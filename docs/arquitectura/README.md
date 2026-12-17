# Arquitectura

Borrador para la revisión de arquitectura con Gastón Mousqués, el 16/12/2026. **No es definitivo:** evoluciona con las versiones, como el resto del producto. Las vistas siguen el modelo C4 (Simon Brown): contexto, contenedores y despliegue, más una vista de módulos. Cubren las tres familias de Views and Beyond: módulos, componentes y conectores, y asignación. Los diagramas son código (Mermaid) y se versionan con el producto. En todos, una flecha va de quien inicia la comunicación a quien la recibe, y su rótulo dice qué viaja; en la vista de módulos, la flecha quiere decir «usa».

Las respuestas punto por punto a la guía de la revisión están en [guia-de-revision.md](guia-de-revision.md).

## Impulsores de la arquitectura

1. **Datos de salud de varias personas con permisos distintos** dentro de la misma familia (escenarios QS1, QS2 y QS10 del [plan de calidad](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/04-plan-de-calidad.md#escenarios-de-calidad)).
2. **Un asistente con RAG** que entiende mensajes, audios y fotos, cita la fuente y nunca opina (QS3, QS4, QS5).
3. **Dos canales sobre la misma información:** la app y WhatsApp para avisos (QS9).
4. **Equipo de tres personas, unas 15 horas por semana cada una:** la operación tiene que ser simple.
5. **Ley 18.331:** región de los datos, consentimiento y auditoría.
6. **El código lo escriben agentes de IA** y lo revisa el equipo: stack muy conocido, tipos estrictos y controles automáticos en cada PR ([ADR-0013](adr/0013-repositorio-y-trabajo-con-agentes.md)).
7. **Solo Uruguay, piloto de 10 a 50 familias en 3 o 4 meses**, con presupuesto a definir: costo bajo y pocos proveedores.

## Vista de contexto

```mermaid
flowchart TB
    ORG["Organizadora<br/>(Sofía)"]
    CUI["Cuidadora<br/>(Rosa)"]
    MAY["Adulto mayor<br/>(Antonio)"]
    FAM["Otros integrantes<br/>(Lucía, Fernando)"]
    NIDO["Nido<br/>Organiza la salud de la familia"]
    WA["WhatsApp Business<br/>(avisos)"]
    LLM["Proveedor de modelo de lenguaje"]
    PUSH["Servicio de notificaciones<br/>(APNs / FCM)"]
    ORG -->|carga, organiza, asigna| NIDO
    CUI -->|registra tomas y cuidados| NIDO
    MAY -->|ve, marca, pide ayuda| NIDO
    FAM -->|ve lo compartido| NIDO
    NIDO -->|avisos y confirmaciones| WA
    NIDO -->|extracción y respuestas con contexto filtrado| LLM
    NIDO -->|avisos en el celular| PUSH
```

## Vista de contenedores (propuesta del 11/12)

```mermaid
flowchart TB
    subgraph Clientes
        APP["App Expo<br/>iOS, Android y web"]
        WAU["WhatsApp del adulto mayor"]
    end
    subgraph SUPA["Supabase · EE. UU. este"]
        AUTH["Supabase Auth<br/>código por WhatsApp"]
        API["Edge Function api<br/>Hono, monolito modular<br/>calendario, tareas, medicación, permisos"]
        WHK["Edge Function whatsapp-webhook"]
        REC["Recordatorios<br/>pg_cron + Queues"]
        ASI["Edge Function asistente<br/>llamada al modelo, guardas clínicas, extracción"]
        DB[("Postgres con RLS<br/>datos, búsqueda de texto, auditoría")]
        OBJ[("Storage privado<br/>fotos y documentos")]
    end
    LLM["Claude · API de Anthropic<br/>inference_geo us"]
    STT["Transcripción de audio<br/>(a elegir con prueba)"]
    META["WhatsApp Cloud API<br/>Meta"]
    PUSH["Expo Push<br/>APNs / FCM"]
    APP --> AUTH
    APP --> API
    API --> DB
    API --> OBJ
    API -->|pregunta + registros que la persona puede ver| ASI
    ASI --> LLM
    ASI --> STT
    REC --> DB
    REC --> META
    REC --> PUSH
    META --> WAU
    WAU -->|botones| META
    META --> WHK
    WHK --> DB
```

La regla central no cambia: **el asistente nunca decide permisos**. La consulta de recuperación corre con la identidad de la sesión y bajo RLS, y el asistente solo recibe lo que esa consulta devuelve y los últimos turnos de esa conversación, sin los que citan registros que la persona ya no puede ver (tabla `turn_sources`; [ADR-0003](adr/0003-autorizacion-antes-de-recuperar-en-el-rag.md), [ADR-0010](adr/0010-recuperacion-sin-indice-vectorial-en-el-poc.md)).

## Vista de módulos (propuesta del 12/12)

Cómo se divide el código del monorepo ([ADR-0013](adr/0013-repositorio-y-trabajo-con-agentes.md)) y qué puede usar a qué. Una flecha llena quiere decir «usa»: el de origen importa al de destino. Las punteadas no son importaciones: `api` depende del esquema de las migraciones, y la API llama al asistente por HTTP.

```mermaid
flowchart TB
    MOV["apps/movil<br/>Expo Router: Hoy, Calendario, Medicación,<br/>Documentos, Familia, Asistente"]
    subgraph FUN["supabase/functions"]
        API["api · monolito modular<br/>calendario y actividades · medicación · documentos<br/>familia y permisos · avisos · auditoría"]
        ASI["asistente<br/>llamada al modelo, guardas clínicas, extracción"]
        WHK["whatsapp-webhook"]
        REC["recordatorios"]
    end
    DOM["packages/dominio<br/>tipos y validaciones (Zod)"]
    IA["packages/ia<br/>prompts, esquemas, adaptadores de Claude<br/>y del Transcriptor, set de evaluación"]
    MIG["supabase/migrations<br/>esquema y políticas RLS<br/>(probadas en supabase/tests)"]
    MOV --> DOM
    API --> DOM
    ASI --> DOM
    ASI --> IA
    WHK --> DOM
    REC --> DOM
    API -.->|usa el esquema| MIG
    API -.->|pregunta + registros, por HTTP| ASI
```

- `packages/dominio` no depende de Supabase ni de Expo: si la API se muda a Node, el dominio no se reescribe ([ADR-0007](adr/0007-plataforma-typescript-expo-y-supabase.md)).
- Los módulos de `api` se hablan por su interfaz, no por las tablas del otro, y cada uno tiene sus pruebas ([ADR-0006](adr/0006-monolito-modular-y-asistente-aparte.md)).
- `packages/ia` es el único lugar que habla con los proveedores de IA ([ADR-0009](adr/0009-claude-por-la-api-de-anthropic.md), [ADR-0011](adr/0011-transcripcion-de-audio.md)). El asistente no tiene acceso directo a la base.

## Vista de despliegue (propuesta del 11/12)

```mermaid
flowchart LR
    subgraph CEL["Celular de la familia"]
        APP["App Nido<br/>(App Store, Google Play o web)"]
        WAC["WhatsApp"]
    end
    subgraph US["Supabase · us-east-1 · plan Pro"]
        AU["Auth"]
        EF["Edge Functions<br/>api · asistente · whatsapp-webhook · recordatorios"]
        PG[("Postgres<br/>RLS, pg_cron, Queues, auditoría")]
        ST[("Storage privado")]
    end
    ANT["API de Anthropic<br/>inference_geo us"]
    STT["Transcripción<br/>(a elegir con la prueba)"]
    META["WhatsApp Cloud API<br/>Meta"]
    PUSH["Expo Push<br/>APNs / FCM"]
    OBS["Sentry y PostHog<br/>sin datos de salud"]
    GH["GitHub Actions<br/>CI y despliegue"]
    EAS["EAS<br/>builds y actualizaciones"]
    APP -->|HTTPS + sesión| AU
    APP -->|HTTPS + JWT| EF
    EF --> PG
    EF --> ST
    EF -->|HTTPS| ANT
    EF -->|HTTPS| STT
    EF -->|HTTPS| META
    META --> WAC
    META -->|webhook firmado| EF
    EF --> PUSH
    PUSH --> APP
    APP --> OBS
    EF --> OBS
    GH -->|publica las funciones| EF
    GH -->|aplica las migraciones| PG
    EAS -->|binarios y actualizaciones| APP
```

| Ambiente | Dónde | Datos |
| --- | --- | --- |
| Local | Supabase CLI en la máquina (Docker) y Expo Go | Semilla ficticia |
| Preview por PR | CI de GitHub con Supabase local; build interna de Expo | Semilla ficticia |
| Staging | Proyecto Supabase aparte, misma región | Ficticios |
| Producción | Proyecto Supabase en `us-east-1`, plan Pro; app en las tiendas | Reales, con consentimiento ([ADR-0008](adr/0008-region-de-datos-y-ley-18331.md)) |

Todo en EE. UU., costa este, para que haya una sola transferencia internacional que explicar y consentir.

## Costo estimado del piloto (50 familias, USD por mes)

| Rubro | Estimado | Fuente |
| --- | --- | --- |
| Supabase Pro | 25 | Precio publicado |
| Claude (extracción y asistente) | 140 a 310 | [ADR-0009](adr/0009-claude-por-la-api-de-anthropic.md) |
| WhatsApp | 30 a 60 | [ADR-0012](adr/0012-whatsapp-con-la-cloud-api-de-meta.md) |
| Transcripción de audio | menos de 10 | [ADR-0011](adr/0011-transcripcion-de-audio.md) |
| Expo (EAS), Sentry, PostHog | 0 a 20 | Planes gratuitos o de entrada |
| Cuentas de tienda | unos 10 | Apple USD 99 por año; Google USD 25 una vez |
| **Total** | **unos 200 a 430** | Se reemplaza por el costo medido en la etapa 1 |

El rubro que más pesa es la IA. Con las reglas de [ADR-0015](adr/0015-costo-del-piloto-por-tarea.md) (Opus solo en la extracción, Sonnet en el asistente con menos contexto, respuestas directas sin IA y WhatsApp solo para quien no usa la app), el total baja a unos USD 115 a 140 por mes, o USD 2,30 a 2,80 por familia.

## Pendiente de verificar antes de la etapa 1 del piloto

- Que Anthropic y Supabase no estén en la lista del Data Privacy Framework (fuente secundaria), en dataprivacyframework.gov.
- La tarifa oficial de Meta para Uruguay y los límites de mensajes antes de verificar el negocio.
- El checklist legal de [ADR-0008](adr/0008-region-de-datos-y-ley-18331.md), con un asesor; entre otras cosas, constituir la empresa.
- Los límites actuales de las Edge Functions de Supabase (las fuentes no coinciden en el tiempo de CPU).
- Que el plan Pro de Supabase guarde una copia diaria durante 7 días, y el precio de la recuperación a cualquier momento (PITR).

La lista completa de lo que queda abierto, incluidas las decisiones, está en la [guía de la revisión](guia-de-revision.md#lo-que-queda-abierto).

## Decisiones (ADR)

| ADR | Decisión | Estado |
| --- | --- | --- |
| [0000](adr/0000-plantilla.md) | Plantilla | — |
| [0001](adr/0001-registrar-decisiones-en-adr.md) | Registrar las decisiones de arquitectura en ADR | Aceptada |
| [0002](adr/0002-asistente-en-la-app-y-whatsapp-para-avisos.md) | Asistente en la app; WhatsApp solo para avisos | Aceptada (ratificada por el equipo el 07/12) |
| [0003](adr/0003-autorizacion-antes-de-recuperar-en-el-rag.md) | Autorización antes de recuperar en el RAG | Propuesta (el mecanismo lo reemplaza ADR-0010) |
| [0004](adr/0004-la-ia-propone-y-una-persona-confirma.md) | La IA propone y una persona confirma | Aceptada |
| [0005](adr/0005-criterios-para-elegir-tecnologias.md) | Criterios y matriz para elegir tecnologías | Propuesta |
| [0006](adr/0006-monolito-modular-y-asistente-aparte.md) | Monolito modular, con el asistente como servicio aparte | Propuesta |
| [0007](adr/0007-plataforma-typescript-expo-y-supabase.md) | TypeScript de punta a punta, Expo para la app y Supabase como plataforma | Propuesta |
| [0008](adr/0008-region-de-datos-y-ley-18331.md) | Datos en Estados Unidos, con consentimiento expreso para la transferencia | Propuesta (validación legal pendiente) |
| [0009](adr/0009-claude-por-la-api-de-anthropic.md) | Claude por la API de Anthropic para la extracción y el asistente | Propuesta |
| [0010](adr/0010-recuperacion-sin-indice-vectorial-en-el-poc.md) | Recuperación con filtros en Postgres y búsqueda de texto, sin índice vectorial en el POC | Propuesta |
| [0011](adr/0011-transcripcion-de-audio.md) | Audios transcritos por un servicio externo, elegido con una prueba propia | Propuesta |
| [0012](adr/0012-whatsapp-con-la-cloud-api-de-meta.md) | WhatsApp con la Cloud API de Meta, sin intermediarios | Propuesta |
| [0013](adr/0013-repositorio-y-trabajo-con-agentes.md) | Monorepo con controles automáticos, para que el código lo escriban agentes de IA | Propuesta |
| [0014](adr/0014-integridad-ante-reintentos.md) | Integridad ante reintentos: idempotencia y aviso en la misma transacción | Propuesta |
| [0015](adr/0015-costo-del-piloto-por-tarea.md) | Bajar el costo del piloto: cada tarea con el modelo y el canal que le alcanza | Propuesta (reparto de modelos elegido el 17/12) |

## Trazabilidad requisito → componente → prueba

| Requerimiento | Componente | Prueba |
| --- | --- | --- |
| RF-PER-02, RF-PER-07, RNF-PRI-01, RNF-PRI-03 | API del núcleo (permisos), políticas RLS y consulta de recuperación | QS1, QS2, SEC-03, SEC-04, SEC-09, SEC-10 |
| RF-ASI-01, RF-ASI-03, RNF-CLI-02 | Servicio del asistente | QS4, SEC-02, SEC-06 |
| RF-DOC-04, RNF-CLI-03, RNF-CLI-04 | Servicio del asistente (extracción) + API | QS5, SEC-05, SEC-08 |
| RF-AVI-01 a 05, RF-MED-03, RF-MED-04 | Avisos y recordatorios, webhook de WhatsApp (ADR-0014) | QS9, SEC-11 |
| RNF-PRI-02, RNF-PRI-06 | Logs, analítica y avisos push | SEC-14 |
| RNF-TRA-01, RNF-TRA-02 | Auditoría | QS10 |
| RF-HOY-01 | App + API | QS8 |
