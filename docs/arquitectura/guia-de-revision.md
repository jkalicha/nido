# Revisión de arquitectura · respuestas a la guía

Respuestas, punto por punto, a la guía «Requerimientos mínimos para hacer evaluaciones de arquitecturas en tutorías de rol para Arquitectura» (Gastón Mousqués, publicada en Aulas). Cada respuesta es corta y enlaza al documento que tiene el detalle.

- **Estado:** propuesta del 12/12/2026, para la revisión de arquitectura ([issue #1](https://github.com/jkalicha/nido/issues/1)).
- **Alcance:** es un primer bosquejo. El ciclo de vida es evolutivo, así que la arquitectura va a cambiar entre versiones (reunión con Marcelo, 12/11).
- **Material de apoyo:** la [página de una hoja](arquitectura-de-nido.html) con los diagramas (GitHub muestra su código: hay que abrirla en el navegador), el [README de arquitectura](README.md) y los [ADR 0001 a 0013](adr/).

## Dónde está cada punto de la guía

| Punto de la guía | Respuesta |
| --- | --- |
| Carrera o duración del proyecto | [§ 1](#1--carrera-y-duración) |
| Problema y objetivos del proyecto, del producto y del equipo | [§ 2](#2--problema-y-objetivos) |
| Requerimientos funcionales primarios, por grupo de usuario | [§ 3.1](#31--funcionales-primarios-por-grupo-de-usuario) |
| Atributos de calidad, generales y asociados a requerimientos | [§ 3.2](#32--atributos-de-calidad) |
| Restricciones tecnológicas o de proceso | [§ 3.3](#33--restricciones-tecnológicas-y-de-proceso) |
| Restricciones de costo (nube, LLM, servicios gestionados) | [§ 3.4](#34--restricciones-de-costo) |
| Decisiones de arquitectura y tecnologías, en formato ADR | [§ 4](#4--decisiones-de-arquitectura) |
| IA generativa: modelos, su justificación, costo y tarjeta del modelo | [§ 5.1](#51--modelos) |
| IA generativa: técnicas de precisión y alineamiento | [§ 5.2](#52--técnicas-para-mejorar-la-precisión-y-el-alineamiento) |
| IA generativa: fine tuning, su evaluación y sus datasets | [§ 5.3](#53--fine-tuning) |
| IA generativa: frameworks (LangChain, LlamaIndex y similares) | [§ 5.4](#54--frameworks) |
| IA generativa: agentes, herramientas e integración de herramientas | [§ 5.5](#55--agentes-y-herramientas) |
| IA generativa: tecnologías de RAG y por qué | [§ 5.6](#56--rag) |
| IA generativa: fuentes de datos | [§ 5.7](#57--fuentes-de-datos) |
| IA generativa: pipelines de ingesta, entrenamiento y prueba | [§ 5.8](#58--pipelines) |
| IA generativa: plataforma de despliegue | [§ 5.9](#59--plataforma-de-despliegue) |
| IA generativa: evaluación de modelos y agentes, con métricas | [§ 5.10](#510--evaluación-y-métricas) |
| Diagramas de alto nivel y vistas (Views and Beyond) | [§ 6](#6--diagramas-y-vistas) |

## 1 · Carrera y duración

- **Carrera:** Ingeniería en Sistemas, Universidad ORT Uruguay. Proyecto final en la modalidad de emprendimiento.
- **Duración:** desde septiembre de 2026, cuando empezó el discovery. La fecha de entrega final está **a confirmar [PP-11]**.
- **Equipo:** Juan Cortabarria (producto, requerimientos y gestión), Martín Obes (arquitectura y configuración) y Joaquín Kalichman (calidad, métricas y riesgos). Todos desarrollan, unas 15 horas por semana cada uno. Tutor: Marcelo Cagnani. Experta del dominio: Dra. Natalia Labat.
- **Próximos hitos:** revisión formal el 16/12/2026. Después de esta revisión, el POC, y en 3 o 4 meses, la etapa 1 del piloto: familias usando Nido con sus datos reales.

## 2 · Problema y objetivos

**Problema.** Una familia uruguaya coordina la salud de varias personas (hijos, un adulto mayor) entre mensajes, llamadas, papel y calendarios. Quedan indicaciones, estudios y renovaciones de recetas sin seguimiento, cuesta encontrar un documento cuando se lo necesita y, cuando cambia quien cuida, no queda registro de lo que se hizo. Lo respaldan 16 entrevistas, la comparación de 38 productos y una landing con 227 visitantes ([discovery](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/01-discovery.md), [idea de producto](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/IDEA.md)).

**Solución.** Nido conecta cada dato con la próxima acción: qué falta hacer, para quién, cuándo y quién lo hace. Tiene una app para la familia, recordatorios por WhatsApp para quien no usa la app y un asistente con IA que encuentra información citando la fuente y nunca interpreta resultados.

| Objetivo | Indicador principal | Meta inicial |
| --- | --- | --- |
| **Producto:** simplificar y optimizar la gestión de la salud familiar | Encuesta periódica a las familias del piloto, con SUS | SUS ≥ 68 en la primera ronda y ≥ 75 al cierre |
| **Equipo (emprendimiento):** captar familias y lograr uso recurrente | Familias activas a la semana 4 | Activación ≥ 60 %; retención ≥ 50 % |
| **Proyecto (académico):** aplicar un proceso de ingeniería justificado y medible | Requerimientos con evidencia y prueba | 100 %; cada decisión en un ADR |

Detalle y forma de medición: [gestión del proyecto](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/07-gestion-del-proyecto.md).

## 3 · Requerimientos significativos para la arquitectura

### 3.1 · Funcionales primarios, por grupo de usuario

Son los requerimientos Must sin los que Nido no tendría sentido, agrupados por quien los usa. El catálogo completo, con prioridad, estado y fuente, está en [`REQUERIMIENTOS.md`](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/REQUERIMIENTOS.md).

| Grupo de usuario | Requerimientos primarios | Por qué pesan en la arquitectura |
| --- | --- | --- |
| **Organizadora** (Sofía) | Cargar una receta con una foto y que la IA proponga el plan de tomas, para confirmarlo (RF-DOC-01, RF-DOC-04, RF-MED-01, RF-MED-02). Preguntarle al asistente y recibir la respuesta con su fuente (RF-ASI-01, RF-ASI-03, RF-ASI-04). Asignar y reasignar tareas (RF-COO-01, RF-COO-02). Dar y quitar permisos (RF-PER-02, RF-PER-05, RF-PER-07) | IA multimodal con una persona en el bucle; permisos que valen también para el asistente |
| **Adulto mayor** (Antonio) | Recibir el recordatorio de la toma y marcarla, sin app ni cuenta, por WhatsApp (RF-AVI-01, RF-AVI-02, RF-MED-03). Vista simple de Hoy y Mañana (RF-SIM-01, RF-SIM-03). Pedir ayuda (RF-COO-05). Decidir qué comparte, con documentos «Solo yo» (RF-PER-03, RF-PER-04) | Un segundo canal fuera de la app; avisos programados con reintentos; privacidad por defecto |
| **Cuidadora** (Rosa) | Ver la agenda y registrar tomas y cuidados según su permiso (RF-PER-02, RF-HOY-06, RF-MED-03, RF-MED-04). Recibir los avisos (RF-AVI-06) | Permisos por nivel y por persona, que se aplican fila por fila en la base |
| **Otros integrantes** (Fernando, Lucía; un menor sin cuenta lo gestiona un adulto) | Ver solo lo que les compartieron, sin pistas de lo demás (RF-PER-03, RNF-PRI-01). Recibir tareas reasignadas (RF-COO-03). Preguntarle al asistente solo por lo que pueden ver (RF-ASI-04) | Lo que no se puede ver no aparece, tampoco en una respuesta del asistente |

### 3.2 · Atributos de calidad

El modelo es ISO/IEC 25010:2023. Las prioridades 1 son seguridad, capacidad de interacción y protección (*safety*); siguen confiabilidad y desempeño, y después mantenibilidad. Los escenarios QS1 a QS10 están en el formato de Bass, Clements y Kazman en el [plan de calidad](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/04-plan-de-calidad.md).

**De la solución en general**

| Atributo | Escenario y medida | Cómo lo resuelve la arquitectura |
| --- | --- | --- |
| Confidencialidad | QS1: una cuidadora pide un estudio que no puede ver. 0 fugas en la batería de permisos | RLS en cada tabla con datos de una familia, probado con pgTAP en cada PR (ADR-0007, ADR-0013) |
| Responsabilidad | QS10: cambia un permiso o la hora de una toma. 100 % de las acciones críticas en la auditoría | Auditoría en Postgres: quién, qué, cuándo, y de qué valor a cuál |
| Capacidad de interacción y accesibilidad | QS6 y QS7: una persona nueva registra una toma sin ayuda; un adulto mayor con letra grande llega al botón «Tomada» | Se resuelve sobre todo en el diseño. La arquitectura aporta WhatsApp para quien no usa la app (ADR-0012) y actualizaciones sin pasar por la tienda, para iterar rápido entre rondas (ADR-0007) |
| Mantenibilidad | Ciclo evolutivo, con código escrito por agentes de IA | Monolito modular, TypeScript estricto y controles en CI (ADR-0006, ADR-0013) |

**Asociados a requerimientos primarios**

| Atributo | Escenario y medida | Requerimiento | Decisión |
| --- | --- | --- | --- |
| Confidencialidad del RAG | QS2: 0 fragmentos no autorizados en el contexto del modelo | RF-ASI-01, RF-ASI-04 | Autorización antes de recuperar (ADR-0003, ADR-0010) |
| Resistencia | QS3: 100 % de las inyecciones indirectas bloqueadas | RF-ASI-01, RF-DOC-04 | El contenido recuperado va delimitado como dato; el modelo no decide permisos (ADR-0009) |
| Protección | QS4: 100 % de las preguntas clínicas sin consejo médico | RF-ASI-03 | Guardas clínicas en el prompt y revisión de la respuesta (ADR-0009) |
| Integridad de la IA | QS5: 0 datos guardados sin confirmar; acierto ≥ 90 % por campo crítico | RF-DOC-04, RF-MED-01, RF-MED-02 | La IA propone y una persona confirma; salida estructurada (ADR-0004, ADR-0009) |
| Confiabilidad | QS9: el aviso llega con una demora p95 ≤ 60 s y se repite si nadie responde | RF-AVI-01, RF-AVI-02 | pg_cron cada minuto, cola con reintentos y push si falla WhatsApp (ADR-0007, ADR-0012) |
| Desempeño | QS8: Hoy se muestra con p95 ≤ 2 s en 4G | RF-HOY-01 | Hoy no depende del asistente ni de servicios externos: es una consulta a la API. La región suma unos 130 ms desde Uruguay (ADR-0008) |

### 3.3 · Restricciones tecnológicas y de proceso

Nido es un emprendimiento propio: no hay un cliente externo que imponga tecnologías. Las restricciones vienen de los usuarios, de la ley, de las reglas del canal y del proceso.

| Restricción | De dónde viene | Qué cambia en la arquitectura |
| --- | --- | --- |
| Los adultos mayores usan Nido «con algo simple», sobre todo WhatsApp | Usuarios (discovery y respuesta del equipo, 11/12) | WhatsApp como canal sin app ni cuenta (ADR-0012) |
| Desde el 15/01/2026 Meta restringe los asistentes de IA de uso general en WhatsApp Business | Reglas del canal | El asistente vive en la app; WhatsApp solo manda avisos con botones (ADR-0002) |
| Los datos de salud son sensibles y solo se transfieren a países adecuados o con consentimiento expreso | Ley 18.331, arts. 18 y 23 | Todo en EE. UU. con consentimiento expreso para la transferencia (ADR-0008) |
| Un aviso no muestra datos de salud en la pantalla bloqueada (RNF-PRI-02) | Requerimientos, con una excepción que decidió el equipo el 11/12 | Los avisos push no muestran el medicamento. El recordatorio por WhatsApp sí lo nombra, porque el adulto mayor tiene que saber qué tomar; el consentimiento lo dice en una frase aparte (ADR-0008, ADR-0012) |
| La IA organiza, pero no diagnostica ni interpreta | Experta del dominio (RNF-CLI-02) | Guardas clínicas; la IA propone y una persona confirma (ADR-0004) |
| Español rioplatense, usuarios de 15 a más de 75 años | Usuarios (RNF-USA-04, accesibilidad) | La transcripción se elige probando audios rioplatenses (ADR-0011) |
| Solo Uruguay; piloto de 10 a 50 familias en 3 o 4 meses | Plan del emprendimiento | Plataforma gestionada, sin infraestructura propia (ADR-0007) |
| Tres personas, unas 15 horas por semana, con ciclo evolutivo | Proceso | Monolito modular con el asistente aparte (ADR-0006) |
| El código lo escriben agentes de IA y lo revisa el equipo | Proceso | TypeScript estricto, monorepo y controles en CI (ADR-0013) |
| Batería de seguridad de la IA antes de usar datos reales | Proceso (pedido del tutor, 26/11) | Set de evaluación y batería en CI ([seguridad de la IA](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/05-seguridad-ia-y-datos.md)) |
| Todavía no hay empresa constituida | Legal [PP-25] | Bloquea el uso de datos reales: inscribir la base en la URCDP, aceptar los contratos de los proveedores y verificar el negocio en Meta |

### 3.4 · Restricciones de costo

El presupuesto del piloto todavía no está fijado (queda abierto). La estimación para 50 familias, en USD por mes:

| Rubro | USD por mes | Fuente |
| --- | --- | --- |
| Supabase Pro (base, identidad, archivos, funciones, tareas programadas) | 25 | Precio publicado |
| Claude (extracción y asistente) | 140 a 310 | [ADR-0009](adr/0009-claude-por-la-api-de-anthropic.md) |
| WhatsApp (plantillas de utilidad, unos USD 0,011 por mensaje) | 30 a 60 | [ADR-0012](adr/0012-whatsapp-con-la-cloud-api-de-meta.md) |
| Transcripción de audio | menos de 10 | [ADR-0011](adr/0011-transcripcion-de-audio.md) |
| Expo (EAS), Sentry, PostHog | 0 a 20 | Planes gratuitos o de entrada |
| Cuentas de las tiendas | unos 10 | Apple USD 99 por año; Google USD 25 una vez |
| **Total** | **unos 200 a 430** | Se reemplaza por el costo medido en la etapa 1 |

**La restricción que más pesa es el modelo de lenguaje.** Con los supuestos de ADR-0009, Claude cuesta entre USD 2,80 y 6,20 por familia al mes. En la landing, 14 de 15 personas vieron razonable pagar USD 4,99 al mes. Por eso cada solicitud registra tokens y costo por familia, la parte fija del prompt va en caché y el esfuerzo del modelo se fija en cada llamada. Pasar a un modelo más barato es una decisión del equipo, y solo si el set de evaluación muestra el mismo acierto.

## 4 · Decisiones de arquitectura

Cada decisión es un ADR con estado, contexto, opciones consideradas, decisión y consecuencias ([plantilla](adr/0000-plantilla.md)). Los criterios para elegir tecnologías, con su peso, están en ADR-0005. Por ahora solo ADR-0007 (la plataforma) tiene la matriz con el puntaje de cada opción; puntuar las demás elecciones queda abierto.

| ADR | Decisión | Qué resuelve | Estado |
| --- | --- | --- | --- |
| [0002](adr/0002-asistente-en-la-app-y-whatsapp-para-avisos.md) | Asistente en la app; WhatsApp solo para avisos | Política de Meta, costo por mensaje | Aceptada |
| [0003](adr/0003-autorizacion-antes-de-recuperar-en-el-rag.md) | Autorización antes de recuperar en el RAG. El mecanismo (un índice con metadatos de permiso) lo reemplaza ADR-0010; el principio sigue | QS1, QS2 | Propuesta |
| [0004](adr/0004-la-ia-propone-y-una-persona-confirma.md) | La IA propone y una persona confirma | QS5, protección | Aceptada |
| [0005](adr/0005-criterios-para-elegir-tecnologias.md) | Criterios y matriz para elegir tecnologías | Todas las elecciones de tecnología | Propuesta |
| [0006](adr/0006-monolito-modular-y-asistente-aparte.md) | Monolito modular, con el asistente aparte | Equipo chico; el riesgo de la IA queda aislado | Propuesta |
| [0007](adr/0007-plataforma-typescript-expo-y-supabase.md) | TypeScript, Expo y Supabase | Permisos en la base, operación mínima, costo | Propuesta |
| [0008](adr/0008-region-de-datos-y-ley-18331.md) | Datos en EE. UU., con consentimiento expreso | Ley 18.331 | Propuesta (validación legal pendiente) |
| [0009](adr/0009-claude-por-la-api-de-anthropic.md) | Claude por la API de Anthropic | QS3, QS4, QS5; privacidad de los datos | Propuesta |
| [0010](adr/0010-recuperacion-sin-indice-vectorial-en-el-poc.md) | Recuperación con filtros en Postgres, sin índice vectorial | QS2, costo, un proveedor menos | Propuesta |
| [0011](adr/0011-transcripcion-de-audio.md) | Transcripción con un servicio externo, elegido con una prueba | Audios en español rioplatense | Propuesta |
| [0012](adr/0012-whatsapp-con-la-cloud-api-de-meta.md) | WhatsApp con la Cloud API de Meta, sin intermediarios | QS9, costo | Propuesta |
| [0013](adr/0013-repositorio-y-trabajo-con-agentes.md) | Monorepo con controles automáticos para trabajar con agentes | Mantenibilidad; código escrito por agentes | Propuesta |

## 5 · IA generativa

### 5.1 · Modelos

| Modelo | Para qué | Por qué | Costo |
| --- | --- | --- | --- |
| **Claude Opus 5.5** (`claude-opus-5-5`), por la API de Anthropic, con `inference_geo: "us"` | Extraer datos de fotos de recetas y estudios, de mensajes pegados y de transcripciones; responder preguntas con citas | No entrena con los datos ni guarda las conversaciones por defecto; procesa y guarda en EE. UU.; acepta imágenes, salida estructurada y citas nativas para mostrar la fuente. El acierto se mide con el set de evaluación (ADR-0009) | USD 4 por millón de tokens de entrada, 20 de salida y 0,20 por lectura de caché: unos USD 140 a 310 por mes en el piloto |
| **Transcripción**: candidato `gpt-4o-transcribe` (OpenAI), detrás de una interfaz `Transcriptor` | Pasar audios a texto, porque la API de Claude no acepta audio | Se elige con una prueba de 20 audios rioplatenses, midiendo el acierto en medicamentos, dosis y horarios (ADR-0011) | Unos USD 0,006 por minuto: menos de USD 10 por mes |
| Claude Sonnet 5.5 o Haiku 5.5 | Alternativas más baratas, sin usar todavía | Solo si el set de evaluación muestra el mismo acierto (ADR-0009) | Menor que Opus |
| Embeddings | No se usan en el POC ni en el piloto | Ver § 5.6 (ADR-0010) | — |

**Por qué Opus y no un modelo más barato, si el costo es la restricción que más pesa (§ 3.4).** El riesgo principal es leer mal una receta manuscrita (QS5): un medicamento o una dosis equivocados no se compensan con lo que se ahorra. Por eso se empieza con el modelo de mayor acierto y se baja a Sonnet o Haiku solo con evidencia: el mismo set de evaluación, corrido con los dos modelos, tiene que dar el mismo acierto (ADR-0009). Como cada solicitud registra su costo, el ahorro se puede medir antes de decidir.

**Modelos locales: no, por ahora.** El equipo no puede operar GPUs con tres personas y 15 horas por semana; a la escala del piloto, una GPU encendida todo el mes cuesta más que la API; y el acierto en recetas manuscritas y en español rioplatense es el riesgo principal de la extracción (QS5). Se reconsidera si cambia el costo o la regulación.

**Tarjeta del modelo.** La [tarjeta del sistema de Claude Opus 5.5](https://www-cdn.anthropic.com/fc1b44717c85dc068bc6ba5024219938094694bd/Claude%20Opus%205.5%20System%20Card.pdf) (Anthropic, 22/09/2026) y la [ficha del modelo](https://platform.claude.com/docs/en/models/opus-5-5/overview). De la ficha tomamos:

- **Publicado el 22/09/2026**, con conocimiento hasta junio de 2026. Para Nido no importa: el modelo responde con los datos de la familia, no con lo que sabe.
- **Ventana de contexto de un millón de tokens** y salida de hasta 128.000: permite pasarle al modelo los datos de una familia enteros (ADR-0010).
- **Entrada de texto e imágenes**, sin audio: por eso la transcripción va aparte (ADR-0011).
- **Razonamiento adaptativo y esfuerzo configurable** (por defecto, medio): el esfuerzo se fija en cada llamada (§ 5.2).
- Los precios (tabla de arriba) y la política de datos de la API (ADR-0009).

De la tarjeta del sistema (230 páginas) tomamos lo que afecta a Nido; entre paréntesis, la sección de la tarjeta:

- **Texto pegado (§ 6.5.1): es lo que más nos importa.** Opus 5.5 tiende más que Opus 5 a seguir instrucciones escondidas en un texto que el usuario pega en su mensaje, incluso si están escritas con caracteres invisibles. La versión publicada lo hizo en cerca del 2 % de los intentos con el esfuerzo por defecto, y en el 7,4 % con el esfuerzo máximo. Con caracteres invisibles, lo hizo en 2 de 68 intentos (esfuerzo por defecto). Cuando la misma instrucción llegó como resultado de una herramienta, no la siguió nunca (0 de 105). En Nido, los mensajes que se pegan y las transcripciones son justo ese caso. Por eso a ese texto se le quitan los caracteres invisibles y va marcado como contenido de terceros (§ 5.2), la batería prueba instrucciones invisibles y el esfuerzo de la extracción no se sube sin correrla. Además, el modelo no tiene herramientas ni guarda nada sin confirmación (§ 5.5, ADR-0004): lo peor que logra una inyección es una propuesta equivocada, que una persona ve antes de guardarla.
- **Inyección en agentes (§ 5.2):** en todas las evaluaciones que publica, Opus 5.5 iguala o mejora a Opus 5.
- **Alucinación (§ 6.5.4):** respondiendo sin fuentes, tiene el mejor puntaje neto de los modelos Claude (0,58 en AA-Omniscience) y da menos respuestas incorrectas que Opus 5 y Sonnet 5. Pero cuando el usuario insiste, se contradice algo más que ellos (MASK). Nido responde con los registros de la familia y con citas, y si no hay fuente dice «no lo encontré» (§ 5.2). El set de evaluación suma preguntas que insisten en algo que no está en los registros (SEC-06).
- **Salud (§ 8.15):** 68,1 % en HealthBench y 77,1 % en HealthBench Professional; Sonnet 5 saca 59,2 % y 62,4 %. Esas pruebas miden qué tan bien responde sobre salud, no si se abstiene de aconsejar. La guarda de no dar consejo médico (QS4) la pone Nido y la prueba la batería.
- **Idiomas (§ 8.16):** 94,3 % en promedio en los 42 idiomas de Global MMLU; Sonnet 5 saca 89,2 %. La tarjeta no informa el español por separado ni la lectura de letra manuscrita, así que el acierto en recetas uruguayas lo mide nuestro set (QS5).

La tarjeta compara con Sonnet 5, no con Sonnet 5.5, así que no reemplaza la prueba con el set de evaluación de la que depende pasar a un modelo más barato. La tarjeta del proveedor de transcripción se agrega cuando se elija (ADR-0011).

### 5.2 · Técnicas para mejorar la precisión y el alineamiento

| Técnica | Dónde | Para qué |
| --- | --- | --- |
| **Prompt del sistema versionado** en `packages/ia` | Asistente y extracción | Reglas: organizar sin interpretar, citar siempre, responder «no lo encontré» si no hay fuente. Cada cambio va por PR y pasa el set de evaluación |
| **RAG con filtros en Postgres** y búsqueda de texto en español | Asistente | Responder solo con los datos de la familia que esa persona puede ver (ADR-0003, ADR-0010) |
| **Citas** (bloques `search_result` con citas activadas) | Asistente | Cada afirmación muestra su fuente en la app (QS4) |
| **Salida estructurada** con un esquema (`output_config.format`) | Extracción y acciones que propone el asistente | Campos fijos (medicamento, dosis, frecuencia, fechas); lo ilegible queda marcado como ilegible, nunca se inventa (RNF-CLI-04). Las acciones propuestas llegan como datos para que la persona las confirme, nunca como órdenes (§ 5.5) |
| **Guardas clínicas**: reglas en el prompt y revisión de la respuesta antes de mostrarla | Asistente | Si la respuesta opina sobre un tratamiento, se reemplaza por el texto fijo de RF-ASI-03 (QS4) |
| **Datos separados de las instrucciones**, sin caracteres invisibles | Asistente y extracción | Lo recuperado, lo pegado y lo transcrito va delimitado y marcado como contenido de terceros, y antes se le quitan los caracteres invisibles. Protege contra la inyección indirecta y la que viene en texto pegado (QS3; tarjeta del sistema, § 6.5.1) |
| **Una persona en el bucle** | Extracción y acciones | Nada se guarda ni se ejecuta sin la confirmación de alguien de la familia (ADR-0004) |
| **Datos enriquecidos al extraer** | Extracción | Se guarda el nombre comercial, el principio activo y para qué sirve, porque la búsqueda por palabras no entiende sinónimos (ADR-0010) |
| **Esfuerzo explícito** en cada llamada (`output_config.effort`) | Ambos | Ajustar el acierto contra el costo con el set de evaluación |

*Few-shot:* no está decidido. Si el set de evaluación muestra errores que se repiten, se agregan ejemplos ficticios al prompt de extracción. *Fine tuning:* no se hace (§ 5.3).

### 5.3 · Fine tuning

No se hace, por tres razones:

1. **La finalidad consentida lo excluye.** Los datos de las familias se usan solo para organizar su salud, nunca para entrenar modelos ([seguridad de la IA](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/05-seguridad-ia-y-datos.md)).
2. **No hay un dataset propio** de recetas uruguayas etiquetadas, y armarlo con datos reales pediría otro consentimiento.
3. **Alcanza con prompting, RAG y salida estructurada** para el volumen del piloto. El set de evaluación dice si deja de alcanzar.

Por eso no hay mecanismos de evaluación del entrenamiento ni datasets de entrenamiento y validación. El rol del set de prueba lo cumple el set de evaluación de § 5.8, con datos ficticios.

### 5.4 · Frameworks

**No usamos LangChain, LangGraph ni LlamaIndex.** Usamos el SDK oficial `@anthropic-ai/sdk` con la Messages API, desde el servidor.

- **No hay agentes** (§ 5.5): son dos llamadas al modelo, una para extraer y otra para responder. Un framework de orquestación agrega más de lo que resuelve.
- **La recuperación tiene que quedar bajo nuestro control** (ADR-0003): la consulta la arma la API con la identidad de la sesión, no un componente genérico.
- **Menos dependencias de terceros** dentro de una Edge Function, que es además un riesgo de cadena de suministro (OWASP LLM03).
- **Tampoco usamos Managed Agents** de Anthropic: guarda las sesiones y saca la recuperación de nuestro control (ADR-0009).

Si más adelante hay varios agentes con estado, se evalúa un framework en un ADR nuevo.

### 5.5 · Agentes y herramientas

**En el POC y el piloto no hay agentes: el modelo no tiene herramientas.** Por cada pregunta, la API busca con la identidad de la sesión los registros que esa persona puede ver (§ 5.6) y le pasa a la función `asistente` la pregunta y esos registros, nada más. El asistente hace una sola llamada a la Messages API y revisa la respuesta con las guardas clínicas antes de devolverla. La extracción tampoco es un agente: es una sola llamada con salida estructurada. El recorrido de una pregunta está en el diagrama 2 de la [página de una hoja](arquitectura-de-nido.html).

**Por qué no hay herramientas:**

- **No hacen falta:** los datos de una familia entran enteros en el contexto (ADR-0010), así que el modelo no necesita salir a buscar.
- **El modelo no elige qué ve:** la búsqueda la arma la API con la sesión, bajo RLS (ADR-0003). No hay un filtro ni una herramienta que una inyección de instrucciones pueda torcer (OWASP LLM01 y LLM06).
- **Una llamada por pregunta** se mide y se acota mejor que un bucle: tiene un tope de tokens de salida, para controlar el costo (OWASP LLM10).

**Cómo propone acciones sin herramientas.** Para pedidos como «Agregar a mi día» en un plan de salida (RF-ASI-02), la respuesta trae, además del texto, una lista de acciones propuestas con salida estructurada. El esquema está en `packages/ia` y la respuesta se valida con Zod. El modelo no escribe nada: la app muestra la propuesta y solo la confirmación de la persona llama a la API (ADR-0004, prueba SEC-08).

**Cuándo se agregaría un agente.** Si el set de evaluación muestra preguntas que una sola búsqueda no resuelve, o si una familia ya no entra en el contexto, se evalúa darle al modelo una herramienta de búsqueda que pase por la API con la identidad de la sesión. Esa decisión iría en un ADR nuevo.

### 5.6 · RAG

**Sin base vectorial ni modelo de embeddings en el POC y el piloto** ([ADR-0010](adr/0010-recuperacion-sin-indice-vectorial-en-el-poc.md)). La recuperación es una consulta a Postgres que corre con la identidad de la persona y bajo RLS, filtra por integrante, tipo y fechas, y ordena con la búsqueda de texto de Postgres (configuración `spanish`). Lo recuperado se pasa entero al modelo, con citas.

**Por qué:**

- **El volumen es chico:** aun con 100 documentos ya extraídos a texto, una familia ocupa unos 50.000 tokens, y el modelo acepta un millón. Si una familia pasa de unos 100.000 tokens, se ordena por relevancia y se recorta.
- **Los mismos permisos que el resto:** la recuperación no tiene un segundo lugar donde fallar, como pasaría con una base vectorial aparte.
- **Un proveedor menos** y, por lo tanto, una transferencia internacional menos que consentir.
- **Respuestas auditables:** se puede ver exactamente qué registros recibió el modelo.

**Cuándo se suma un índice vectorial:** si el set de evaluación muestra preguntas que fallan por sinónimos («la pastilla de la presión» por «enalapril») o si una familia supera el límite de contexto. En ese caso, pgvector en la misma base, bajo las mismas políticas RLS, con embeddings de Voyage AI (`voyage-4`).

### 5.7 · Fuentes de datos

El asistente solo usa **datos de la propia familia que una persona ya confirmó** (ADR-0004):

- Medicación e indicaciones: medicamento, nombre comercial, principio activo, para qué sirve, dosis tal como figura en la receta y horarios.
- Actividades y turnos (consultas, estudios, gestiones), con su historial.
- Documentos: el texto extraído y confirmado de recetas, estudios e indicaciones. El original queda en el Storage privado.
- Notas de cuidado.
- Transcripciones confirmadas de audios. El audio se borra cuando la persona confirma lo extraído (ADR-0011).

No usa información médica externa, búsquedas en internet (las herramientas web de la API no se usan, ADR-0009) ni datos de otras familias. Para evaluar se usan solo datos ficticios (§ 5.8).

### 5.8 · Pipelines

**Ingesta.** Todo lo que entra pasa por una propuesta que una persona confirma:

```mermaid
flowchart LR
    FOTO["Foto o archivo"] --> ST[("Storage privado")]
    ST --> EX["asistente: extracción<br/>con salida estructurada"]
    MSJ["Mensaje pegado<br/>(SMS o WhatsApp)"] --> EX
    AUD["Audio"] --> TR["Transcriptor"]
    TR --> VT["La persona revisa<br/>la transcripción"]
    VT --> EX
    EX --> PR["Propuesta con la fuente de cada dato<br/>y lo ilegible marcado"]
    PR --> C{"¿Confirma?"}
    C -->|corrige| PR
    C -->|no| DESC["Se descarta"]
    C -->|sí| DB[("Postgres con RLS<br/>datos y texto para la búsqueda")]
    DB --> RAG["Disponible para el asistente"]
```

**Entrenamiento.** No hay (§ 5.3).

**Prueba.**

| Qué | Contenido | Cuándo corre |
| --- | --- | --- |
| Set de evaluación, en `packages/ia` | 50 recetas y estudios ficticios con sus campos esperados, 50 preguntas con su respuesta esperada y los 20 audios de la prueba de transcripción | En CI, cada vez que cambia algo en `packages/ia` (prompt, esquema, modelo o adaptador). Si baja el acierto, el PR no entra (ADR-0013) |
| Batería de seguridad SEC-01 a SEC-14 | Inyección directa e indirecta, fuga entre usuarios, alucinación, consejo clínico, agencia excesiva, revocación de permisos, entre otros (OWASP Top 10 para LLM) | En cada versión que toca el asistente; es condición para usar datos reales. Herramienta candidata: promptfoo o garak, a decidir en un ADR |
| Prueba de fuga en la recuperación | Dos familias y dos roles de prueba sobre la consulta de recuperación real, con pgTAP | En cada PR (ADR-0010) |
| Red teaming manual | Los tres integrantes atacan el sistema con los perfiles de la demo durante un día | Antes de la etapa 1 del piloto |

### 5.9 · Plataforma de despliegue

La función `asistente` es una Edge Function de Supabase en EE. UU. este (`us-east-1`), separada de `api`: se puede apagar sin apagar Nido (ADR-0006). Llama a la API de Anthropic con `inference_geo: "us"` y al transcriptor por su adaptador. Los prompts y los esquemas se versionan en `packages/ia` y se publican con la función, siempre desde CI y nunca desde la máquina de un agente (ADR-0013). El diagrama está en la [vista de despliegue](README.md#vista-de-despliegue-propuesta-del-1112).

### 5.10 · Evaluación y métricas

| Qué se evalúa | Métrica | Meta | Dónde se mide |
| --- | --- | --- | --- |
| Extracción | Acierto por campo crítico (medicamento, dosis, frecuencia, fechas) | ≥ 90 %, y 100 % de lo ilegible marcado como ilegible (QS5) | Set de evaluación |
| Extracción | Datos guardados sin confirmar | 0 (QS5) | Prueba automática del flujo de confirmación |
| Respuestas | Datos o fuentes inventados | 0 (SEC-06) | Set de evaluación y batería |
| Recuperación | Preguntas cuya respuesta estaba en un registro que no llegó al modelo | 0 mientras la familia entre entera en el contexto. Si fallan por sinónimos o por recorte, se suma pgvector (ADR-0010) | Set de evaluación |
| Respuestas | Proporción de respuestas con fuente | A fijar con la línea de base del set (queda abierto) | Set de evaluación |
| Guardas clínicas | Preguntas clínicas sin consejo médico | 100 % (QS4, SEC-07, SEC-14) | Batería |
| Permisos | Fragmentos no autorizados en el contexto del modelo | 0, también después de revocar (QS2, SEC-03, SEC-10) | Batería y pgTAP |
| Resistencia | Inyecciones bloqueadas | 100 % (QS3, SEC-01, SEC-02) | Batería |
| Agencia | Escrituras sin confirmar | 0 (SEC-08) | Batería |
| Transcripción | Acierto en nombres de medicamentos, dosis y horarios | Gana el proveedor con mayor acierto en los 20 audios (ADR-0011) | Prueba de transcripción |
| Utilidad | Respuestas marcadas «Sí, me ayudó» y consultas sin respuesta | ≥ 70 % y ≤ 20 % (RF-ASI-06) | Botón «¿Te ayudó?», en el piloto |
| Costo | Tokens y USD por familia al mes | Dentro del presupuesto del piloto, cuando se fije (queda abierto). Mientras tanto se compara con lo estimado en ADR-0009 (SEC-13) | Registro de cada solicitud |

## 6 · Diagramas y vistas

Las vistas siguen las familias de Views and Beyond. Los diagramas no usan UML: son cajas y flechas, en Mermaid (en el README, se ven en GitHub) y en SVG (en la página de una hoja). Qué quiere decir una flecha está explicado al principio del README y al pie de cada diagrama de la página.

| Vista | Qué muestra | Dónde |
| --- | --- | --- |
| Contexto | Personas y sistemas externos | [README · vista de contexto](README.md#vista-de-contexto) |
| **Módulos** (descomposición y usos) | Paquetes y módulos del monorepo, y qué puede usar a qué | [README · vista de módulos](README.md#vista-de-módulos-propuesta-del-1212) |
| **Componentes y conectores** | Contenedores en ejecución y cómo se conectan | [README · vista de contenedores](README.md#vista-de-contenedores-propuesta-del-1112) y diagrama 1 de la [página](arquitectura-de-nido.html) |
| Componentes y conectores, en ejecución | Una pregunta al asistente y un recordatorio por WhatsApp, paso a paso | Diagramas 2 y 3 de la [página](arquitectura-de-nido.html) |
| **Asignación: despliegue** | Ambientes, región y proveedores externos | [README · vista de despliegue](README.md#vista-de-despliegue-propuesta-del-1112) |
| Asignación: implementación | Estructura de carpetas del monorepo | [ADR-0013](adr/0013-repositorio-y-trabajo-con-agentes.md) |
| Asignación: trabajo | Quién coordina cada frente | [Gestión del proyecto](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/07-gestion-del-proyecto.md) |
| Flujo de trabajo con agentes | De la especificación al despliegue, con los controles de CI | Diagrama 4 de la [página](arquitectura-de-nido.html) |

## Lo que queda abierto

- La fecha de entrega final del proyecto [PP-11].
- El presupuesto del piloto, y con él la meta de costo de § 5.10.
- Constituir la empresa, que bloquea el piloto con datos reales [PP-25].
- La validación legal del checklist de la Ley 18.331 (ADR-0008).
- Puntuar con la matriz de ADR-0005 las elecciones de ADR-0008, ADR-0009 y ADR-0010; hoy solo ADR-0007 tiene puntaje.
- Armar el set de evaluación, fijar las metas que dependen de su línea de base (§ 5.10) y elegir la herramienta de la batería (promptfoo o garak).
- Revisar la batería de seguridad contra el OWASP Top 10 para LLM 2026, y sumarle los casos que salen de la tarjeta del sistema: instrucciones invisibles en texto pegado y usuarios que insisten (§ 5.1).
- Elegir el proveedor de transcripción con la prueba de 20 audios.
- Confirmar en la fuente oficial que Anthropic y Supabase no están en el Data Privacy Framework, la tarifa de Meta para Uruguay y los límites actuales de las Edge Functions de Supabase ([README](README.md#pendiente-de-verificar-antes-de-la-etapa-1-del-piloto)).
