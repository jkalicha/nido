# ADR-0002 · Asistente en la app; WhatsApp solo para avisos

- **Estado:** Aceptada (ratificada por el equipo el 07/12); se revisa con datos del piloto
- **Fecha:** 26/11/2026
- **Responsable:** Martín
- **Relacionado:** RF-AVI-02, RF-C3, riesgo R4, pregunta abierta P3

## Contexto

El discovery mostró que WhatsApp es el canal que todos usan, incluidos adultos mayores y cuidadores que no van a bajar una app. La idea original era un agente completo dentro de WhatsApp. Desde el 15/01/2026 Meta restringe los asistentes de IA de uso general en WhatsApp Business, y el costo por conversación subió.

## Opciones consideradas

1. **Agente completo en WhatsApp:** el canal más accesible; depende de una política que ya cambió y el costo crece con el uso.
2. **Asistente en la app y WhatsApp solo para avisos** con botones (Tomada, Posponer, No puedo): quien no usa la app igual participa; el núcleo no depende de Meta.
3. Solo app: más simple, pero deja afuera a quien no la usa.

## Decisión

Opción 2. El asistente vive en la app. WhatsApp se usa para avisos y confirmaciones con botones, detrás de una interfaz de canal desacoplada del núcleo. El agente completo en WhatsApp se decide con datos del piloto.

## Consecuencias

- Baja el riesgo R4 y el costo por familia.
- La app tiene que ser lo bastante simple para la organizadora; los demás pueden participar desde WhatsApp.
- **Resuelto el 07/12:** vale esta decisión. La presentación ya la refleja: desde la v2 del 10/12 el componente Must es «Asistente multimodal» y la arquitectura dice «App móvil con el asistente» y «WhatsApp para avisos». La versión del 26/11 todavía decía «Agente de WhatsApp» y «WhatsApp, el canal principal».
