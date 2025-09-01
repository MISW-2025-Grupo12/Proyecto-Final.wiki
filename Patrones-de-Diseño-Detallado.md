## Patrón: Microservicios
* **Justificación:** Dada la naturaleza de MeddiSupply es importante mantener las diferentes funcionalidades y contextos en diferentes servicios, de esta forma la aplicación puede escalar de forma independiente de acuerdo a la demanda en cada funcionalidad.
* **Atributos beneficiados:**

**Escalabilidad:** Cada servicio puede escalar de forma independiente, el sistema está altamente desacoplado y los microservicios son agnósticos respecto a la existencia de otros servicios, por lo tanto, la demanda de cada uno es independiente.

**Disponibilidad / Resiliencia:** El sistema puede seguir respondiendo a pesar de que un microservicio tenga problemas, el resto de los servicios pueden mantenerse funcionando dada su arquitectura desacoplada.

**Flexibilidad Tecnológica:** Cada microservicio podría utilizar lenguajes, frameworks y herramientas distintas.

**Mantenibilidad:** Es fácil identificar que componente está fallando gracias a la separación de funcionalidades.


* **Trade offs:**

**Seguridad:** La seguridad puede verse afectada en el tráfico de información entre microservicios.

**Trazabilidad:** Puede ser un poco más complejo llevar la trazabilidad de una solicitud dada la naturaleza de múltiples microservicios y logs separados.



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
* **Justificación:** 
* **Atributos beneficiados:**


* **Trade offs:**



* **ASRs Relacionados:**
[ASRs]()



## Patrón: API-Gateway
* **Justificación:** 
* **Atributos beneficiados:**


* **Trade offs:**



* **ASRs Relacionados:**
[ASRs]()

