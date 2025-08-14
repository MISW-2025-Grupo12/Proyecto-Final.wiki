# Hoja de trabajo

## 1. Objetivos
- Unificar y optimizar los procesos de compras, inventario, ventas y logística en una plataforma integrada, permitiendo la reducción de las pérdidas por vencimientos y los pedidos rechazados en los próximos 2 años.
- Habilitar acceso en tiempo real a información crítica (inventario, rutas, pedidos) para equipos comerciales, logísticos y clientes institucionales, mejorando la satisfacción al cliente.
## 2. Restricciones de Negocio
- El equipo de trabajo no puede ser de más de  4 personas 
- La primera versión del producto se debe desarrollar en 8 semanas una vez se haya finalizado el diseño de la arquitectura 
## 3. Restricciones de Tecnología
- Las tecnologías a usar en la implementación son: Flask con Python para los componentes de back-end, Angular para el front-end, y Kotlin para la aplicación móvil de Android. 
- Se debe usar AWS como plataforma de la nube para alojar los componentes necesarios.

## 4. Requisitos de Calidad
### Latencia:
- Atributo: Consulta de Ubicación de Producto en Bodega.
- Métrica: Tiempo de respuesta ≤ 1 segundo en el 99% de las consultas.
### Escalabilidad:
- Atributo: Escalabilidad en eventos especiales.
- Métrica: atender 100 usuarios concurrentes por país, y hasta 400 transacciones por minuto en campañas sanitarias.

## 5. Backlog de arquitectura: 
Disponible en el [tablero de Jira](https://4501-medi-supply.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog?issueParent=10066&selectedIssue=SCRUM-37), en la épica de `Backlog de arquitectura`.