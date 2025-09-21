# Preparación de Pruebas
Definir cómo se medirán las métricas de evaluación para validar los atributos de calidad (latencia, disponibilidad, throughput).

## Herramientas
- **JMeter**: generación de carga concurrente y validación de throughput.  
- **Cloud Monitoring / Logging / Trace (GCP)**: observabilidad, trazas distribuidas y métricas p95.  
- **Logs con timestamps (Flask)**: registro detallado de tiempos de operación.  
- **Cloud SQL + Cloud Pub/Sub**: almacenamiento y mensajería en la nube para pruebas de CQRS.  

## Escenarios de pruebas
- **Escenario A – Creación de pedido**  
  - Latencia p95 < 3s 
  - Carga ≥100 req/min   
- **Escenario B – Consulta síncrona de productos**  
  - Respuesta < 1s  
- **Escenario C – Latencia CQRS (sincronización)**  
  - Sync de escritura a consulta < 300ms  
- **Escenario D – Procesamiento de eventos Pub/Sub**  
  - Tiempo de consumo < 500ms  

## Criterios de aceptación
Cada métrica debe cumplir con su umbral establecido:
| Métrica                        | Umbral esperado   |
|--------------------------------|------------------|
| Creación de pedido (p95)       | < 3s             |
| Consulta de productos (p95)    | < 1s             |
| Sincronización CQRS            | < 300ms          |
| Procesamiento de eventos       | < 500ms          |
| Throughput sostenido           | ≥ 100 req/min    |


# Escenario A1 – Creación de pedidos (Pico de carga)
## Evidencias de experimentación

**Configuración escenario en Jmeter**

Se definieron **120 usuarios concurrentes**, con un **Ramp-Up de 3 segundos** y un **Loop Count de 3**. 
Esto buscó simular un pico repentino de solicitudes que genera estrés sobre el sistema.

<img width="587" height="277" alt="image" src="https://github.com/user-attachments/assets/614469cb-159e-488b-acef-7b2b24f038b1" />


**Configuración de consumo del microservicio de ventas**
Endpoint: `POST /api/ventas`.
<img width="633" height="486" alt="image" src="https://github.com/user-attachments/assets/80022dc1-3f82-483d-8091-8b9776b4f3a8" />


## Análisis de resultados
A continuación, se muestran los principales resultados de la prueba bajo esta configuración.  

<img width="839" height="226" alt="image" src="https://github.com/user-attachments/assets/8685a64e-1972-46ac-8389-3f411dbcccd9" />

| Métrica JMeter | Valor |
|----------------|-------|
| Latencia promedio | ~8500 ms |
| Latencia p95 | ~25000 ms |
| Solicitudes por minuto | ~558 req/m |
| Error %   | ~47% |

## Impacto arquitectura y conclusiones
Este escenario afecta principalmente al **microservicio de Ventas**, en su **Command side** (creación de pedidos).  
Al tener un **patrón CQRS**, el flujo de “crear pedido” involucra:  
1. **API de Ventas – Command** recibe la orden.  
2. **Repositorio de comandos + PostgreSQL (escritura)** registra el pedido.  
3. **Eventos de confirmación** se propagan vía Pub/Sub para actualizar la base de consultas.  

Bajo picos de carga, el cuello de botella se evidenció en:  
- **Persistencia en PostgreSQL (escritura)**, que se saturó al no poder manejar tantas inserciones simultáneas.  
- **Latencia de propagación de eventos** (Pub/Sub), que se reflejó en la dispersión de los percentiles 90–99.  
- **Recursos de los pods de ventas**, que no escalaron lo suficiente, produciendo casi un 50% de errores.  

**Conclusión:** El sistema mostró **degradación significativa bajo picos de carga**, con latencias muy superiores al umbral objetivo de 3s (p95) y una tasa de errores cercana al 50%. Esto indica que el servicio no está preparado para soportar este nivel de concurrencia y requiere ajustes en escalabilidad o tuning de recursos.


# Escenario A2 – Carga sostenida (~100 req/min)
## Evidencias de experimentación

**Configuración escenario en Jmeter**
Se definieron **20 usuarios concurrentes**, con un **Ramp-Up de 20 segundos** y un **tiempo de duración de 70 segundos**.  
Esto buscó simular una carga continua y estable de ~100 solicitudes por minuto, en contraste con el pico repentino del escenario anterior.

<img width="547" height="402" alt="image" src="https://github.com/user-attachments/assets/4241fca3-88c4-4ff1-8f51-f5aff981df67" />

**Configuración de consumo del microservicio de ventas**  
Endpoint: `POST /api/ventas`.

## Análisis de resultados
A continuación, se muestran los principales resultados de la prueba bajo esta configuración:

<img width="843" height="226" alt="image" src="https://github.com/user-attachments/assets/72a5b2cd-14c3-44c7-ac19-364d8353dc37" />

| Métrica JMeter | Valor |
|----------------|-------|
| Latencia promedio       | ~1920 ms |
| Latencia P95      | ~3900 ms |
| Solicitudes por minuto     | ~29 req/min |
| Error %        | ~7.6% |

## Impacto arquitectura y conclusiones
Este escenario afecta principalmente al **microservicio de Ventas** en su **Command side** (creación de pedidos), dentro de una **carga sostenida y estable**.  

