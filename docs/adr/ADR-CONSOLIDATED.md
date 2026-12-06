# ADR-CONSOLIDATED — SaaS Platform

**Estado** · Antecedente histórico de los 14 ADR aprobados conceptualmente y de la Constitución SDD.

El contenido que sigue conserva el contexto de aprobación original. Los [ADR individuales aprobados](README.md) son la referencia normativa y el [registro de validaciones técnicas](../technical-validation.md) reúne el estado de las comprobaciones.

## ADR-001 — Arquitectura general

**Decisión:** monolito modular asíncrono con Laravel for Rust (no Laravel PHP combinado con Rust). Backend 100 % Rust, Axum y Tokio; monorepo; módulos con responsabilidades claras, entidades, servicios, interfaces y pruebas propias; comunicación mediante interfaces internas y eventos, sin HTTP entre módulos. I/O asíncrono, colas persistentes para tareas críticas y escalado horizontal independiente de API y workers mediante procesos del mismo código. Sin microservicios ni Kubernetes inicialmente.

**Justificación:** velocidad de desarrollo individual y ejecución, baja latencia, concurrencia, bajo consumo de CPU/RAM, simplicidad operativa y posibilidad de extraer módulos posteriormente. Evitar complejidad prematura. Los módulos ilustrados durante la discusión no son una lista definitiva.

**Principios:** Low Resource Consumption, Cost Efficiency, Security by Design, Tenant Isolation, Specification First, Simplicity First, AI Cost Awareness, Horizontal Scalability, Vendor Independence, Performance First, Developer Velocity, Asynchronous First (cuando corresponda), Modular First, Measure Before Optimize.

**Pendiente:** validar madurez, estabilidad, seguridad y capacidades del framework, incluido su modelo de ejecución, antes de producción. Los benchmarks del proveedor no son resultados de nuestra plataforma.

## ADR-002 — Arquitectura frontend

**Decisión:** Svelte 5, TypeScript, Vite, Tailwind CSS; SPA desplegada como archivos estáticos; REST API y WebSockets; sin Node.js en producción.

**Justificación:** poco JavaScript en navegador, bajo consumo, rapidez de carga, navegación, compilación y desarrollo; tipado útil para SDD y agentes; estilos sin runtime JavaScript adicional. Rust/WASM en frontend no garantiza una mejora y puede perjudicar velocidad de desarrollo, disponibilidad de componentes y mantenimiento. Comparaciones de rendimiento orientativas, no benchmarks propios.

**Principio:** Zero Unnecessary Runtime.

## ADR-003 — Base de datos y multi-tenancy

**Decisión:** PostgreSQL, Shared Database / Shared Schema, aislamiento mediante `tenant_id` y Row-Level Security (RLS), UUID v7, índices compuestos por tenant según consultas, migraciones versionadas y pool de conexiones. pgvector cuando sea necesario.

**Justificación:** rendimiento, concurrencia, transacciones ACID, JSONB, búsqueda vectorial y menor complejidad operativa que una base por cliente. Aislamiento tanto en aplicación como en base de datos.

**Principio:** Defense in Depth.

**Pendiente:** validar integración de Laravel for Rust con PostgreSQL, RLS y pool, especialmente ausencia de fugas de contexto entre tenants.

## ADR-004 — Autenticación y autorización

**Decisión:** OpenID Connect (OIDC) para autenticación, OAuth 2.0 para autorización, Authorization Code + PKCE, JWT de corta duración, rotación automática de refresh tokens, RBAC, contexto de tenant validado en backend, MFA mediante TOTP y WebAuthn, SSO compatible con OIDC. Para SPA, priorizar sesiones con cookies HttpOnly, Secure y SameSite; evitar tokens sensibles en localStorage.

**Proveedor:** utilizar capacidades nativas de Laravel for Rust si cumplen los estándares de seguridad; de lo contrario, proveedor OIDC consolidado. Keycloak, Zitadel y Auth0 fueron alternativas evaluadas, no seleccionadas. No implementar protocolos criptográficos desde cero.

**Justificación:** seguridad, interoperabilidad y reducción de infraestructura cuando sea viable.

**Principio:** Secure by Default.

**Pendiente:** validar y seleccionar proveedor de identidad definitivo.

