# S1 - Introducción a IoT y Contextualización: definición, evolución histórica, aplicaciones y tendencias actuales

## 1. Introducción

Tiempo: 20 min.

### 1.1 Contexto

Este curso no empieza con un kit de Arduino sobre la mesa. Empieza con una decisión de equipo: qué invención IoT propia van a construir durante 16 semanas, y si esa invención es capaz de postularse al Programa Patenta del INDECOPI. Antes de tocar un sensor (eso ocurre recién en S2), esta sesión sitúa el concepto de Internet de las Cosas, presenta el reto del semestre y abre los primeros artefactos formales del proceso: el acuerdo de titularidad, el compromiso de confidencialidad y el cuaderno de laboratorio fechado.

### 1.2 Índice

1. Definición de IoT.
2. Evolución histórica de IoT.
3. Aplicaciones y tendencias actuales.
4. El reto del semestre: una invención IoT propia.
5. El Programa Patenta del INDECOPI: marco general.

### 1.3 Propósito de aprendizaje

Al concluir la clase, estarás en condiciones de:

- **Explicar** qué es IoT, su evolución y sus aplicaciones actuales, y **conformar** el equipo de trabajo del semestre, dejando iniciados los artefactos formales (titularidad, confidencialidad, cuaderno de laboratorio y modalidad de postulación) que respaldan una eventual postulación al Programa Patenta del INDECOPI.

### 1.4 Producto de sesión

Equipo conformado (dos a tres integrantes), acuerdo de titularidad y compromiso de confidencialidad firmados, cuaderno de laboratorio abierto con su primera entrada fechada, y modalidad de postulación definida.

### 1.5 Metodología

| Fase | Actividades | Orientaciones | Material |
|---|---|---|---|
| Revisión previa individual | Leer el sílabo del curso y la Guía del Proyecto Sello (ver 1.6 y 1.7). | Trabajo individual, antes de clase; llegar con al menos una idea preliminar de sector o problema técnico de interés. | Sílabo IoT U1, Guía del Proyecto Sello. |
| Clase presencial | Presentación del curso, del reto del semestre y del Programa Patenta; conformación de equipos; apertura guiada de los artefactos formales. | Trabajo en equipo, siguiendo al docente paso a paso; consulta inmediata ante dudas sobre titularidad, confidencialidad o modalidad de postulación. | Pasos 3.1 a 3.6 de esta guía. |
| Evaluación formativa | Revisión en clase de la conformación del equipo y del avance de los artefactos formales. | La evidencia se completa y sustenta de forma individual, fuera del aula, según los criterios mínimos de la sección 4.2. | Plantilla de evidencia individual (4.1), rúbrica de evaluación (5.4). |

### 1.6 Motivación de la sesión

#### 1.6.1 Caso: la lavadora que nadie patentó

En 2011, una empresa lanzó una lavadora doméstica con sensor de carga y conexión Wi-Fi que enviaba una notificación al celular del usuario cuando el ciclo terminaba. La idea parecía simple: un sensor, un microcontrolador y una app. Nadie en el equipo de desarrollo verificó si esa combinación ya estaba descrita en una base de patentes, ni llevó un registro fechado de cuándo probaron cada versión del prototipo. Meses después, un competidor con el mismo producto obtuvo la protección legal primero, y la empresa original no pudo demostrar ni la fecha de su propia experimentación ni la novedad de su solución frente al estado de la técnica.

```text
Si tu equipo construye una invención IoT real este semestre,
¿qué evidencia tendrían hoy mismo para demostrar, con fecha cierta,
que la idea y el prototipo son suyos?
```

Preguntas para los estudiantes:

1. ¿Qué diferencia hay entre "tener una buena idea de IoT" y "tener evidencia fechada y verificable de esa idea"?
2. ¿Por qué un cuaderno de laboratorio fechado importa tanto como el prototipo mismo en un proceso de patente?
3. ¿Qué problema podría surgir en un equipo de tres personas si nunca definen por escrito quién es titular de la invención?

