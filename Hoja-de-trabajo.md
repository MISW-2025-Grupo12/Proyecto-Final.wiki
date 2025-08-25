# 1. Objetivos
- Unificar y optimizar los procesos de compras, inventario, ventas y logística en una plataforma integrada, permitiendo la reducción de las pérdidas por vencimientos y los pedidos rechazados en los próximos 2 años.
- Habilitar acceso en tiempo real a información crítica (inventario, rutas, pedidos) para equipos comerciales, logísticos y clientes institucionales, mejorando la satisfacción al cliente.

# 2. Restricciones de Negocio
- El equipo de trabajo no puede ser de más de  4 personas 
- La primera versión del producto se debe desarrollar en 8 semanas una vez se haya finalizado el diseño de la arquitectura 

# 3. Restricciones de Tecnología
- Las tecnologías a usar en la implementación son: Flask con Python para los componentes de back-end, Angular para el front-end, y Kotlin para la aplicación móvil de Android. 
- Se debe usar AWS como plataforma de la nube para alojar los componentes necesarios.

# 4. Requisitos de Calidad


A continuación se presentan los escenarios de calidad. Cada uno corresponde favorece un atributo de calidad. Al final de cada escenario, se presenta el nivel de prioridad, y la historia de usuario relacionada en el backlog que busca cumplir el escenario de calidad según corresponda. De acuerdo a las recomendaciones, solo se asignaron historias de usuario a los escenarios de calidad prioritarios (prioridad mayor a 7). 

## Escenarios para favorecer la seguridad

**Fuente:** `proveedor`	

**Estimulo:** `cree un nuevo perfil en el sistema`

**Ambiente:** `la plataforma opera en condiciones normales`

**Descripción funcional:** `que toda la información registrada se almacene de manera segura`

**Respuesta:** `que toda la información registrada se almacene de manera segura, con confidencialidad y protección frente a accesos no autorizados`

**Medida de respuesta:** `garantizar la privacidad de mis datos y evitar la pérdida o exposición de información sensible	el 100% de las veces.`

**ASR:** `Como` proveedor, `cuando` cree un nuevo perfil en el sistema `dado que` la plataforma opera en condiciones normales `quiero` que toda la información registrada se almacene de manera segura, con confidencialidad y protección frente a accesos no autorizados `para` garantizar la privacidad de mis datos y evitar la pérdida o exposición de información sensible. `Esto debe suceder` el 100% de las veces.

**Prioridad:** 9

