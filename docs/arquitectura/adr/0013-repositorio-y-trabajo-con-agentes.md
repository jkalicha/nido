# ADR-0013 · Monorepo con controles automáticos, para que el código lo escriban agentes de IA

- **Estado:** Propuesta
- **Fecha:** 11/12/2026
- **Responsable:** Juan
- **Relacionado:** [ADR-0007](0007-plataforma-typescript-expo-y-supabase.md), [gestión de la configuración](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/07-gestion-del-proyecto.md#gestión-de-la-configuración), [plan de calidad](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/04-plan-de-calidad.md)

## Contexto

El código del producto lo van a escribir agentes de IA, y el equipo lo revisa y lo aprueba. Un agente escribe rápido, pero puede romper reglas que no ve. La práctica que más se repite en los equipos que trabajan así: **lo que se puede verificar con una máquina se verifica en CI**, y en el archivo de instrucciones para agentes (`AGENTS.md`) va solo lo que una máquina no puede verificar.

## Opciones consideradas

1. **Monorepo con pnpm y Turborepo:** el agente ve la app, la API y los tipos compartidos en un solo lugar, y un cambio que cruza capas entra en un solo PR.
2. **Un repositorio por parte:** el agente ve menos contexto y cuesta más mantener los tipos alineados.
3. **Monorepo con Nx:** lo mismo, con una herramienta más pesada, pensada para equipos grandes.

## Decisión

Opción 1, en un **repositorio nuevo `nido`** (este). El prototipo y la documentación de la tesis siguen en [VaPrototipo_Nido](https://github.com/JuanCortabarria/VaPrototipo_Nido).

```text
nido/
├─ AGENTS.md              reglas para agentes (CLAUDE.md lo importa)
├─ apps/movil/            Expo: iOS, Android y web
├─ supabase/
│  ├─ migrations/         SQL versionado, con políticas RLS
│  ├─ functions/          api, asistente, whatsapp-webhook, recordatorios
│  └─ tests/              pruebas de permisos (pgTAP)
├─ packages/dominio/      tipos y validaciones (Zod) compartidos
└─ packages/ia/           prompts versionados, adaptadores y set de evaluación
```

| Control | Qué hace | Dónde |
| --- | --- | --- |
| Tipos estrictos | `tsc` sin errores en todo el monorepo | CI, cada PR |
| Estilo | Biome (lint y formato) | CI y antes de cada commit |
| Pruebas | Vitest para dominio y API; Maestro para flujos de la app | CI |
| Permisos | Pruebas pgTAP: cada tabla con datos de familia tiene RLS, y una persona no ve los datos de otra familia ni de otro rol (QS1, QS2) | CI, con Supabase local |
| IA | El set de evaluación ([ADR-0009](0009-claude-por-la-api-de-anthropic.md)) corre si cambia algo en `packages/ia`; si baja el acierto, el PR no entra | CI |
| Secretos | Escaneo de secretos; los agentes nunca reciben credenciales de producción | CI y configuración |
| Revisión humana | `main` protegida; todo PR necesita la aprobación de una persona; las migraciones y `packages/ia` piden además a un responsable fijo (CODEOWNERS) | GitHub |
| Despliegue | Las migraciones y funciones se publican desde CI al fusionar, nunca desde la máquina de un agente | GitHub Actions |

**Forma de trabajo:** cada historia empieza con una especificación corta (criterios de aceptación y pruebas esperadas), que el agente implementa en un PR chico. Coincide con la pista de entrega de Scrumban y con la [gestión del proyecto](https://github.com/JuanCortabarria/VaPrototipo_Nido/blob/main/docs/tesis/07-gestion-del-proyecto.md).

## Consecuencias

- **Más fácil:** el agente tiene todo el contexto y la CI frena los errores comunes antes de que llegue la revisión humana.
- **Más difícil:** hay que mantener `AGENTS.md` corto y al día. Si una regla se rompe seguido, se convierte en un control de CI.
- **A vigilar:** el tiempo de CI (que no pase de unos 10 minutos) y los PR demasiado grandes para revisarlos bien.
- **Cómo se verifica:** en la retrospectiva, cada dos semanas, se revisan cuántos PR rechazó la CI y cuántos la revisión humana. Las fallas que se repiten se pasan a la CI.
