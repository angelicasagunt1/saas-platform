# ADR-011 — Seguridad y protección de datos

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-011--seguridad-y-protección-de-datos)

## Decisión

- OWASP ASVS nivel 2, TLS 1.2/1.3, AES-256-GCM para datos sensibles y Argon2id si corresponde gestionar contraseñas.
- SOPS + age para secretos. RLS y validación en el backend.
- Cloudflare, logs de auditoría y rate limiting.
- `cargo-audit`, `cargo-deny`, `npm audit` y Trivy.
- Validación de herramientas de IA y protección contra prompt injection.

## Reglas

IA sin acceso directo a base de datos. Operaciones mediante funciones de negocio autorizadas. Permisos verificados siempre en backend. Backups cifrados. Políticas de retención y eliminación. Verificaciones de seguridad automatizadas en CI/CD.

## Justificación

Seguridad integrada desde el diseño y protección de datos y cadena de suministro.

## Principios

Zero Trust, Least Privilege, Privacy by Design, Secure Software Supply Chain.

## Pendiente

Requisitos regulatorios por mercado y validación de mecanismos criptográficos disponibles en Laravel for Rust.
