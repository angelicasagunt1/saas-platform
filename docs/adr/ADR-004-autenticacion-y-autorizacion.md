# ADR-004 — Autenticación y autorización

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-004--autenticación-y-autorización)

## Decisión

OpenID Connect (OIDC) para autenticación, OAuth 2.0 para autorización, Authorization Code + PKCE, JWT de corta duración, rotación automática de refresh tokens, RBAC, contexto de tenant validado en backend, MFA mediante TOTP y WebAuthn, SSO compatible con OIDC. Para SPA, priorizar sesiones con cookies HttpOnly, Secure y SameSite. Evitar tokens sensibles en localStorage.

## Proveedor

Utilizar capacidades nativas de Laravel for Rust si cumplen los estándares de seguridad. De lo contrario, proveedor OIDC consolidado. La evaluación consideró Keycloak, Zitadel y Auth0 como alternativas. La selección sigue abierta. No implementar protocolos criptográficos desde cero.

## Justificación

Seguridad, interoperabilidad y reducción de infraestructura cuando sea viable.

## Principio

Secure by Default.

## Pendiente

Validar y seleccionar proveedor de identidad definitivo.
