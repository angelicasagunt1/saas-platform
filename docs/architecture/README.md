# Arquitectura de SaaS Platform

El diseño aprobado es un monolito modular asíncrono en un monorepo. La aplicación web estática, la API, los workers y el scheduler forman la topología prevista para el MVP. Las capacidades del framework, la carga y los umbrales operativos siguen sujetos a validación. [Registro de ADR](../adr/README.md)

## Componentes y comunicación

| Componente | Responsabilidad |
| --- | --- |
| Frontend | SPA con Svelte 5, TypeScript, Vite y Tailwind CSS. Se publica como archivos estáticos y consume REST y WebSockets. El despliegue prescinde de un runtime de Node.js. |
| API | Backend en Rust con Laravel for Rust, Axum y Tokio. Valida identidad, autorización y contexto de tenant, atiende solicitudes y deriva el trabajo asíncrono a las colas persistentes. |
| Workers y scheduler | Ejecutan tareas de fondo y programadas. La API y los workers son procesos del mismo código y se pueden escalar de forma independiente. |
| PostgreSQL | Persiste los datos de negocio, las conversaciones, las sesiones y las colas. Admite pgvector para búsqueda vectorial cuando corresponda. |
| AI Gateway | Encapsula los proveedores de IA detrás de adaptadores e integra las reglas de costo, latencia y concurrencia de la plataforma. |
| Messaging Gateway | Integra directamente Meta WhatsApp Business Cloud API y permite incorporar otros canales. |

Los módulos tienen responsabilidades, entidades, servicios, interfaces y pruebas propios. Se comunican dentro del monolito mediante interfaces internas y eventos. El catálogo de módulos se concreta en las especificaciones. [ADR-001](../adr/ADR-001-arquitectura-general.md) · [ADR-002](../adr/ADR-002-arquitectura-frontend.md) · [ADR-007](../adr/ADR-007-arquitectura-de-ia.md) · [ADR-008](../adr/ADR-008-integracion-whatsapp.md)

## Identidad y aislamiento de datos

OIDC cubre la autenticación y OAuth 2.0 la autorización. El diseño incluye Authorization Code + PKCE, JWT de corta duración y rotación automática de refresh tokens. La SPA prioriza sesiones con cookies HttpOnly, Secure y SameSite. PostgreSQL es la fuente de verdad de las sesiones. El backend valida permisos con RBAC y el contexto de tenant. El diseño incluye MFA con TOTP y WebAuthn y SSO compatible con OIDC. El proveedor definitivo se seleccionará tras evaluar el cumplimiento de los requisitos de seguridad por las capacidades nativas del framework. [ADR-004](../adr/ADR-004-autenticacion-y-autorizacion.md) · [ADR-006](../adr/ADR-006-cache-y-sesiones.md)

Los tenants comparten base y esquema en PostgreSQL. El aislamiento combina `tenant_id` y RLS con validaciones de la aplicación. El diseño adopta UUID v7, migraciones versionadas, índices compuestos por tenant según las consultas y un pool de conexiones. Las pruebas deben verificar el aislamiento entre tenants, incluida la ausencia de fugas de contexto al reutilizar conexiones. [ADR-003](../adr/ADR-003-base-de-datos-y-multi-tenancy.md) · [ADR-012](../adr/ADR-012-testing-y-calidad.md)

Moka es la caché local L1 con límites estrictos de memoria. Las claves incluyen `tenant_id` y la invalidación combina eventos y TTL. Valkey se incorpora cuando se necesite coordinación distribuida, invalidación entre instancias o rate limiting global. Las decisiones críticas de seguridad se mantienen fuera de la caché local. [ADR-006](../adr/ADR-006-cache-y-sesiones.md)

## Trabajo asíncrono y servicios externos

- **Colas y eventos.** PostgreSQL soporta las colas persistentes y el Transactional Outbox. Los workers Rust con Tokio procesan colas separadas para WhatsApp de alta prioridad, IA con concurrencia controlada, recordatorios programados y procesos internos de prioridad normal. El diseño incorpora Durable Workflows, idempotencia, backpressure, reintentos con backoff exponencial y jitter, y Dead Letter Queue. [ADR-005](../adr/ADR-005-colas-y-eventos.md)
- **WhatsApp.** Cada tenant incorpora su propia cuenta WhatsApp Business mediante Embedded Signup. El gateway recibe webhooks de mensajes y estados de entrega, registra conversaciones en PostgreSQL y procesa envíos por la cola. Los recordatorios usan plantillas aprobadas por Meta y se ejecutan de forma independiente de la IA. Se contemplan credenciales cifradas, costos y cuotas por tenant, y transferencia de conversaciones de IA a operadores humanos. [ADR-008](../adr/ADR-008-integracion-whatsapp.md) · [ADR-014](../adr/ADR-014-escalabilidad-y-costos.md)
- **IA.** Las reglas deterministas tienen prioridad cuando resuelven la tarea. El gateway administra prompts versionados, contexto selectivo, Structured Outputs, routing por complejidad, costo y latencia, límites de tokens y concurrencia y fallback ante fallos del proveedor. Mide consumo por tenant y conversación y aplica presupuestos por tenant. Para RAG se usará PostgreSQL con pgvector cuando corresponda. Las herramientas invocadas por IA se limitan a funciones de negocio autorizadas y validadas. Python queda como extensión especializada opcional. [ADR-007](../adr/ADR-007-arquitectura-de-ia.md) · [ADR-011](../adr/ADR-011-seguridad-y-proteccion-de-datos.md)

## Despliegue y escalado

