# Experimento #1

## 1. Propósito del Experimento

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Título del Experimento** | Evaluación de latencia en generación de prompts con CQRS en GCP |
| **Propósito del experimento** | Validar que la implementación del patrón CQRS en GCP permite cumplir con el requisito de latencia (<3 segundos) en la construcción de prompts para recomendaciones de productos, integrando datos de múltiples microservicios distribuidos. |
| **Atributo de calidad** | Latencia |
| **Resultados esperados** | Confirmar que el tiempo total de construcción del prompt se mantiene bajo 3 segundos con servicios distribuidos en diferentes regiones de GCP. |
| **Recursos requeridos** | - Cuenta de GCP con acceso a múltiples regiones 
|| - Servicio de ventas mock 
|| - Servicio de logistica mock
|| - Servicio de productos mock 
|| - Herramienta para analizar los resultado a partir de logs |
| **Elementos de arquitectura involucrados** | Microservicios en Cloud Run, Cloud SQL (PostgreSQL), Memorystore (Redis), API Gateway, Pub/Sub |
| **Esfuerzo estimado** | 37 horas hombre |

## 2. Identificación del Punto de Sensibilidad

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Punto de sensibilidad** | La latencia en la integración de datos desde múltiples microservicios distribuidos en GCP para construir el prompt de recomendaciones |
| **Historia de arquitectura asociada** | SCRUM-92: "Como vendedor, cuando requiera crear un pedido dado que el sistema opera bajo alta demanda (mas de 100 solicitudes x minuto)quiero que el sistema muestre recomendaciones con base a variables del contexto (Ubicación, perfil clínico, temporada del año, etc.) para incrementar la venta por pedido. Esto debe suceder sin que se superen los 3 segundos de respuesta." |
| **Nivel de incertidumbre** | Intermedio (depende de la latencia de red entre regiones de GCP y del desempeño de Cloud SQL) |

## 3. Patrones y Tácticas de Arquitectura

| **Patrones de arquitectura asociados al experimento** | **Descripción** |
|--------|------------|
| CQRS (Command Query Responsibility Segregation) | Separación de las operaciones de lectura y escritura en modelos diferentes |
| API Gateway | Punto único de entrada para gestionar y enrutar las solicitudes en GCP |
| Microservicios | Maximiza la modularidad, la escalabilidad, y la independencia de los componentes. Cada servicio se puede desarrollar, desplegar y escalar de forma independiente. |

| **Tácticas de arquitectura asociados al experimento** | **Descripción** |
|--------|------------|
| Prioritización de recursos | Asignar más recursos a las consultas de lectura para recomendaciones |
| Cache de datos | Almacenar datos frecuentemente accedidos en Memorystore (Redis) para reducir latencia |
| Compensación de latencia | Paralelizar llamadas a servicios usando Cloud Run con concurrencia |

## 4. Identificación de Microservicios

| **Conector** | **Comportamiento deseado en el experimento** | **Tecnología Asociada** |
|--------|------------|-----------------|
| Servicio de Productos | Proporcionar información de catálogo y disponibilidad en <500ms | Cloud Run, Cloud SQL |
| Servicio de Ventas | Entregar historial de compras y preferencias en <500ms | Cloud Run, Cloud SQL |
| Servicio de Logística | Proporcionar datos de inventario y tiempos de entrega en <500ms | Cloud Run, Memorystore |
| Servicio de Usuarios | Entregar perfil del cliente y segmentación en <400ms | Cloud Run, Cloud SQL |
| Servicio de Recomendaciones | Integrar datos y generar prompt en <1.2s | Cloud Run, Cloud SQL |

## 5. Ficha de Resumen Tecnológico

