# ADR-003 — Base de datos y multi-tenancy

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-003--base-de-datos-y-multi-tenancy)

## Decisión

PostgreSQL, Shared Database / Shared Schema, aislamiento mediante `tenant_id` y Row-Level Security (RLS), UUID v7, índices compuestos por tenant según consultas, migraciones versionadas y pool de conexiones. pgvector cuando sea necesario.

## Justificación

Rendimiento, concurrencia, transacciones ACID, JSONB, búsqueda vectorial y menor complejidad operativa que una base por cliente. Aislamiento tanto en aplicación como en base de datos.

## Principio

Defense in Depth.

## Pendiente

Validar integración de Laravel for Rust con PostgreSQL, RLS y pool, especialmente ausencia de fugas de contexto entre tenants.
