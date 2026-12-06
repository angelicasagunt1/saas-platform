# Constitución de SaaS Platform

Esta constitución recoge los principios y restricciones aprobados para especificar, diseñar, verificar y revisar cambios en SaaS Platform. El Product Owner / Technical Lead conserva la aprobación final. [Registro de ADR](adr/README.md)

## I. Especificación primero y control humano

Cada funcionalidad parte de una especificación con criterios de aceptación verificables. El flujo de trabajo sigue Constitution → Specify → Plan → Tasks → Implement → Verify → Review. Los agentes trabajan con contexto explícito, cambios pequeños y verificación continua. Las decisiones arquitectónicas requieren autorización y se registran como ADR. [ADR-013](adr/ADR-013-sdd-y-agentes.md) · [ADR-012](adr/ADR-012-testing-y-calidad.md)

## II. Simplicidad, modularidad y consumo acotado

Mantener el monorepo y el monolito modular, con interfaces internas, eventos e I/O asíncrono cuando corresponda. Usar colas persistentes para tareas críticas y aplicar idempotencia y backpressure al trabajo asíncrono. Mantener el frontend estático y la memoria de caché acotada. Incorporar dependencias e infraestructura adicional cuando una necesidad comprobada lo justifique. [ADR-001](adr/ADR-001-arquitectura-general.md) · [ADR-002](adr/ADR-002-arquitectura-frontend.md) · [ADR-005](adr/ADR-005-colas-y-eventos.md) · [ADR-006](adr/ADR-006-cache-y-sesiones.md)

## III. Seguridad, privacidad y aislamiento por diseño

Aplicar mínimo privilegio y defensa en profundidad. Validar permisos y contexto de tenant en el backend y aplicar RLS sobre los datos compartidos. Proteger credenciales, datos sensibles y backups, y excluir información sensible de los logs. Incorporar controles automatizados de seguridad en CI/CD y verificar el aislamiento entre tenants. [ADR-003](adr/ADR-003-base-de-datos-y-multi-tenancy.md) · [ADR-004](adr/ADR-004-autenticacion-y-autorizacion.md) · [ADR-010](adr/ADR-010-observabilidad.md) · [ADR-011](adr/ADR-011-seguridad-y-proteccion-de-datos.md) · [ADR-012](adr/ADR-012-testing-y-calidad.md)

## IV. IA del producto según necesidad y con costos controlados

Usar reglas deterministas cuando basten y mantener los recordatorios independientes de la IA. Mantener proveedores de IA intercambiables, limitar el contexto, los tokens y la concurrencia, y medir consumo por tenant y conversación. Restringir las acciones de IA a funciones de negocio autorizadas y prever la transferencia a operadores humanos en WhatsApp. [ADR-007](adr/ADR-007-arquitectura-de-ia.md) · [ADR-008](adr/ADR-008-integracion-whatsapp.md) · [ADR-011](adr/ADR-011-seguridad-y-proteccion-de-datos.md)

## V. Operación reproducible y escalado basado en métricas

Automatizar infraestructura y despliegues. Tratar el costo operativo como requisito no funcional de cada especificación, al mismo nivel que rendimiento y seguridad. Instrumentar desde el inicio, medir antes de optimizar y ajustar capacidad a la demanda y a los requisitos de disponibilidad. [ADR-009](adr/ADR-009-infraestructura-y-despliegue.md) · [ADR-010](adr/ADR-010-observabilidad.md) · [ADR-014](adr/ADR-014-escalabilidad-y-costos.md)

## VI. Verificación antes de aprobar y desplegar

Verificar los criterios de aceptación con pruebas de los comportamientos críticos y de los riesgos de cada cambio. Cubrir aislamiento entre tenants, contratos, rendimiento y regresiones de calidad y costo de IA según corresponda. Preservar el sentido de las pruebas y bloquear despliegues con pruebas críticas fallidas. La revisión humana cierra el flujo SDD. [ADR-012](adr/ADR-012-testing-y-calidad.md) · [ADR-013](adr/ADR-013-sdd-y-agentes.md)
