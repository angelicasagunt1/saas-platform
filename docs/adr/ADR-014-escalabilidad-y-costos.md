# ADR-014 — Escalabilidad y optimización de costos

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-014--escalabilidad-y-optimización-de-costos)

## Decisión

API horizontal. Workers según demanda y tipo de cola. PostgreSQL con optimización vertical antes de distribuir. Frontend estático y CDN. Presupuestos y límites de IA por tenant. Control de costos y cuotas WhatsApp por tenant. Límites CPU, RAM y concurrencia. Protección contra Noisy Neighbor. Escalado basado en métricas.

## Indicadores

Costo operativo por tenant, por conversación y por recordatorio. Margen bruto por cliente. Capacidad de procesamiento por servidor. Latencia p95. Memoria por proceso.

## Regla

Costo operativo como requisito no funcional de cada especificación SDD, al mismo nivel que rendimiento y seguridad. No pagar anticipadamente por capacidad innecesaria.

## Justificación

Crecimiento progresivo, rentabilidad y costos predecibles.

## Principios

Cost Awareness, Resource Efficiency, Predictable Costs, No Premature Scaling.

## Pendiente

Definir límites concretos de capacidad, latencia y costos mediante pruebas de carga y el modelo de negocio.