### 1.7 Ubicación en el curso

- Unidad: U1 - Fundamentos de Internet de las Cosas.
- Producto de unidad: datalogger basado en sensores de su elección para la obtención de datos y su persistencia en bases de datos, acompañado de un informe analítico con reporte de búsqueda de antecedentes en bases de patentes.
- Producto del curso: Proyecto Sello: prototipo funcional de Internet de las Cosas end-to-end (sensores, comunicación, nube, seguridad e inteligencia de datos), sustentado junto con el documento técnico de patente (memoria descriptiva, pliego de reivindicaciones y dibujos técnicos) exigido por el Programa Patenta del INDECOPI.
- Avance del producto en esta sesión: conformación del equipo, elección preliminar de sector o problema técnico de interés, apertura del cuaderno de laboratorio, firma del acuerdo de titularidad y del compromiso de confidencialidad, y definición de la modalidad de postulación. El datalogger en sí todavía no se construye: eso empieza en S2, con la demostración práctica de kits de desarrollo.

Roadmap del producto de la unidad:

```mermaid
flowchart TB
    S1["S1<br/>Introducción a IoT y<br/>conformación de equipos<br/>HOY"]
    S2["S2<br/>Componentes fundamentales:<br/>sensores, actuadores,<br/>microcontroladores"]
    S3["S3<br/>Arquitectura de referencia<br/>en capas"]
    S4["S4<br/>Protocolos y estándares<br/>de comunicación"]
    S5["S5<br/>Evaluación U1:<br/>datalogger funcional"]

    S1 --> S2 --> S3 --> S4 --> S5

    classDef today fill:#ffe08a,stroke:#9a6b00,stroke-width:2px,color:#111;
    class S1 today;
```

## 2. Explica

Tiempo: 25 min.

### 2.1 Mapa conceptual de la sesión

```mermaid
flowchart TB
    A[Qué es IoT] --> B[Evolución histórica]
    B --> C[Aplicaciones y tendencias]
    C --> D[Reto del semestre:<br/>invención IoT propia]
    D --> E[Programa Patenta<br/>del INDECOPI]
```

Lectura del diagrama: la sesión avanza de lo conceptual (qué es IoT, de dónde viene, dónde se aplica) a lo concreto para el curso (el reto que cada equipo asume) y de ahí al marco institucional que da sentido a los artefactos que se abren hoy (titularidad, confidencialidad, cuaderno de laboratorio, modalidad de postulación).

### 2.2 ¿Qué es IoT?

**Internet de las Cosas (IoT)** es la red de objetos físicos —sensores, actuadores, electrodomésticos, vehículos, maquinaria— equipados con la capacidad de conectarse, recolectar e intercambiar datos a través de internet u otras redes, generalmente sin intervención humana directa en cada transmisión. Un sistema IoT típico combina cuatro elementos: un objeto físico instrumentado con **sensores** (que perciben el entorno) y opcionalmente **actuadores** (que actúan sobre él), un **microcontrolador** que procesa localmente esa señal, una **red de comunicación** que transporta el dato, y una **capa de aplicación** (nube, dashboard, sistema con IA) que lo convierte en información útil.

**Error frecuente:** confundir "IoT" con "tener un sensor conectado a Wi-Fi". Un sistema IoT completo requiere además persistencia de datos, algún grado de procesamiento y un propósito claro para el usuario final; un sensor aislado que solo enciende un LED no es, por sí mismo, una solución IoT.

### 2.3 Evolución histórica de IoT