**Historia de usuario relacionada**: [Registro de proveedor](https://4501-medi-supply.atlassian.net/browse/SCRUM-100?atlOrigin=eyJpIjoiNzdmMmNmMDZkYzUxNDY5ZGFjYzMzZTI2ODNlYmNiNWEiLCJwIjoiaiJ9)

----
**Fuente:** `proveedor`  

**Estimulo:** `registre y cargue la información de mis productos en el sistema`  

**Ambiente:** `la plataforma opera en condiciones normales`  

**Descripción funcional:** `que los datos asociados a cada producto se almacenen y transmitan de forma segura, garantizando confidencialidad, integridad y acceso controlado`  

**Respuesta:** `que los datos asociados a cada producto se almacenen y transmitan de forma segura, garantizando confidencialidad, integridad y acceso controlado`  

**Medida de respuesta:** `evitar alteraciones, pérdidas o exposición no autorizada de información crítica sobre mis productos el 100% de las veces.`  

**ASR:** `Como` proveedor, `cuando` registre y cargue la información de mis productos en el sistema `dado que` la plataforma opera en condiciones normales `quiero` que los datos asociados a cada producto se almacenen y transmitan de forma segura, garantizando confidencialidad, integridad y acceso controlado `para` evitar alteraciones, pérdidas o exposición no autorizada de información crítica sobre mis productos. `Esto debe suceder` el 100% de las veces.  

**Prioridad:** 8

**Historia de usuario relacionada**: [Cargar producto individual](https://4501-medi-supply.atlassian.net/browse/SCRUM-102?atlOrigin=eyJpIjoiZGRiNmQxMWQzOWVhNGQxMmEzM2M4OTQ2NTNjZWU3ZjgiLCJwIjoiaiJ9)

## Escenarios para favorecer la integración

**Fuente:** `vendedor`  

**Estimulo:** `diseñe y guarde un plan de venta`  

**Ambiente:** `la plataforma opera en condiciones normales`  

**Descripción funcional:** `que el sistema integre de forma confiable los servicios involucrados en este proceso mediante APIs y eventos de dominio`  

**Respuesta:** `que el sistema integre de forma confiable los servicios involucrados en este proceso mediante APIs y eventos de dominio`  

**Medida de respuesta:** `asegurar la interoperabilidad, consistencia de datos y coordinación de reservas/dispachos sin errores entre dominios el 100% de las veces.`  

**ASR:** `Como` vendedor, `cuando` diseñe y guarde un plan de venta `dado que` la plataforma opera en condiciones normales `quiero` que el sistema integre de forma confiable los servicios involucrados en este proceso mediante APIs y eventos de dominio `para` asegurar la interoperabilidad, consistencia de datos y coordinación de reservas/dispachos sin errores entre dominios. `Esto debe suceder` el 100% de las veces.  

**Prioridad:** 8

**Historia de usuario relacionada**: [Creación de planes de venta](https://4501-medi-supply.atlassian.net/browse/SCRUM-150?atlOrigin=eyJpIjoiMjQ2ZGEyOTg4NTkwNGIwN2I3Njk1ZTMwMTg4NGQ5N2EiLCJwIjoiaiJ9)


----

**Fuente:** `administrador de MediSupply`  

**Estimulo:** `se recibe un cambio en las regulaciones tributarias o legales para un producto en un país específico`  

**Ambiente:** `la plataforma opera en condiciones normales`  

**Descripción funcional:** `que el sistema permita actualizar las condiciones legales y tributarias de un producto en un país de manera ágil y confiable`  

**Respuesta:** `que el sistema permita actualizar las condiciones legales y tributarias de un producto en un país de manera ágil y confiable`  

**Medida de respuesta:** `que las actualizaciones se apliquen consistentemente a todos los módulos afectados (compras, ventas, inventario) sin interrumpir operaciones en ≤ 10 horas/hombre por producto o lote de productos afectados.`  

**ASR:** `Como` administrador de MediSupply, `cuando` se recibe un cambio en las regulaciones tributarias o legales para un producto en un país específico `dado que` la plataforma opera en condiciones normales `quiero` que el sistema permita actualizar las condiciones legales y tributarias de un producto en un país de manera ágil y confiable `para` que las actualizaciones se apliquen consistentemente a todos los módulos afectados (compras, ventas, inventario) sin interrumpir operaciones. `Esto debe suceder` en ≤ 10 horas/hombre por producto o lote de productos afectados.  

**Prioridad:** 3


## Escenarios para favorecer la confidencialidad

**Fuente:** `vendedor`  

**Estimulo:** `consulte los productos y sus ubicaciones en las bodegas del sistema`  

**Ambiente:** `la plataforma opera en condiciones normales`  

**Descripción funcional:** `que la información de localización (cantidades, bodegas asignadas y movimientos de inventario) se mantenga confidencial y accesible unicamente para usuarios autorizados`  

**Respuesta:** `que la información de localización (cantidades, bodegas asignadas y movimientos de inventario) se mantenga confidencial y accesible unicamente para usuarios autorizados`  

**Medida de respuesta:** `evitar que usuarios no autorizados accedan a información sensible sobre disponibilidad, inventario y ubicación de estos productos el 100% de las veces.`  

**ASR:** `Como` vendedor, `cuando` consulte los productos y sus ubicaciones en las bodegas del sistema `dado que` la plataforma opera en condiciones normales `quiero` que la información de localización (cantidades, bodegas asignadas y movimientos de inventario) se mantenga confidencial y accesible unicamente para usuarios autorizados `para` evitar que usuarios no autorizados accedan a información sensible sobre disponibilidad, inventario y ubicación de estos productos. `Esto debe suceder` el 100% de las veces.  

**Prioridad:** 7

**Historia de usuario relacionada**: [Localización de producto en bodega](https://4501-medi-supply.atlassian.net/browse/SCRUM-111?atlOrigin=eyJpIjoiMDI4MjlkYjk0MWIyNGE2NTg4NGRjZjA4NWIwODk1MzgiLCJwIjoiaiJ9)

----

**Fuente:** `cliente institucional de MediSupply`  

**Estimulo:** `acceda a la plataforma para consultar mis pedidos`  

**Ambiente:** `la plataforma opera en condiciones normales`  

**Descripción funcional:** `que solo pueda ver información relacionada con mi propia institución`  

**Respuesta:** `que solo pueda ver información relacionada con mi propia institución`  

**Medida de respuesta:** `proteger la privacidad de mis datos y evitar accesos no autorizados a información de otras entidades el 100% de las veces.`  

**ASR:** `Como` cliente institucional de MediSupply, `cuando` acceda a la plataforma para consultar mis pedidos `dado que` la plataforma opera en condiciones normales `quiero` que solo pueda ver información relacionada con mi propia institución `para` proteger la privacidad de mis datos y evitar accesos no autorizados a información de otras entidades. `Esto debe suceder` el 100% de las veces.  

**Prioridad:** 2

## Escenarios para favorecer la disponibilidad

**Fuente:** `vendedor`  

**Estimulo:** `requiera registrar una visita`  

**Ambiente:** `el sistema opera en condición normal`  

**Descripción funcional:** `que el sistema permita introducir novedades, datos del cliente que me atendió, pedidos, imágenes y videos`  

**Respuesta:** `que el sistema permita introducir novedades, datos del cliente que me atendió, pedidos, imágenes y videos`  

**Medida de respuesta:** `tener registro de las visitas el 99.99 % de las veces.`  

**ASR:** `Como` vendedor, `cuando` requiera registrar una visita `dado que` el sistema opera en condición normal `quiero` que el sistema permita introducir novedades, datos del cliente que me atendió, pedidos, imágenes y videos `para` tener registro de las visitas. `Esto debe suceder` el 99.99 % de las veces. 

**Prioridad:** 8 

**Historia de usuario relacionada**: [Registro de la visita de un cliente](https://4501-medi-supply.atlassian.net/browse/SCRUM-153?atlOrigin=eyJpIjoiNDM0NzUwZWI5MTFlNGFiYzg5NTNkMDhjODQxZTQwNzkiLCJwIjoiaiJ9)

----

**Fuente:** `vendedor`  

**Estimulo:** `requiera consultar la ruta de visitas por fecha`  

**Ambiente:** `el sistema opera en condición normal`  

**Descripción funcional:** `que el sistema muestre el listado de clientes y direcciones asignadas para la fecha seleccionada`  

**Respuesta:** `que el sistema muestre el listado de clientes y direcciones asignadas para la fecha seleccionada`  

**Medida de respuesta:** `permitir que el vendedor visualice su agenda y planifique eficientemente su recorrido en menos de 2 segundos el 100% de las veces.`  

**ASR:** `Como` vendedor, `cuando` requiera consultar la ruta de visitas por fecha `dado que` el sistema opera en condición normal `quiero` que el sistema muestre el listado de clientes y direcciones asignadas para la fecha seleccionada `para` permitir que el vendedor visualice su agenda y planifique eficientemente su recorrido. `Esto debe suceder` en menos de 2 segundos el 100% de las veces.  

**Prioridad:** 8

**Historia de usuario relacionada**: [Consultar ruta de visita de venta por fecha](https://4501-medi-supply.atlassian.net/browse/SCRUM-152?atlOrigin=eyJpIjoiNGU2NzJkMTE1NDdiNDc4Y2JlOGI5NzAzMzg2Njc4OGIiLCJwIjoiaiJ9)

## Escenarios para favorecer la escalabilidad

**Fuente:** `servicio de ventas`  

**Estimulo:** `se requiera procesar hasta 400 pedidos simultáneamente`  

**Ambiente:** `el sistema opera bajo condiciones de alta demanda`  

**Descripción funcional:** `que los pedidos sean procesados correctamente y sin pérdidas de información`  

**Respuesta:** `que los pedidos puedan ser gestionados eficientemente por los equipos de ventas y logística`  

**Medida de respuesta:** `el sistema debe procesar el 100% de los pedidos en un periodo máximo de una hora.`  

**ASR:** `Como` servicio de ventas, `cuando` se requiera procesar hasta 400 pedidos simultáneamente `dado que` el sistema opera bajo condiciones de alta demanda `quiero` que los pedidos sean procesados correctamente y sin pérdidas de información `para` que puedan ser gestionados eficientemente por los equipos de ventas y logística. `Esto debe suceder` procesando el 100% de los pedidos en un periodo máximo de una hora.  

**Prioridad:** 7

**Historia de usuario relacionada**: [Creación de un pedido en línea con consulta de inventario](https://4501-medi-supply.atlassian.net/browse/SCRUM-154?atlOrigin=eyJpIjoiMzBlYjg1N2I4YTc1NDU1NjhjNzljYjE0MmI1NjEyZGMiLCJwIjoiaiJ9)

----

**Fuente:** `vendedor`  

**Estimulo:** `cree un pedido con uno o varios productos`  

**Ambiente:** `la plataforma opera en picos de demanda`  

**Descripción funcional:** `que el sistema escale y propague en tiempo real las actualizaciones de inventario y del catálogo a todos los canales de consulta`  

**Respuesta:** `mantener una experiencia fluida para el usuario, evitando la sobreventa y garantizando que la disponibilidad y los precios visibles sean siempre actuales`  

**Medida de respuesta:** `el sistema debe garantizarlo el 100% de las veces durante periodos continuos de al menos una hora.`  

**ASR:** `Como` vendedor, `cuando` cree un pedido con uno o varios productos `dado que` la plataforma opera en picos de demanda `quiero` que el sistema escale y propague en tiempo real las actualizaciones de inventario y del catálogo a todos los canales de consulta `para` mantener una experiencia fluida, evitar la sobreventa y garantizar que la disponibilidad y los precios visibles sean siempre actuales. `Esto debe suceder` el 100% de las veces durante periodos continuos de al menos una hora.  

**Prioridad:** 4

## Escenarios para favorecer la latencia

**Fuente:** `sistema de generación de ruta`  

**Estimulo:** `se alcance la hora programada para realizar el cálculo de rutas`  

**Ambiente:** `el sistema opera bajo condiciones de carga normal`  

**Descripción funcional:** `que se calcule la ruta óptima considerando prioridad clínica, distancia y tipo de producto`  

**Respuesta:** `garantizar entregas oportunas mediante la selección de rutas eficientes`  

**Medida de respuesta:** `el cálculo debe completarse en menos de 3 segundos el 100% de las veces.`  

**ASR:** `Como` sistema de generación de ruta, `cuando` se alcance la hora programada para realizar el cálculo de rutas `dado que` el sistema opera bajo condiciones de carga normal `quiero` que se calcule la ruta óptima considerando prioridad clínica, distancia y tipo de producto `para` garantizar entregas oportunas mediante la selección de rutas eficientes. `Esto debe suceder` en menos de 3 segundos el 100% de las veces.  

**Prioridad:** 8

**Historia de usuario relacionada**: [Generación de Rutas de Entrega](https://4501-medi-supply.atlassian.net/browse/SCRUM-151?atlOrigin=eyJpIjoiZTk3ZWMwOTg4NmQ0NDA2MzkwMjJjNmNiMGU2NjdhMWYiLCJwIjoiaiJ9)

----

**Fuente:** `vendedor`  

**Estimulo:** `requiera consultar el listado de clientes`  

**Ambiente:** `el sistema opera en condición normal`  

**Descripción funcional:** `que el sistema muestre los clientes de forma ordenada y con opciones de filtrado`  

**Respuesta:** `permitir visualizar el estado de uno o varios clientes de manera rápida y clara`  

**Medida de respuesta:** `el sistema debe mostrar el 100% de los clientes en menos de 2 segundos.`  

**ASR:** `Como` vendedor, `cuando` requiera consultar el listado de clientes `dado que` el sistema opera en condición normal `quiero` que el sistema muestre los clientes de forma ordenada y con opciones de filtrado `para` permitir visualizar el estado de uno o varios clientes de manera rápida y clara. `Esto debe suceder` mostrando el 100% de los clientes en menos de 2 segundos.  

**Prioridad:** 10

**Historia de usuario relacionada**: [Consultar listado de clientes](https://4501-medi-supply.atlassian.net/browse/SCRUM-148?atlOrigin=eyJpIjoiYWY5YWE5ZmUzZDUwNGI3NWJjMjc3NjhhZmExNGM4MDUiLCJwIjoiaiJ9)



# 5. Backlog de arquitectura: 
Disponible en el [tablero de Jira](https://4501-medi-supply.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog?issueParent=10066&selectedIssue=SCRUM-37), en la épica de `Backlog de arquitectura`.