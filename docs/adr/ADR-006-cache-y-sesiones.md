# ADR-006 — Caché y gestión de sesiones

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-006--caché-y-gestión-de-sesiones)

## Decisión

Moka como caché local L1 con límites estrictos de memoria. Valkey como L2 distribuida y rate limiting distribuido cuando sea necesario. Sesiones persistentes en PostgreSQL, fuente de verdad. Invalidación mediante eventos y TTL. Claves con `tenant_id`.

## Justificación

Velocidad local y bajo consumo inicial. Valkey es compatible con protocolo Redis y tiene licencia BSD. Incorporarlo cuando se requiera coordinación distribuida, invalidación entre instancias o rate limiting global.

## Restricciones y riesgos

Evitar datos obsoletos, fugas entre tenants y uso de caché local para decisiones críticas de seguridad.

## Principios

Cache by Design, Bounded Memory.

## Pendiente

Validar compatibilidad con Laravel for Rust.