| Época | Hito | Relevancia |
|---|---|---|
| 1982 | Una máquina expendedora de Coca-Cola en la Universidad Carnegie Mellon se conecta a internet para reportar su inventario. | Se reconoce como uno de los primeros objetos cotidianos conectado a una red. |
| 1999 | Kevin Ashton acuña el término "Internet of Things" en una presentación sobre etiquetas RFID para Procter & Gamble. | Nace formalmente el concepto y su primera aplicación industrial (cadena de suministro). |
| 2008-2009 | El número de dispositivos conectados a internet supera al número de personas en el planeta. | Punto de inflexión citado como el "nacimiento" simbólico de IoT a escala global. |
| 2010s | Masificación de microcontroladores baratos (Arduino, luego ESP8266/ESP32) y de protocolos ligeros (MQTT, CoAP). | IoT deja de ser exclusivo de la industria y llega a makers, hogares y proyectos académicos. |
| 2020s | Convergencia de IoT con edge computing, 5G e inteligencia artificial (IA embebida, visión por computadora en el borde). | El dato ya no solo se envía a la nube: se procesa cada vez más cerca del sensor. Es el punto donde arranca este curso. |

### 2.4 Aplicaciones y tendencias actuales

| Sector | Aplicación típica |
|---|---|
| Agricultura de precisión | Sensores de humedad de suelo y clima para riego automatizado. |
| Salud | Dispositivos vestibles (wearables) que monitorean signos vitales en tiempo real. |
| Industria (IIoT) | Mantenimiento predictivo de maquinaria mediante sensores de vibración y temperatura. |
| Ciudades inteligentes | Sensores de tráfico, calidad de aire y alumbrado público conectado. |
| Hogar inteligente | Control remoto de electrodomésticos, seguridad y consumo energético. |
| Logística | Trazabilidad de carga mediante GPS y sensores de condición (temperatura, humedad, golpes). |

Tendencias que marcan el semestre: edge computing (procesar en el dispositivo en vez de enviar todo a la nube), integración de IA embebida para interpretar datos localmente, y protocolos de bajo consumo (LoRaWAN, NB-IoT) para sensores que operan meses con batería. Estas tres tendencias son justamente los ejes de las Unidades 2 y 3 del curso.

### 2.5 El reto del semestre: una invención IoT propia

Este curso no se evalúa con un proyecto de práctica desconectado de la realidad: cada equipo de dos a tres integrantes diseña, construye y documenta **una invención IoT propia**, con un problema técnico real detrás, que es postulable al Programa Patenta del INDECOPI. "Postulable" no significa que la postulación sea opcional como ejercicio de aula: es el eje que organiza el curso completo, desde el datalogger de la Unidad 1 hasta el documento técnico de patente finalizado en la Unidad 3 (ver Guía del Proyecto Sello, `docs/proyecto-sello/index.md`).

**Error frecuente:** pensar que "inventar algo con IoT" significa copiar un proyecto tutorial de internet y cambiarle el nombre. Una invención postulable requiere delimitar un problema técnico real y verificar que no esté ya resuelto de la misma forma en el estado de la técnica (eso se trabaja recién en S2 y S3, con la búsqueda en bases de patentes); hoy solo se elige, en equipo, un sector o problema de interés preliminar.

### 2.6 El Programa Patenta del INDECOPI: marco general

El **Programa Patenta** es la iniciativa de la Dirección de Invenciones y Nuevas Tecnologías del INDECOPI para acompañar a inventores peruanos, incluidos estudiantes universitarios, en el proceso de proteger legalmente una invención mediante una patente. Tres condiciones de participación son relevantes desde hoy mismo:

- El programa exige contar con prototipo, modelo computarizado, planos detallados o experimentación realizada; el producto de la Unidad 1 (el datalogger funcional) es, precisamente, esa evidencia.
- Solo se evalúan las cien primeras postulaciones válidas de cada convocatoria: por eso la modalidad de postulación del equipo se decide desde la primera sesión, y no se improvisa cerca de la fecha límite.
- Se admite un máximo de tres invenciones por persona natural y de cinco por persona jurídica, lo que condiciona si el equipo postula como personas naturales (los propios integrantes como coinventores) o a través de una persona jurídica (por ejemplo, la universidad).

## 3. Aplica: actividad práctica guiada

Tiempo: 2h.

Hoja de ruta de la sesión práctica:

