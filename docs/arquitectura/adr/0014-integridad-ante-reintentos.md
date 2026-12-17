# ADR-0014 · Integridad ante reintentos: idempotencia y aviso en la misma transacción

- **Estado:** Propuesta
- **Fecha:** 14/12/2026
- **Responsable:** Martín
- **Relacionado:** [ADR-0007](0007-plataforma-typescript-expo-y-supabase.md), [ADR-0012](0012-whatsapp-con-la-cloud-api-de-meta.md), RF-ACT-01, RF-MED-03, RF-MED-04, RF-AVI-01 a 03, RNF04 de la presentación (integridad), QS9, SEC-11

## Contexto

Varias personas cuidan a la misma, con celulares que pierden señal, y Meta reenvía un webhook si no recibe respuesta a tiempo. Un registro se puede romper sin que nadie lo note de tres maneras (RNF04 de la presentación del 26/11):

- **Un reintento duplica.** Alguien toca «Tomada» dos veces o Meta reenvía el mismo botón: la toma queda anotada dos veces y el stock baja dos unidades (RF-MED-04).
- **Dos personas responden a la vez.** Rosa marca «Tomada» en la app y Antonio en WhatsApp.
- **Se guarda la tarea pero no su aviso**, o al revés: la toma está en la agenda y nadie recibe el recordatorio.

Además, una respuesta de WhatsApp que no viene de Meta, o que llega para una toma que ya cambió, no puede registrar nada (SEC-11 del plan de seguridad).

## Opciones consideradas

1. **Confiar en la interfaz** (deshabilitar el botón después de tocarlo): es simple, pero no cubre los reenvíos de Meta ni dos teléfonos.
2. **Idempotencia y restricciones en la base:** cada escritura que se puede repetir lleva una clave, la base rechaza el duplicado y la tarea se guarda con su aviso en una sola transacción. Pide un poco más de diseño en cada tabla.
3. **Una cola de eventos aparte** que entregue cada mensaje exactamente una vez: es más de lo que el piloto necesita y es un componente más para operar.

## Decisión

Opción 2: las reglas de integridad viven en Postgres, igual que los permisos (ADR-0007).

| Caso | Mecanismo |
| --- | --- |
| La app reintenta una confirmación | La app genera una clave de idempotencia por acción. La API la guarda con una restricción única; si la clave llega repetida, devuelve el resultado anterior sin volver a escribir |
| Dos respuestas para la misma toma | Cada toma programada tiene un solo registro de estado. La API lo cambia solo si sigue «Sin registrar», en la misma transacción que descuenta del stock la cantidad por toma que indica el plan (medio comprimido, 20 gotas, 5 ml; decisión del 17/12). El stock se guarda en la misma unidad que el plan y no puede quedar negativo. La segunda respuesta encuentra la toma registrada y no escribe |
| Meta reenvía un webhook | `whatsapp-webhook` verifica la firma de Meta (encabezado `X-Hub-Signature-256`) y guarda el identificador del mensaje con una restricción única. Si el mensaje se repite, responde 200 y lo descarta |
| Respuesta tardía o desde otro número | Se acepta solo si viene del destinatario de ese aviso y la toma sigue vigente. Si no, se descarta y queda en la auditoría |
| Confirmar una tarea y programar su aviso | Una sola transacción guarda la tarea, quién la confirmó y su aviso pendiente. Después el trabajador de la cola (ADR-0007) manda el aviso, y antes de mandarlo vuelve a comprobar la hora, la vigencia, el destinatario y el permiso |

## Consecuencias

- **Más fácil:** un toque repetido o un reenvío de Meta no cambia nada, y no quedan tareas sin aviso.
- **Más difícil:** cada endpoint que escribe tiene que aceptar la clave, y cada tabla de estados necesita su restricción única. Va en la plantilla de los módulos de la API (ADR-0013).
- **A vigilar:** si el trabajador se cae después de mandar un aviso y antes de marcarlo como enviado, el aviso sale dos veces. Se acepta (decisión del 15/12): es mejor un aviso repetido que una toma sin aviso. Para que el segundo mensaje no parezca otra pastilla, el recordatorio dice la hora de la toma («tu toma de las 8:00», ADR-0012), y la toma se registra una sola vez.
- **Cómo se verifica:** con pruebas de integración que reenvían una confirmación, responden desde dos sesiones a la vez y repiten un webhook con la firma correcta y con una falsa. Cada caso tiene que terminar en una sola toma y una sola unidad menos de stock. Forma parte de SEC-11 y de QS9.
