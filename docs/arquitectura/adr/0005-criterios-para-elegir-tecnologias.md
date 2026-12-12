# ADR-0005 · Criterios y matriz para elegir tecnologías

- **Estado:** Propuesta
- **Fecha:** 26/11/2026
- **Responsable:** Martín
- **Relacionado:** RNF-PRI-03 a 05, RNF-PLA-01 a 04, riesgos R4, R5 y R8

## Contexto

Todavía no elegimos tecnologías, a propósito: primero fijamos los criterios. Las decisiones abiertas son la nube y la región de los datos, el proveedor del modelo, el motor del índice vectorial y la tecnología de la app (móvil y web).

## Opciones consideradas

1. **Elegir cada tecnología por separado**, con la experiencia del equipo: es rápido, pero cada elección se justifica con una vara distinta y cuesta defenderla.
2. **Fijar criterios con peso antes de comparar** y puntuar cada opción con ellos: lleva más trabajo, pero todas las elecciones se justifican igual y se ve qué pesó.

## Decisión

Opción 2, con los criterios y pesos que siguen.

### Criterios y pesos (propuestos, a acordar)

| Criterio | Peso | Qué se evalúa |
| --- | --- | --- |
| Datos de salud | 25 % | Región de los datos, cifrado, cumplimiento de la Ley 18.331, transferencia internacional |
| IA | 25 % | El proveedor no entrena con los datos; soporte de filtros por metadatos en el índice (ADR-0003); calidad de extracción en español rioplatense |
| Canal | 15 % | Soporte probado para la API de WhatsApp Business y notificaciones push |
| Equipo | 15 % | Experiencia previa o aprendizaje acotado con un spike |
| Costo | 10 % | Costo por familia activa sostenible durante el piloto |
| Madurez | 10 % | Comunidad, documentación, mantenimiento activo |

Cada opción se puntúa de 1 a 5 por criterio; gana el mayor puntaje ponderado, salvo que una opción no cumpla un criterio de datos de salud (eso la descarta).

### Matriz (propuesta del 11/12)

| Decisión | Opciones a comparar | Resultado |
| --- | --- | --- |
| Nube y región | Supabase, AWS, Firebase; UE, San Pablo, EE. UU. | Supabase en EE. UU. este ([ADR-0007](0007-plataforma-typescript-expo-y-supabase.md), [ADR-0008](0008-region-de-datos-y-ley-18331.md)) |
| Proveedor del modelo | Anthropic directo, Bedrock o Vertex, OpenAI o Gemini | Claude por la API de Anthropic ([ADR-0009](0009-claude-por-la-api-de-anthropic.md)) |
| Índice vectorial | pgvector, base vectorial aparte, búsqueda en Postgres | Sin índice vectorial en el POC ([ADR-0010](0010-recuperacion-sin-indice-vectorial-en-el-poc.md)) |
| App móvil y web | Expo, nativo por plataforma, web | Expo ([ADR-0007](0007-plataforma-typescript-expo-y-supabase.md)) |

## Consecuencias

- Cada fila de la matriz, al decidirse, genera su propio ADR con el puntaje.
- **Al 12/12:** solo [ADR-0007](0007-plataforma-typescript-expo-y-supabase.md) tiene el puntaje; puntuar las demás filas queda abierto.