## ADR-005 — Colas, eventos y procesamiento asíncrono

**Decisión:** PostgreSQL para colas persistentes, eventos internos, workers Rust + Tokio, scheduler, Durable Workflows, reintentos con Exponential Backoff + Jitter, Dead Letter Queue, idempotencia y Transactional Outbox. Colas independientes: WhatsApp (prioridad alta), IA (concurrencia controlada), recordatorios (ejecución programada), procesos internos (prioridad normal). Workers escalables independientemente.

**Restricción:** no incorporar Redis, RabbitMQ ni Kafka para colas inicialmente; evaluar necesidad con métricas reales.

**Justificación:** mantener API rápida, controlar concurrencia y costos de IA, preservar recordatorios y evitar infraestructura adicional prematura.

**Principios:** Reliability First, Idempotency by Design, Backpressure.

**Pendiente:** validar colas y workflows nativos con PostgreSQL y realizar pruebas de carga.

## ADR-006 — Caché y gestión de sesiones

**Decisión:** Moka como caché local L1 con límites estrictos de memoria; Valkey como L2 distribuida y rate limiting distribuido cuando sea necesario; sesiones persistentes en PostgreSQL, fuente de verdad; invalidación mediante eventos y TTL; claves con `tenant_id`.

**Justificación:** velocidad local y bajo consumo inicial. Valkey es compatible con protocolo Redis y tiene licencia BSD; incorporarlo cuando se requiera coordinación distribuida, invalidación entre instancias o rate limiting global.

**Restricciones y riesgos:** evitar datos obsoletos, fugas entre tenants y uso de caché local para decisiones críticas de seguridad.

**Principios:** Cache by Design, Bounded Memory.

**Pendiente:** validar compatibilidad con Laravel for Rust.

## ADR-007 — Arquitectura de inteligencia artificial

**Decisión:** AI Gateway interno en Rust, proveedores intercambiables mediante adaptadores; routing según complejidad, costo y latencia; prompts versionados en Git; Structured Outputs; contexto selectivo y limitado; RAG con PostgreSQL + pgvector; tool calling mediante funciones de negocio controladas; medición por tenant y conversación, presupuestos configurables por tenant, control de tokens y concurrencia, fallback ante fallos del proveedor.

Rust gestiona conversaciones, prompts, contexto, selección de modelos, costos, concurrencia y reglas de negocio. Python es una extensión especializada opcional, bajo demanda, para modelos locales, machine learning, predicciones, procesamiento avanzado de documentos, fine-tuning y entrenamiento. No es dependencia obligatoria inicial si solo se consumen APIs externas.

**Restricciones:** no incorporar LangChain ni frameworks externos de orquestación inicialmente. Usar reglas deterministas cuando basten, modelos económicos para tareas simples y avanzados para tareas complejas; evitar historiales completos innecesarios; recordatorios mediante plantillas sin IA cuando no sea necesaria; aprovechar prompt caching si el proveedor lo permite.

**Justificación:** controlar rentabilidad, latencia, consumo y complejidad operativa sin renunciar al ecosistema Python especializado.

**Principios:** AI Only When Needed, Model Agnostic, Cost by Design, Latency First.

**Pendiente:** selección de proveedores/modelos según benchmarks de calidad, velocidad y costo. OpenAI, Anthropic, Google y modelos locales son alternativas, no compromisos comerciales.

## ADR-008 — Integración con WhatsApp

**Decisión:** Meta WhatsApp Business Cloud API directa, sin intermediarios comerciales; Embedded Signup; cada cliente con su propia cuenta WhatsApp Business; Messaging Gateway en Rust extensible a otros canales; webhooks entrantes y de estados de entrega; mensajes salientes por colas asíncronas; recordatorios mediante plantillas aprobadas por Meta; conversaciones persistidas en PostgreSQL; credenciales cifradas por tenant; registro de costos por tenant; idempotencia y backoff; transferencia de IA a operadores humanos.

**Restricción:** recordatorios independientes de IA.

**Justificación:** evitar sobrecostos de intermediarios, asegurar ejecución de recordatorios y permitir atención humana.

**Principios:** Channel Agnostic, Human in the Loop.

