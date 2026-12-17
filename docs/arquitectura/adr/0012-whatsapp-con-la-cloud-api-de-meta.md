# ADR-0012 · WhatsApp con la Cloud API de Meta, sin intermediarios

- **Estado:** Propuesta
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0002](0002-asistente-en-la-app-y-whatsapp-para-avisos.md), [ADR-0008](0008-region-de-datos-y-ley-18331.md), RF-AVI-01 a 05, RF-COO-02, RNF-PRI-02 (excepción), QS9, SEC-11, [ADR-0014](0014-integridad-ante-reintentos.md), riesgo R4

## Contexto

Según ADR-0002, WhatsApp se usa para avisos con botones y el asistente vive en la app. Además, los adultos mayores van a usar Nido «con algo simple», sobre todo desde WhatsApp (respuesta del equipo, 11/12). Por lo tanto WhatsApp es **el canal principal de los adultos mayores**.

Lo que encontramos:

- Meta cobra por mensaje de plantilla. Uruguay está en el grupo «Resto de Latinoamérica»: un mensaje de utilidad cuesta unos USD 0,0113, según agregadores que citan la tarifa vigente desde el 01/10/2026 (se confirma en la tarifa oficial de Meta). Las respuestas dentro de la ventana de 24 horas que abrió la persona no se cobran.
- Los intermediarios (Twilio, 360dialog) cobran un recargo por mensaje.
- Para salir de los límites iniciales hay que verificar el negocio en Meta, y eso pide una empresa (ADR-0008, obligación 4).

## Opciones consideradas

1. **Cloud API de Meta directo:** lo más barato y con control total. Hay que hacer la verificación y la aprobación de plantillas nosotros.
2. **Twilio:** más fácil de arrancar, pero con recargo, un proveedor más y otra transferencia que consentir.
3. **Solo push en el POC:** no sirve para los adultos mayores, que son justamente los que usan WhatsApp.

## Decisión

Opción 1.

| Uso | Cómo funciona |
| --- | --- |
| Recordatorio de medicación | Plantilla de utilidad con el nombre del medicamento, la hora de la toma («tu toma de las 8:00», para que un aviso repetido no parezca otra pastilla, ADR-0014) y los mismos tres botones que en la app: «Tomada», «Posponer» y «No puedo» (ADR-0002, RF-AVI-02). **Decisión del equipo (11/12): el recordatorio siempre lleva el nombre**, y el consentimiento lo explica. Es una excepción a RNF-PRI-02: la vista previa de WhatsApp muestra el nombre en la pantalla bloqueada. Los avisos push de la app siguen RNF-PRI-02 y no lo muestran |
| Confirmación | El botón llega al webhook (función `whatsapp-webhook`), que verifica la firma de Meta y descarta los mensajes repetidos (ADR-0014). «Tomada» registra la toma; «Posponer» vuelve a mandar el recordatorio más tarde; «No puedo» avisa a la organizadora para que se lo pida a otra persona (RF-COO-02). Si no hubo respuesta en el plazo configurado, también avisa a la organizadora |
| Adultos mayores sin app | La organizadora los invita desde la app; el adulto mayor acepta respondiendo al primer mensaje (opt-in). No necesita cuenta ni contraseña |
| Inicio de sesión en la app | Código de un solo uso enviado como plantilla de autenticación por nuestra propia integración (hook de envío de Supabase Auth), sin Twilio |
| Mensajes libres | Si alguien le escribe una pregunta a Nido por WhatsApp, recibe un enlace a la app: el asistente no responde por WhatsApp (ADR-0002 y política de Meta, R4) |

Costo estimado del piloto: un adulto mayor con 3 recordatorios por día genera unos 90 mensajes por mes, cerca de USD 1. Con 50 familias y otros avisos, **unos USD 30 a 60 por mes**.

## Consecuencias

- **Más fácil:** costo mínimo y un solo proveedor del canal.
- **Más difícil:** cada plantilla nueva pasa por la aprobación de Meta. Las primeras se piden al comienzo del POC.
- **A vigilar:** cambios en la tarifa o en la política de Meta (R4). El canal está desacoplado del núcleo: si WhatsApp falla, los avisos salen por push.
- **Cómo se verifica:** QS9 de punta a punta (recordatorio, botón, registro de la toma y aviso a la organizadora) en el spike de ADR-0007.
