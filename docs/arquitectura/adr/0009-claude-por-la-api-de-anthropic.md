# ADR-0009 · Claude por la API de Anthropic para la extracción y el asistente

- **Estado:** Propuesta
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0003](0003-autorizacion-antes-de-recuperar-en-el-rag.md), [ADR-0004](0004-la-ia-propone-y-una-persona-confirma.md), [ADR-0008](0008-region-de-datos-y-ley-18331.md), [seguridad de la IA](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/05-seguridad-ia-y-datos.md), QS3, QS4, QS5, riesgos R5 y R6

## Contexto

La IA cumple dos tareas: **extraer** datos de fotos de recetas y estudios (medicamento, dosis, frecuencia, fechas), con al menos 90 % de acierto por campo crítico (QS5), y **responder preguntas** de la familia citando la fuente y sin opinar sobre lo clínico (QS3, QS4). Los datos son de salud, así que importa qué guarda el proveedor y si entrena con ellos.

Lo que dice la documentación de Anthropic (consultada el 11/12):

- El contenido de las conversaciones **no se guarda por defecto** y **nunca se usa para entrenar** sin permiso expreso. La excepción son los «Covered Models» (Fable y Mythos), que exigen guardar 30 días: no los usamos.
- `inference_geo: "us"` mantiene el procesamiento en EE. UU.; los datos en reposo ya están solo en EE. UU.
- Hay funciones que **guardan datos**: Files API (hasta que se borran), Batch (29 días), ejecución de código (hasta 30 días) y Managed Agents (sesiones que persisten).
- La API no acepta audio como entrada ([ADR-0011](0011-transcripcion-de-audio.md)).

## Opciones consideradas

1. **API directa de Anthropic:** todas las funciones apenas salen, `inference_geo`, y Anthropic es el encargado de datos.
2. **Claude en Amazon Bedrock o Vertex AI:** el encargado pasa a ser AWS o Google. Tiene sentido si el resto estuviera en esa nube, pero no es nuestro caso.
3. **Otro proveedor (OpenAI, Gemini):** habría que rehacer el diseño del asistente, pensado para Claude, sin una ventaja clara.

## Decisión

Opción 1, con estas reglas:

| Tema | Regla |
| --- | --- |
| SDK | `@anthropic-ai/sdk` oficial, siempre desde el servidor (nunca desde la app) |
| Modelo | `claude-opus-5-5` para extraer y para responder. Pasar a un modelo más barato (`claude-sonnet-5-5`, `claude-haiku-5-5`) es una decisión del equipo, y solo si el set de evaluación muestra el mismo acierto |
| Esfuerzo | Se fija explícito en cada llamada (`output_config.effort`) y se ajusta con el set de evaluación |
| Extracción | Salida estructurada (`output_config.format`) con un esquema. **El esquema nunca lleva datos de salud**: solo nombres de campos |
| Respuestas | Los registros que la API autorizó se pasan como bloques `search_result` con citas activadas; la app muestra la cita junto a cada afirmación (QS4) |
| Llamada del asistente | Una llamada a la Messages API por pregunta, en la función `asistente`, con la pregunta y los registros que ya filtró la API. El modelo no tiene herramientas (decisión del 12/12, [guía de la revisión § 5.5](../guia-de-revision.md#55--agentes-y-herramientas)). **No usamos Managed Agents**: guarda las sesiones y saca la recuperación de nuestro control (ADR-0003) |
| Funciones que no se usan con datos de salud | Files API, Batch, ejecución de código, message threads y herramientas web. Las imágenes se mandan dentro de la solicitud |
| Rechazos | Se revisa `stop_reason` antes de leer la respuesta; si el modelo rechaza, la app ofrece seguir sin IA |
| Costo | Caché de prompts para la parte fija (instrucciones y esquemas). Cada solicitud registra tokens y costo por familia |

Las guardas clínicas (no opinar, derivar al médico) van en el prompt del sistema y en la clasificación de la pregunta, que cambia la respuesta por un texto fijo (guía § 5.2). Se prueban con la batería de seguridad (SEC-02, SEC-06).

### Costo estimado del piloto (50 familias)

| Uso | Supuesto | USD por mes |
| --- | --- | --- |
| Extracción | 20 documentos por familia al mes, unos 3.000 tokens de entrada y 500 de salida cada uno | 25 a 35 |
| Asistente | 10 preguntas por familia a la semana, unos 20.000 tokens de contexto (mayormente en caché) y 800 de salida | 100 a 250 |
| **Total con el recargo de EE. UU.** | | **140 a 310** |

Son estimaciones con los precios publicados (Opus 5.5: USD 4 por millón de tokens de entrada, 20 de salida y 0,20 por lectura de caché). Se reemplazan por el costo real medido en la etapa 1.

## Consecuencias

- **Más fácil:** una sola relación con un proveedor; el procesamiento y el guardado quedan en EE. UU., como pide ADR-0008.
- **Más difícil:** dependemos de Anthropic. La contingencia de R5 sigue en pie: apagar el asistente y seguir con la búsqueda simple.
- **A vigilar:** el costo por familia activa y el acierto de la extracción. Con estos supuestos el costo pasa la meta: [ADR-0015](0015-costo-del-piloto-por-tarea.md) propone Sonnet 5.5 en el asistente, con menos contexto, y deja Opus 5.5 en la extracción, si el set de evaluación da el mismo acierto. El contexto de la familia casi nunca queda en caché, porque las preguntas llegan espaciadas: la caché sirve para la parte fija del prompt. Según su tarjeta del sistema (§ 6.5.1), Opus 5.5 sigue más que Opus 5 las instrucciones escondidas en texto pegado: los mensajes pegados y las transcripciones se limpian de caracteres invisibles y se prueban en la batería ([guía de la revisión § 5.1](../guia-de-revision.md#51--modelos)).
- **Cómo se verifica:** un set de evaluación con al menos 50 recetas y estudios **ficticios** y 50 preguntas con su respuesta esperada. Corre en CI cada vez que cambia un prompt ([ADR-0013](0013-repositorio-y-trabajo-con-agentes.md)).
