# ADR-0007 · TypeScript de punta a punta, Expo para la app y Supabase como plataforma

- **Estado:** Propuesta, para discutir en la revisión de arquitectura
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0005](0005-criterios-para-elegir-tecnologias.md) (matriz), [ADR-0006](0006-monolito-modular-y-asistente-aparte.md), [ADR-0003](0003-autorizacion-antes-de-recuperar-en-el-rag.md), RNF-PLA-01 a 04, riesgos R3 y R8

## Contexto

Hay que elegir la tecnología de la app (móvil y web) y la nube. Las fuerzas que pesan:

- **El código lo escriben agentes de IA**, revisados por el equipo. Conviene un lenguaje y un stack que los agentes conozcan muy bien, con tipos estrictos que atrapen errores antes de la revisión humana.
- **Somos una startup de tres personas con unas 15 horas por semana cada una.** La operación tiene que ser mínima.
- **Alcance:** solo Uruguay en los próximos dos años; piloto de 10 a 50 familias con datos reales en 3 o 4 meses (respuesta del equipo, 11/12).
- **Datos de salud de varias personas con permisos distintos:** la autorización tiene que valer en cada consulta, también para el asistente (ADR-0003).
- **Adultos mayores:** usan Nido «con algo simple», sobre todo desde WhatsApp (11/12).

## Opciones consideradas

Puntaje de 1 a 5 por criterio, con los pesos de ADR-0005.

| Criterio (peso) | A. Supabase + Expo | B. AWS (RDS, Lambda, Cognito, S3) + Expo | C. Firebase + Expo |
| --- | --- | --- | --- |
| Datos de salud (25 %) | 4: permisos por fila en Postgres (RLS), cifrado en reposo, región elegible | 5: el control más fino, pero hay que armarlo | 3: reglas de seguridad sobre documentos, sin modelo relacional |
| IA (25 %) | 4: búsqueda de texto y pgvector en la misma base, bajo los mismos permisos | 4: pgvector en RDS, con más piezas | 3: búsqueda vectorial aparte de los permisos |
| Canal (15 %) | 4: funciones para el webhook de WhatsApp; push con Expo | 4 | 4 |
| Equipo (15 %) | 5: TypeScript y SQL, muy conocidos por los agentes; entorno local con un comando | 2: mucha infraestructura como código | 4 |
| Costo (10 %) | 5: plan Pro de USD 25 por mes | 3 | 4 |
| Madurez (10 %) | 4 | 5 | 5 |
| **Total ponderado** | **4,25** | 3,95 | 3,60 |

También se consideró **D. una app web instalable (PWA) y un backend en Python con FastAPI, en contenedores** (propuesta de Martín, 13/12). Aprovecha lo que el equipo hizo con Python y LangGraph, pero LangGraph no hace falta porque no hay agentes (guía § 5.4). En iPhone, el push web solo llega si la persona agrega Nido a la pantalla de inicio. Los permisos quedarían en el código de la API, no en la base. Y serían dos lenguajes y más piezas que operar: contenedores, cola e identidad. El 15/12 se mantuvo la opción A.

## Decisión

Opción A.

| Pieza | Elección | Por qué |
| --- | --- | --- |
| Lenguaje | **TypeScript estricto** en la app, la API, el asistente y los tipos compartidos | Un solo lenguaje para los agentes y para la revisión; los tipos del dominio se escriben una vez |
| App | **Expo (React Native) con Expo Router**: una base de código para iOS, Android y web | Builds en la nube (EAS), actualizaciones sin pasar por la tienda, push gratis con `expo-notifications` |
| Base de datos | **Postgres de Supabase**, con permisos por fila (RLS) en cada tabla con datos de una familia | La regla «solo lo que tu rol permite» queda en la base y vale para la API y para el asistente |
| Identidad | **Supabase Auth**: código de un solo uso por WhatsApp para la app ([ADR-0012](0012-whatsapp-con-la-cloud-api-de-meta.md)); passkeys cuando salgan de beta | Sin contraseñas, pensado para personas mayores |
| Documentos | **Supabase Storage**, en un bucket privado con enlaces firmados de corta duración | Fotos de recetas y estudios, nunca públicos |
| API del núcleo | **Una Edge Function `api` con Hono**, dividida en módulos por dominio (monolito modular, ADR-0006) | Un solo despliegue; los módulos se separan por carpeta, cada uno con su interfaz y sus pruebas |
| Asistente | **Una Edge Function `asistente` aparte** ([ADR-0009](0009-claude-por-la-api-de-anthropic.md)) | Se puede apagar sin apagar Nido |
| Recordatorios | **Supabase Cron (pg_cron) y Queues (pgmq)**: cada minuto se encolan los avisos que vencen y un trabajador los envía | Precisión de un minuto, con reintentos, sin otro proveedor. El aviso se guarda en la misma transacción que la tarea (ADR-0014) |
| Web | Exportación web de Expo publicada en **EAS Hosting**, solo si el piloto la necesita | La organizadora puede usar la computadora |
| Errores y uso | **Sentry** (errores de la app y las funciones, sin datos personales) y **PostHog** (uso, ya se usa en el prototipo, sin datos de salud) | Detectar fallas antes que las familias |

La lógica del dominio vive en paquetes TypeScript que no dependen del entorno de Supabase. Si los límites de las Edge Functions molestan (2 s de CPU y 400 s de duración por solicitud en planes pagos, según la documentación de Supabase), la API se mueve a Node en otro proveedor sin reescribir el dominio.

## Consecuencias

- **Más fácil:** un proveedor para base, identidad, archivos, funciones y trabajos programados; un solo contrato de encargado de datos para todo eso ([ADR-0008](0008-region-de-datos-y-ley-18331.md)).
- **Más difícil:** Supabase y Expo pasan a ser dependencias fuertes. Lo mitigamos con Postgres estándar (migraciones en SQL) y con el dominio separado del entorno.
- **A vigilar:** que ninguna tabla con datos de familia quede sin RLS. Hay una prueba automática que lo verifica en cada PR ([ADR-0013](0013-repositorio-y-trabajo-con-agentes.md)).
- **Cómo se verifica:** un spike de una semana antes del POC con inicio de sesión, una tabla con RLS y su prueba, un push y el webhook de WhatsApp de punta a punta.