**Pendiente:** aprobación de Meta, requisitos de proveedor tecnológico, incorporación de clientes y gestión de facturación WhatsApp.

## ADR-009 — Infraestructura y despliegue

**Decisión:** Hetzner Cloud como proveedor inicial, Debian Stable, Docker, Docker Compose, Caddy, TLS automático con Let's Encrypt, Cloudflare para DNS/CDN/protección DDoS, GitHub Actions, OpenTofu, Ansible, pgBackRest y almacenamiento externo S3 compatible para backups. Entornos Development, Staging y Production. Aprovisionamiento y despliegue automatizados.

**Evolución:** desarrollo local con Compose; MVP en un VPS con backups externos (frontend estático, API, workers, scheduler y PostgreSQL); separar aplicación y base de datos cuando métricas o disponibilidad lo justifiquen; posteriormente réplicas de API/workers y redundancia/failover según necesidad. Valkey solo cuando sea necesario.

**Restricciones iniciales:** sin Kubernetes, microservicios, bases administradas costosas ni infraestructura multirregión.

**Justificación:** infraestructura económica, portable, sencilla de operar por un único desarrollador. Dimensionamiento provisional: 4 vCPU / 8 GB RAM. Estimación orientativa no verificada: USD 20–35/mes (VPS 15–25, backups 5–10, Cloudflare Free y GitHub Actions dentro de cuotas); excluye IA, WhatsApp y otros servicios comerciales.

**Principios:** Infrastructure as Code, Reproducible Deployments, Progressive Scaling, Operational Simplicity.

**Pendiente:** pruebas de carga, dimensionamiento, latencia respecto de mercados objetivo y requisitos de disponibilidad. Un único VPS no proporciona alta disponibilidad.

## ADR-010 — Observabilidad y monitoreo

**Decisión:** OpenTelemetry como estándar principal desde el primer día; logs estructurados Rust Tracing + JSON; métricas VictoriaMetrics, visualización Grafana, errores Sentry, disponibilidad Uptime Kuma, alertas Alertmanager; trazabilidad mediante Correlation ID + Tenant ID. Incorporar herramientas progresivamente según necesidad, sin duplicar funcionalidades ni desplegar todo el stack en el VPS inicial.

**Métricas prioritarias:** CPU, RAM, disco, conexiones, latencia API p50/p95/p99, tiempo de respuesta IA, costo IA y WhatsApp por tenant, colas pendientes y fallidas, recordatorios enviados y fallidos, consultas lentas PostgreSQL y disponibilidad.

**Justificación:** detectar problemas antes de afectar clientes sin consumo excesivo.

**Restricción:** logs sin credenciales, tokens ni información sensible de clientes.

**Principios:** Observability by Design, Measurable Performance.

## ADR-011 — Seguridad y protección de datos

**Decisión:** OWASP ASVS nivel 2; TLS 1.2/1.3; AES-256-GCM para datos sensibles; Argon2id para contraseñas si corresponde; SOPS + age para secretos; RLS y validación backend; Cloudflare; audit logs; cargo-audit + cargo-deny; npm audit; Trivy; rate limiting; validación de herramientas de IA y protección contra prompt injection.

**Reglas:** IA sin acceso directo a base de datos; operaciones mediante funciones de negocio autorizadas; permisos verificados siempre en backend; backups cifrados; políticas de retención y eliminación; verificaciones de seguridad automatizadas en CI/CD.

**Justificación:** seguridad integrada desde el diseño y protección de datos y cadena de suministro.

**Principios:** Zero Trust, Least Privilege, Privacy by Design, Secure Software Supply Chain.

**Pendiente:** requisitos regulatorios por mercado y validación de mecanismos criptográficos disponibles en Laravel for Rust.

## ADR-012 — Testing y control de calidad

**Decisión:** `cargo test` para pruebas unitarias e integración, `#[tokio::test]` para async, Testcontainers para integración con PostgreSQL real, Vitest, Playwright, OpenAPI Contract Testing, k6, Proptest, datasets y evaluaciones automatizadas de IA, Clippy + Rustfmt, ESLint + Prettier.

