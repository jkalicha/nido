# ADR-0006 · Monolito modular, con el asistente como servicio aparte

- **Estado:** Propuesta, para discutir en la revisión de arquitectura
- **Fecha:** 04/12/2026
- **Responsable:** Martín
- **Relacionado:** impulsores 1 a 4 de la [arquitectura](../README.md), riesgo R3

## Contexto

En la reunión del 26/11 se mencionó una arquitectura de microservicios. El equipo son tres personas con unas 15 horas por semana, y el ciclo es evolutivo: los límites entre módulos todavía van a cambiar. A la vez, el asistente tiene necesidades distintas al resto (dependencia de un proveedor externo, costo variable, otras pruebas, prompts versionados).

## Opciones consideradas

1. **Microservicios desde el inicio:** límites fuertes, pero mucha operación (despliegues, observabilidad, comunicación) para un equipo chico, y límites que se fijan antes de conocerlos.
2. **Monolito modular único:** simple de operar; el asistente queda mezclado con el núcleo y sus fallas o costos afectan a todo.
3. **Monolito modular para el núcleo** (calendario, tareas, medicación, permisos, avisos) **más el asistente como servicio aparte**, que solo recibe datos ya filtrados por la API.

## Decisión propuesta

Opción 3. Los módulos del núcleo se separan por dominio dentro de un mismo despliegue; si un módulo necesita escalar o cambiar de ritmo, se extrae después.

## Consecuencias

- Menos operación para el equipo; el riesgo de la IA queda aislado (se puede apagar el asistente sin apagar Nido, contingencia de R5).
- Hay que cuidar que los módulos no se acoplen: cada uno con su interfaz y sus pruebas.
