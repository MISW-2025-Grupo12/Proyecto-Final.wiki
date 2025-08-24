# a. Problema de negocio a resolver
MediSupply es una empresa multinacional dedicada a la distribución de insumos médicos, medicamentos de alta complejidad y equipos biomédicos en Colombia, Perú, Ecuador y México.  
Actualmente enfrenta múltiples problemas críticos en su cadena de suministro:

- Falta de integración con inventarios reales y demanda proyectada, provocando sobreabastecimiento o desabastecimiento.
- Descoordinación entre ventas y compras, generando compras tardías o mal dimensionadas.
- Pérdidas anuales por vencimiento de medicamentos y ruptura de la cadena de frío.
- Información incompleta sobre proveedores, lo que dificulta la negociación regional.
- Ausencia de un portafolio global unificado, provocando compras duplicadas.
- Baja visibilidad del inventario en tiempo real y deficiencias en la trazabilidad de entregas.
- Promesas de entrega incumplidas por falta de información actualizada al equipo comercial.
- Ineficiencias en la planificación de rutas y entregas fuera de los tiempos comprometidos.

# b. Objetivos de los skateholdres

| Stakeholder | Objetivos |
|-------------|-----------|
| **Directora General** | - Incrementar ingresos anuales en ≥ 10% respecto al año anterior.<br>- Aumentar el número de clientes activos en ≥ 5% anual.<br>- Alcanzar y mantener un nivel de satisfacción del cliente ≥ 90%. |
| **Director de Tecnología y Operaciones** | - Integrar datos en tiempo real para toma de decisiones estratégicas.<br>- Implementar algoritmos predictivos para anticipar demanda y optimizar compras.<br>- Garantizar disponibilidad ≥ 99.95% en módulos críticos. |
| **Director de Logística y Cadena de Frío** | - Reducir pérdidas por vencimiento en 60% en un año.<br>- Disminuir pedidos rechazados en 30% en dos años.<br>- Optimizar rutas y entregas generando planes en ≤ 3 segundos y seguimiento en tiempo real. |
| **Gerente Comercial Regional** | - Mejorar la disponibilidad de productos clave para reducir devoluciones y rechazos.<br>- Reducir tiempos de entrega a ≤ 24 horas en instituciones críticas. |
| **Fuerza de Ventas y Clientes Institucionales** | - Acceder a inventario en tiempo real desde la aplicación móvil.<br>- Registrar y dar seguimiento a pedidos con trazabilidad completa.<br>- Visualizar y reordenar productos frecuentes de forma ágil y segura. |


# c. Riesgos
| Riesgo | Descripción / Detalle | Consecuencia | Plan de respuesta | Responsable |
|---|---|---|---|---|
| Retrasos por falta de datos de negocio | Demoras en la entrega de datos de inventarios, proveedores y clientes necesarios para pruebas y modelado | Aplazamiento de validaciones e iteraciones del prototipo | Solicitar y acordar entrega de datos mock duramte semana 4 o 5| Equipo de QA |
| Cambios de alcance en mitad del proyecto | Solicitudes adicionales o modificaciones no previstas después de la semana 2 | Retraso en entregables y sobrecarga del equipo | Congelar alcance del prototipo en semana 2; documentar cambios para fases futuras | Gerente de proyecto |
| Fallas técnicas en infraestructura | Errores o caídas en servidores, red o servicios en la nube durante el desarrollo o pruebas | Indisponibilidad del sistema en momentos críticos | Configurar entornos redundantes; ejecutar pruebas de carga y resiliencia | Arquitecto de software |
| Baja disponibilidad del cliente | Dificultad para agendar reuniones y obtener retroalimentación o aprobaciones | Decisiones tardías que retrasan el desarrollo | Establecer reuniones semanales fijas con suplentes autorizados | Gerente de proyecto |
| Riesgo en cadena de frío no simulado | Imposibilidad de replicar escenarios reales de transporte y almacenamiento con temperatura controlada | Validaciones incompletas de procesos críticos | Documentar supuestos y plan de integración futura con hardware y sensores IoT | Líder técnico |
| Alta dependencia entre servicios internos y externos | Fallos en un servicio pueden impactar a otros módulos de la solución | Interrupciones en cascada en la operación | Diseñar arquitectura desacoplada y resiliente con aislamiento de fallos | Arquitecto de software |

# d. Restricciones de negocio y tecnología

### Restricciones de Negocio
- El equipo de trabajo no puede ser de más de 4 personas
- La primera versión del producto se debe desarrollar en 8 semanas una vez se haya finalizado el diseño de la arquitectura
- El prototipo debe demostrarse en 16 semanas totales (8 de diseño + 8 de desarrollo). No hay margen para extensiones.
- El proceso de compras debe cumplir con normativas de los entes regulatorios de sanidad en todos los países operados.


### Restricciones de Tecnología

- Las tecnologías a usar en la implementación son: Flask con Python para los componentes de back-end, Angular para el front-end, y Kotlin para la aplicación móvil de Android.
- Se debe usar AWS como plataforma de la nube para alojar los componentes necesarios.
- Se deben adoptar estrategias de CI/CD para realizar despliegues frecuentes sin downtime.
- Se debe usar la estrategia de branching Gitflow para llevar a cabo la integración de los cambios en los repositorios de código. 


# e. Esfuerzo estimado
* Sprint 1 - 2 semanas - 30 puntos de historia
* Sprint 2 - 2 semanas - 30 puntos de historia
* Sprint 3 - 3 semanas - 40 puntos de historia

# f. Modelo de contexto
<img width="907" height="668" alt="MediSupply-contexto drawio_v2" src="https://github.com/user-attachments/assets/450ec8e8-88a2-4edf-a6d9-f9ad1ce03e75" />

# g. Modelo de dominio
<img width="1592" height="770" alt="MediSupply-dominio drawio_V2" src="https://github.com/user-attachments/assets/ce3798ca-5ae6-4cd4-a48d-a0a0abe11c72" />


# h. Modelo de componentes
<img alt="Diagrama de Componentes MediSupply" src="https://github.com/user-attachments/assets/4431f724-87b2-4982-adec-3c14330886ad" />


# i. Modelo de despliegue
<img alt="Diagrama Despliegue Medisupply" src="https://github.com/user-attachments/assets/09ad015e-a672-4e3a-84fb-fcce410d73c4" />
