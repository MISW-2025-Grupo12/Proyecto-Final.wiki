## Prototipo final WEB

[Ir al prototipo](https://www.figma.com/proto/RsX2kagez0yRlVTRrA3iuE/Mockups-MediSupply?node-id=136-2057&p=f&t=IuYT232hDUVXqxwV-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=136%3A2057&show-proto-sidebar=1)

## Prototipo final Móvil

[Ir al prototipo](https://www.figma.com/proto/RsX2kagez0yRlVTRrA3iuE/Mockups-MediSupply?node-id=25-19022&p=f&t=Xlq5sA6sJLkipjf9-1&scaling=min-zoom&content-scaling=fixed&page-id=3%3A2&starting-point-node-id=25%3A19022&show-proto-sidebar=1)

## Documentación técnica


### Framework para componente WEB
* Angular 20.0 o superior
* Pruebas Unitarias: Jasmine + Karma.
* Pruebas E2E: Cypress
* Internacionalización: i18n nativo de angular y ngx-translate para traducción dinámica

### Framework para componente Móvil
* Kotlin 2.2.0 + JDK Zulu 24
* Pruebas Unitarias: JUnit framework de pruebas unitarias para Java
* Pruebas E2E: Espresso pruebas de interfaz de usuario.
* Internacionalización: Uso de strings.xml nativo de Kotlin

### Backend
* Framework de desarrollo: Flask 2.x + Python 3.11 o superior.
* Pruebas Unitarias: Pytest
* Pruebas E2E: Pytest + SQLite + unittest.mock
* Pruebas de Carga: Postman + Apache Jmeter

### Cloud 
* Proveedor de Nube: Google Cloud Platform
* Base de Datos: GCP RDS
* Infraestructura de nube: Google Kubernetes Engine + Cloud Load Balancing 

### CI/CD
Vamos a utilizar Github Actions y una cuenta de servicio de GCP que nos va a permitir crear y desplegar imágenes de docker y actualizarlas en el clúster de GKE.

* GitHub Actions
* Service Account GCP
* Artifact Registry GCP
* Kubectl de GKE GCP

### Ambientes 
* Staging / QA (Opcional)
* Producción

## Guía de usuario 
[Guia de Usuario](https://uniandes-my.sharepoint.com/:w:/g/personal/jn_malagon_uniandes_edu_co/EWEKtvd1ttxLr4HxZJsR7oIBij5K95OGP1Ip8Z_nID5SBQ?e=Nnu79D)
