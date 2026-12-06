# ADR-010 — Observabilidad y monitoreo

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-010--observabilidad-y-monitoreo)

## Decisión

OpenTelemetry como estándar principal desde el primer día. Logs estructurados Rust Tracing + JSON. Métricas VictoriaMetrics, visualización Grafana, errores Sentry, disponibilidad Uptime Kuma, alertas Alertmanager. Trazabilidad mediante Correlation ID + Tenant ID. Incorporar herramientas progresivamente según necesidad, sin duplicar funcionalidades ni desplegar todo el stack en el VPS inicial.

## Métricas prioritarias

CPU, RAM, disco, conexiones, latencia API p50/p95/p99, tiempo de respuesta IA, costo IA y WhatsApp por tenant, colas pendientes y fallidas, recordatorios enviados y fallidos, consultas lentas PostgreSQL y disponibilidad.

## Justificación

Detectar problemas antes de afectar clientes sin consumo excesivo.

## Restricción

Logs sin credenciales, tokens ni información sensible de clientes.

## Principios

Observability by Design, Measurable Performance.