- **3.1** Presentación del curso, del sílabo y de la Guía del Proyecto Sello.
- **3.2** Presentación del reto del semestre y del Programa Patenta.
- **3.3** Conformación de equipos de dos a tres integrantes.
- **3.4** Lluvia de ideas inicial: sectores y problemas técnicos candidatos.
- **3.5** Apertura guiada del cuaderno de laboratorio y de la modalidad de postulación.
- **3.6** Redacción conjunta del acuerdo de titularidad y del compromiso de confidencialidad.

### 3.1 Presentación del curso, del sílabo y de la Guía del Proyecto Sello

**Producto del paso:** mapa mental individual del curso (unidades, productos y evaluación).

El docente recorre las tres unidades del sílabo (Fundamentos, Tecnologías y Servicios, Aplicaciones y Seguridad), la ponderación de la evaluación y la Guía del Proyecto Sello. Cada estudiante identifica, por escrito, qué producto se entrega al cierre de cada unidad y en qué fecha.

### 3.2 Presentación del reto del semestre y del Programa Patenta

**Producto del paso:** síntesis individual del reto (en no más de cinco líneas).

El docente explica que el proyecto del semestre no es un ejercicio simulado: es una invención IoT real, con un problema técnico real, que se postula al Programa Patenta del INDECOPI. Se presentan las condiciones de participación (evidencia de experimentación, límite de cien postulaciones válidas por convocatoria, máximo de invenciones por titular) y el cronograma general de etapas (postulación, evaluación, comunicación de resultados, asesorías) que el curso sigue de cerca en las unidades siguientes.

### 3.3 Conformación de equipos de dos a tres integrantes

**Producto del paso:** lista de equipos con integrantes confirmados.

Los estudiantes se agrupan en equipos de dos o tres integrantes. Cada equipo registra: nombres completos, correos institucionales y un primer acuerdo verbal sobre cómo se repartirán las tareas del semestre (ese acuerdo se formaliza por escrito en 3.6).

### 3.4 Lluvia de ideas inicial: sectores y problemas técnicos candidatos

**Producto del paso:** lista preliminar de dos a tres sectores o problemas técnicos de interés del equipo.

Cada equipo discute, sin comprometerse todavía, en qué sector le interesaría intervenir (agricultura, salud, hogar, industria, ciudades, logística u otro) y qué problema concreto observan en ese sector. Esta lista es deliberadamente preliminar: la elección de tres ideas candidatas con su problema técnico asociado, respaldadas con búsqueda en bases de patentes, se formaliza recién en S2.

### 3.5 Apertura guiada del cuaderno de laboratorio y de la modalidad de postulación

**Producto del paso:** cuaderno de laboratorio abierto con su primera entrada fechada, y modalidad de postulación elegida.

El docente explica qué es un **cuaderno de laboratorio fechado**: un registro cronológico, con fecha en cada entrada, de las ideas, pruebas, decisiones y resultados del equipo a lo largo del semestre. Sirve como evidencia de la fecha real en que se concibió y experimentó la invención, y respalda, más adelante, el reporte de experimentación que exige el Programa Patenta. Puede ser un cuaderno físico foliado o un documento digital con control de versiones y fecha verificable (por ejemplo, un archivo en el repositorio del equipo con historial de commits fechados); lo esencial es que las entradas no se puedan reescribir sin dejar rastro.

Cada equipo abre su cuaderno con una primera entrada fechada que incluye: integrantes, fecha de conformación del equipo, y la lista preliminar de sectores o problemas técnicos de 3.4.

En paralelo, el equipo decide su **modalidad de postulación**: como personas naturales (cada integrante figura como coinventor, con un máximo de tres invenciones por persona natural en la convocatoria) o a través de una persona jurídica (la universidad, con un máximo de cinco invenciones). Esta decisión se registra en el cuaderno de laboratorio y no se cambia sin justificación documentada.

### 3.6 Redacción conjunta del acuerdo de titularidad y del compromiso de confidencialidad

