# Despliegue
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Despliegue| Despliegue| Microservicios | Grupo 12| 1.0|

|     Convenciones      | Diagrama|
|--------|------------|
| <img width="900" height="600" alt="Diagrama de Despliegue Medisupply - Página 1 (3)" src="https://github.com/user-attachments/assets/945f5349-166c-4f2a-8fd1-16dde66a2e04" /> |<img alt="Copia de Diagrama de Despliegue - Página 1" src="https://github.com/user-attachments/assets/dec17712-f92b-4322-93b0-64768a3171d4" /> |


## Razonamiento sobre las decisiones de arquitectura tomadas en este modelo

**ACTUALIZACIÓN - Pub-Sub:** Para garantizar que todas las peticiones sean recibidas bajo alta carga se propone incluir un componente que redirija estas peticiones a PubSub y de allí los servicios expuestos a alta demanda tomaran las solicitudes entrantes, de esta manera se garantiza que los servicios tengan espacio para escalar y que el sistema no rechace solicitudes durante el escalado. 

**Google Identity Platform:** Este servicio nos va a ayudar a autenticar los usuarios por medio de una cuenta de Google con oAuth 2.0. Su integración es sencilla, soporta millones de usuarios y mejora la experiencia de usuario.

**Cloud API Gateway:** Permite la autorización de usuarios a determinados microservicios, facilita el monitoreo de métricas de uso y errores centralizados, con este servicio no se necesita implementar autorización o validación de roles en cada microservicio.

**Google Kubernetes Engine:** Facilita la implementación y escalado de contenedores, en este caso microservicios, incluye herramientas para la seguridad y observabilidad de contenedores. 

**Ingress:** Un recurso proporcionado por GKE que brinda un único punto de acceso para múltiples microservicios, facilita el enrutamiento del sistema, al usar ingress solo se requiere un solo balanceador de carga. 

**Cloud Load Balancer:** Al crear un clúster de GKE el load balancer se provee automáticamente y facilita la escalabilidad horizontal ya que es automática, provee balanceo entre múltiples zonas y regiones. 

**Cloud SQL:** Se dispondrá de una base de datos para cada microservicio, Cloud SQL permite utilizar diferentes motores de bases de datos, tiene alta disponibilidad y backups automáticos. Utiliza cifrado de datos y soporta SSL/TLS. Es sencillo de integrar con GKE. 

**Vertex AI:** Servicio de inteligencia Artificial de GCP, cuenta con modelos pre-entrenados y planea usarse para la generación de recomendaciones.

**Cloud Storage:** Este servicio permite almacenar el contenido estático, se utilizará para el almacenamiento de videos, imágenes y archivos csv. 

**Pub/Sub:** Servicio de mensajería asíncrona de GCP, se utilizará para el cargue masivo de productos y funcionalidades que deban ejecutarse de forma asíncrona.

## Tácticas para la Seguridad
_Authenticate Users:_ Por medio del servicio de GCP Identity and Access Management (IAM) autenticaremos a los usuarios usando JWT/OAuth2 integrándolo también con el API Gateway.

_Authorize Users:_ Usando roles en el token JWT, desde el API Gateway se va a validar si el usuario tiene acceso a los servicios solicitados. Todas las políticas pueden ser gestionadas desde allí.

_Encrypted Communication Channel:_ La puerta de entrada al sistema API Gateway solo recibirá comunicaciones en HTTPs (LTS), además los tokens JWT están firmados digitalmente.

## Tácticas para la Integración

_Intermediario confiable:_ Mediante el uso de API Gateway se estandariza la integración con el frontend web, mobile y con cualquier otra interfaz o aplicación que se desee integrar. 

_Adaptador:_ En el caso de la integración del servicio de recomendaciones se usará un componente adaptador que permitirá mantener desacoplado al sistema de componente externos de AI, se planea usar Vertex AI pero gracias a este componente cualquier otra conexión solo debe configurarse desde allí.


## Tácticas para la Confidencialidad

_Restrict access using roles:_ El token JWT contiene el Rol del usuario el cual es validado desde el API gateway y previene que usuarios no deseados tengan acceso a servicios confidenciales.

_Isolate data repositories:_ Cada servicio tiene su propia base de datos de esta manera se mantiene aislada información y es más fácil de mantener el acceso de acuerdo a autorizaciones. Se evita la filtración cruzada de información.


## Tácticas para la Disponibilidad

_Introduce Redundancy:_ Al aplicar deployments y replicasets en cada servicio se evita puntos únicos de fallo, si un POD falla otro asume la carga manteniendo el servicio disponible.

_Introduce an intermediary:_ Como tenemos una cola de mensajes (Pub/Sub) esta va a almacenar los eventos mientras algún servicio no está disponible, cuando el servicio se encuentre saludable la cola va a enviar el evento manteniendo la disponibilidad del sistema y los fallos invisibles al usuario. 

_Fault Detection, Recovery and Prevention:_ El ingress es capaz de identificar fallas mediante un hearthbeat de cada servicio, Si uno de los servicios se encuentra abajo el sistema va a lanzar una nueva instancia, el uso de Sagas en procesos como la generación de recomendaciones también va a permitir reintentar o realizar acciones compensatorias en el sistema, la prevención se da al mantener al menos dos instancias (pods) del servicio activos.

## Tácticas para la Escalabilidad

_Introduce concurrency:_ Cada servicio al menos va a tener 2 pods ejecutándose en paralelo, además van a poder escalar horizontalmente cuando haya alta demanda.