El flujo involucrado es:  
1. **API de Ventas – Command** recibe las órdenes.  
2. **Repositorio de comandos + PostgreSQL (escritura)** registra los pedidos de manera continua.  
3. **Eventos de confirmación** se propagan vía Pub/Sub hacia la base de consultas.  

Bajo esta carga, los hallazgos fueron:  
- El sistema **se mantuvo más estable** que en el pico de carga, con un promedio cercano a 2 segundos y percentil 95 por debajo de 4 segundos.  
- Sin embargo, se registró un **7.6% de errores**, lo que sugiere que algunos pedidos no fueron procesados de forma consistente bajo esta presión continua.  
- Es probable que los **recursos de los pods** y la **sincronización con PostgreSQL** empiecen a presentar saturación cuando el tráfico sostenido se prolonga.  

**Conclusión:** El sistema mostró un desempeño razonable bajo carga sostenida, con latencias dentro de un rango aceptable para la mayoría de las solicitudes, aunque con un nivel de errores no despreciable (~8%). Esto indica que con ajustes de escalado y optimización en la persistencia (PostgreSQL) y en la capacidad de respuesta de los pods de ventas, la arquitectura podría cumplir consistentemente con el umbral de latencia definido.

## **Carga excesiva en muy corto tiempo**

**Configuración Jmeter**
Se definieron **xx usuarios concurrentes**, con un **Ramp-Up de x segundos** y un **Loop Count de x**. lo que ocasiono que casi el 100% de las peticiones generaran error.

<img width="1018" height="441" alt="image" src="https://github.com/user-attachments/assets/fbdec1bd-2e47-413c-8d2c-3d42297aed0b" />


Response en rojo = 502 Server Error
Tu backend (Flask/Werkzeug) devuelve “temporary error” cuando se sobrecarga → no alcanza a procesar todas las peticiones.

## **Resultados de prueba**

<img width="898" height="235" alt="image" src="https://github.com/user-attachments/assets/2de4e6f8-7072-4962-ba01-35cd085a2b64" />

- 6.034 requests,
- Latencia promedio ≈ 204 ms (bastante buena).
- Error % ≈ 98.29% → casi todas las peticiones fallaron con 502.

**Caida de pods en GCP**
Durante la prueba se evidenció la **caída de pods** del microservicio de ventas en Kubernetes.  
La sobrecarga generada por la avalancha de requests disparó errores y reinicios automáticos.

<img width="947" height="556" alt="image" src="https://github.com/user-attachments/assets/08b7a4fb-9a02-4ba6-8a05-21f43fa3e1b0" />

### Conclusiones técnicas
- Aunque la **latencia promedio exitosa** fue baja (~200 ms), el sistema **no escala** lo suficiente y colapsa con ~6K peticiones en corto tiempo.  
- Se recomienda:  
  - Habilitar **autoscaling más agresivo en pods**.  
  - Ajustar límites de CPU/memoria para evitar reinicios inmediatos.  
  - Implementar un **circuit breaker o cola de peticiones** para amortiguar picos.


# Escenario B - Consulta de productos
## Evidencias de experimentación
**Configuración escenario en Jmeter**
Se definieron **120 usuarios concurrentes**, con un **Ramp-Up de 50 segundos** y un **Loop Count = infinto**.  
Esto buscó simular un escenario moderado de consultas repetitivas a productos, manteniendo cierta concurrencia sostenida en el tiempo. 

<img width="553" height="450" alt="image" src="https://github.com/user-attachments/assets/a660bb64-fae6-4004-ae43-8ed1b0d0b193" />


**Configuración de consumo del microservicio de productos**

Endpoint: `GET /api/producto`.  

<img width="804" height="379" alt="image" src="https://github.com/user-attachments/assets/d267a088-7278-4644-9ecb-247de373555a" />

**Respuestas recibidas en las pruebas** 
El servicio devolvió consistentemente respuestas HTTP 200 OK, con payload JSON de productos (ejemplo: *Dolex 500g*).
<img width="864" height="223" alt="image" src="https://github.com/user-attachments/assets/3f6d191c-09b3-4372-8f79-ea5af1f606f1" />


# Análisis de resultados
A continuación se presentan los principales resultados del experimento de consulta síncrona:

| Métrica JMeter | Valor aproximado |
|----------------|------------------|
| Latencia promedio       | ~112 ms |
| Latencia P90     | ~124 ms |
| Solicitudes por minuto   | ~29 req/min |
| Error %        | 0% |

## Impacto arquitectura y conclusiones
Este escenario pone a prueba el **lado Query del microservicio de Productos**, bajo la arquitectura **CQRS**.  

El flujo ejecutado fue:
1. **API de Productos – Query** recibe la consulta.  
2. **Repositorio de consultas + PostgreSQL (lectura)** responde con el catálogo.  
3. La respuesta se entrega directamente al cliente con baja latencia.

Los resultados muestran que:  
- Todas las consultas respondieron en menos de **150 ms** (muy por debajo del umbral de **1 segundo**).  
- La **consistencia de la latencia** (desviación mínima) demuestra que la base de datos de lectura está dimensionada correctamente.  
- No se presentaron errores, lo que valida la estabilidad del endpoint bajo concurrencia moderada.

**Conclusión:**  
El sistema cumple con el escenario de **consulta síncrona de productos con respuesta <1s**, confirmando que el diseño CQRS facilita consultas rápidas y confiables para el usuario final.