- **Entornos.** Development, Staging y Production. El desarrollo local usa Docker Compose. GitHub Actions, OpenTofu y Ansible cubren la automatización aprobada de CI/CD, aprovisionamiento y despliegue. [ADR-009](../adr/ADR-009-infraestructura-y-despliegue.md)
- **MVP.** Un VPS de Hetzner Cloud con Debian Stable, Docker y Compose aloja el frontend estático, la API, los workers, el scheduler y PostgreSQL. Caddy gestiona TLS con Let's Encrypt y Cloudflare proporciona DNS, CDN y protección DDoS. pgBackRest realiza backups cifrados en almacenamiento externo compatible con S3. El dimensionamiento de referencia es provisional, con 4 vCPU y 8 GB de RAM. [ADR-009](../adr/ADR-009-infraestructura-y-despliegue.md) · [ADR-011](../adr/ADR-011-seguridad-y-proteccion-de-datos.md)
- **Evolución.** Las métricas y los requisitos de disponibilidad determinan cuándo separar aplicación y PostgreSQL y cuándo incorporar réplicas, redundancia o failover. La API escala horizontalmente y los workers según la demanda de cada cola. PostgreSQL se optimiza verticalmente antes de distribuirse. Se aplican límites de CPU, RAM y concurrencia para proteger la capacidad compartida entre tenants. [ADR-009](../adr/ADR-009-infraestructura-y-despliegue.md) · [ADR-014](../adr/ADR-014-escalabilidad-y-costos.md)

## Seguridad, observabilidad y calidad

OWASP ASVS nivel 2 guía los controles de seguridad. El diseño incluye TLS 1.2/1.3, AES-256-GCM para datos sensibles, Argon2id si corresponde gestionar contraseñas, SOPS y age para secretos, rate limiting, auditoría y políticas de retención y eliminación. CI/CD incorpora las verificaciones de seguridad aprobadas. [ADR-011](../adr/ADR-011-seguridad-y-proteccion-de-datos.md)

La instrumentación parte de OpenTelemetry y logs JSON con Rust Tracing. Correlation ID y Tenant ID permiten seguir el trabajo entre componentes. Los logs excluyen credenciales, tokens e información sensible de clientes. VictoriaMetrics, Grafana, Sentry, Uptime Kuma y Alertmanager se incorporan progresivamente según necesidad. Las señales prioritarias cubren recursos, disponibilidad, latencia, PostgreSQL, estado de colas y recordatorios, y costos de IA y WhatsApp por tenant. [ADR-010](../adr/ADR-010-observabilidad.md)

La verificación cubre contratos OpenAPI, flujos críticos, aislamiento entre tenants, rendimiento y regresiones de calidad y costo de IA. Las especificaciones incluyen costo operativo junto con rendimiento y seguridad. Las decisiones de escalado se apoyan en costo por tenant, conversación y recordatorio, margen bruto por cliente, capacidad por servidor, latencia p95 y memoria por proceso. [ADR-012](../adr/ADR-012-testing-y-calidad.md) · [ADR-014](../adr/ADR-014-escalabilidad-y-costos.md)

## Validaciones abiertas

| Área | Qué queda por comprobar o decidir |
| --- | --- |
| Framework | Madurez, estabilidad, seguridad, modelo de ejecución y compatibilidad con mecanismos criptográficos, caché y herramientas de pruebas. [ADR-001](../adr/ADR-001-arquitectura-general.md) · [ADR-006](../adr/ADR-006-cache-y-sesiones.md) · [ADR-011](../adr/ADR-011-seguridad-y-proteccion-de-datos.md) · [ADR-012](../adr/ADR-012-testing-y-calidad.md) |
| PostgreSQL y trabajo asíncrono | Integración con RLS y pool de conexiones, ausencia de fugas de contexto, compatibilidad de colas y workflows nativos y comportamiento bajo carga. [ADR-003](../adr/ADR-003-base-de-datos-y-multi-tenancy.md) · [ADR-005](../adr/ADR-005-colas-y-eventos.md) |
| Identidad | Validar las capacidades nativas y seleccionar el proveedor definitivo. [ADR-004](../adr/ADR-004-autenticacion-y-autorizacion.md) |
| IA | Seleccionar proveedores y modelos a partir de pruebas de calidad, velocidad y costo. [ADR-007](../adr/ADR-007-arquitectura-de-ia.md) |
| WhatsApp | Aprobación de Meta, requisitos como proveedor tecnológico, incorporación de clientes y gestión de facturación. [ADR-008](../adr/ADR-008-integracion-whatsapp.md) |
| Operación y cumplimiento | Dimensionamiento y carga, latencia respecto de mercados objetivo, disponibilidad, requisitos regulatorios por mercado y umbrales de rendimiento, capacidad y costo. [ADR-009](../adr/ADR-009-infraestructura-y-despliegue.md) · [ADR-011](../adr/ADR-011-seguridad-y-proteccion-de-datos.md) · [ADR-012](../adr/ADR-012-testing-y-calidad.md) · [ADR-014](../adr/ADR-014-escalabilidad-y-costos.md) |
| SDD | Compatibilidad de GitHub Spec Kit con el flujo acordado. [ADR-013](../adr/ADR-013-sdd-y-agentes.md) |

La secuencia acordada después de la formalización documental es configurar Spec Kit, realizar un spike técnico de Laravel for Rust, inicializar el stack y elaborar las especificaciones funcionales previas a la implementación del MVP. [Estado de validación original](../adr/ADR-CONSOLIDATED.md#estado-de-validación)
