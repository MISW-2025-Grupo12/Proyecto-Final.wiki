# Preparación de Pruebas
Definir cómo se medirán las métricas de evaluación para validar los atributos de calidad (latencia, disponibilidad, throughput).

## Herramientas
- **JMeter**: generación de carga concurrente y validación de throughput.  
- **Cloud Monitoring / Logging / Trace (GCP)**: observabilidad, trazas distribuidas y métricas p95.  
- **Logs con timestamps (Flask)**: registro detallado de tiempos de operación.  
- **Cloud SQL + Cloud Pub/Sub**: almacenamiento y mensajería en la nube para pruebas de CQRS.  

## Escenarios de pruebas
- **Escenario A – Creación de pedido**  
  - Carga ≥100 req/min  
  - Latencia p95 < 3s  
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


# Evidencias de experimentación



# Análisis de resultados