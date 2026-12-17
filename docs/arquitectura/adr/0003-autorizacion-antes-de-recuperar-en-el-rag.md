# ADR-0003 · Autorización antes de recuperar en el RAG

- **Estado:** Propuesta
- **Fecha:** 04/12/2026
- **Responsable:** Martín y Joaquín
- **Relacionado:** RF-PER-02, RF-PER-04, RF-PER-07, RF-ASI-04, RNF-PRI-01, QS2, SEC-03, SEC-09, SEC-10, riesgo R5

## Contexto

El asistente responde con los documentos de la familia. Dentro de una misma familia, cada persona ve cosas distintas (agenda, salud, medicación, documentos «Solo yo»). Si el modelo recibe un fragmento que la persona no puede ver, ya hay una fuga, aunque después se intente filtrar la respuesta (OWASP LLM02 y LLM09, edición 2026).

## Opciones consideradas

1. **Filtrar la respuesta después del modelo:** el modelo ya vio datos no autorizados; un prompt ingenioso los saca. Descartada.
2. **Un índice por persona:** aislamiento fuerte, pero duplica documentos compartidos y hace lenta la revocación.
3. **Un índice por familia, con metadatos de permiso en cada fragmento** (persona dueña, nivel, «Solo yo»), y un filtro que arma la API con la identidad de la sesión y se aplica en la consulta al índice.

## Decisión

Opción 3. La identidad sale de la sesión, nunca del texto de la pregunta. El servicio del asistente no puede consultar el índice sin el filtro que le pasa la API. Revocar un permiso actualiza los metadatos en la misma operación.

## Consecuencias

- Ningún fragmento no autorizado llega al modelo: se verifica con SEC-03, SEC-09 y SEC-10 (meta: 0).
- El motor de índice elegido tiene que soportar filtros por metadatos en la búsqueda (criterio de ADR-0005).
- Hay que probar la latencia del filtro con familias grandes en el POC.
- **Actualizado el 17/12:** la autorización también vale para la historia de la conversación. Cada turno guarda los registros que recibió y citó (`turn_sources`), y los turnos que citan algo que la persona ya no puede ver no vuelven al modelo (SEC-09). Pedir un registro sin permiso devuelve 404, igual que si no existiera (RNF-PRI-01).
- **Actualizado el 12/12:** [ADR-0010](0010-recuperacion-sin-indice-vectorial-en-el-poc.md) reemplaza el mecanismo de la opción 3: en el POC no hay índice, y el filtro lo aplica RLS en la consulta de recuperación. El principio de esta decisión sigue: la identidad sale de la sesión y la autorización va antes de recuperar.