| **Tecnología asociada al experimento** | **Justificación** |
|--------|------------|
| **Lenguajes de programación** | Python (Flask) - Alineado con restricciones técnicas del proyecto |
| **Plataforma de despliegue** | GCP (Multi-región: us-central1, southamerica-east1) - Para distribución geográfica |
| **Bases de datos** | Cloud SQL PostgreSQL (datos transaccionales), Memorystore Redis (cache) |
| **Herramientas de analisis** | Cloud Monitoring, Cloud Trace para monitoreo de latencia y rendimiento |
| **Librerias** | Redis-py (cache), SQLAlchemy (ORM), Google Cloud Client Libraries |
| **Frameworks de desarrollo** | Flask (microframework ligero para APIs), Pytest (pruebas de rendimiento) |

## 6. Configuración GCP Específica
- **Regiones:** us-central1 (Iowa) y southamerica-east1 (São Paulo)
- **Cloud SQL:** Instancia de PostgreSQL con réplica de lectura en segunda región
- **Memorystore:** Instancia Redis para caché distribuido
- **Cloud Run:** Despliegue de microservicios con auto-escalamiento
- **Load Balancing:** Global Load Balancer para distribución de tráfico
- **Monitoring:** Cloud Monitoring con métricas personalizadas de latencia

## 7. Métricas de Evaluación
- Latencia p95 en generación de prompts < 3 segundos
- Tiempo de respuesta Cloud SQL < 200ms
- Hit rate de Memorystore > 90%
- Latencia cross-region < 150ms

## Distribución actividades del equipo
| Integrante | Tareas a realizar | Esfuerzo estimado |
|--------|------------|-----------------|
| Sergio | Desplegar infraestructura necesaria inicial, y definición de flujos CI/CD | 10 horas |
| Nicolas | Desarrollar servicio de usuarios mock | 5 horas |
| Nicolas | Ejecutar las pruebas desde Postman | 3 horas |
| Jairo | Desarrollar servicio de inventario mock | 5 horas |
| Jairo | Desarrollar servicio de logistica mock | 5 horas |
| Manuel | Desarrollar servicio de ventas mock | 5 horas |
| Manuel | Recopílar e interpretar de los resultados | 4 horas |

# Experimento #2

## Definir propósito del experimento

| Titulo Experimento | Manejo de fallas con CQRS + Sagas para disponibilidad |
|--------|------------|
| Propósito del experimento| Validar que la combinación de CQRS y Sagas permite mantener la disponibilidad del flujo de creación de pedidos incluso cuando se presentan fallas parciales en microservicios críticos (ej. Productos o Logística). |
| Atributo de calidad | Disponibilidad |
| Resultados esperados |1) 0% de pedidos “colgados” (todo termina Confirmado o Cancelado con compensación). |
| Recursos requeridos | 4 microservicios Flask (Ventas, Productos, Logística, Usuarios) en Cloud Run; Cloud SQL (PostgreSQL); Pub/Sub (o Kafka, ver nota abajo); Cloud Logging (métricas/tiempos por logs); JMeter para carga |
| Elementos de arquitectura involucrados | Ventas (comandos, outbox, orquestador de la Saga), Productos (reserva/liberación de stock), Logística (planificar ruta / anular ruta), Usuarios (datos del cliente), Bus de eventos (Pub/Sub), Read model (tablas/vistas para consultas). |
| Esfuerzo estimado | 1 semana, 8 horas/ hombre, total de 32 horas hombre.​ |

## Identificación del punto de sensibilidad

|| Hipótesis de diseño |
|--------|------------|
| Punto de sensibilidad | El flujo “Crear pedido” puede quedar inconsistente si falla Productos o Logística luego de haber avanzado pasos previos. |
| Historia de arquitectura asociada | SCRUM-77 Procesamiento confiable en carga estándar de pedidos. Como servicio de ventas, cuando procese 100 pedidos por minuto dado que el sistema opera en condiciones normales, quiero que los pedidos sean procesados correctamente y sin pérdida, para que puedan ser gestionados por los equipos de ventas y logística, y que esto suceda procesando el 100% de los pedidos. |
| Nivel de incertidumbre | Incertidumbre |


## Patrones y tácticas de arquitectura

