# ADR-0010 · Recuperación con filtros en Postgres y búsqueda de texto, sin índice vectorial en el POC

- **Estado:** Propuesta
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0003](0003-autorizacion-antes-de-recuperar-en-el-rag.md) (reemplaza el mecanismo de su opción 3; el principio sigue), [ADR-0009](0009-claude-por-la-api-de-anthropic.md), QS1, QS2, QS4, riesgo R5

## Contexto

ADR-0003 fija que la autorización va **antes** de recuperar: la API arma el filtro con la identidad de la sesión y el asistente solo ve lo que ese filtro permite. Faltaba decidir cómo se recupera (el «índice vectorial» de ADR-0005).

El volumen de una familia es chico: decenas de medicamentos, turnos y documentos. Aun con 100 documentos ya extraídos a texto, son unos 50.000 tokens, y el modelo acepta un millón.

## Opciones consideradas

1. **pgvector en la misma base, con embeddings de Voyage AI** (`voyage-4`, unos USD 0,06 por millón de tokens): búsqueda por significado bajo los mismos permisos. Agrega un proveedor más, y por lo tanto una transferencia más que consentir.
2. **Base vectorial aparte** (Pinecone, Qdrant): los permisos quedan en otro sistema y hay que sincronizarlos. Contradice el espíritu de ADR-0003.
3. **Filtros en Postgres y búsqueda de texto en español:** la consulta corre con la identidad de la persona y bajo RLS, filtra por integrante, tipo y fechas, y ordena con la búsqueda de texto de Postgres (configuración `spanish`). Lo recuperado se pasa entero al modelo, con citas.

## Decisión

Opción 3 en el POC y en el piloto. Si una familia pasa de unos 100.000 tokens de contexto, se ordena por relevancia y se recorta.

**Disparadores para sumar la opción 1:** que el set de evaluación muestre preguntas que fallan por no encontrar el registro correcto (por ejemplo, sinónimos como «la pastilla de la presión» por «enalapril»), o que una familia supere el límite de contexto. En ese caso se agrega pgvector a la misma base, bajo las mismas políticas RLS, y se actualiza el consentimiento.

## Consecuencias

- **Más fácil:** la recuperación usa los mismos permisos que el resto de la API (no hay un segundo lugar donde fallar), sin proveedor extra y con respuestas auditables: se puede ver exactamente qué registros recibió el modelo.
- **Más difícil:** la búsqueda por palabras no entiende sinónimos. Lo compensamos guardando, al extraer, el nombre comercial, el principio activo y para qué sirve cada medicamento.
- **A vigilar:** el tamaño del contexto por pregunta, porque afecta el costo (ADR-0009).
- **Cómo se verifica:** la prueba de fuga entre usuarios de QS1 y QS2 corre sobre la consulta de recuperación real, con dos familias y dos roles de prueba, en cada PR.
