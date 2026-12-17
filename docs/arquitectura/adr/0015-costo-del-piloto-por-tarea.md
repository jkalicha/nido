# ADR-0015 · Bajar el costo del piloto: cada tarea con el modelo y el canal que le alcanza

- **Estado:** Propuesta
- **Fecha:** 17/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0009](0009-claude-por-la-api-de-anthropic.md), [ADR-0010](0010-recuperacion-sin-indice-vectorial-en-el-poc.md), [ADR-0011](0011-transcripcion-de-audio.md), [ADR-0012](0012-whatsapp-con-la-cloud-api-de-meta.md), [ADR-0014](0014-integridad-ante-reintentos.md), [guía de la revisión § 3.4 y § 5.1](../guia-de-revision.md), QS3, QS4, QS5, SEC-13, riesgo R4

## Contexto

Con los supuestos de ADR-0009, el piloto cuesta entre USD 3,90 y 8,10 por familia al mes. El precio es USD 4,99 y la meta es ≤ USD 3 en total y ≤ USD 1,50 en IA (guía § 3.4). Así como está, Nido pierde plata con cada familia.

Rehicimos la cuenta para 50 familias, con 10 preguntas por familia a la semana (unas 2.170 al mes) y 20 documentos por familia al mes. Salen tres cosas:

- **El que pesa es el asistente, no la extracción.** La extracción con Opus 5.5 cuesta unos USD 28 al mes. El asistente cuesta unos USD 250.
- **La caché no cubre el contexto de la familia.** ADR-0009 supone 20.000 tokens de contexto «mayormente en caché». Pero la caché dura 5 minutos y las preguntas de una familia llegan espaciadas, así que esos 20.000 tokens se pagan casi siempre a precio completo (USD 4 por millón con Opus). La caché sí sirve para la parte fija: instrucciones, esquemas y textos de las guardas.
- **El riesgo no está repartido igual.** Leer mal una receta es el riesgo principal (QS5) y justifica el mejor modelo. El asistente responde con citas, solo con registros ya confirmados, y dice «no lo encontré» si no hay fuente (QS3, QS4). Un modelo más barato tiene menos para romper ahí.

En WhatsApp, cada recordatorio es una plantilla de utilidad de unos USD 0,011 (ADR-0012). Hasta septiembre de 2026, las plantillas de utilidad enviadas dentro de la ventana de 24 horas eran gratis. Desde el 01/10/2026 Meta las cobra de nuevo, según Twilio y SleekFlow; la página de Meta todavía dice otra cosa, así que hay que confirmarlo. Por eso no contamos con esa ventana para ahorrar.

Precios usados, en USD por millón de tokens de entrada y de salida, consultados el 16/12: Opus 5.5, 4 y 20; Sonnet 5.5, 2 y 10; Haiku 5.5, 0,10 y 0,50 con prompts de hasta 100.000 tokens.

## Opciones consideradas

1. **Seguir con Opus 5.5 para todo y decidir con el costo medido en la etapa 1.** No cambia nada del diseño, pero arrancamos el piloto con unos USD 5,60 por familia solo en IA, por encima del precio.
2. **Pasar todo a Sonnet 5.5.** Baja la IA a la mitad, pero también la extracción, que es justo donde un error no se compensa con lo que se ahorra (QS5). Y aun así queda entre USD 2,50 y 5,00 por familia.
3. **Cada tarea con el modelo y el canal que le alcanza.** Opus en la extracción; en el asistente, menos contexto, Sonnet y respuestas sin IA cuando el dato es exacto; en WhatsApp, solo para quien no usa la app y con tomas agrupadas.
4. **Limitar las preguntas por familia o subir el precio.** Funciona, pero lo pagan las familias y es una decisión de producto, no de arquitectura. Queda como red de seguridad: un tope por familia que avisa cuando se pasa.

## Decisión

**Opción 3**, con la opción 4 como tope de seguridad. El reparto de modelos (Sonnet en el asistente, Opus en la extracción) lo eligió el equipo el 17/12. Cada paso que cambia de modelo se adopta solo si el set de evaluación da el mismo acierto, como ya pide ADR-0009.

| Tarea | Regla | Por qué |
| --- | --- | --- |
| Extracción de recetas y estudios | Sigue en `claude-opus-5-5`. La imagen se achica y se recorta antes de mandarla | Es el riesgo principal (QS5) y cuesta poco del total |
| Clasificar la pregunta | `claude-haiku-5-5` decide si va a una respuesta directa, a una guarda clínica o al asistente | Cuesta menos de un centavo de dólar cada 100 preguntas. Las siete categorías clínicas siguen devolviendo su texto fijo |
| Respuestas directas | Lo que se responde con un dato exacto (horario de una toma, qué hay hoy o mañana, cuántos días alcanza el stock) sale de una consulta SQL bajo RLS y una plantilla, con la cita al registro. No llama al modelo | Estimamos un 30 % de las preguntas. Es más rápido y no puede inventar |
| Asistente | `claude-sonnet-5-5`. Recibe lo vigente (medicación activa y agenda de los próximos 7 días) y los registros más relevantes según la búsqueda de texto, hasta unos 5.000 tokens en total, no la familia entera (ADR-0010). Esfuerzo bajo, fijado en cada llamada, y tope a la salida | El contexto era el motor del costo |
| Caché | La parte fija del prompt va en caché | Es lo único que se repite entre preguntas |
| Batch API (50 % menos) | Solo para correr el set de evaluación, que usa datos ficticios | ADR-0009 no lo permite con datos de salud |
| Recordatorios | Push a quien tiene la app. WhatsApp solo a quien no la usa, como Antonio. Las tomas de una misma persona a la misma hora van en un solo mensaje | Baja la cantidad de plantillas sin dejar afuera a nadie |
| Tope por familia | Un límite mensual de preguntas al asistente por familia, alto, que avisa al equipo cuando se pasa. Las respuestas directas no cuentan | Si una familia usa mucho más de lo previsto, el costo no se dispara |

