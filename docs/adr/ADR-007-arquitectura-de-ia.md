# ADR-007 — Arquitectura de inteligencia artificial

**Estado** · Aprobado conceptualmente

[Fuente de aprobación](ADR-CONSOLIDATED.md#adr-007--arquitectura-de-inteligencia-artificial)

## Decisión

AI Gateway interno en Rust, proveedores intercambiables mediante adaptadores. Routing según complejidad, costo y latencia. Prompts versionados en Git. Structured Outputs. Contexto selectivo y limitado. RAG con PostgreSQL + pgvector. Tool calling mediante funciones de negocio controladas. Medición por tenant y conversación, presupuestos configurables por tenant, control de tokens y concurrencia, fallback ante fallos del proveedor.

Rust gestiona conversaciones, prompts, contexto, selección de modelos, costos, concurrencia y reglas de negocio. Python es una extensión especializada opcional, bajo demanda, para modelos locales, machine learning, predicciones, procesamiento avanzado de documentos, fine-tuning y entrenamiento. El consumo inicial de APIs externas puede funcionar solo con Rust.

## Restricciones

No incorporar LangChain ni frameworks externos de orquestación inicialmente. Usar reglas deterministas cuando basten, modelos económicos para tareas simples y avanzados para tareas complejas. Evitar historiales completos innecesarios. Aprovechar prompt caching si el proveedor lo permite.

La ejecución de recordatorios debe ser independiente de la IA. Los recordatorios de WhatsApp se envían mediante plantillas aprobadas por Meta. [ADR-008](ADR-008-integracion-whatsapp.md#restricción) · [Constitución, principio IV](../constitution.md#iv-ia-del-producto-según-necesidad-y-con-costos-controlados)

## Justificación

Controlar rentabilidad, latencia, consumo y complejidad operativa sin renunciar al ecosistema Python especializado.

## Principios

AI Only When Needed, Model Agnostic, Cost by Design, Latency First.

## Pendiente

Selección de proveedores/modelos según benchmarks de calidad, velocidad y costo. La evaluación contempla OpenAI, Anthropic, Google y modelos locales. La selección sigue abierta.
