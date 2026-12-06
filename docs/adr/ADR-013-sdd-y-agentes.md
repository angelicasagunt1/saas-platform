# ADR-013 — SDD y agentes de IA

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-013--sdd-y-agentes-de-ia)

## Decisión

El flujo utiliza GitHub Spec Kit, AGENTS.md, Markdown, Git, OpenAPI y GitHub Actions. Sigue las etapas Constitution → Specify → Plan → Tasks → Implement → Verify → Review, desde los principios y restricciones hasta las pruebas de aceptación y la aprobación humana. El enfoque inspirado en Andrej Karpathy utiliza contexto explícito, cambios pequeños, simplicidad y verificación continua.

## Estructura acordada

Monorepo con `AGENTS.md`, `docs/constitution.md`, `docs/architecture/`, `docs/adr/`, `specs/feature-name/spec.md`, `plan.md`, `tasks.md`, `backend/`, `frontend/`, `infrastructure/`, `tests/`, `.github/workflows/`. La organización posterior contempla `agents/` y `docs/technical-validation.md`.

## Siete roles

Orchestrator (coordinación, tareas y dependencias). Architect (arquitectura y ADR). Spec Writer (especificaciones, planes y aceptación). Backend Engineer (Rust, PostgreSQL e integraciones). Frontend Engineer (Svelte, TypeScript y UX). QA & Security (testing, seguridad, rendimiento y revisión). DevOps Engineer (infraestructura, CI/CD y observabilidad).

Los roles se activan según la tarea y pueden compartir recursos de ejecución y suscripción. El contexto se comparte mediante specs, ADR, AGENTS.md y Git. El usuario es Product Owner / Technical Lead y conserva la aprobación final. Se añaden roles cuando hay una necesidad identificada.

## Reglas

Leer specs y ADR antes de programar. No tomar decisiones arquitectónicas sin autorización. Priorizar simplicidad y eficiencia. No incorporar dependencias innecesarias. No modificar requisitos para justificar implementación. Mantener documentación y código sincronizados. Tareas pequeñas y verificables.

## Justificación

Permitir desarrollo y mantenimiento individual asistido por IA sin perder control arquitectónico.

## Principios

Human in Control, Context Engineering, Spec First.

## Pendiente

Validar compatibilidad de Spec Kit con el flujo de trabajo.
