# Experimento #1

## 1. Propósito del Experimento

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Título del Experimento** | Evaluación de latencia en generación de prompts con CQRS |
| **Propósito del experimento** | Validar que la implementación del patrón CQRS que permite cumplir con el requisito de latencia (<3 segundos) en la construcción de prompts para recomendaciones de productos, integrando datos de múltiples microservicios distribuidos. |
| **Atributo de calidad** | Latencia |
| **Resultados esperados** | Confirmar que el tiempo total de construcción del prompt se mantiene bajo 3 segundos con servicios distribuidos. |
| **Recursos requeridos** | - Ambiente de Docker con los servicios integrados 
|| - Servicio de ventas mock 
|| - Servicio de logistica mock
|| - Servicio de productos mock 
|| - Servicio de usuarios mock 
|| - Herramienta para analizar los resultado a partir de logs |
| **Elementos de arquitectura involucrados** | Microservicios en ambiente de Docker, Base de datos local en PostgreSQL, Pub/Sub|
| **Esfuerzo estimado** | 40 horas hombre |

## 2. Identificación del Punto de Sensibilidad

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Punto de sensibilidad** | La latencia en la integración de datos desde múltiples microservicios para construir el prompt de recomendaciones |
| **Historia de arquitectura asociada** | SCRUM-92: "Como vendedor, cuando requiera crear un pedido dado que el sistema opera bajo alta demanda (mas de 100 solicitudes x minuto)quiero que el sistema muestre recomendaciones con base a variables del contexto (Ubicación, perfil clínico, temporada del año, etc.) para incrementar la venta por pedido. Esto debe suceder sin que se superen los 3 segundos de respuesta." |
| **Nivel de incertidumbre** | Intermedio (depende de la implementación del patrón CQRS en los servicios involucrados). |

## 3. Patrones y Tácticas de Arquitectura

| **Patrones de arquitectura asociados al experimento** | **Descripción** |
|--------|------------|
| CQRS (Command Query Responsibility Segregation) | Separación de las operaciones de lectura y escritura en modelos diferentes |
| Microservicios | Maximiza la modularidad, la escalabilidad, y la independencia de los componentes. Cada servicio se puede desarrollar, desplegar y escalar de forma independiente. |

| **Tácticas de arquitectura asociados al experimento** | **Descripción** |
|--------|------------|
| Prioritización de recursos | Asignar más recursos a las consultas de lectura para recomendaciones |
| Endpoint/colas de comandos | Definir los endopints/colas de acciones que ejecutan comandos (modifican datos en la aplicación) |
| Endpoint/colas de consultas | Definir los endopints/colas de las acciones que ejecutan solamente consultas (no modifican datos en la aplicación) |

## 4. Identificación de Microservicios

| **Conector** | **Comportamiento deseado en el experimento** | **Tecnología Asociada** |
|--------|------------|-----------------|
| Servicio de Productos | Proporcionar información de catálogo y disponibilidad en <500ms | Docker, PostgreSQL |
| Servicio de Ventas | Entregar historial de compras y preferencias en <500ms | Docker, PostgreSQL |
| Servicio de Logística | Proporcionar datos de inventario y tiempos de entrega en <500ms | Docker |
| Servicio de Usuarios | Entregar perfil del cliente y segmentación en <400ms | Docker, PostgreSQL |
| Servicio de Recomendaciones | Integrar datos y generar prompt en <1.2s | Docker, PostgreSQL |

## 5. Ficha de Resumen Tecnológico

| **Tecnología asociada al experimento** | **Justificación** |
|--------|------------|
| **Lenguajes de programación** | Python (Flask) - Alineado con restricciones técnicas del proyecto |
| **Plataforma de despliegue** | Docker - para la gestión y despliegue del ambiente en local |
| **Bases de datos** | PostgreSQL desplegado en ambiente local |
| **Herramientas de analisis** | Logs generados por los diferentes servicios con su respectiva marca de tiempo |
| **Librerias** | SQLAlchemy (ORM), Pika (para comunicación con Pub/Sub) |
| **Frameworks de desarrollo** | Flask (microframework ligero para APIs), Pytest (pruebas de rendimiento) |

## 6. Métricas de Evaluación
- Latencia p95 en generación de prompts < 3 segundos
- Tiempo de respuesta PostgreSQL < 200m
- Latencia de plataforma de mensajería (Pub/Sub) < 150ms

