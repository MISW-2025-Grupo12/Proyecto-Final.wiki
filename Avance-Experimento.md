# Replanteamiento de Experimento

<img alt="Experimento - Página 1 (4)" src="https://github.com/user-attachments/assets/ed196e7c-4fca-4002-af7c-5739f477148b" />



## 1. Propósito del Experimento

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Título del Experimento** | Evaluación de latencia en operaciones CQRS con sincronización automática entre microservicios |
| **Propósito del experimento** | Validar que la implementación del patrón CQRS con sincronización automática entre bases de datos de comandos y consultas permite cumplir con el requisito de latencia (<3 segundos) en operaciones de creación de pedidos, integrando datos de múltiples microservicios distribuidos con comunicación síncrona y asíncrona. |
| **Atributo de calidad** | Latencia |
| **Resultados esperados** | Confirmar que el tiempo total de creación de pedidos se mantiene bajo 3 segundos con sincronización automática entre bases de datos CQRS y comunicación inter-servicios. |
| **Recursos requeridos** | - Ambiente de Docker con los servicios integrados<br/>- Servicio de Productos (CQRS implementado)<br/>- Servicio de Ventas (CQRS implementado)<br/>- PostgreSQL para comandos y consultas<br/>- Sistema Pub/Sub para eventos<br/> |
| **Elementos de arquitectura involucrados** | Microservicios CQRS, PostgreSQL (comandos/consultas), Pub/Sub, Sincronización automática, Comunicación síncrona/asíncrona |
| **Esfuerzo estimado** | 40 horas hombre |

## 2. Identificación del Punto de Sensibilidad

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Punto de sensibilidad** | La latencia en la consulta de datos que involucran varios servicios, por ejemplo, el servicio de recomendaciones donde debe almacenar información de diferentes servicios |
| **Historia de arquitectura asociada** | SCRUM-92: "Como vendedor, cuando requiera crear un pedido dado que el sistema opera bajo alta demanda (mas de 100 solicitudes x minuto) quiero que el sistema muestre recomendaciones con base a variables del contexto (Ubicación, perfil clínico, temporada del año, etc.) para incrementar la venta por pedido. Esto debe suceder sin que se superen los 3 segundos de respuesta." <br/> La histora de usuario se relaciona al escenario planteado en cuanto a que recomendaciones va a almacenar en su base de datos de consulta toda la información de los diferentes servicios en formato Json de forma Denormalizada, en ese caso, cuando se requiera generar una recomendación este servicio no va a tener que realizar consultas asíncronas porque su base de datos ya se encuentra actualizada. De esta forma la latencia va a verse beneficiada al transformarse en solo una consulta dentro del sistema. |
| **Nivel de incertidumbre** | Intermedio (depende de la implementación del patrón CQRS en los servicios involucrados) |

## 3. Patrones y Tácticas de Arquitectura

| **Patrones de arquitectura asociados al experimento** | **Descripción** |
|--------|------------|
| **CQRS (Command Query Responsibility Segregation)** | Separación de operaciones de lectura y escritura con sincronización automática entre bases de datos |
| **Event-Driven Architecture** | Comunicación asíncrona entre microservicios mediante eventos (PedidoCreado) |
| **Microservicios** | Servicios independientes con responsabilidades específicas (Productos, Ventas) |
| **Saga Pattern** | Coordinación de transacciones distribuidas entre servicios |

| **Tácticas de arquitectura asociados al experimento** | **Descripción** |
|--------|------------|
| **Sincronización automática** | Método `_sync_to_queries()` en repositorios de comandos |
| **Comunicación dual** | Síncrona (API calls) + Asíncrona (eventos) |
| **Desnormalización** | Bases de consultas optimizadas para lectura rápida |

## 4. Identificación de Microservicios

| **Servicio** | **Comportamiento deseado en el experimento** | **Tecnología Asociada** |
|--------|------------|------------|
| **Servicio de Productos** | - Consulta síncrona de productos: <1 s<br/>- Actualización de stock vía eventos: <1s | Docker, PostgreSQL (comandos/consultas), Pub/Sub |
| **Servicio de Ventas** | - Creación de pedidos: <1.5 s | Docker, PostgreSQL (comandos/consultas), Pub/Sub |


## 5. Ficha de Resumen Tecnológico

| **Tecnología asociada al experimento** | **Justificación** |
|--------|------------|
| **Lenguajes de programación** | Python (Flask) |
| **Plataforma de despliegue** | Docker Compose |
| **Bases de datos** | PostgreSQL con CQRS (comandos/consultas separadas) |
| **Comunicación** | HTTP (síncrona) + Pub/Sub (asíncrona) |
| **Herramientas de análisis** | Logs con timestamps de cada operación |
| **Librerías** | SQLAlchemy (ORM), Flask, Google Pub/Sub |
| **Frameworks de desarrollo** | Flask, Event-driven architecture |

## 6. Métricas de Evaluación

### **Métricas de Latencia:**
- **Creación de pedido completa**: < 3 segundos
- **Consulta síncrona de productos**: < 1 s
- **Sincronización CQRS**: < 300ms
- **Procesamiento de eventos**: < 500ms

### **Métricas de Carga:**
- **Solicitudes concurrentes**: 100+ por minuto
- **Throughput sostenido**: Validar bajo carga
- **Tiempo de respuesta p95**: < 3 segundos


# Análisis de Resultados y Justificación de Decisiones de Diseño

### Decisiones de diseño validadas:
* CQRS: Bases separadas optimizan consultas rápidas, no se compite por recursos entre consultas y comandos.
* Comunicación por eventos: Comunicación por eventos entre microservicios
* Desnormalización y Redundancia: Los datos almacenados como agregaciones JSON en las bases de datos de consulta reducen la latencia y favorecen la disponibilidad. 

### Decisiones a revisar:
* Rollback parcial: Solo en sincronización, no en operaciones principales o transacciones completas.
* Retries: Pueden implementarse retries para los eventos que son fallidos.
* Trazabilidad: Deben incorporarse componentes que faciliten el monitoreo de los microservicios ya que puede ser complejo rastrear una transacción.
