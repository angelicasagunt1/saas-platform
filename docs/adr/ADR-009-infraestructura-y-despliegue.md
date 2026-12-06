# ADR-009 — Infraestructura y despliegue

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-009--infraestructura-y-despliegue)

## Decisión

Hetzner Cloud como proveedor inicial, Debian Stable, Docker, Docker Compose, Caddy, TLS automático con Let's Encrypt, Cloudflare para DNS/CDN/protección DDoS, GitHub Actions, OpenTofu, Ansible, pgBackRest y almacenamiento externo S3 compatible para backups. Entornos Development, Staging y Production. Aprovisionamiento y despliegue automatizados.

## Evolución

Desarrollo local con Compose. MVP en un VPS con backups externos (frontend estático, API, workers, scheduler y PostgreSQL). Separar aplicación y base de datos cuando métricas o disponibilidad lo justifiquen. Posteriormente réplicas de API/workers y redundancia/failover según necesidad. Valkey solo cuando sea necesario.

## Restricciones iniciales

Sin Kubernetes, microservicios, bases administradas costosas ni infraestructura multirregión.

## Justificación

Infraestructura económica, portable, sencilla de operar por un único desarrollador. Dimensionamiento provisional: 4 vCPU / 8 GB RAM. La estimación orientativa, aún por verificar, es de USD 20–35/mes (VPS 15–25, backups 5–10, Cloudflare Free y GitHub Actions dentro de cuotas). Excluye IA, WhatsApp y otros servicios comerciales.

## Principios

Infrastructure as Code, Reproducible Deployments, Progressive Scaling, Operational Simplicity.

## Pendiente

Pruebas de carga, dimensionamiento, latencia respecto de mercados objetivo y requisitos de disponibilidad. La alta disponibilidad requerirá una topología posterior a la de un único VPS.
