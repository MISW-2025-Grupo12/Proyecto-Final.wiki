## Flujo de Trabajo
Se utilizará **GitFlow** como flujo de trabajo para todos los repositorios: 
<img  alt="image" src="https://github.com/user-attachments/assets/5fd9bcf2-01de-47de-a320-78f175c563bb" />

" GitFlow identifica y sugiere el uso de diferentes ramas y tipos de ramas en el proyecto:
* un branch principal que almacena la history de lanzamientos oficiales (main)
* un branch de integración de las feature (develop)
* los feature branch, que nacen y hacen merge en el branch de integración, reconocibles porque el nombre comienza por feature
* los branch de release, que nacen del branch de integración, sobre qué correcciones se pueden realizar y cuáles, una vez liberadas, se fusionan tanto en la rama principal como en la rama de integración; el nombre de esta rama inicia por release y contiene la versión de la versión que se está publicando
* los branch de hotfix, que surgen de la rama principal, contienen correcciones importantes individuales para versiones ya lanzadas, y que luego se fusionan tanto en la rama principal como en la rama de integración; los nombres de estas ramas comienzan con hotfix "

Obtenido de https://aulab.es/articulos-guias-avanzadas/102/gitflow-en-git el 19 de Octubre de 2025

## Versionamiento
Se utilizará Versionamiento semántico (SemVer)

**MAJOR.MINOR.PATCH**

* **MAJOR** → Cambios incompatibles o grandes refactors.

* **MINOR** → Nuevas funcionalidades retrocompatibles.

* **PATCH** → Corrección de errores o mejoras menores.