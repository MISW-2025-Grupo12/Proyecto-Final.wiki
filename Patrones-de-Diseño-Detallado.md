## Patrón: Microservicios
* **Justificación:** 
* **Atributos beneficiados:**


* **Trade offs:**



* **ASRs Relacionados:**
[ASRs]()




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

