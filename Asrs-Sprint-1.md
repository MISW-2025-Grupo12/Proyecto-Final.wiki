## 🧩 Relación de HUs con ASRs – Sprint 1 MediSupply

| **HU (Jira)** | **Nombre de la Historia de Usuario** | **ASR Asociado** | **Atributo de Calidad** | **Evidencia esperada / validación** |
|----------------|--------------------------------------|------------------|--------------------------|------------------------------------|
| [**SCRUM-102**](https://4501-medi-supply.atlassian.net/browse/SCRUM-102) | Cargar producto individual | Como proveedor, cuando registre y cargue la información de mis productos en el sistema dado que la plataforma opera en condiciones normales quiero que los datos asociados a cada producto se almacenen y transmitan de forma segura, garantizando confidencialidad, integridad y acceso controlado para evitar alteraciones, pérdidas o exposición no autorizada de información crítica sobre mis productos. | 🔒 **Seguridad / Confidencialidad** | Uso de HTTPS entre cliente y backend, cifrado en BD, autenticación JWT y control de acceso por roles. |
| [**SCRUM-111**](https://4501-medi-supply.atlassian.net/browse/SCRUM-111) | Localización de producto en bodega | Como vendedor, cuando consulte los productos y sus ubicaciones en las bodegas del sistema dado que la plataforma opera en condiciones normales quiero que la información de localización se mantenga confidencial y accesible únicamente para usuarios autorizados, para evitar accesos no autorizados a información sensible sobre disponibilidad, inventario y ubicación de productos. | 🔐 **Confidencialidad** | Acceso restringido por rol (solo usuarios autorizados). Validación de endpoints protegidos. |
| [**SCRUM-152**](https://4501-medi-supply.atlassian.net/browse/SCRUM-152) | Consultar ruta de visita de venta a clientes por fecha | Como vendedor, cuando requiera consultar la ruta de visitas por fecha dado que el sistema opera en condición normal quiero que el sistema muestre el listado de clientes y direcciones asignadas para la fecha seleccionada para permitir planificar eficientemente su recorrido. Esto debe suceder en menos de 2 segundos el 100% de las veces. | ⚡ **Disponibilidad / Latencia** | Respuesta <2s validada con JMeter. Endpoint responde correctamente bajo carga moderada. |
| [**SCRUM-153**](https://4501-medi-supply.atlassian.net/browse/SCRUM-153) | Registro de la visita de un cliente | Como vendedor, cuando requiera registrar una visita dado que el sistema opera en condición normal quiero que el sistema permita introducir novedades, datos del cliente que me atendió, pedidos, imágenes y videos para tener registro de las visitas el 99.99% de las veces. | ☁️ **Disponibilidad** | Endpoint funcional y persistente. Validación de uptime de contenedor y registro de datos exitoso. |
| [**SCRUM-155**](https://4501-medi-supply.atlassian.net/browse/SCRUM-155) | Creación de pedido para cliente (Vendedor) | Como vendedor, cuando cree un pedido con uno o varios productos dado que la plataforma opera en picos de demanda quiero que el sistema escale y propague en tiempo real las actualizaciones de inventario y del catálogo a todos los canales de consulta para mantener una experiencia fluida y evitar la sobreventa. Esto debe suceder el 100% de las veces durante periodos continuos de al menos una hora. | ⚙️ **Escalabilidad / Integración** | Pruebas concurrentes simulando hasta 400 pedidos simultáneos. Comunicación entre microservicios de ventas e inventario. |
| [**SCRUM-157**](https://4501-medi-supply.atlassian.net/browse/SCRUM-157) | Consulta de las entregas programadas | Como administrador de MediSupply, cuando se recibe un cambio en las regulaciones tributarias o legales para un producto en un país específico dado que la plataforma opera en condiciones normales quiero que el sistema permita actualizar las condiciones legales y tributarias de un producto en un país de manera ágil y confiable para que las actualizaciones se apliquen consistentemente a todos los módulos afectados. | 🔄 **Integración** | Validación de integración entre servicios (ventas-logística) mediante HTTP y mensajería asíncrona. |
| [**SCRUM-210**](https://4501-medi-supply.atlassian.net/browse/SCRUM-210) | Generación de informe para vendedores | — | 🧠 **Sin ASR directo (componente funcional)** | Evidencia de integración y consistencia de datos entre módulos (ventas e informes). |

---

### 🔒 Seguridad / Confidencialidad
**ASR asociado:**  
Como proveedor, cuando registre y cargue la información de mis productos en el sistema quiero que los datos se almacenen y transmitan de forma segura para evitar exposición o pérdida de información.

**HU relacionada:**  
[SCRUM-102](https://4501-medi-supply.atlassian.net/browse/SCRUM-102) – Cargar producto individual

**Táctica aplicada:**  
- Comunicación segura HTTPS  
- Autenticación JWT  
- Control de acceso por roles (Flask-Security o middleware)  
- Cifrado de datos sensibles en base de datos  

**Evidencias:**  
- Captura del endpoint protegido (`/api/proveedores/productos`)  
- Token JWT válido requerido en cabecera  
- Logs que registran acceso denegado cuando no hay autorización  
- Prueba Postman y captura del código 401 sin token  

---

### 🔐 Confidencialidad
**ASR asociado:**  
Como vendedor, cuando consulte los productos y sus ubicaciones en bodega quiero que la información sea accesible solo para usuarios autorizados.

**HU relacionada:**  
[SCRUM-111](https://4501-medi-supply.atlassian.net/browse/SCRUM-111) – Localización de producto en bodega

**Táctica aplicada:**  
- Validación de permisos por rol (vendedor, admin)  
- Filtros de datos por usuario autenticado  
- Auditoría de accesos  

**Evidencias:**  
- Capturas de roles y JWT  
- Consulta exitosa solo para el usuario autorizado  
- Log de acceso en backend  

---

### ☁️ Disponibilidad
**ASR asociado:**  
Como vendedor, cuando requiera registrar una visita quiero que el sistema permita introducir datos y evidencias sin fallos.

**HU relacionada:**  
[SCRUM-153](https://4501-medi-supply.atlassian.net/browse/SCRUM-153) – Registro de la visita de un cliente

**Táctica aplicada:**  
- Despliegue en contenedores con auto-reinicio  
- Backend desplegado en Kubernetes con health checks  
- Monitoreo activo del servicio  

**Evidencias:**  
- Log de uptime del contenedor  
- Screenshot de servicio saludable en Kubernetes  
- Prueba de persistencia de registro de visita  

---

### ⚡ Latencia
**ASR asociado:**  
Como vendedor, cuando consulte la ruta de visitas por fecha quiero que la información se muestre en menos de 2 segundos.

**HU relacionada:**  
[SCRUM-152](https://4501-medi-supply.atlassian.net/browse/SCRUM-152) – Consultar ruta de visita de venta a clientes por fecha

**Táctica aplicada:**  
- Cache de consultas en memoria  
- Indexación en base de datos  
- Despliegue regional cercano al usuario  

**Evidencias:**  
- Reporte de JMeter con tiempos promedio < 2s  
- Logs de Flask con tiempos de respuesta  

---

### ⚙️ Escalabilidad / Integración
**ASR asociado:**  
Como vendedor, cuando cree un pedido con uno o varios productos quiero que el sistema escale y propague actualizaciones en tiempo real a todos los canales.

**HU relacionada:**  
[SCRUM-155](https://4501-medi-supply.atlassian.net/browse/SCRUM-155) – Creación de pedido para cliente

**Táctica aplicada:**  
- Kubernetes con autoescalado horizontal  
- Comunicación asincrónica mediante mensajería (Pub/Sub o RabbitMQ mock)  
- API REST entre servicios  

**Evidencias:**  
- Captura del HPA de Kubernetes  
- Logs del microservicio de ventas procesando pedidos simultáneos  
- Resultados de prueba de carga con 400 requests en una hora  

---

### 🔄 Integración
**ASR asociado:**  
Como administrador, cuando se reciban cambios regulatorios quiero que las actualizaciones se apliquen de manera consistente en todos los módulos.

**HU relacionada:**  
[SCRUM-157](https://4501-medi-supply.atlassian.net/browse/SCRUM-157) – Consulta de las entregas programadas

**Táctica aplicada:**  
- APIs bien definidas entre módulos  
- Uso de HTTP + mensajería asíncrona (mock)  
- Validación de consistencia en logs y respuestas  

**Evidencias:**  
- Diagrama de secuencia de integración  
- Logs entre servicios con trazabilidad  
- Resultados de pruebas de flujo ventas-logística  

---

### 🧠 Reportes
**HU sin ASR directo:**  
[SCRUM-210](https://4501-medi-supply.atlassian.net/browse/SCRUM-210) – Generación de informe para vendedores

**Rol:** Evidencia funcional de consistencia e integración interna (ventas e informes).  
**Validación:** Capturas del flujo de consulta de datos y respuesta agregada por servicio de informes.
