# Diagrama de despliegue

La solución MediSupply se implementa como un conjunto de microservicios en Python/Flask desplegados sobre un clúster de GKE, expuestos a través de un balanceador de carga e Ingress, con un Auth service central que gestiona la autenticación y autorización por JWT para todos los módulos (Usuarios, Productos, Ventas y Logística). Cada servicio persiste sus datos en una base lógica independiente dentro de un único Cloud SQL y se comunica de forma asíncrona mediante Pub/Sub, lo que permite desacoplar procesos como la confirmación de pedidos y las actualizaciones de inventario, contribuyendo al cumplimiento de los ASRs de desempeño, disponibilidad y escalabilidad definidos para el sistema. El servicio de Ventas consume y almacena evidencias en Cloud Storage y delega la generación de sugerencias a un Adaptador de IA, que hoy se integra con Vertex AI pero está diseñado como capa intermedia, permitiendo cambiar o combinar distintos proveedores de IA en el futuro sin afectar a los demás servicios.

<img alt="Diagrama de Despliegue - Page 2" src="https://github.com/user-attachments/assets/3eb77bf8-9a9d-405c-bfe0-c6ed5b471f06" />


