# ADR-015 — AI Development Efficiency & Context Engineering

**Estado** · Propuesta pendiente de aprobación

## Contexto

El desarrollo asistido por IA del proyecto sigue SDD y utiliza contexto explícito, cambios pequeños y verificación continua. Esta propuesta aborda la eficiencia de la IA que se utiliza para desarrollar el repositorio. El ADR-007 regula la IA que forma parte del producto SaaS. [ADR-013](ADR-013-sdd-y-agentes.md) · [ADR-007](ADR-007-arquitectura-de-ia.md)

## Alcance propuesto

- **Skills.** Definir cuándo corresponde reutilizar o crear una skill y qué contexto requiere cada tarea.
- **Hooks.** Evaluar qué eventos del flujo de desarrollo se beneficiarían de automatización y qué controles requieren.
- **Gestión de contexto.** Definir cómo seleccionar el contexto pertinente de las especificaciones, ADR y guías del repositorio para cada tarea.
- **Selección de modelos.** Definir criterios para elegir un modelo según la tarea y las necesidades de verificación.
- **Consumo de tokens.** Definir cómo medir el consumo y evaluar reducciones preservando la calidad de los cambios y su verificación.

## Validaciones pendientes

Validar la compatibilidad de skills y hooks con Codex CLI y con el flujo SDD del proyecto. Quedan pendientes las decisiones sobre qué incorporar, qué modelos utilizar y cómo medir la eficiencia. La propuesta se registra sin skills ni hooks creados o instalados. Su adopción queda sujeta a aprobación del Product Owner / Technical Lead.
