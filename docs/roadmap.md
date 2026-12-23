# Roadmap — Tactical Messaging Lab

Este documento es un itinerario de aprendizaje, no un compromiso de implementación detallado. Los enunciados de los hitos futuros se redactarán cuando se hayan comprendido y cerrado los anteriores. Cada hito podrá desglosarse en actividades de 30–60 minutos.

La plataforma representa nodos y equipos ficticios de apoyo y coordinación. Los escenarios se construyen con telemetría y datos sintéticos.

## Etapa I — Fundamentos locales

| Hito | Problema que motiva el cambio | Conceptos y experimentos previstos |
|---|---|---|
| **H00 · Procesamiento síncrono** | No existe todavía una referencia de corrección o rendimiento. | Modelo de mensaje, validación, TDD, medición de duración y throughput. |
| H01 · Cola y desacoplamiento | El productor y el procesamiento están acoplados. | FIFO elemental; productor y consumidor; introducir dos hilos; estudiar visibilidad y sincronización; cola concurrente propia y comparación con una cola del JDK. |
| H02 · Pool de trabajadores | Un único consumidor limita la capacidad. | Ejecución concurrente, pools, estado compartido, coordinación de finalización y escalabilidad con 1, 2, 4 y más trabajadores. |
| H03 · Sobrecarga | Los mensajes llegan más deprisa de lo que se procesan. | Colas acotadas, bloqueo, rechazo explícito, backpressure, diferencia entre latencia y throughput. |

En H01 no se pasará directamente a una cola concurrente artesanal. Primero se estudiarán FIFO, hilos y las garantías necesarias mediante ejercicios pequeños. Una alternativa solo se comparará cuando su comportamiento sea correcto y haya una política de capacidad equivalente.

## Etapa II — Comunicación, persistencia y fallos

| Hito | Problema que motiva el cambio | Conceptos y experimentos previstos |
|---|---|---|
| H04 · Separación en procesos | Productor y consumidor comparten una JVM. | Límites de proceso, serialización, comunicación local entre procesos, medición desde el emisor y errores de conexión. |
| H05 · Durabilidad | Una caída elimina mensajes residentes solo en memoria. | Persistencia elemental, recuperación y coste de las operaciones de almacenamiento. |
| H06 · Semánticas de entrega | Hay incertidumbre sobre qué mensajes llegaron o se procesaron. | Confirmaciones, reintentos, duplicados, idempotencia, distinguir procesamiento de entrega. |
| H07 · Distribución horizontal | Un único proceso limita la capacidad y la disponibilidad. | Distribución por claves, orden por clave, concurrencia entre consumidores; comparar diseños y garantías. |

Los fallos serán simulados en un laboratorio aislado, con datos ficticios. No se conectará el ejercicio a redes, equipos ni sistemas reales de terceros.

## Etapa III — Herramientas profesionales

| Hito | Cambio | Propósito |
|---|---|---|
| H08 · Kafka nativo | Introducir el cliente Java y un broker local. | Relacionar las abstracciones de Kafka con problemas experimentados previamente; estudiar particiones, offsets y grupos. |
| H09 · Spring Kafka | Incorporar una abstracción de integración. | Comprender qué gestiona el framework, qué sigue siendo responsabilidad de la aplicación y sus costes. |
| H10 · Spring Cloud Stream | Incorporar una abstracción de más alto nivel. | Estudiar configuraciones y límites de abstraer el broker en la aplicación. |

Las versiones concretas de estas dependencias se seleccionarán y verificarán en sus hitos, sin anticiparlas ahora.

Las comparaciones entre la implementación artesanal y un broker no serán automáticamente equivalentes: habrá que fijar las garantías, la carga, la configuración, y aclarar si se está midiendo envío, recepción o procesamiento. Algunas alternativas serán ramas independientes.

## Etapa IV — Extensiones opcionales

Cuando se hayan dominado los fundamentos, se podrán estudiar:

- Transactional Outbox, gestión de mensajes fallidos e idempotencia persistente.
- Observabilidad, métricas e investigación de cuellos de botella.
- JMH para microbenchmarks y herramientas de carga para experimentos integrales.
- Hilos virtuales y comparación con hilos tradicionales bajo distintas cargas.
- Comparación con otro broker, por ejemplo RabbitMQ, cuando se entiendan las diferencias de semántica.
- Recuperación, sobrecarga y comportamiento bajo recursos limitados en escenarios sintéticos.

## Regla de transición

Antes de avanzar, responder:

1. ¿Qué limitación tiene la versión anterior?
2. ¿Qué propiedad promete resolver el nuevo diseño?
3. ¿Cómo demostraremos que esa propiedad se cumple?
4. ¿Qué medimos y qué mantenemos fijo?
5. ¿Qué nuevas limitaciones y costes introdujimos?

Si no podemos responder, dedicaremos un microejercicio adicional de fundamentos al concepto.

**Hito actual:** [H00 — Procesamiento síncrono](exercises/H00.md).
