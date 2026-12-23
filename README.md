# Tactical Messaging Lab

Laboratorio personal de ingeniería de software para aprender, desde los fundamentos, cómo diseñar, medir y evolucionar sistemas de mensajería distribuidos que deben tolerar fallos.

## 1. Propósito

Construiremos una plataforma ficticia de coordinación de nodos de apoyo, inspirada en los entornos de defensa. El primer caso de uso es la recepción de informes de estado de equipos; posteriormente se podrán incorporar comunicaciones, mantenimiento y logística.

Todos los datos, equipos y escenarios serán ficticios. El propósito es estudiar fundamentos de arquitectura, mensajería y fiabilidad, no construir un sistema operativo real.

El proyecto empieza con una aplicación Java local y síncrona. Cada evolución introduce un problema nuevo, una solución que se puede estudiar y un experimento para evaluar sus consecuencias.

El objetivo no es llegar rápidamente a Kafka: es entender por qué necesitamos un broker y qué responsabilidad conserva nuestra aplicación incluso cuando lo utilizamos.

## 2. Punto de partida y metodología

Se presuponen conocimientos generales de programación Java, pero no conocimientos previos de:

- Concurrencia y sincronización.
- Funcionamiento interno de la JVM.
- Benchmarking.
- Comunicaciones entre procesos.
- Sistemas distribuidos.
- Semánticas de mensajería y brokers.

Java moderno se introducirá mediante ejemplos pequeños y necesidades concretas. Cuando aparezca un concepto nuevo, se explicará primero su finalidad, se propondrá un ejercicio independiente si es necesario y después se aplicará al laboratorio.

### Aprendizaje por iteraciones

Cada hito se dividirá, en lo posible, en microejercicios de 30–60 minutos. No hay un calendario obligatorio. Si un concepto requiere más tiempo, se divide el trabajo en pasos adicionales.

1. Leer el enunciado e identificar los conocimientos necesarios.
2. Estudiar los fundamentos y consultar documentación.
3. Diseñar y escribir las pruebas.
4. Implementar la solución personalmente.
5. Refactorizar manteniendo las pruebas correctas.
6. Ejecutar el benchmark y los experimentos que procedan.
7. Documentar resultados y decisiones.
8. Someter la solución a una revisión exigente, corregirla y responder preguntas técnicas.
9. Cerrar el hito y continuar con el siguiente.

### Uso de IA

Este proyecto tiene como objetivo adquirir dominio práctico, no delegar el desarrollo.

- No utilizar IA para producir, completar ni corregir el código durante la implementación.
- Se permite consultar documentación oficial, libros, apuntes, ejemplos independientes y materiales formativos.
- La IA puede explicar conceptos, preparar enunciados, sugerir casos de prueba y revisar el código posteriormente.
- La ayuda ordinaria consiste en pistas y orientación, no en una arquitectura de clases prescrita ni en una solución lista para copiar.
- Diseños y pautas más detallados solo se proporcionarán si el autor los solicita.
- En la revisión se identificarán los defectos y se explicará por qué importan. Las correcciones las realizará el autor.
- Si se consulta una solución externa para desbloquearse, se anotará qué concepto no se dominaba y se practicará después de forma independiente.

## 3. Estrategia: construir antes de abstraer

Cuando tenga sentido didáctico, primero resolveremos un problema mediante una implementación elemental y después con una herramienta estándar.

Ejemplos:

- Procesamiento directo → cola elemental → cola concurrente propia → cola del JDK.
- Medición manual → metodología de medición mejorada → herramientas especializadas.
- Comunicación entre procesos → persistencia y garantías de entrega → broker.
- Cliente de Kafka → Spring Kafka → Spring Cloud Stream.

No construiremos una implementación artesanal completa de cada tecnología. Nos detendremos cuando entendamos qué problema resuelve la abstracción, qué invariantes protege y qué coste introduce.

## 4. Entorno inicial

| Decisión inicial | Elección |
|---|---|
| Lenguaje | Java 21 |
| Construcción | Maven |
| Pruebas | JUnit 5 (Jupiter) |
| Desarrollo | IntelliJ IDEA o editor equivalente; WSL2 como entorno de ejecución recomendado |
| Control de versiones | Git |
| Medición H00 | Implementación propia, sin JMH |
| Dependencias H00 | JUnit 5 para pruebas; ninguna dependencia de runtime externa |

El autor creará el proyecto Maven, elegirá las versiones compatibles y escribirá todo el código. Debe conservarse la versión exacta de Java, Maven y las dependencias para reproducir los experimentos.

No se incorporarán Spring, Kafka, Docker, bases de datos, conexiones de red ni concurrencia hasta que los ejercicios los requieran.

## 5. Documentación del repositorio

Estructura prevista (los directorios sin contenido se crearán cuando sean necesarios):

```text
tactical-messaging-lab/
├── README.md
├── pom.xml
├── src/
│   ├── main/java/
│   └── test/java/
├── docs/
│   ├── roadmap.md
│   ├── exercises/
│   │   └── H00.md
│   └── results/
│       └── H00.md
└── benchmarks/           # Solo si resulta útil separar scripts o datos
```

