Para ver el prototipo con los flujos implementados, se puede visitar [este](https://www.figma.com/proto/RsX2kagez0yRlVTRrA3iuE/Mockups-MediSupply?node-id=83-18885&p=f&t=pWBPzvwrIjYNDa32-1&scaling=contain&content-scaling=fixed&page-id=3%3A2&starting-point-node-id=105%3A1495&show-proto-sidebar=1) enlace.

Para ver los archivos usados en el prototipo, así como el sistema de diseño, se puede visitar [este](https://www.figma.com/design/RsX2kagez0yRlVTRrA3iuE/Mockups-MediSupply?node-id=3-2&t=Y1lgTVGn1JG6gkaZ-1) enlace.

## Condiciones de usabilidad

Para la implementación de condiciones de usabilidad en las aplicaciones de MediSupply, se plantea el siguiente abordaje:

### Accesibilidad
Se integrarán prácticas de desarrollo accesible para la aplicación web siguiendo las recomendaciones de las WCAG 2.1. Se verificará el cumplimiento mediante pruebas automatizadas utilizando la herramienta Axe en Cypress, lo que permitirá detectar problemas de contraste, estructura semántica y compatibilidad con lectores de pantalla.

### Localización
La aplicación móvil será capaz de adaptarse a contextos regionales específicos. Se implementará soporte para formatos de fecha y moneda correspondientes a:

- es-CO (Español - Colombia): fechas en formato `dd/MM/yyyy`, moneda en pesos colombianos (COP).

- en-US (Inglés - Estados Unidos): fechas en formato `MM/dd/yyyy`, moneda en dólares estadounidenses (USD).

### Internacionalización
Desde el diseño de la aplicación móvil se aplicarán técnicas de i18n, separando el contenido textual de la lógica de negocio para permitir la carga dinámica de cadenas traducidas. Esto facilitará la extensión a nuevos idiomas y regiones en el futuro sin modificaciones estructurales significativas.