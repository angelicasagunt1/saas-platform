# Registro de validaciones técnicas

Los ADR aprobados fijan el diseño y las condiciones de adopción. La [arquitectura](architecture/README.md) describe la implementación prevista. El estado de este registro refleja comprobaciones del proyecto respaldadas por evidencia.

**Pendiente** indica que aún falta evidencia de cierre. **Sujeta a aprobación** identifica una propuesta cuya evaluación operativa requiere autorización. Para cerrar una validación, registrar el resultado y enlazar la evidencia indicada, con fecha, versiones y entorno cuando corresponda. Los criterios de la tabla guían la comprobación y dejan abiertos los umbrales que los ADR remiten a pruebas y al modelo de negocio.

## Validaciones del diseño aprobado

| ID | Validación | ADR asociado | Estado | Criterio de éxito | Evidencia requerida |
| --- | --- | --- | --- | --- | --- |
| VT-01 | Laravel for Rust y modelo de ejecución | [ADR-001](adr/ADR-001-arquitectura-general.md#pendiente) | Pendiente | El spike confirma que la versión evaluada cumple las capacidades, madurez, estabilidad y seguridad requeridas para el uso previsto. | Informe del spike con versión, escenarios, resultados reproducibles y limitaciones. |
| VT-02 | PostgreSQL, RLS y pool | [ADR-003](adr/ADR-003-base-de-datos-y-multi-tenancy.md#pendiente) | Pendiente | La aplicación accede solo a los datos autorizados y el contexto de tenant se aísla al reutilizar conexiones. | Resultado de pruebas de integración sobre PostgreSQL con tenants distintos y reutilización de conexiones. |
| VT-03 | Identidad | [ADR-004](adr/ADR-004-autenticacion-y-autorizacion.md#pendiente) | Pendiente | Se comprueban los requisitos de seguridad de las capacidades nativas y se documenta la selección del proveedor conforme al ADR. | Matriz de requisitos, resultados de pruebas de los flujos y registro de la selección. |
| VT-04 | Colas y workflows con PostgreSQL | [ADR-005](adr/ADR-005-colas-y-eventos.md#pendiente) | Pendiente | Se demuestra que las colas y los workflows satisfacen los requisitos de persistencia, ejecución programada, idempotencia y manejo de fallos bajo la carga evaluada. | Pruebas de integración y de carga con registro de recuperación, reintentos y fallos. |
| VT-05 | Caché y sesiones | [ADR-006](adr/ADR-006-cache-y-sesiones.md#pendiente) | Pendiente | La integración con el framework respeta límites, aislamiento e invalidación y mantiene las sesiones en PostgreSQL. La parte distribuida se comprueba cuando corresponda adoptarla. | Pruebas de integración y mediciones de memoria e invalidación para los componentes evaluados. |
| VT-06 | Proveedores y modelos de IA del producto | [ADR-007](adr/ADR-007-arquitectura-de-ia.md#pendiente) | Pendiente | La selección se fundamenta en resultados comparables de calidad, latencia y costo para las tareas previstas. | Dataset, configuración de cada evaluación, resultados y justificación de la selección. |
| VT-07 | Alta y facturación de WhatsApp | [ADR-008](adr/ADR-008-integracion-whatsapp.md#pendiente) | Pendiente | Se obtiene la aprobación de Meta, se confirman los requisitos como proveedor tecnológico y se verifica la incorporación de clientes y la gestión de su facturación. | Confirmación de Meta y evidencia del flujo de alta y facturación con datos sensibles omitidos. |
| VT-08 | Despliegue y dimensionamiento | [ADR-009](adr/ADR-009-infraestructura-y-despliegue.md#pendiente) | Pendiente | La carga, la latencia desde los mercados objetivo y los requisitos de disponibilidad respaldan el dimensionamiento inicial. | Informe de pruebas de carga y latencia, configuración evaluada y análisis de disponibilidad. |
| VT-09 | Mecanismos criptográficos | [ADR-011](adr/ADR-011-seguridad-y-proteccion-de-datos.md#pendiente) | Pendiente | Los mecanismos disponibles en el framework satisfacen los requisitos criptográficos aplicables del ADR. | Inventario de mecanismos evaluados, versiones y resultados de pruebas o revisión técnica. |
| VT-10 | Requisitos regulatorios | [ADR-011](adr/ADR-011-seguridad-y-proteccion-de-datos.md#pendiente) | Pendiente | Quedan identificados los requisitos de protección de datos aplicables a los mercados objetivo y los controles que los cubren. | Matriz por mercado con fuentes, requisitos y controles correspondientes. |
| VT-11 | Integración de herramientas de calidad | [ADR-012](adr/ADR-012-testing-y-calidad.md#pendiente) | Pendiente | Las herramientas aplicables se ejecutan con el framework y producen resultados reproducibles. | Resultados de ejecución con versiones, configuración y casos representativos. |
| VT-12 | Umbrales de rendimiento, capacidad y costo | [ADR-012](adr/ADR-012-testing-y-calidad.md#pendiente) · [ADR-014](adr/ADR-014-escalabilidad-y-costos.md#pendiente) | Pendiente | Los umbrales de rendimiento, latencia, capacidad y costo se justifican con pruebas de carga y el modelo de negocio. | Informe de carga, supuestos del modelo y trazabilidad de los límites propuestos a los resultados. |
| VT-13 | Spec Kit y flujo SDD | [ADR-013](adr/ADR-013-sdd-y-agentes.md#pendiente) | Pendiente | Un piloto reproduce el flujo acordado sobre un caso acotado, conserva una sola Constitución editable y mantiene la trazabilidad hasta la revisión humana. | Versiones, diff de la prueba y artefactos del piloto revisados. |

## Requisitos pendientes de definición

Antes de ejecutar cada validación, documentar los requisitos que quedan por definir.

| ID | Definiciones pendientes |
| --- | --- |
| VT-01 | Lista de capacidades obligatorias para el uso previsto, incluido el modelo de ejecución, y condiciones de aceptación para madurez, estabilidad y seguridad. |
| VT-04 | Perfil de carga, escenarios de fallo y condiciones de aceptación para persistencia, ejecución programada, idempotencia y manejo de fallos. |
| VT-08 | Mercados objetivo y puntos de medición, perfil de carga, requisitos de disponibilidad y umbrales de aceptación para dimensionamiento y latencia. |

## Validaciones ligadas a propuestas

| ID | Validación | ADR asociado | Estado | Criterio de éxito | Evidencia requerida |
| --- | --- | --- | --- | --- | --- |
| VT-14 | Eficiencia y contexto de la IA de desarrollo | [ADR-015](adr/ADR-015-ai-development-efficiency-and-context-engineering.md#validaciones-pendientes) | Sujeta a aprobación | Si se autoriza la evaluación, se comprueba la compatibilidad de skills y hooks con Codex CLI y el flujo SDD. Se comparan las opciones de contexto, selección de modelos y consumo sin perder calidad ni capacidad de verificación. | Resultados de pruebas de compatibilidad, criterios de selección y comparación reproducible con métricas disponibles. |

## Prueba documental de recuperación de contexto

Caso de etapa Plan. Se revisó un checklist acotado de recordatorios de WhatsApp. La consulta selectiva usó los ADR-005, 007 y 008, el principio IV de la Constitución, la sección de trabajo asíncrono de Arquitectura y las filas VT-04 y VT-07. Tanto esa consulta como la lectura amplia de los 14 ADR permitieron confirmar los mismos cuatro puntos del checklist.

1. La ejecución es independiente de la IA.
2. La cola es persistente y la ejecución del recordatorio es programada.
3. Las plantillas de WhatsApp requieren aprobación de Meta.
4. Las validaciones de colas y alta de WhatsApp siguen abiertas.

La lectura de ADR pasó de 2.185 palabras en la consulta amplia a 517 en la selectiva, una reducción del 76,3 %. La prueba aporta evidencia documental y deja abiertos los estados técnicos de la tabla.
