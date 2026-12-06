# ADR-005 — Colas, eventos y procesamiento asíncrono

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-005--colas-eventos-y-procesamiento-asíncrono)

## Decisión

PostgreSQL para colas persistentes. El procesamiento asíncrono utiliza eventos internos, workers Rust con Tokio, un scheduler y Durable Workflows. El diseño incorpora reintentos con Exponential Backoff + Jitter, Dead Letter Queue, idempotencia y Transactional Outbox. Los workers escalan independientemente.

Las colas se separan por tipo de trabajo.

| Cola | Política |
| --- | --- |
| WhatsApp | Prioridad alta. |
| IA | Concurrencia controlada. |
| Recordatorios | Ejecución programada. |
| Procesos internos | Prioridad normal. |

## Restricción

No incorporar Redis, RabbitMQ ni Kafka para colas inicialmente. Evaluar necesidad con métricas reales.

## Justificación

Mantener API rápida, controlar concurrencia y costos de IA, preservar recordatorios y evitar infraestructura adicional prematura.

## Principios

Reliability First, Idempotency by Design, Backpressure.

## Pendiente

Validar colas y workflows nativos con PostgreSQL y realizar pruebas de carga.