### Costo estimado con esta decisión (50 familias, USD por mes)

| Paso | Asistente | IA total | IA por familia |
| --- | --- | --- | --- |
| Hoy: Opus con la familia entera (20.000 tokens sin caché) | 251 | 279 | 5,59 |
| 1. Solo los registros relevantes (5.000 tokens) | 121 | 149 | 2,99 |
| 2. El asistente pasa a Sonnet 5.5 | 61 | 89 | 1,77 |
| 3. Esfuerzo bajo y tope a la salida | 43 | 71 | 1,43 |
| 4. Un 30 % de las preguntas se responde sin IA | 31 | 59 | **1,17** |

La extracción queda en unos USD 28 en todos los pasos. Cada pregunta se calculó con unos 1.000 tokens de razonamiento y respuesta (1.800 antes del paso 3).

| Rubro | Antes | Con esta decisión |
| --- | --- | --- |
| Supabase Pro | 25 | 25 |
| Claude | 140 a 310 | unos 60 |
| WhatsApp | 30 a 60 | unos 16 (supuesto: 40 % de las personas por WhatsApp y 1,5 tomas por mensaje; se mide en la etapa 1) |
| Transcripción | menos de 10 | menos de 10 |
| Expo, Sentry, PostHog | 0 a 20 | 0 a 20 |
| Tiendas y dominio | unos 10 | unos 10 |
| **Total** | **unos 225 a 475** | **unos 115 a 140, o USD 2,30 a 2,80 por familia** |

Son estimaciones. Se reemplazan por el costo medido en la etapa 1.

## Consecuencias

- **Más fácil:** el piloto queda por debajo de la meta de USD 3 por familia con 50 familias, con margen bajo el precio. Las respuestas directas son más rápidas que el asistente y no pueden inventar.
- **Más difícil:**
  - Hay tres modelos en vez de uno. Todos viven en `packages/ia`, detrás de la misma interfaz (ADR-0013), y cada solicitud registra qué modelo usó.
  - El clasificador es una pieza más que puede equivocarse. Si manda a respuesta directa algo que no lo era, la plantilla no tiene el dato y la pregunta pasa al asistente.
  - Mandar solo los registros relevantes rompe un supuesto de ADR-0010: que la familia entera entra en el contexto. Desde ahora, «preguntas cuya respuesta estaba en un registro que no llegó al modelo» deja de dar 0 por construcción y hay que medirla. Si pasa el disparador (más de 2 de las 20 preguntas con sinónimos), se prueba subir el límite y después se suma pgvector. ADR-0010 ya está actualizado con esta regla, y agrega que lo vigente (la medicación activa y la agenda de los próximos 7 días) va siempre, aunque la búsqueda no lo encuentre.
  - Un mensaje con varias tomas necesita su propia regla con los botones. «Tomada» registra cada toma del mensaje con su propia clave de idempotencia (ADR-0014), y quien tomó solo algunas lo marca en la app o con «No puedo».
- **A vigilar:**
  - **Los costos fijos.** Con 10 familias, Supabase y las tiendas ya dan unos USD 3,50 por familia. La meta se cumple recién desde unas 20 familias.
  - **Las tarifas de Meta (R4).** Que la plantilla de utilidad dentro de la ventana se cobre desde el 01/10/2026 se confirma en la tarifa oficial de Meta, junto con la tarifa de Uruguay (ADR-0012).
  - **La cantidad de preguntas por semana.** El supuesto de 10 no sale de un dato medido, y el costo del asistente escala con él. Se deja en 10 y se reemplaza con lo que se mida en la etapa 1 (decisión del 17/12).
  - **Cuántas personas usan WhatsApp.** El 40 % es un supuesto, no un dato: se mide en la etapa 1 (decisión del 17/12). Cada 10 puntos más mueven unos USD 4 al mes.
- **Cómo se verifica:**
  - El set de evaluación se corre con Opus y con Sonnet en el asistente. Sonnet se adopta si da el mismo acierto en citas (≥ 95 %), «no lo encontré» (≥ 95 %) y guardas clínicas (100 %).
  - El set de clasificación mide que Haiku mande a la guarda las 70 preguntas clínicas y que no marque como clínicas más de 3 de las 30 consultas válidas.
  - El registro de cada solicitud (`ai_request_metrics`: tokens, modelo, costo y latencia, sin texto clínico) da el costo real por familia. El tope de USD 2.000 del piloto mantiene sus alertas al 50 y al 80 % (SEC-13).

Fuentes de las tarifas de WhatsApp: [Meta](https://developers.facebook.com/docs/whatsapp/pricing), [Twilio](https://support.twilio.com/hc/en-us/articles/53100480177819-Notice-Changes-to-WhatsApp-s-Pricing-October-2026), [SleekFlow](https://sleekflow.io/blog/whatsapp-business-price).