- [Roadmap](docs/roadmap.md): itinerario previsto de aprendizaje; se ajustará según los resultados.
- [H00 — Procesamiento síncrono](docs/exercises/H00.md): primer ejercicio.
- `docs/results/`: decisiones, mediciones, configuración del entorno y conclusiones de cada hito.

## 6. Versionado

- `main`: contiene la documentación general y puede contener una versión estable si se decide mantenerla.
- `h00-synchronous`: primera implementación y línea base.
- Cada nueva rama acumulativa partirá del hito anterior terminado, no de una versión arbitraria de `main`.
- Una alternativa destinada a comparar dos técnicas partirá de la misma base que su alternativa, siempre que sea posible.
- Al cerrar un hito se creará una etiqueta Git que identifique el commit exacto medido (por ejemplo, `h00-complete`).
- Cada resultado indicará rama, commit o etiqueta, configuración y carga de trabajo.

No reescribir los resultados antiguos para mejorar su apariencia. Si cambiamos la metodología, documentaremos el cambio y volveremos a medir las versiones necesarias.

## 7. TDD: regla de trabajo

Seguiremos el ciclo **Red → Green → Refactor**.

1. **Red:** escribir una prueba pequeña que falle por la ausencia del comportamiento esperado.
2. **Green:** implementar lo mínimo necesario para que pase.
3. **Refactor:** mejorar el diseño sin cambiar ese comportamiento; ejecutar todas las pruebas de nuevo.

La prueba debe describir un comportamiento observable. Los requisitos y sus casos límite se deciden antes de escribir la funcionalidad correspondiente.

Una prueba del benchmark no debe exigir tiempos mínimos o máximos arbitrarios: los resultados de rendimiento dependen del entorno. Las pruebas verifican la corrección del cálculo y del protocolo; los experimentos registran el rendimiento.

## 8. Principios del benchmark

### Qué se mantiene constante

Para una comparación, fijar la carga, los datos de entrada, la lógica de negocio, la definición de finalización, las versiones relevantes y el entorno de ejecución.

Cambiar una dimensión cada vez siempre que sea viable. Si cambian las garantías de entrega o la definición de procesamiento, indicarlo: los resultados pueden no ser directamente comparables.

### Qué observaremos

| Métrica | Incorporación prevista |
|---|---|
| Tiempo total y throughput (mensajes/s) | H00 |
| Latencia y percentiles | Al introducir espera y asincronía |
| CPU, memoria y coste de GC | Cuando necesitemos explicar diferencias o saturación |
| Backlog y capacidad de cola | Al introducir colas |
| Mensajes faltantes y duplicados | Al introducir discontinuidades o reintentos |
| Tiempo de recuperación | Al introducir fallos controlados |

Distinguiremos en adelante entre un mensaje generado, un mensaje aceptado por una capa de transporte y un mensaje cuyo procesamiento de negocio ha concluido. No son estados equivalentes.

En la línea base, un mensaje procesado es un informe que ha recibido un resultado definitivo de validación, sea válido o rechazado por datos inválidos. Rechazar correctamente un informe no es perderlo.

### Cómo comparar

- Calentar la JVM antes de tomar mediciones.
- Repetir y conservar las muestras individuales; evitar conclusiones a partir de una sola ejecución.
- Separar preparación de datos y presentación de resultados de la región medida.
- Mantener la unidad explícita y comprobar los resultados funcionales de cada medición.
- No registrar cada mensaje en consola dentro de la medición.
- No considerar un rendimiento mayor como una mejora si se pierde corrección o cambian las garantías.
- No exigir que todos los evolutivos sean más rápidos: la fiabilidad, la durabilidad y la observabilidad pueden añadir coste.

## 9. Cierre de un hito

Un hito se considera cerrado cuando:

- [ ] Se han completado los microejercicios y requisitos aplicables.
- [ ] Las pruebas se ejecutan y pasan desde Maven.
- [ ] El código y la implementación son propios.
- [ ] Las mediciones se han registrado, incluyendo condiciones de ejecución.
- [ ] Se han documentado limitaciones y decisiones técnicas.
- [ ] El código ha sido revisado y se han corregido los defectos pertinentes.
- [ ] Se pueden explicar las decisiones principales sin recurrir a una respuesta memorizada.
- [ ] Se ha guardado la referencia exacta de Git.

### Revisión técnica

La revisión buscará defectos de corrección, legibilidad, diseño, pruebas, complejidad, rendimiento, manejo de fallos y, cuando proceda, concurrencia y gestión de recursos. También incluirá preguntas de entrevista técnica sobre el código escrito.

Las decisiones pueden ser distintas de las esperadas por el revisor: si cumplen los requisitos, tienen una justificación y las pruebas las respaldan, son candidatas válidas.

## 10. Primer paso

Leer exclusivamente [H00](docs/exercises/H00.md) y comenzar por el primer microejercicio. No diseñar aún para necesidades de transporte, paralelismo, persistencia o brokers.