|Patrones de arquitectura asociados al experimento | Descripción |
|--------|------------|
| CQRS | Comandos (crear/cancelar) separados de consultas (estado del pedido). Escritura en Postgres; lecturas desde vistas/consultas optimizadas. |
| Saga (orquestada) | Ventas actúa como orquestador: CrearPedido → ReservarStock → PlanificarRuta → Confirmar. Si un paso falla: Compensación (CancelarPedido y LiberarStock). |
| Event-Driven Architecture | Eventos de dominio en Pub/Sub (PedidoCreado, StockReservado, RutaPlanificada, PedidoCancelado). |
| Outbox Pattern | Tabla outbox en Ventas/Productos: guardamos evento en la misma transacción que el cambio de estado; un worker publica a Pub/Sub para entrega confiable. |

|Tácticas de arquitectura asociados al experimento | Descripción |
|--------|------------|
Manejo de excepciones | Capturar timeouts/errores de Productos/Logística y reportarlos a la Saga con el contexto del pedido.
Rollback / Compensación | Si falla un paso, cancelar el pedido y liberar stock inmediatamente.
Checkpoints | Validar estado intermedio antes de avanzar: no intentamos ruta si no hay StockReservado.
Retries con backoff | Reintentos con espera creciente (máx. N) para operaciones remotas (reservar stock / planificar ruta).
Idempotencia | Campo idempotency_key en Pedido y deduplicación en endpoints para evitar efectos duplicados durante reintentos.


## Identificación de microservicios
Listado de componentes (microservicios) involucrados en el experimento
| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|--------|------------|-----------------|
Ventas → Productos (HTTP/REST) | POST /inventario/reservar (con idempotency_key). Responder 200 con reserva_id o error. Ventas reintenta con backoff ante timeout. | Flask en Cloud Run + requests
Ventas → Logística (HTTP/REST) | POST /rutas/planificar (con pedido_id). Si falla, Saga ejecuta compensación. | Flask en Cloud Run
Productos → Ventas (evento) | Emite StockReservado o ReservaFallida. Ventas escucha y continúa/compensa. | Pub/Sub (o Kafka)
Logística → Ventas (evento) | Emite RutaPlanificada o RutaFallida. Ventas escucha y confirma/cancela. | Pub/Sub (o Kafka)
Ventas → Bus de eventos | Publica PedidoCreado, PedidoConfirmado, PedidoCancelado (a partir de Outbox). | Worker Python + Pub/Sub
Lecturas (CQRS) | Proyecciones simples en Postgres (vw_pedidos_estado) para el GET /pedidos/{id}. | Postgres (read-model simple)

## Ficha de resumen tecnológico
| Tecnología asociada al experimento | Justificación |
|--------|------------|
| **Lenguajes de programación** | Python (Flask) |
| **Plataforma de despliegue** | GCP Cloud Run |
| **Bases de datos** | Cloud SQL PostgreSQL (write-model y proyecciones de lectura, incluye tabla outbox) |
| **Mensajería / Event Bus** | Pub/Sub para comunicación de eventos y coordinación de la Saga |
| **Patrón Saga** | Orquestación en el microservicio de Ventas para manejar compensaciones |
| **Herramientas de análisis** | JMeter para pruebas de carga y Cloud Logging para métricas |
| **Librerías** | SQLAlchemy, google-cloud-pubsub, requests |
| **Frameworks de desarrollo** | Flask |

## Distribución actividades del equipo
| Integrante | Tareas a realizar | Esfuerzo estimado |
|--------|------------|-----------------|
| Sergio | Definir diagrama y flujo de la Saga; modelar los pasos y compensaciones. | 10h |
| Nicolas | Implementar microservicio de Ventas con CQRS y outbox. | 12h |
| Jairo | Configurar Kafka y la integración con Productos y Logística. | 8h |
| Manuel | Preparar pruebas de carga con JMeter, recopilar métricas y documentar resultados. | 10h |