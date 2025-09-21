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

# Escenario C – Latencia CQRS (sincronización)
## Evidencias de experimentación

> Nota: la siguiente configuración fue la misma tanto para el [Escenario C](#escenario-c--latencia-cqrs-sincronización) , como el [Ir al Escenario D](#escenario-d--procesamiento-de-eventos-pubsub).

**Configuración escenario en Jmeter**

Se definieron **un solo solo usuario por solicitud (1 Thread)**, con un **Ramp-Up de 1 segundos** y un **Loop Count de 100**. 
Esto buscó enviar solicitudes de de una en una de forma controlada, ya que no se busca saturar el sistema, sino obtener los valores de las métricas de sincronización de la base de datos.

<img width="574" height="377" alt="image" src="https://github.com/user-attachments/assets/8e4c248c-af23-4329-beef-5d78fc5038e2" />

Se puso un timer para simular un delay de 2 segundos entre solicitudes:

<img width="425" height="153" alt="image" src="https://github.com/user-attachments/assets/38955a23-bc7c-4fa1-958e-f645eacacd64" />


**Configuración de consumo del microservicio de ventas**
Endpoint: `POST /api/ventas`.

<img width="790" height="419" alt="image" src="https://github.com/user-attachments/assets/2662db16-f86e-4fe6-b992-c609f0491d37" />


Se verificó que las instacias de los microservicios estuvieran funcionando correctamente:

<img width="1281" height="507" alt="image" src="https://github.com/user-attachments/assets/7b8ddf01-1b8e-4967-a26e-21b4c394b5f4" />

Luego, se capturaron los logs del microservicio de ventas para el análisis. Esto se hizo usando kubectl:

<img width="1044" height="52" alt="image" src="https://github.com/user-attachments/assets/b6898ac6-24d8-4d62-b600-fee69c16bf41" />

## Análisis de resultados
A continuación, se muestran los principales resultados de la prueba en JMeter:  

<img width="953" height="294" alt="image" src="https://github.com/user-attachments/assets/e9bba98a-9b8d-4bb3-b340-2a26b029e293" />

se evidencia que todas las solicitudes fueron procesadas correctamente. 

| Métrica JMeter | Valor |
|----------------|-------|
| Latencia promedio | ~200 ms |
| Solicitudes por minuto | ~27.4 req/m |
| Error %   | ~0% |

Sin embargo, esto no responde a nuestra métrica de sync de escritura a consulta < 300ms. Para esto, se deben analizar los logs del microservicio. Los logs de una solicitud tiene la siguiente forma:

```log
INFO:src.api.ventas:[METRICS-START] Crear pedido - Timestamp: 2025-09-20T04:28:10.331406 - Request #44
INFO:src.api.ventas:[METRICS-VALIDATION] Validación y mapeo pedido - Latencia: 0.21ms - Cliente: 987e6543-e21b-43d2-a654-426614174999
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-START] Crear pedido comando - Timestamp: 2025-09-20T04:28:10.333537 - Cliente: 987e6543-e21b-43d2-a654-426614174999
INFO:modulos.ventas.infraestructura.cliente_productos:✅ Producto 4e583921-e8f6-440e-84e6-e929362cd9b2 obtenido: Dolex 500g
Fabricando pedido:  PedidoDTO(cliente_id=UUID('987e6543-e21b-43d2-a654-426614174999'), fecha_pedido=datetime.datetime(2024, 1, 15, 16, 45), estado=<EstadoPedido.PENDIENTE: 'PENDIENTE'>, items=[ItemDTO(producto_id=UUID('4e583921-e8f6-440e-84e6-e929362cd9b2'), cantidad=50, precio=3000.5, total=150025.0)], total=150025.0, id=None)
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-PRODUCTS] Obtención precios productos - Latencia: 29.53ms - Items: 1
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-CALCULATION] Cálculo total pedido - Latencia: 0.02ms - Total: 150025.0
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-DTO] Creación DTO y entidad - Latencia: 0.28ms
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-PERSISTENCE] Persistencia comando - Latencia: 20.88ms
📡 Despachador: Recibido evento PedidoCreado con ID: bc6cbdf2-1e62-459c-a61d-82b9446bb8a9
📋 Despachador: Datos del evento: {'id': 'bc6cbdf2-1e62-459c-a61d-82b9446bb8a9', 'fecha_evento': '2025-09-20T04:28:10.385527', 'version': 1, 'tipo_evento': 'PedidoCreado', 'datos': {'pedido_id': '4b866f3d-8e72-4833-8419-5a4950697761', 'cliente_id': '987e6543-e21b-43d2-a654-426614174999', 'fecha_pedido': '2024-01-15T16:45:00', 'estado': 'PENDIENTE', 'items_info': [{'producto_id': '4e583921-e8f6-440e-84e6-e929362cd9b2', 'cantidad': 50, 'precio': 3000.5, 'total': 150025.0}], 'total': 150025.0}}
🔄 Despachador: Publicando a 1 publicadores externos
📤 Despachador: Enviando a publicador: PublicadorPubSub
PubSub: Iniciando publicación de evento PedidoCreado
🔧 PubSub: Publicador disponible, procediendo con la publicación
ℹ️ PubSub: Topics ya existen, continuando...
📡 PubSub: Topic seleccionado: pedidos-creados -> projects/desarrolloswcloud/topics/pedidos-creados
📦 PubSub: Evento serializado, tamaño: 462 bytes
📤 PubSub: Enviando mensaje a Pub/Sub...
✅ PubSub: Evento PedidoCreado publicado con ID: 16049003323008024
📋 PubSub: Datos del evento: {'id': 'bc6cbdf2-1e62-459c-a61d-82b9446bb8a9', 'fecha_evento': '2025-09-20T04:28:10.385527', 'version': 1, 'tipo_evento': 'PedidoCreado', 'datos': {'pedido_id': '4b866f3d-8e72-4833-8419-5a4950697761', 'cliente_id': '987e6543-e21b-43d2-a654-426614174999', 'fecha_pedido': '2024-01-15T16:45:00', 'estado': 'PENDIENTE', 'items_info': [{'producto_id': '4e583921-e8f6-440e-84e6-e929362cd9b2', 'cantidad': 50, 'precio': 3000.5, 'total': 150025.0}], 'total': 150025.0}}
INFO:seedwork.infraestructura.pubsub:✅ Evento PedidoCreado publicado con ID: 16049003323008024
INFO:seedwork.infraestructura.pubsub:📋 Datos del evento: {'id': 'bc6cbdf2-1e62-459c-a61d-82b9446bb8a9', 'fecha_evento': '2025-09-20T04:28:10.385527', 'version': 1, 'tipo_evento': 'PedidoCreado', 'datos': {'pedido_id': '4b866f3d-8e72-4833-8419-5a4950697761', 'cliente_id': '987e6543-e21b-43d2-a654-426614174999', 'fecha_pedido': '2024-01-15T16:45:00', 'estado': 'PENDIENTE', 'items_info': [{'producto_id': '4e583921-e8f6-440e-84e6-e929362cd9b2', 'cantidad': 50, 'precio': 3000.5, 'total': 150025.0}], 'total': 150025.0}}
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-EVENT] Disparo evento creación - Latencia: 78.16ms
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-END] Crear pedido comando - Latencia total: 130.47ms - Cliente: 987e6543-e21b-43d2-a654-426614174999
INFO:src.api.ventas:[METRICS-END] Crear pedido - Latencia total: 132.36ms - Cliente: 987e6543-e21b-43d2-a654-426614174999 - Items: 1
🏠 Despachador: Buscando manejadores locales para PedidoCreado
⚠️ Despachador: No hay manejadores registrados para PedidoCreado

``` 

Para sacar los tiempos de cada log, se desarrolló un script para obtener los tiempos de respuesta de la capa de persistencia de cada solicitud:

```py
import re
import json

# Regex
start_pattern = re.compile(r"Request\s+#(\d+)")
persistence_pattern = re.compile(r"\[METRICS-PERSISTENCE\].*Latencia:\s+([\d.]+)ms")

# Resultados
results = {}
current_request = None

with open("logs_ventas.log", "r") as logfile:
    for line in logfile:
        # Detectar inicio de request
        start_match = start_pattern.search(line)
        if start_match:
            current_request = start_match.group(1)
            results[current_request] = None  # aún no tenemos latencia

        # Detectar latencia de persistencia
        if current_request:
            persistence_match = persistence_pattern.search(line)
            if persistence_match:
                results[current_request] = float(persistence_match.group(1))

# Calcular estadísticas
latencies = [lat for lat in results.values() if lat is not None]
if latencies:
    stats = {
        "total_solicitudes":len(latencies) ,
        "promedio_event_ms": sum(latencies) / len(latencies),
        "min_event_ms": min(latencies),
        "max_event_ms": max(latencies)
    }

    # Guardar en JSON
    with open("estadisticas_c.json", "w") as jsonfile:
        json.dump(stats, jsonfile, indent=4)

    print("✅ Archivo generado: estadisticas_c.json")
else:
    print("⚠️ No se encontraron latencias en los logs")
```

Al ejecutar el script de análisis, se obtienen los siguientes resultados:

```json
{
    "total_solicitudes": 100,
    "promedio_event_ms": 41.0674,
    "min_event_ms": 9.36,
    "max_event_ms": 179.25
}
```
Donde se evidencia que el tiempo promedio de la sincronización es de 41ms, y el tiempo máximo es de 179ms.


## Impacto arquitectura y conclusiones
Este escenario afecta principalmente al **microservicio de Ventas**, en su **Command side** (creación de pedidos).  
Al tener un **patrón CQRS**, el flujo de “crear pedido” involucra:  
1. **API de Ventas – Command** recibe la orden.  
2. **Repositorio de comandos + PostgreSQL (escritura)** registra el pedido.  
3. **Eventos de confirmación** se propagan vía Pub/Sub para actualizar la base de consultas.  

Bajo carga normal, se evidenció que los tiempos de sincronización de la base de datos son los adecuados, ya que están por debajo de 300ms.

**Conclusión:** El sistema mostró **comportamiento normal y tiempos de sincronización adecuados** en condiciones de carga normal, con latencias inferiores a 200ms, las cuales son aceptables ya que el umbral objetivo de 300ms. Esto indica que el la replicación de la base de datos es funciona adecuandamente para realizar la sincronización de los datos cuando el sistema opera en carga normal. 


# Escenario D – Procesamiento de eventos Pub/Sub
## Evidencias de experimentación

Si hizo la misma configuración del [Escenario C](#escenario-c--latencia-cqrs-sincronización).

## Análisis de resultados
A continuación, se muestran los principales resultados de la prueba en JMeter:  

<img width="953" height="294" alt="image" src="https://github.com/user-attachments/assets/e9bba98a-9b8d-4bb3-b340-2a26b029e293" />

se evidencia que todas las solicitudes fueron procesadas correctamente. 

| Métrica JMeter | Valor |
|----------------|-------|
| Latencia promedio | ~200 ms |
| Solicitudes por minuto | ~27.4 req/m |
| Error %   | ~0% |
 
Sin embargo, esto no responde a nuestra métrica de sync de tiempo de consumo < 500ms. Para esto, se deben analizar los logs del microservicio. Los logs de una solicitud tiene la siguiente forma:

```log
INFO:src.api.ventas:[METRICS-START] Crear pedido - Timestamp: 2025-09-20T04:28:10.331406 - Request #44
INFO:src.api.ventas:[METRICS-VALIDATION] Validación y mapeo pedido - Latencia: 0.21ms - Cliente: 987e6543-e21b-43d2-a654-426614174999
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-START] Crear pedido comando - Timestamp: 2025-09-20T04:28:10.333537 - Cliente: 987e6543-e21b-43d2-a654-426614174999
INFO:modulos.ventas.infraestructura.cliente_productos:✅ Producto 4e583921-e8f6-440e-84e6-e929362cd9b2 obtenido: Dolex 500g
Fabricando pedido:  PedidoDTO(cliente_id=UUID('987e6543-e21b-43d2-a654-426614174999'), fecha_pedido=datetime.datetime(2024, 1, 15, 16, 45), estado=<EstadoPedido.PENDIENTE: 'PENDIENTE'>, items=[ItemDTO(producto_id=UUID('4e583921-e8f6-440e-84e6-e929362cd9b2'), cantidad=50, precio=3000.5, total=150025.0)], total=150025.0, id=None)
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-PRODUCTS] Obtención precios productos - Latencia: 29.53ms - Items: 1
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-CALCULATION] Cálculo total pedido - Latencia: 0.02ms - Total: 150025.0
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-DTO] Creación DTO y entidad - Latencia: 0.28ms
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-PERSISTENCE] Persistencia comando - Latencia: 20.88ms
📡 Despachador: Recibido evento PedidoCreado con ID: bc6cbdf2-1e62-459c-a61d-82b9446bb8a9
📋 Despachador: Datos del evento: {'id': 'bc6cbdf2-1e62-459c-a61d-82b9446bb8a9', 'fecha_evento': '2025-09-20T04:28:10.385527', 'version': 1, 'tipo_evento': 'PedidoCreado', 'datos': {'pedido_id': '4b866f3d-8e72-4833-8419-5a4950697761', 'cliente_id': '987e6543-e21b-43d2-a654-426614174999', 'fecha_pedido': '2024-01-15T16:45:00', 'estado': 'PENDIENTE', 'items_info': [{'producto_id': '4e583921-e8f6-440e-84e6-e929362cd9b2', 'cantidad': 50, 'precio': 3000.5, 'total': 150025.0}], 'total': 150025.0}}
🔄 Despachador: Publicando a 1 publicadores externos
📤 Despachador: Enviando a publicador: PublicadorPubSub
PubSub: Iniciando publicación de evento PedidoCreado
🔧 PubSub: Publicador disponible, procediendo con la publicación
ℹ️ PubSub: Topics ya existen, continuando...
📡 PubSub: Topic seleccionado: pedidos-creados -> projects/desarrolloswcloud/topics/pedidos-creados
📦 PubSub: Evento serializado, tamaño: 462 bytes
📤 PubSub: Enviando mensaje a Pub/Sub...
✅ PubSub: Evento PedidoCreado publicado con ID: 16049003323008024
📋 PubSub: Datos del evento: {'id': 'bc6cbdf2-1e62-459c-a61d-82b9446bb8a9', 'fecha_evento': '2025-09-20T04:28:10.385527', 'version': 1, 'tipo_evento': 'PedidoCreado', 'datos': {'pedido_id': '4b866f3d-8e72-4833-8419-5a4950697761', 'cliente_id': '987e6543-e21b-43d2-a654-426614174999', 'fecha_pedido': '2024-01-15T16:45:00', 'estado': 'PENDIENTE', 'items_info': [{'producto_id': '4e583921-e8f6-440e-84e6-e929362cd9b2', 'cantidad': 50, 'precio': 3000.5, 'total': 150025.0}], 'total': 150025.0}}
INFO:seedwork.infraestructura.pubsub:✅ Evento PedidoCreado publicado con ID: 16049003323008024
INFO:seedwork.infraestructura.pubsub:📋 Datos del evento: {'id': 'bc6cbdf2-1e62-459c-a61d-82b9446bb8a9', 'fecha_evento': '2025-09-20T04:28:10.385527', 'version': 1, 'tipo_evento': 'PedidoCreado', 'datos': {'pedido_id': '4b866f3d-8e72-4833-8419-5a4950697761', 'cliente_id': '987e6543-e21b-43d2-a654-426614174999', 'fecha_pedido': '2024-01-15T16:45:00', 'estado': 'PENDIENTE', 'items_info': [{'producto_id': '4e583921-e8f6-440e-84e6-e929362cd9b2', 'cantidad': 50, 'precio': 3000.5, 'total': 150025.0}], 'total': 150025.0}}
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-EVENT] Disparo evento creación - Latencia: 78.16ms
INFO:modulos.ventas.aplicacion.comandos.crear_pedido:[METRICS-END] Crear pedido comando - Latencia total: 130.47ms - Cliente: 987e6543-e21b-43d2-a654-426614174999
INFO:src.api.ventas:[METRICS-END] Crear pedido - Latencia total: 132.36ms - Cliente: 987e6543-e21b-43d2-a654-426614174999 - Items: 1
🏠 Despachador: Buscando manejadores locales para PedidoCreado
⚠️ Despachador: No hay manejadores registrados para PedidoCreado

``` 

Para sacar los tiempos de cada log, se desarrolló un script para obtener los tiempos de respuesta de la capa de persistencia de cada solicitud:

```py
import re
import json

# Regex
start_pattern = re.compile(r"Request\s+#(\d+)")
persistence_pattern = re.compile(r"\[METRICS-PERSISTENCE\].*Latencia:\s+([\d.]+)ms")

# Resultados
results = {}
current_request = None

with open("logs_ventas.log", "r") as logfile:
    for line in logfile:
        # Detectar inicio de request
        start_match = start_pattern.search(line)
        if start_match:
            current_request = start_match.group(1)
            results[current_request] = None  # aún no tenemos latencia

        # Detectar latencia de persistencia
        if current_request:
            persistence_match = persistence_pattern.search(line)
            if persistence_match:
                results[current_request] = float(persistence_match.group(1))

# Calcular estadísticas
latencies = [lat for lat in results.values() if lat is not None]
if latencies:
    stats = {
        "total_solicitudes":len(latencies) ,
        "promedio_event_ms": sum(latencies) / len(latencies),
        "min_event_ms": min(latencies),
        "max_event_ms": max(latencies)
    }

    # Guardar en JSON
    with open("estadisticas_c.json", "w") as jsonfile:
        json.dump(stats, jsonfile, indent=4)

    print("✅ Archivo generado: estadisticas_c.json")
else:
    print("⚠️ No se encontraron latencias en los logs")
```

Al ejecutar el script de análisis, se obtienen los siguientes resultados:

```json
{
    "total_solicitudes": 100,
    "promedio_event_ms": 41.0674,
    "min_event_ms": 9.36,
    "max_event_ms": 179.25
}
```
Donde se evidencia que el tiempo promedio de la sincronización es de 41ms, y el tiempo máximo es de 179ms.


## Impacto arquitectura y conclusiones
Este escenario afecta principalmente al **microservicio de Ventas**, en su **Command side** (creación de pedidos).  
Al tener un **patrón CQRS**, el flujo de “crear pedido” involucra:  
1. **API de Ventas – Command** recibe la orden.  
2. **Repositorio de comandos + PostgreSQL (escritura)** registra el pedido.  
3. **Eventos de confirmación** se propagan vía Pub/Sub para actualizar la base de consultas.  

Bajo carga normal, se evidenció que los tiempos de sincronización de la base de datos son los adecuados, ya que están por debajo de 300ms.

**Conclusión:** El sistema mostró **comportamiento normal y tiempos de sincronización adecuados** en condiciones de carga normal, con latencias inferiores a 200ms, las cuales son aceptables ya que el umbral objetivo de 300ms. Esto indica que el la replicación de la base de datos es funciona adecuandamente para realizar la sincronización de los datos cuando el sistema opera en carga normal. 

