# ADR-0010 · Recuperación con filtros en Postgres y búsqueda de texto, sin índice vectorial en el POC

- **Estado:** Propuesta
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0003](0003-autorizacion-antes-de-recuperar-en-el-rag.md) (reemplaza el mecanismo de su opción 3; el principio sigue), [ADR-0009](0009-claude-por-la-api-de-anthropic.md), [ADR-0015](0015-costo-del-piloto-por-tarea.md) (cambia cuánto se le pasa al modelo, 17/12), QS1, QS2, QS4, riesgo R5

## Contexto

ADR-0003 fija que la autorización va **antes** de recuperar: la API arma el filtro con la identidad de la sesión y el asistente solo ve lo que ese filtro permite. Faltaba decidir cómo se recupera (el «índice vectorial» de ADR-0005).

El volumen de una familia es chico: decenas de medicamentos, turnos y documentos. Aun con 100 documentos ya extraídos a texto, son unos 50.000 tokens, y el modelo acepta un millón.

**Actualizado el 17/12.** Que la familia entre en el contexto no quiere decir que convenga mandarla entera. El contexto se paga en cada pregunta y casi nunca queda en caché, porque las preguntas llegan espaciadas: con 20.000 tokens por pregunta, el asistente cuesta unos USD 250 al mes para 50 familias, y es lo que más pesa en el costo del piloto ([ADR-0015](0015-costo-del-piloto-por-tarea.md)).

## Opciones consideradas

1. **pgvector en la misma base, con embeddings de Voyage AI** (`voyage-4`, unos USD 0,06 por millón de tokens): búsqueda por significado bajo los mismos permisos. Agrega un proveedor más, y por lo tanto una transferencia más que consentir.
2. **Base vectorial aparte** (Pinecone, Qdrant): los permisos quedan en otro sistema y hay que sincronizarlos. Contradice el espíritu de ADR-0003.
3. **Filtros en Postgres y búsqueda de texto en español:** la consulta corre con la identidad de la persona y bajo RLS, filtra por integrante, tipo y fechas, y ordena con la búsqueda de texto de Postgres (configuración `spanish`). Lo recuperado se pasa entero al modelo, con citas.

## Decisión

Opción 3 en el POC y en el piloto, con un límite de contexto por pregunta (actualizado el 17/12, junto con ADR-0015). La consulta, con la identidad de la sesión y bajo RLS, arma el contexto en dos partes:

| Parte | Qué lleva | Por qué |
| --- | --- | --- |
| Lo vigente, siempre | De los integrantes por los que se pregunta: la medicación activa con su plan y la agenda de los próximos 7 días | Es lo que más se pregunta, ocupa poco y no depende de que la búsqueda acierte |
| Lo más relevante | Documentos, estudios e historial ordenados por la búsqueda de texto (`ts_rank`, configuración `spanish`), hasta completar unos 5.000 tokens en total | El resto de la familia no se manda |

Las dos partes van como bloques `search_result` con citas, igual que antes (ADR-0009). Si una pregunta no menciona a ningún integrante, lo vigente es el de todos los integrantes que la persona puede ver. El límite de 5.000 tokens es el punto de partida: se ajusta con el set de evaluación.

**Disparadores para sumar la opción 1:** que el set de evaluación muestre preguntas que fallan por no encontrar el registro correcto: más de 2 de las 20 preguntas con sinónimos (por ejemplo, «la pastilla de la presión» por «enalapril»), o más de 2 de las 50 preguntas con respuesta en las que el registro con el dato quedó afuera del contexto. Antes de sumar pgvector se prueba subir el límite de tokens, que es más barato que un proveedor nuevo. En ese caso se agrega pgvector a la misma base, bajo las mismas políticas RLS, y se actualiza el consentimiento.

## Consecuencias

- **Más fácil:** la recuperación usa los mismos permisos que el resto de la API (no hay un segundo lugar donde fallar), sin proveedor extra y con respuestas auditables: se puede ver exactamente qué registros recibió el modelo.
- **Más difícil:** la búsqueda por palabras no entiende sinónimos. Lo compensamos guardando, al extraer, el nombre comercial, el principio activo y para qué sirve cada medicamento.
- **Más difícil (desde el 17/12):** con el límite, un registro relevante puede quedar afuera si la búsqueda por palabras no lo encuentra. Antes eso no podía pasar, porque la familia iba entera. Por eso lo vigente va siempre y la métrica de registros que no llegaron al modelo se mide en cada corrida del set.
- **A vigilar:** el tamaño del contexto por pregunta, porque afecta el costo (ADR-0009, ADR-0015), y la proporción de respuestas «no lo encontré» en el piloto: si sube, puede ser el límite y no la falta del dato.
- **Cómo se verifica:** la prueba de fuga entre usuarios de QS1 y QS2 corre sobre la consulta de recuperación real, con dos familias y dos roles de prueba, en cada PR. El set de evaluación mide, para cada pregunta con respuesta, si el registro con el dato llegó al modelo.
