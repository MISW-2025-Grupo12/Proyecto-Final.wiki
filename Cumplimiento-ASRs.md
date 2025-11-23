A continuación se presenta la sustentación del cumplimiento de los ASRs requeridos en la implementaciópn del MVP de MediSupply

# Seguridad
- El flujo de autenticación utiliza tecnologías conocdad y probadas en implementaciones a gran escala (JWT) para soportar procesos de login seguros y escalables
- Además de autenticación, tambien se manejan flujos de autorización basados en roles de usuarios, los cuales se encargan de limitar los accesos de los usuarios a los diferentes servicios de la aplicación de acuerdo a su rol en la misma
- Para la aplicación web, la navegabilidad está limitada por politicas de seguridad, un usuario sin credenciales no podrá acceder a la plataforma; y continuando con el flujo, un usuario autenticado estará limitado a las funcionalidades habilitadas para ru rol en específico
- A nivel de implementación, los servcios solo permiten el acceso a clientes previamente identificados
- Hay un unico punto de acceso a los servicios que se encarga de avalar o restringir el acceso de acuerdo a los headers de la petición realizada 

# Integración
- Para servicios externos como el servicio de procesamiento de video y generación de recomendaciónes, se implementó una abstracción, con esto logramos ser agnosticos de la tecnología que se utilice y solo se expone el contrato de funcionalidades que tiene el servicio de procesamiento

# Confidencialidad
- Como se mencionó en el ASR de seguridad, contamos con politicas de autorización basados en roles de usuario, por medio de estos, un usuario solo podrá acceder a las funcionalidades y servicios que su rol le permita. De esta forma garantizamos la confidencialidad de la información
- El acceso a lectura de las bases de datos está limitado a los servicios, de esta forma también protegemos la información almacenada por el sistema

# Disponibilidad


# Escalabilidad


# Latencia