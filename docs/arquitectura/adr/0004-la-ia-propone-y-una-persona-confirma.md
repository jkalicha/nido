# ADR-0004 · La IA propone y una persona confirma

- **Estado:** Aceptada
- **Fecha:** 12/11/2026 (decisión de producto); registrada el 04/12/2026
- **Responsable:** Juan
- **Relacionado:** RNF-CLI-02, RNF-CLI-03, RNF-CLI-04, RF-DOC-04, QS4, QS5, SEC-05, SEC-08, riesgo R2

## Contexto

La IA lee fotos de indicaciones y recetas, y responde preguntas. Un dato mal extraído (una dosis) o una respuesta que interpreta un resultado puede dañar a alguien. La experta y las sesiones del 11/11 coincidieron: organizar sí, interpretar no.

## Opciones consideradas

1. La IA guarda directamente lo que extrae: más rápido, inaceptable para la seguridad del paciente.
2. **La IA propone, muestra de dónde salió cada dato y una persona confirma;** lo ilegible queda marcado y nunca se inventa.

## Decisión

Opción 2, para todo dato que la IA produce y para toda acción que escribe (crear, cambiar o borrar tareas). El asistente no tiene herramientas que escriban sin confirmación (OWASP LLM03, edición 2026).

## Consecuencias

- Un paso más para la persona; se compensa con datos precargados y la fuente visible.
- Se mide con «0 datos guardados sin confirmar» y el acierto por campo antes de confirmar.
