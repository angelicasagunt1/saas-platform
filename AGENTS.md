# Guía de trabajo para agentes

El Product Owner / Technical Lead conserva la aprobación final. La [Constitución](docs/constitution.md) fija los principios y los [ADR individuales aprobados](docs/adr/README.md) fijan las decisiones. Si una instrucción de trabajo entra en conflicto con ellos o falta una decisión, eleva la duda antes de ejecutar la parte afectada. [Flujo SDD y roles](docs/adr/ADR-013-sdd-y-agentes.md)

## Cómo trabajar

- **Think Before Coding.** Explicita el objetivo, las restricciones y los supuestos que afecten el resultado. Resuelve las dudas que cambien el alcance o la aceptación.
- **Simplicity First.** Elige la solución más sencilla que cumpla los criterios y reutiliza lo que el repositorio ya ofrece.
- **Surgical Changes.** Limita el diff a la tarea autorizada. Mantén sincronizados los requisitos, las decisiones y las pruebas que el cambio afecte. Solicita autorización para cambios arquitectónicos.
- **Goal-Driven Execution.** Define cómo se comprobará el resultado antes de actuar. Verifica los criterios de aceptación, conserva el propósito de las pruebas y presenta la evidencia y los pendientes.

## Qué leer por tarea y etapa

Empieza por el artefacto vigente de la tarea. Consulta las secciones pertinentes de la Constitución y, para localizar componentes, de la [arquitectura](docs/architecture/README.md). Usa el índice para abrir solo los ADR relacionados. Antes de programar, comprueba la especificación, el plan y la tarea aplicables. Lee los contratos OpenAPI cuando el cambio los afecte.

Para un cambio documental, parte del documento afectado y de la decisión que respalda el texto. Amplía la lectura si una dependencia, contradicción o criterio de aceptación requiere otra fuente.

| Etapa | Contexto y salida |
| --- | --- |
| Constitution / Specify | Principios aplicables y necesidad del usuario. Define criterios verificables y requisitos de seguridad, rendimiento y costo en `specs/<feature>/spec.md`. |
| Plan | Especificación, ADR y contratos afectados, y [validaciones abiertas](docs/technical-validation.md) pertinentes. Registra diseño, riesgos y verificación en `plan.md`. |
| Tasks | Especificación y plan. Define en `tasks.md` tareas acotadas, dependencias y criterios de cierre. |
| Implement | Tarea activa y secciones pertinentes de la especificación, plan, código y pruebas. Ejecuta el alcance autorizado. |
| Verify / Review | Criterios de aceptación, diff y evidencia. Aplica los controles pertinentes del [ADR-012](docs/adr/ADR-012-testing-y-calidad.md) y presenta los resultados para aprobación humana. |

Guarda las aclaraciones duraderas, decisiones y pendientes en sus documentos del repositorio. Usa enlaces a las secciones pertinentes para retomar el trabajo.
