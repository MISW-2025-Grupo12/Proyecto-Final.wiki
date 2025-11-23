# Sustentación del Cumplimiento de ASRs  
## MVP – MediSupply

A continuación se presenta la sustentación del cumplimiento de los Atributos de Calidad (ASRs) implementados en el MVP de **MediSupply**, describiendo las tácticas arquitectónicas aplicadas y las decisiones de diseño que soportan el comportamiento esperado de la plataforma.

---

# Seguridad

- El flujo de autenticación utiliza tecnologías ampliamente adoptadas y probadas como **JWT (JSON Web Tokens)**, lo que permite implementar procesos de login seguros, escalables y compatibles con arquitecturas distribuidas.
- Además de autenticación, se implementa un flujo de **autorización basado en roles (RBAC)** que garantiza que cada usuario solo acceda a las funcionalidades permitidas por su rol.
- En la aplicación web (Angular + Firebase), las rutas están protegidas mediante **guards** y políticas de seguridad que bloquean el acceso a usuarios sin credenciales válidas.
- A nivel de servicios backend, cada microservicio valida tokens y permite el acceso únicamente a clientes autenticados.
- Se implementa un **único punto de entrada** a los servicios mediante un API Gateway/Ingress en GKE, el cual se encarga de permitir o bloquear el acceso basándose en los headers y autenticación.

---

# Integración

- Para servicios externos como el procesamiento de video o la generación de recomendaciones, se diseñó una **capa de abstracción** que desacopla la tecnología empleada por estos proveedores.
- Esta abstracción expone un contrato claro de funcionalidades, permitiendo reemplazar proveedores o servicios sin afectar el core de MediSupply.
- Este diseño garantiza flexibilidad, mantenibilidad y la posibilidad de extender funcionalidades sin afectar la arquitectura interna.

---

# Confidencialidad

- La confidencialidad se garantiza mediante el sistema de autorización por roles descrito en seguridad.  
  Cada usuario solo puede acceder a los módulos y operaciones permitidas para su perfil.
- El acceso directo a bases de datos está restringido únicamente a los microservicios correspondientes, evitando lecturas directas desde clientes externos o servicios no autorizados.
- El tráfico entre frontend y backend se realiza mediante **HTTPS**, evitando exposición de datos sensibles.

---

# Disponibilidad

- Los microservicios del backend están desplegados en **Google Kubernetes Engine (GKE)**, proporcionando alta disponibilidad gracias a:
  - Réplicas distribuidas en nodos diferentes.
  - Auto-recuperación de pods fallidos (self-healing).
  - Load balancing automático vía Ingress.
- La aplicación web está desplegada en **Firebase Hosting**, que ofrece una infraestructura altamente disponible respaldada por la red global de Google.
- Al estar distribuida vía CDN, la aplicación continúa accesible incluso ante fallas localizadas.
- Servicios de monitoreo y alertamiento en **Cloud Monitoring** permiten detectar anomalías en tiempo real.

---

# Escalabilidad

- Gracias a la arquitectura containerizada y orquestada por Kubernetes, cada microservicio puede **escalar horizontalmente** mediante **Horizontal Pod Autoscaler (HPA)** basado en CPU, memoria o latencia.
- El clúster utiliza **Cluster Autoscaler**, permitiendo agregar nodos automáticamente cuando la demanda crece.
- La separación en microservicios evita cuellos de botella y permite que cada componente (Usuarios, Productos, Órdenes, etc.) escale de forma independiente.
- Firebase Hosting escala automáticamente según el tráfico, sin necesidad de aprovisionamiento manual.
- La arquitectura está preparada para integrar caching distribuido (Redis/Memorystore) en fases posteriores.

---

# Latencia

- La aplicación web Angular es servida a través de **Firebase Hosting**, el cual distribuye el contenido mediante una red global CDN. Esto reduce significativamente la distancia física entre el usuario final y los servidores, mejorando los tiempos de carga iniciales.
- Los microservicios backend están desplegados en **Google Kubernetes Engine (GKE)** dentro de una región de GCP cercana a la zona horaria de los usuarios objetivo. Esto minimiza la latencia de red al reducir el número de saltos y la distancia entre cliente y servidor.
- Kubernetes balancea la carga entre múltiples réplicas de cada servicio, evitando saturación y manteniendo tiempos de respuesta constantes incluso bajo alta concurrencia.
- Todos los servicios utilizan **estructuras de datos optimizadas**, índices adecuados en las bases de datos y modelos de consulta diseñados para minimizar accesos innecesarios. Esto garantiza que las operaciones de lectura y escritura se realicen de manera eficiente.
- Los microservicios implementan repositorios aislados por dominio y consultas específicas (en lugar de consultas genéricas o excesivamente complejas), reduciendo tiempos de acceso a datos.
- El sistema utiliza protocolos ligeros como **REST + JSON** y evita sobrecarga en la serialización de datos, contribuyendo a respuestas más rápidas.
- Procesos repetitivos como la verificación de tokens JWT se apoyan en cachés internos cuando es posible, reduciendo el tiempo de operaciones frecuentes.
- La arquitectura está preparada para integrar mecanismos adicionales de optimización como:
  - caching distribuido (Redis/Memorystore),
  - compresión de respuestas HTTP,
  - lazy-loading y prefetching en el frontend,
  si el tráfico o la complejidad de los datos crece.