## Distribución actividades del equipo
| Integrante | Tareas a realizar | Esfuerzo estimado |
|--------|------------|-----------------|
| Sergio | Definir diagrama y comandos y consultas, definir endpoints/colas de los microservicios. | 10 horas |
| Nicolas | Desarrollar servicio de usuarios mock | 5 horas |
| Nicolas | Ejecutar las pruebas desde Postman | 3 horas |
| Jairo | Desarrollar servicio de inventario mock | 5 horas |
| Jairo | Desarrollar servicio de logistica mock | 5 horas |
| Manuel | Desarrollar servicio de ventas mock | 5 horas |
| Manuel | Desarrollar servicio de recomendaciones mock | 5 horas |
| Manuel | Recopílar e interpretar de los resultados | 2 horas |

<img width="513" height="360" alt="Experimento" src="https://github.com/user-attachments/assets/5ffcec84-2deb-425e-8cca-8ccdd9477e4b" />

Nota: El experimento no incluye la integración con Vertex AI.

# Experimento #2

## Definir propósito del experimento

| Titulo Experimento | Manejo de fallas con CQRS + Sagas para disponibilidad |
|--------|------------|
| Propósito del experimento| Validar que la combinación de CQRS y Sagas permite mantener la disponibilidad del flujo de creación de pedidos incluso cuando se presentan fallas parciales en microservicios críticos (ej. Productos o Logística). |
| Atributo de calidad | Disponibilidad |
| Resultados esperados |1) 0% de pedidos “colgados” (todo termina Confirmado o Cancelado con compensación). |
| Recursos requeridos | 4 microservicios Flask (Ventas, Productos, Logística, Usuarios) en **Docker**; **PostgreSQL** en Docker; **Pub/Sub** (bus de eventos); **JMeter** para pruebas de carga; logging a archivo/consola. |
| Elementos de arquitectura involucrados | Ventas (CQRS + orquestador de Saga + outbox), Productos (reserva/liberación de stock), Logística (planificar/anular ruta), Usuarios (datos cliente), **Pub/Sub** (eventos), **PostgreSQL** (write-model, lecturas y outbox). |
| Esfuerzo estimado | 1 semana, 8 horas/ hombre, total de 32 horas hombre.​ |

## Identificación del punto de sensibilidad

|| Hipótesis de diseño |
|--------|------------|
| Punto de sensibilidad | El flujo “Crear pedido” puede quedar inconsistente si falla Productos o Logística luego de haber avanzado pasos previos. |
| Historia de arquitectura asociada | SCRUM-77 Procesamiento confiable en carga estándar de pedidos. Como servicio de ventas, cuando procese 100 pedidos por minuto dado que el sistema opera en condiciones normales, quiero que los pedidos sean procesados correctamente y sin pérdida, para que puedan ser gestionados por los equipos de ventas y logística, y que esto suceda procesando el 100% de los pedidos. |
| Nivel de incertidumbre | Intermedio (depende de la implementación del patrón CQRS en los servicios involucrados). |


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
| Ventas → Productos | `POST /inventario/reservar` con idempotency_key; retries con backoff | Flask (REST) + requests |
| Ventas → Logística | `POST /rutas/planificar`; si falla, compensación | Flask (REST) + requests |
| Productos → Ventas | Emitir `StockReservado` / `ReservaFallida` | **Pub/Sub** (producer) |
| Logística → Ventas | Emitir `RutaPlanificada` / `RutaFallida` | **Pub/Sub** (producer) |
| Ventas → Event Bus | Publicar `PedidoCreado/Confirmado/Cancelado` desde **outbox** | **Pub/Sub**|

## Ficha de resumen tecnológico
| Tecnología asociada al experimento | Justificación |
|--------|------------|
| **Lenguajes de programación** | Python (Flask) |
| **Plataforma de ejecución** | **Docker Compose** (servicios y dependencias locales) |
| **Bases de datos** | **PostgreSQL** (write-model, lecturas y tabla outbox) |
| **Mensajería / Event Bus** | **Pub/Sub** (eventos de la Saga) |
| **Patrón Saga** | Orquestación en Ventas para compensaciones |
| **Herramientas de análisis** | **JMeter** (carga), logs a archivo/consola |
| **Librerías** | SQLAlchemy, requests, Pub/Sub |
| **Frameworks de desarrollo** | Flask |

## Distribución actividades del equipo
| Integrante | Tareas a realizar | Esfuerzo estimado |
|--------|------------|-----------------|
| Sergio | Definir diagrama y flujo de la Saga; modelar los pasos y compensaciones. | 10h |
| Nicolas | Implementar microservicio de Ventas con CQRS y outbox. | 12h |
| Jairo | Configurar Pub/Sub y la integración con Productos y Logística. | 8h |
| Manuel | Preparar pruebas de carga con JMeter, recopilar métricas y documentar resultados. | 10h |
<img width="947" height="675" alt="Exprimento 2 (1)" src="https://github.com/user-attachments/assets/8a49849e-e137-459d-8ac3-a6076faa5f27" />
