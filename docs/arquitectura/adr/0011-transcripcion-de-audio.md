# ADR-0011 · Audios transcritos por un servicio externo, elegido con una prueba propia

- **Estado:** Propuesta
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0004](0004-la-ia-propone-y-una-persona-confirma.md), [ADR-0008](0008-region-de-datos-y-ley-18331.md), [ADR-0009](0009-claude-por-la-api-de-anthropic.md), QS5

## Contexto

El asistente entiende mensajes, audios y fotos. La API de Claude acepta texto, imágenes y documentos, pero **no audio**. Hace falta pasar el audio a texto antes, y en español rioplatense, con nombres de medicamentos.

Las comparaciones publicadas están hechas casi siempre por los propios proveedores y no miden el español rioplatense. Ubican a `gpt-4o-transcribe` de OpenAI y a Scribe de ElevenLabs entre los más precisos, y a Deepgram Nova-3 como el más rápido.

## Opciones consideradas

1. **OpenAI `gpt-4o-transcribe`:** preciso, unos USD 0,006 por minuto.
2. **ElevenLabs Scribe:** muy buen resultado en español según su propia medición, precio parecido.
3. **Deepgram Nova-3:** el más rápido, con menor precisión según las comparaciones.
4. **Dictado del propio celular:** gratis, pero solo sirve si la persona habla dentro de la app, no para los audios que llegan por otros medios.

## Decisión

El código habla con una interfaz `Transcriptor` y no con un proveedor concreto. El proveedor se elige con una **prueba de una tarde:** 20 audios grabados por el equipo con datos ficticios, al estilo de las familias («Mamá toma el enalapril de 10 a las 8 y a las 20»), midiendo el acierto en nombres de medicamentos, dosis y horarios.

Candidato inicial: `gpt-4o-transcribe`. Para cumplir ADR-0004, la transcripción se le muestra a la persona antes de extraer, y **el audio se borra** cuando la persona confirma lo que se extrajo.

## Consecuencias

- **Más fácil:** cambiar de proveedor es cambiar un adaptador.
- **Más difícil:** es un proveedor más, que entra en el consentimiento y en los contratos de encargado (ADR-0008).
- **A vigilar:** el acierto en nombres de medicamentos, que es donde más se equivocan estos servicios.
- **Cómo se verifica:** los 20 audios de la prueba entran al set de evaluación y corren con cada cambio del adaptador.
