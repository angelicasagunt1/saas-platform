# ADR-001 — Arquitectura general

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-001--arquitectura-general)

## Decisión

Monolito modular asíncrono con Laravel for Rust. Backend 100 % Rust, Axum y Tokio. Monorepo. Módulos con responsabilidades claras, entidades, servicios, interfaces y pruebas propias. Comunicación mediante interfaces internas y eventos, sin HTTP entre módulos. I/O asíncrono, colas persistentes para tareas críticas y escalado horizontal independiente de API y workers mediante procesos del mismo código. Sin microservicios ni Kubernetes inicialmente.

## Justificación

Velocidad de desarrollo individual y ejecución, baja latencia, concurrencia, bajo consumo de CPU/RAM, simplicidad operativa y posibilidad de extraer módulos posteriormente. Evitar complejidad prematura. El catálogo de módulos se definirá a medida que se especifiquen las funcionalidades.

## Principios

Low Resource Consumption, Cost Efficiency, Security by Design, Tenant Isolation, Specification First, Simplicity First, AI Cost Awareness, Horizontal Scalability, Vendor Independence, Performance First, Developer Velocity, Asynchronous First (cuando corresponda), Modular First, Measure Before Optimize.

## Pendiente

Validar madurez, estabilidad, seguridad y capacidades del framework, incluido su modelo de ejecución, antes de producción. Los benchmarks disponibles corresponden al proveedor. Las mediciones de la plataforma quedan pendientes.
