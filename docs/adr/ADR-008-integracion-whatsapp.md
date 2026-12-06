# ADR-008 — Integración con WhatsApp

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-008--integración-con-whatsapp)

## Decisión

Meta WhatsApp Business Cloud API directa, sin intermediarios comerciales. Embedded Signup. Cada cliente con su propia cuenta WhatsApp Business. Messaging Gateway en Rust extensible a otros canales. Webhooks entrantes y de estados de entrega. Mensajes salientes por colas asíncronas. Recordatorios mediante plantillas aprobadas por Meta. Conversaciones persistidas en PostgreSQL. Credenciales cifradas por tenant. Registro de costos por tenant. Idempotencia y backoff. Transferencia de IA a operadores humanos.

## Restricción

Recordatorios independientes de IA.

## Justificación

Evitar sobrecostos de intermediarios, asegurar ejecución de recordatorios y permitir atención humana.

## Principios

Channel Agnostic, Human in the Loop.

## Pendiente

Aprobación de Meta, requisitos de proveedor tecnológico, incorporación de clientes y gestión de facturación WhatsApp.
