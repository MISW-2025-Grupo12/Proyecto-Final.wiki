# Despliegue
| Vista | Despliegue |
|--------|------------|
| Modelo |Despliegue |
| Estilo| Microservicios |
| Elaboración | Grupo 12 |
| Versión | 1.0 |

| Modelo | Convenciones |
|--------|--------------|
|<img alt="Diagrama de Despliegue Medisupply - Página 1 (1)" src="https://github.com/user-attachments/assets/cc93369e-dc59-4d06-8c62-8cb38221e484" />|<img width="300" height="850" alt="Diagrama de Despliegue Medisupply - Página 1 (3)" src="https://github.com/user-attachments/assets/945f5349-166c-4f2a-8fd1-16dde66a2e04" />|

## Razonamiento sobre las decisiones de arquitectura tomadas en este modelo.
**Google Identity Platform:** Este servicio nos va a ayudar a autenticar los usuarios por medio de una cuenta de Google con oAuth 2.0. Su integración es sencilla, soporta millones de usuarios y mejora la experiencia de usuario.

**Cloud API Gateway:** Permite la autorización de usuarios a determinados microservicios, facilita el monitoreo de métricas de uso y errores centralizados, con este servicio no se necesita implementar autorización o validación de roles en cada microservicio.

**Google Kubernetes Engine:** Facilita la implementación y escalado de contenedores, en este caso microservicios, incluye herramientas para la seguridad y observabilidad de contenedores. 

**Ingress:** Un recurso proporcionado por GKE que brinda un único punto de acceso para múltiples microservicios, facilita el enrutamiento del sistema, al usar ingress solo se requiere un solo balanceador de carga. 

**Cloud Load Balancer:** Al crear un clúster de GKE el load balancer se provee automáticamente y facilita la escalabilidad horizontal ya que es automática, provee balanceo entre múltiples zonas y regiones. 

**Cloud SQL:** Se dispondrá de una base de datos para cada microservicio, Cloud SQL permite utilizar diferentes motores de bases de datos, tiene alta disponibilidad y backups automáticos. Utiliza cifrado de datos y soporta SSL/TLS. Es sencillo de integrar con GKE. 

**Vertex AI:** Servicio de inteligencia Artificial de GCP, cuenta con modelos pre-entrenados y planea usarse para la generación de recomendaciones.

**Cloud Storage:** Este servicio permite almacenar el contenido estático, se utilizará para el almacenamiento de videos, imágenes y archivos csv. 

**Pub/Sub:** Servicio de mensajería asíncrona de GCP, se utilizará para el cargue masivo de productos y funcionalidades que deban ejecutarse de forma asíncrona.

# Componentes y conectores

## Sistema completo

## Usuarios

## Ventas

## Productos

## Logística

# Información

## Sistema completo

## Usuarios

## Ventas

## Productos

## Logística
