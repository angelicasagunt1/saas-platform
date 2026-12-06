# Guía de trabajo para agentes

Estas instrucciones se aplican al monorepo SaaS Platform. El Product Owner / Technical Lead conserva la aprobación final de los cambios y de las decisiones arquitectónicas. [ADR-013](docs/adr/ADR-013-sdd-y-agentes.md)

## Contexto de trabajo

Antes de programar, leer la [constitución](docs/constitution.md), la [arquitectura](docs/architecture/README.md), los [ADR aplicables](docs/adr/README.md) y la especificación, el plan y las tareas de la funcionalidad. Revisar los contratos OpenAPI pertinentes cuando existan. Usar Markdown y Git para mantener el contexto compartido y trazable.

Si falta una decisión necesaria o la especificación entra en conflicto con un ADR, plantear el punto al Product Owner / Technical Lead antes de ejecutar la parte afectada. Los ADR aprobados guían el trabajo. Las propuestas se revisan con su estado explícito. [Registro de ADR](docs/adr/README.md)

## Flujo SDD

| Etapa | Resultado esperado |
| --- | --- |
| Constitution | Consultar los principios y las restricciones aplicables. |
| Specify | Definir el comportamiento y criterios de aceptación verificables en `specs/<feature>/spec.md`. Incluir seguridad, rendimiento y costo operativo como requisitos no funcionales. |
| Plan | Detallar en `specs/<feature>/plan.md` el diseño, los contratos afectados, los riesgos y cómo se verificará el cambio. |
| Tasks | Dividir el plan en tareas pequeñas y verificables en `specs/<feature>/tasks.md`. Identificar dependencias y criterios de finalización. |
| Implement | Ejecutar las tareas dentro del alcance autorizado y de las decisiones aprobadas. Mantener especificaciones, documentación y código sincronizados. |
| Verify | Comparar el resultado con los criterios de aceptación y ejecutar las pruebas pertinentes. Registrar la evidencia y las validaciones pendientes. |
| Review | Presentar el cambio, la evidencia y los puntos abiertos al Product Owner / Technical Lead para aprobación. |

GitHub Spec Kit y GitHub Actions forman parte del flujo aprobado. La compatibilidad de Spec Kit se validará en su etapa de configuración. [ADR-013](docs/adr/ADR-013-sdd-y-agentes.md) · [ADR-014](docs/adr/ADR-014-escalabilidad-y-costos.md)

## Reglas de ejecución y verificación

- Hacer explícitos el objetivo, las restricciones y los supuestos. Preferir cambios pequeños, simples y verificables. Verificar cada cambio contra la tarea y la especificación.
- Evitar dependencias innecesarias. Solicitar autorización para cambios arquitectónicos y registrar las decisiones aprobadas en un ADR. Preservar los requisitos y el propósito de las pruebas.
- Dar prioridad a comportamientos críticos y riesgos. Automatizar las pruebas de funcionalidades críticas y verificar el aislamiento entre tenants. Aplicar las pruebas de contratos, rendimiento y regresiones de IA según el cambio. Bloquear despliegues con pruebas críticas fallidas.
- En cambios que accedan a datos de tenants, comprobar que el backend valida permisos y contexto y que se preserva RLS. Para acciones de la IA del producto, usar las funciones de negocio autorizadas. Excluir secretos, tokens e información sensible de clientes de los logs.

Las herramientas, controles y validaciones aprobados se detallan en sus ADR. [ADR-003](docs/adr/ADR-003-base-de-datos-y-multi-tenancy.md) · [ADR-010](docs/adr/ADR-010-observabilidad.md) · [ADR-011](docs/adr/ADR-011-seguridad-y-proteccion-de-datos.md) · [ADR-012](docs/adr/ADR-012-testing-y-calidad.md) · [ADR-013](docs/adr/ADR-013-sdd-y-agentes.md)

## Roles

Los roles se asumen según la necesidad de cada tarea. El contexto compartido se mantiene en especificaciones, ADR, este archivo y Git. [ADR-013](docs/adr/ADR-013-sdd-y-agentes.md)

| Rol | Responsabilidad |
| --- | --- |
| Orchestrator | Coordinar tareas y dependencias. |
| Architect | Mantener el diseño y los ADR. Elevar propuestas para aprobación. |
| Spec Writer | Redactar especificaciones, planes y criterios de aceptación. |
| Backend Engineer | Trabajar sobre Rust, PostgreSQL e integraciones. |
| Frontend Engineer | Trabajar sobre Svelte, TypeScript y UX. |
| QA & Security | Verificar calidad, seguridad y rendimiento, y participar en la revisión. |
| DevOps Engineer | Trabajar sobre infraestructura, CI/CD y observabilidad. |
