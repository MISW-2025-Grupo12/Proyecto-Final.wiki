## Patrón: Microservicios
* **Justificación:** Dada la naturaleza de MeddiSupply es importante mantener las diferentes funcionalidades y contextos en diferentes servicios, de esta forma la aplicación puede escalar de forma independiente de acuerdo a la demanda en cada funcionalidad.
* **Atributos beneficiados:**

**Escalabilidad:** Cada servicio puede escalar de forma independiente, el sistema está altamente desacoplado y los microservicios son agnósticos respecto a la existencia de otros servicios, por lo tanto, la demanda de cada uno es independiente.

**Disponibilidad / Resiliencia:** El sistema puede seguir respondiendo a pesar de que un microservicio tenga problemas, el resto de los servicios pueden mantenerse funcionando dada su arquitectura desacoplada.

**Flexibilidad Tecnológica:** Cada microservicio podría utilizar lenguajes, frameworks y herramientas distintas.

**Mantenibilidad:** Es fácil identificar que componente está fallando gracias a la separación de funcionalidades.


* **Trade offs:**

**Seguridad:** La seguridad puede verse afectada en el tráfico de información entre microservicios.

**Trazabilidad:** Puede ser complejo llevar la trazabilidad de una solicitud dada la naturaleza de múltiples microservicios y logs separados.



* **ASRs Relacionados:**
[ASRs](https://github.com/MISW-2025-Grupo12/Proyecto-Final/wiki/Hoja-de-trabajo#escenarios-para-favorecer-la-escalabilidad)




## Patrón: CQRS
* **Justificación:** La separación de operaciones de escritura y lectura como comandos y consultas es beneficioso para reducir la latencia ya que estas pueden escalar de forma independiente, se planea aplicar en los servicios de Ventas, Productos, Logistica y Usuarios.
* **Atributos beneficiados:**

**Latencia:** Al tener interfaces separadas para comandos y consultas pueden escalar de forma independiente.

**Mantenibilidad:** El código es más claro dada su naturaleza de eventos, reglas de negocios, query por archivo y por lo tanto es más limpio y sencillo de mantener. Agregar reglas de negocio, validaciones o nuevas consultas no generan impacto en otros módulos o capas del codigo.

**Disponibilidad:** Los servicios de consulta pueden seguir funcionando incluso si algún servicio de escritura esta fallando y viceversa. 

* **Trade offs:**

**Complejidad:** El diseño y desarrollo de la aplicación puede ser más complejo dado que se deben tener muchos más conceptos en cuenta.
**Trazabilidad:** El rastreo de transacciones, logs o fallos puede ser más complejo dada su naturaleza de eventos asíncronos. 

* **ASRs Relacionados:**
[ASRs](https://github.com/MISW-2025-Grupo12/Proyecto-Final/wiki/Hoja-de-trabajo#escenarios-para-favorecer-la-latencia)

## Patrón: Sagas
* **Justificación:** Nos permiten coordinar todos los microservicios para lograr que una solicitud sea ejecutada correctamente, nos ayuda a mantener los sistemas desacoplados.
* **Atributos beneficiados:**

**Consistencia:** Las sagas nos permiten ejecutar acciones compensatorias en caso de que suceda algún error durante el flujo de una transacción, de esta manera todos los microservicios mantienen información consistente. 

**Disponibilidad:** Si uno de los servicios falla en medio de un flujo de un proceso las sagas pueden realizar acciones para recuperar la solicitud del error.

* **Trade offs:**

**Mantenibilidad:** La saga puede aumentar la complejidad del código y su diseño debe ser cuidadoso. Debe conocerse muy bien la lógica de negocio a un alto nivel de abstracción desde diferentes servicios para darle mantenimiento a este componente.


* **ASRs Relacionados:**
[ASRs](https://github.com/MISW-2025-Grupo12/Proyecto-Final/wiki/Hoja-de-trabajo#escenarios-para-favorecer-la-disponibilidad)



## Patrón: API-Gateway
* **Justificación:** Permite la autorización de usuarios a determinados microservicios, facilita el monitoreo de métricas de uso y errores centralizados, con este servicio no se necesita implementar autorización o validación de roles en cada microservicio.

* **Atributos beneficiados:**

**Seguridad:** Permite centralizar la autenticación y autorización de todos los microservicios.

**Trazabilidad:** Como punto único de entrada facilita la trazabilidad de solicitudes recibidas y enviadas desde y hacia el exteriordel sistema.

* **Trade offs:**

**Disponibilidad:** Puede generarse un punto único de fallo y dejar inaccesible el sistema, deben levantarse diferentes instancias en diferentes zonas para mantener la disponibilidad.



* **ASRs Relacionados:**
[ASRs](https://github.com/MISW-2025-Grupo12/Proyecto-Final/wiki/Hoja-de-trabajo#escenarios-para-favorecer-la-seguridad)