**Reglas:** criterios de aceptación verificables por especificación; pruebas automatizadas de funcionalidades críticas; agentes no pueden modificar tests simplemente para hacerlos pasar; sin despliegues con pruebas críticas fallidas; pruebas obligatorias de aislamiento entre tenants; benchmarks de rendimiento, latencia y recursos; regresiones de calidad y costos de IA. Priorizar cobertura de comportamientos críticos y riesgos, sin porcentaje global arbitrario.

**Justificación:** validación objetiva del desarrollo asistido por IA y prevención de regresiones.

**Principios:** Specification as Source of Truth, Automated Quality Gates, Regression Prevention.

**Pendiente:** validar integración de herramientas con framework y definir umbrales de rendimiento.

## ADR-013 — SDD y agentes de IA

**Decisión:** GitHub Spec Kit, AGENTS.md, Markdown, Git, OpenAPI y GitHub Actions. Flujo: Constitution (principios y restricciones), Specify (qué), Plan (cómo), Tasks (tareas verificables), Implement, Verify (tests y aceptación), Review (aprobación humana). Enfoque inspirado en Andrej Karpathy: contexto explícito, cambios pequeños, simplicidad y verificación continua.

**Estructura acordada:** monorepo con `AGENTS.md`, `docs/constitution.md`, `docs/architecture/`, `docs/adr/`, `specs/feature-name/spec.md`, `plan.md`, `tasks.md`, `backend/`, `frontend/`, `infrastructure/`, `tests/`, `.github/workflows/`. La organización posterior contempla `agents/` y `docs/technical-validation.md`.

**Siete roles:** Orchestrator (coordinación, tareas y dependencias); Architect (arquitectura y ADR); Spec Writer (especificaciones, planes y aceptación); Backend Engineer (Rust, PostgreSQL e integraciones); Frontend Engineer (Svelte, TypeScript y UX); QA & Security (testing, seguridad, rendimiento y revisión); DevOps Engineer (infraestructura, CI/CD y observabilidad). Son roles activados según tarea, no siete procesos permanentes ni siete suscripciones. Contexto compartido mediante specs, ADR, AGENTS.md y Git. El usuario es Product Owner / Technical Lead y conserva aprobación final. No añadir roles hasta identificar necesidad real.

**Reglas:** leer specs y ADR antes de programar; no tomar decisiones arquitectónicas sin autorización; priorizar simplicidad y eficiencia; no incorporar dependencias innecesarias; no modificar requisitos para justificar implementación; mantener documentación y código sincronizados; tareas pequeñas y verificables.

**Justificación:** permitir desarrollo y mantenimiento individual asistido por IA sin perder control arquitectónico.

**Principios:** Human in Control, Context Engineering, Spec First.

**Pendiente:** validar compatibilidad de Spec Kit con el flujo de trabajo.

## ADR-014 — Escalabilidad y optimización de costos

**Decisión:** API horizontal; workers según demanda y tipo de cola; PostgreSQL con optimización vertical antes de distribuir; frontend estático y CDN; presupuestos y límites de IA por tenant; control de costos y cuotas WhatsApp por tenant; límites CPU, RAM y concurrencia; protección contra Noisy Neighbor; escalado basado en métricas.

**Indicadores:** costo operativo por tenant, por conversación y por recordatorio; margen bruto por cliente; capacidad de procesamiento por servidor; latencia p95; memoria por proceso.

**Regla:** costo operativo como requisito no funcional de cada especificación SDD, al mismo nivel que rendimiento y seguridad. No pagar anticipadamente por capacidad innecesaria.

**Justificación:** crecimiento progresivo, rentabilidad y costos predecibles.

**Principios:** Cost Awareness, Resource Efficiency, Predictable Costs, No Premature Scaling.

**Pendiente:** definir límites concretos de capacidad, latencia y costos mediante pruebas de carga y modelo de negocio, no estimaciones arbitrarias.

---

## Estado de validación

Los 14 ADR están aprobados. Las validaciones pendientes indicadas en cada ADR permanecen abiertas. La secuencia acordada es formalizar la constitución, arquitectura, ADR y agentes; configurar Spec Kit; realizar un Technical Spike de Laravel for Rust; inicializar el stack y elaborar especificaciones funcionales antes de implementar el MVP. No se ha validado aún la arquitectura mediante implementación.
