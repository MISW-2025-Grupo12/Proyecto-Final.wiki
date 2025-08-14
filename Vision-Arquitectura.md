# Problema de negocio a resolver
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

# Objetivos de los skateholdres

| Stakeholder | Objetivos |
|-------------|-----------|
| **Directora General** | - Incrementar ingresos anuales en ≥ 10% respecto al año anterior.<br>- Aumentar el número de clientes activos en ≥ 5% anual.<br>- Alcanzar y mantener un nivel de satisfacción del cliente ≥ 90%. |
| **Director de Tecnología y Operaciones** | - Integrar datos en tiempo real para toma de decisiones estratégicas.<br>- Implementar algoritmos predictivos para anticipar demanda y optimizar compras.<br>- Garantizar disponibilidad ≥ 99.95% en módulos críticos. |
| **Director de Logística y Cadena de Frío** | - Reducir pérdidas por vencimiento en 60% en un año.<br>- Disminuir pedidos rechazados en 30% en dos años.<br>- Optimizar rutas y entregas generando planes en ≤ 3 segundos y seguimiento en tiempo real. |
| **Gerente Comercial Regional** | - Mejorar la disponibilidad de productos clave para reducir devoluciones y rechazos.<br>- Reducir tiempos de entrega a ≤ 24 horas en instituciones críticas. |
| **Fuerza de Ventas y Clientes Institucionales** | - Acceder a inventario en tiempo real desde la aplicación móvil.<br>- Registrar y dar seguimiento a pedidos con trazabilidad completa.<br>- Visualizar y reordenar productos frecuentes de forma ágil y segura. |


# Riesgos
| Riesgo | Descripción / Detalle | Consecuencia | Plan de respuesta | Responsable |
|---|---|---|---|---|
| Retrasos por falta de datos de negocio | Demoras en la entrega de datos de inventarios, proveedores y clientes necesarios para pruebas y modelado | Aplazamiento de validaciones e iteraciones del prototipo | Solicitar y acordar entrega de datos mock duramte semana 4 o 5| Equipo de QA |
| Cambios de alcance en mitad del proyecto | Solicitudes adicionales o modificaciones no previstas después de la semana 2 | Retraso en entregables y sobrecarga del equipo | Congelar alcance del prototipo en semana 2; documentar cambios para fases futuras | Gerente de proyecto |
| Fallas técnicas en infraestructura | Errores o caídas en servidores, red o servicios en la nube durante el desarrollo o pruebas | Indisponibilidad del sistema en momentos críticos | Configurar entornos redundantes; ejecutar pruebas de carga y resiliencia | Arquitecto de software |
| Baja disponibilidad del cliente | Dificultad para agendar reuniones y obtener retroalimentación o aprobaciones | Decisiones tardías que retrasan el desarrollo | Establecer reuniones semanales fijas con suplentes autorizados | Gerente de proyecto |
| Riesgo en cadena de frío no simulado | Imposibilidad de replicar escenarios reales de transporte y almacenamiento con temperatura controlada | Validaciones incompletas de procesos críticos | Documentar supuestos y plan de integración futura con hardware y sensores IoT | Líder técnico |
| Persistencia del monolito actual | La arquitectura actual dificulta despliegues ágiles y escalabilidad | Lentitud en liberaciones y menor capacidad de innovación | Migrar progresivamente a microservicios orientados a eventos | Arquitecto de software |
| Limitantes del stack tecnológico actual | Restricciones de compatibilidad e innovación por tecnologías legadas | Riesgo de bloqueo técnico en nuevos desarrollos | Adoptar un stack moderno definido: Python, Angular, Kotlin | Equipo de desarrollo |
| Alta dependencia entre servicios | Fallos en un servicio pueden impactar a otros módulos de la solución | Interrupciones en cascada en la operación | Diseñar arquitectura desacoplada y resiliente con aislamiento de fallos | Arquitecto de software |
| Coordinación entre equipos distribuidos | Diferencias horarias y culturales en equipos internacionales | Retrasos en la ejecución y errores de comunicación | Definir procesos y herramientas colaborativas estandarizadas | Gerente de proyecto |
| Pruebas largas y lentas sobre sistema completo | Ejecución de QA requiere demasiado tiempo por dependencia del sistema completo | Retrasos en ciclos de validación | Implementar pruebas modulares, paralelización y entornos aislados | Equipo de QA |zación | Proyecto Alpes Partners |