_Partitioning:_ Mantener microservicios desplegados para las diferentes funcionalidades del sistema permite escalar el sistema horizontalmente de acuerdo a necesidades específicas de manera dinámica. 

## Tácticas para la Latencia
_Introduce concurrency , Maintain multiple copies:_ cada servicio va a mantener al menos dos instancias ejecutándose de esta manera el tiempo de procesamiento de una solicitud (latencia) va a reducirse. 

_Dynamic scaling:_ Los recursos de los servicios se gestionan de acuerdo a la demanda identificada en el balanceador de carga, cada servicio puede escalar por separado horizontalmente y de forma dinámica de acuerdo a nuestras preferencias. 

# Componentes y conectores

## Sistema completo

| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Componentes | Componentes | Microservicios | Grupo 12| 2.0|

<img alt="C C MediSupply drawio" src="https://github.com/user-attachments/assets/5700b958-f2a0-4e23-80de-d2fe3df6ad69" />

## Razonamiento sobre las decisiones de arquitectura tomadas en este modelo

* Se tiene 4 servicios principales: usuarios, productos, ventas y logistia. Ellos se encargan de cumplir con los flujos y trabajos requeridos para entregar al interesado lo que requiere para que el negocio de MediSupply funcione.

* La comunicación entre las aplicaciones cliente web y móvil se realiza de forma centralizada a traves de un API Gateway que distribuirá las peticiones de a cuerdo al servicio que corresponda. Además, el API Gateway se encargará de validar la validez y vigencia del token de autenticación y autorización generado por el servicio de usuarios.

* Se incluyen algunos servicios externos que no necesariamente serán implementados en ninguno de los 4 servicios previamente mencionados como lo son el servicio de recomendaciones y el servicio de mensajeria, pero que sin embargo son necesarios para cumplir con los requerimientos de negocio.

## Usuarios
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Componentes | Componentes | Microservicios | Grupo 12| 1.0|

<img alt="componentes y conectores srv usuarios drawio" src="https://github.com/user-attachments/assets/90f3d25f-c716-4595-bfe2-27d4da1b4c66" />

## Ventas
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Componentes | Componentes | Microservicios | Grupo 12| 1.0|

<img width="1101" height="751" alt="Diagrama - Ventas-Componentes drawio" src="https://github.com/user-attachments/assets/b5f27618-1c66-4475-9b5a-ffcc007051e9" />

## Productos
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Componentes | Componentes | Microservicios | Grupo 12| 1.0|

<img alt="Componentes Producto drawio" src="https://github.com/user-attachments/assets/31e49281-f9d6-4bd9-a97c-d72a30523645" />


## Logística
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Componentes | Componentes | Microservicios | Grupo 12| 1.0|

<img alt="Diagrama_componentes_logistica" src="https://github.com/user-attachments/assets/b91c4ad7-f304-494c-92d2-665092873348" />

## Recomandaciones
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Componentes | Componentes | Microservicios | Grupo 12| 1.0|

<img width="721" height="901" alt="Componentes srv recomendaciones drawio" src="https://github.com/user-attachments/assets/6c38dc3b-54bc-4271-b818-f1dc85d681e4" />

# Información

## Sistema completo
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Información| Informacíon| Microservicios | Grupo 12| 1.0|

<img  alt="Informacion MediSupply drawio" src="https://github.com/user-attachments/assets/09de3fff-1b27-4a08-a0e8-1cbe05532eb5" />

## Razonamiento sobre las decisiones de arquitectura tomadas en este modelo

* El API Gateway es la puerta de entrada al sistema de MediSupply, este se encargara de enrutar la comunicación hacia los diferentes servicios de la aplicación mediante peticiones sincrónicas

* Una vez las peticiones lleguen a los servicios, estos se comunicarán por medio del broker de mensajería, mediante el uso de comando y eventos, cada uno de los servicios se encargará de publicar los comandos que requiera y estará suscrito a los eventos necesarios para completar los flujos de trabajo de manera correcta, está comunicación se realizará de manera asíncrona

## Usuarios
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Información| Información| Microservicios | Grupo 12| 1.0|

<img alt="Informacion srv usuarios drawio (1)" src="https://github.com/user-attachments/assets/91cdb439-16c2-49ef-a01a-563e83f7fbc5" />

## Ventas
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Información| Información| Microservicios | Grupo 12| 1.0|

<img width="672" height="571" alt="Diagrama - Ventas-Información drawio" src="https://github.com/user-attachments/assets/90439540-7123-49ea-aef3-f6d791abe9ab" />

## Productos
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Información| Información| Microservicios | Grupo 12| 1.0|

<img alt="Diagrama de informacion Productos drawio" src="https://github.com/user-attachments/assets/ef637ba7-2dff-4c4d-94d9-5ae680c74910" />


## Logística
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Información| Información| Microservicios | Grupo 12| 1.0|

<img  alt="Diagrama_informacion_logistica" src="https://github.com/user-attachments/assets/09b59377-8a2f-4314-b214-3fafa92c4b01" />


## Recomendaciones
| Vista | Modelo | Estilo| Elaboración | Versión |
|-------|--------|-------|------------|-----------|
| Información| Información| Microservicios | Grupo 12| 1.0|

<img width="636" height="361" alt="Informacion srv recomendaciones drawio" src="https://github.com/user-attachments/assets/eaf239cf-8e6e-4f6b-844f-3e670355adc7" />
