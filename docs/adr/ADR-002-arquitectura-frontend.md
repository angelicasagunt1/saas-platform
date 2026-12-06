# ADR-002 — Arquitectura frontend

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-002--arquitectura-frontend)

## Decisión

Svelte 5, TypeScript, Vite, Tailwind CSS. SPA desplegada como archivos estáticos. REST API y WebSockets. Sin Node.js en producción.

## Justificación

Poco JavaScript en navegador, bajo consumo, rapidez de carga, navegación, compilación y desarrollo. Tipado útil para SDD y agentes. Estilos sin runtime JavaScript adicional. Rust/WASM en frontend puede perjudicar la velocidad de desarrollo, la disponibilidad de componentes y el mantenimiento. Su posible mejora de rendimiento queda por demostrar. Las comparaciones de rendimiento disponibles son orientativas.

## Principio

Zero Unnecessary Runtime.
