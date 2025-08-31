# Experimento #1
## Definir propósito del experimento

| Titulo Experimento | Titulo |
|--------|------------|
| Propósito del experimento| Propósito |
| Atributo de calidad | Atributo |
| Resultados esperados | Resultados |
| Recursos requeridos | Recursos |
| Elementos de arquitectura involucrados | Elementos|
| Esfuerzo estimado | Esfuerzo |

## Identificación del punto de sensibilidad

|| Hipótesis de diseño |
|--------|------------|
| Punto de sensibilidad | Sensibilidad |
| Historia de arquitectura asociada | HA |
| Nivel de incertidumbre | Incertidumbre |


## Patrones y tácticas de arquitectura

|Patrones de arquitectura asociados al experimento | Descripción |
|--------|------------|
|     |        |

|Tácticas de arquitectura asociados al experimento | Descripción |
|--------|------------|
|     |        |

## Identificación de microservicios
Listado de componentes (microservicios) involucrados en el experimento
| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|--------|------------|-----------------|
|         |              |            |

## Ficha de resumen tecnológico
| Tecnología asociada al experimento | Justificación |
|--------|------------|
| Lenguajes de programación | |
| Plataforma de despliegue |  |
| Bases de datos |  |
| Herramientas de analisis|  |
| Librerias |  |
| Frameworks de desarrollo |  |

## Distribución actividades del equipo
| Integrante | Tareas a realizar | Esfuerzo estimado |
|--------|------------|-----------------|
| Sergio |              |            |
| Nicolas |              |            |
| Jairo |              |            |
| Manuel |              |            |

# Experimento #2

## Definir propósito del experimento

| Titulo Experimento | Manejo de fallas con CQRS + Sagas para disponibilidad |
|--------|------------|
| Propósito del experimento| Validar que la combinación de CQRS y Sagas permite mantener la disponibilidad del flujo de creación de pedidos incluso cuando se presentan fallas parciales en microservicios críticos (ej. Productos o Logística). |
| Atributo de calidad | Disponibilidad |
| Resultados esperados | Que los pedidos no queden en estados inconsistentes. Con Saga se espera que menos del 0.5% de los pedidos falle, mientras que sin Saga la tasa de inconsistencia podría estar entre el 5–10%.  |
| Recursos requeridos | 4 microservicios (Ventas, Productos, Logística, Usuarios), Event Bus (Kafka o RabbitMQ), base de datos Postgres para write-model, un motor de proyecciones (Postgres read replica), JMeter para pruebas de estrés. |
| Elementos de arquitectura involucrados | Microservicios de Ventas, Productos, Logística, Event Bus, Outbox, Saga Orquestador. |
| Esfuerzo estimado | 1 semana, 8 horas/ hombre, total de 32 horas hombre.​ |

## Identificación del punto de sensibilidad

|| Hipótesis de diseño |
|--------|------------|
| Punto de sensibilidad | El flujo de creación de pedido puede quedar inconsistente si un microservicio falla después de haber ejecutado pasos previos. |
| Historia de arquitectura asociada | HA |
| Nivel de incertidumbre | Incertidumbre |


## Patrones y tácticas de arquitectura

|Patrones de arquitectura asociados al experimento | Descripción |
|--------|------------|
| CQRS | Separar escrituras (comandos de creación/cancelación de pedidos) de lecturas (consultas de pedidos confirmados). |
| Saga (orquestada) | Coordina la transacción distribuida del pedido con pasos y compensaciones: crear pedido → reservar stock → planificar ruta → confirmar/cancelar. |
| Event-Driven Architecture | Comunicación por eventos entre Ventas, Productos y Logística para mantener el desacoplamiento. |
| Outbox Pattern | Garantiza publicación confiable de eventos junto a la transacción local en cada servicio. |

|Tácticas de arquitectura asociados al experimento | Descripción |
|--------|------------|
| Manejo de excepciones | Controlar fallas específicas de cada microservicio y propagarlas a la Saga. |
| Rollback / Compensación | Cancelar pedidos y liberar stock cuando un paso falla. |
| Checkpoints | Validar estados intermedios (ej. stock reservado) antes de continuar al siguiente paso. |
| Retries con backoff | Reintentar operaciones críticas (ej. reserva de stock) con control de tiempos. |

## Identificación de microservicios
Listado de componentes (microservicios) involucrados en el experimento
| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|--------|------------|-----------------|
| Ventas → Productos | Solicitud de reserva de stock. Si falla, se ejecuta compensación cancelando pedido. | REST + Kafka |
| Ventas → Logística | Solicitud de planificación de ruta. Si falla, rollback de pedido y liberación de stock. | REST + Kafka |
| Productos → Ventas | Evento de stock reservado o fallido. | Kafka |
| Logística → Ventas | Evento de ruta planificada o fallida. | Kafka |
| Ventas → Event Bus | Publicación de eventos de pedido (creado, confirmado, cancelado). | Outbox + Kafka |

## Ficha de resumen tecnológico
| Tecnología asociada al experimento | Justificación |
|--------|------------|
| Lenguajes de programación | Python  |
| Plataforma de despliegue | GCP |
| Bases de datos | PostgreSQL para write-model y proyecciones de lectura. |
| Herramientas de análisis | JMeter |
| Librerías | Dependencias de Flask |
| Frameworks de desarrollo | Flask |

## Distribución actividades del equipo
| Integrante | Tareas a realizar | Esfuerzo estimado |
|--------|------------|-----------------|
| Sergio | Definir diagrama y flujo de la Saga; modelar los pasos y compensaciones. | 10h |
| Nicolas | Implementar microservicio de Ventas con CQRS y outbox. | 12h |
| Jairo | Configurar Kafka y la integración con Productos y Logística. | 8h |
| Manuel | Preparar pruebas de carga con JMeter, recopilar métricas y documentar resultados. | 10h |