**Producto del paso:** acuerdo de titularidad y compromiso de confidencialidad firmados por todos los integrantes.

El docente entrega la plantilla de dos documentos que el equipo completa y firma antes de iniciar cualquier desarrollo:

- **Acuerdo de titularidad:** establece por escrito quiénes son los titulares de la futura invención, en qué proporción (por ejemplo, partes iguales entre los integrantes) y qué ocurre si un integrante se retira del equipo o del curso. Evita disputas posteriores sobre a quién pertenece la invención que el equipo construya.
- **Compromiso de confidencialidad:** obliga a los integrantes (y, cuando corresponda, a terceros que conozcan detalles del proyecto) a no divulgar públicamente los elementos técnicos de la invención antes de la postulación. Es relevante porque la divulgación pública previa puede destruir la novedad exigida para obtener una patente.

Ambos documentos se archivan junto con el cuaderno de laboratorio como parte de la evidencia del equipo.

## 4. Crea: actividad autónoma

Tiempo: 2h fuera del aula.

Cada estudiante consolida, de forma individual, la evidencia de lo trabajado en equipo durante la sesión.

### 4.1 Plantilla de evidencia individual

Entrega un PDF con el siguiente nombre:

```text
S01_IOT_Equipo##_ApellidoNombre.pdf
```

#### 4.1.1 Datos del estudiante

- Nombre:
- Equipo:
- Sesión: S01 - Introducción a IoT y Contextualización
- Rol o aporte realizado:
- Link del repositorio del equipo:

#### 4.1.2 Trabajo autónomo realizado

Completa y evidencia estas tareas:

1. Buscar y resumir tres noticias o artículos actuales sobre implementaciones de IoT en distintos sectores (uno por sector, no repetir sector), indicando fuente, fecha y un resumen breve de la aplicación descrita.
2. Adjuntar el acuerdo de titularidad firmado por todos los integrantes del equipo.
3. Adjuntar el compromiso de confidencialidad firmado por todos los integrantes del equipo.
4. Adjuntar evidencia (foto o captura) de la primera entrada fechada del cuaderno de laboratorio del equipo.
5. Registrar la modalidad de postulación definida por el equipo (persona natural o persona jurídica) y una línea que justifique la elección.

#### 4.1.3 Evidencia técnica

Incluye:

- Tres fichas de noticias o artículos sobre IoT, con fuente y resumen.
- Copia del acuerdo de titularidad firmado.
- Copia del compromiso de confidencialidad firmado.
- Captura o foto de la primera entrada fechada del cuaderno de laboratorio.
- Ficha de modalidad de postulación elegida.

#### 4.1.4 Error o hallazgo

Describe al menos un error o hallazgo: qué supuesto tenías sobre IoT o sobre patentes antes de esta sesión, qué información nueva encontraste en las noticias revisadas o en la explicación del Programa Patenta, y qué ajustaste en tu forma de ver el reto del semestre.

#### 4.1.5 Reflexión técnica breve

Responde en 5 a 8 líneas:

```text
¿Por qué un cuaderno de laboratorio fechado y un acuerdo de titularidad
son tan importantes como el prototipo mismo en un proceso de patente?
```

### 4.2 Criterios mínimos de aceptación

La evidencia individual se considera completa si:

- El archivo respeta el nombre solicitado.
- Incluye las tres fichas de noticias, cada una con fuente, fecha y sector distinto.
- Incluye el acuerdo de titularidad y el compromiso de confidencialidad, ambos firmados.
- Incluye evidencia verificable de la primera entrada fechada del cuaderno de laboratorio.
- Registra la modalidad de postulación elegida por el equipo, con su justificación.

## 5. Cierre evaluativo

Tiempo: 20 min.

### 5.1 Resultados esperados

Al finalizar la sesión, el estudiante debe demostrar que:

- Explica qué es IoT, su evolución histórica y sus aplicaciones y tendencias actuales.
- Comprende el reto del semestre: una invención IoT propia, postulable al Programa Patenta del INDECOPI.
- Forma parte de un equipo de dos a tres integrantes con roles iniciales claros.
- Reconoce el propósito del acuerdo de titularidad, el compromiso de confidencialidad, el cuaderno de laboratorio fechado y la modalidad de postulación.

### 5.2 Evidencia del producto de sesión

Cada estudiante entrega un PDF individual siguiendo la plantilla de la sección 4.1.

Nombre del archivo:

```text
S01_IOT_Equipo##_ApellidoNombre.pdf
```

La evidencia debe demostrar:

- Equipo conformado y registrado.
- Tres noticias o artículos de IoT, con sector y fuente identificados.
- Acuerdo de titularidad y compromiso de confidencialidad firmados.
- Primera entrada fechada del cuaderno de laboratorio.
- Modalidad de postulación definida y justificada.

### 5.3 Preguntas de defensa y reflexión

1. ¿Qué distingue a IoT de "tener un sensor conectado a internet"?
2. ¿Qué sector o problema técnico le interesa a tu equipo, y por qué?
3. ¿Qué pasaría si tu equipo no hubiera firmado el acuerdo de titularidad antes de empezar a construir el prototipo?
4. ¿Por qué el Programa Patenta exige evidencia de experimentación, y qué rol cumple el cuaderno de laboratorio en eso?

### 5.4 Rúbrica de evaluación

| Dimensión | Peso | 3 - Logro destacado | 2 - Logro | 1 - Proceso | 0 - Inicio | Puntuación obtenida |
|---|---:|---|---|---|---|---:|
| 1. Comprensión de IoT | 2 | Explica con claridad definición, evolución y aplicaciones actuales de IoT. | Explica correctamente los conceptos centrales de IoT. | Explicación parcial o con imprecisiones. | No explica los conceptos de IoT. | |
| 2. Equipo y tema preliminar | 2 | Equipo conformado con roles claros y sector/problema preliminar bien argumentado. | Equipo conformado con un sector o problema preliminar identificado. | Equipo conformado sin claridad sobre el tema preliminar. | No conforma equipo ni identifica tema. | |
| 3. Búsqueda de noticias IoT | 2 | Tres noticias de sectores distintos, bien resumidas y con fuente verificable. | Tres noticias con fuente, resumen suficiente. | Noticias incompletas o sin fuente clara. | No presenta noticias. | |
| 4. Artefactos del Programa Patenta | 2 | Acuerdo de titularidad, compromiso de confidencialidad, cuaderno de laboratorio y modalidad de postulación completos y coherentes entre sí. | Presenta los cuatro artefactos, con detalles menores por precisar. | Presenta artefactos incompletos o poco consistentes. | No presenta los artefactos exigidos. | |
| 5. Aporte individual | 1 | Aporte verificable y bien documentado dentro del equipo. | Aporte identificable. | Aporte mencionado de forma general. | Sin aporte individual verificable. | |
| 6. Orden y reflexión | 1 | Evidencia ordenada y reflexión técnica clara sobre titularidad y cuaderno de laboratorio. | Evidencia suficiente y reflexión comprensible. | Evidencia incompleta o reflexión superficial. | Evidencia desordenada o sin reflexión. | |

Puntuación acumulada = suma de (`Peso` * `Puntuación obtenida`) = ____.

Nota final = (`Puntuación acumulada` / 30) * 20 = ____.

Para usar la rúbrica con IA, solicita:

```text
Evalúa el PDF usando la rúbrica de la sesión.
Para cada dimensión selecciona la puntuación obtenida usando la escala Inicio=0, Proceso=1, Logro=2, Logro destacado=3.
Justifica brevemente cada puntuación.
Calcula la puntuación acumulada con la fórmula: suma de (Peso * Puntuación obtenida).
Calcula la nota final sobre 20 con la fórmula: (Puntuación acumulada / 30) * 20.
Indica 2 fortalezas y 2 recomendaciones.
```
