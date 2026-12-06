# ADR-012 — Testing y control de calidad

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-012--testing-y-control-de-calidad)

## Decisión

`cargo test` para pruebas unitarias e integración, `#[tokio::test]` para async, Testcontainers para integración con PostgreSQL real, Vitest, Playwright, OpenAPI Contract Testing, k6, Proptest, datasets y evaluaciones automatizadas de IA, Clippy + Rustfmt, ESLint + Prettier.

## Reglas

Criterios de aceptación verificables por especificación. Pruebas automatizadas de funcionalidades críticas. Agentes no pueden modificar tests simplemente para hacerlos pasar. Sin despliegues con pruebas críticas fallidas. Pruebas obligatorias de aislamiento entre tenants. Benchmarks de rendimiento, latencia y recursos. Regresiones de calidad y costos de IA. Priorizar cobertura de comportamientos críticos y riesgos, sin porcentaje global arbitrario.

## Justificación

Validación objetiva del desarrollo asistido por IA y prevención de regresiones.

## Principios

Specification as Source of Truth, Automated Quality Gates, Regression Prevention.

## Pendiente

Validar integración de herramientas con framework y definir umbrales de rendimiento.
