# ADR-0001 · Registrar las decisiones de arquitectura en ADR

- **Estado:** Aceptada
- **Fecha:** 26/11/2026
- **Responsable:** Martín
- **Relacionado:** RNF-CAL-04, objetivo académico «arquitectura validada»

## Contexto

El ciclo de vida es evolutivo: la arquitectura va a cambiar entre versiones. Si las decisiones quedan solo en reuniones o en la presentación, se pierde el porqué, y en la defensa no podemos justificar el diseño.

## Opciones consideradas

1. Documento de arquitectura único, actualizado a mano: se desactualiza y no muestra la historia.
2. **ADR** (Nygard, 2011): un archivo corto por decisión, con contexto, opciones, decisión y consecuencias, versionado en el repositorio.

## Decisión

Usamos ADR en `docs/arquitectura/adr/` (en el repositorio del prototipo, `docs/tesis/arquitectura/adr/`), con la [plantilla](0000-plantilla.md). Una decisión no se borra: si cambia, se escribe un ADR nuevo que reemplaza al anterior.

## Consecuencias

- Cada decisión queda trazable a requerimientos y escenarios de calidad.
- Cuesta unos minutos por decisión; se revisa en el PR como cualquier otro cambio.
