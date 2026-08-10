# Guía del Proyecto Sello de Electivo I - Conectividad de las Cosas

## 1. Propósito

El Proyecto Sello integra las sesiones de **Electivo I - Conectividad de las Cosas** alrededor de un mismo prototipo IoT que evoluciona desde un datalogger inicial hasta un sistema conectado a la nube, seguro y con una capa de inteligencia de datos. En paralelo al desarrollo técnico, cada equipo construye el documento técnico de patente exigido por el Programa Patenta del INDECOPI, de modo que todo elemento reivindicado exista en el prototipo y todo elemento del prototipo aparezca numerado en los dibujos técnicos.

### Competencia o capacidad del proyecto

Al finalizar el Proyecto Sello, el estudiante demuestra que puede diseñar, implementar y defender una solución IoT end-to-end, integrando sensores, actuadores, protocolos de comunicación, servicios en la nube, seguridad e inteligencia de datos, y sustentando su coherencia técnica mediante un documento de patente basado en el mismo prototipo.

### Competencias relacionadas

| Código | Competencia | Relación con el proyecto |
|---|---|---|
| CE023 | Programación | Evidencia la construcción de un sistema distribuido escalable basado en servicios interoperables (CE0234): dispositivos, protocolos de comunicación y servicios en la nube integrados en un mismo sistema IoT. |
| CE022 | Ingeniería de la Información | Evidencia la ingesta, persistencia y procesamiento de datos de sensores, incluyendo análisis, machine learning o visión por computadora según la invención. |
| CE024 | Calidad de Software | Evidencia la seguridad del dispositivo y la comunicación, la validación experimental del prototipo, la documentación técnica y la sustentación integral. |

Fuente oficial de los códigos: [Transcripción de evidencias por competencia — Ingeniería de Software](https://upeuoficial.github.io/planb/transcripcion/#c-area-de-ingenieria-de-software).

```text
Problema técnico -> Prototipo IoT -> Comunicación -> Nube -> Seguridad -> Inteligencia de datos -> Documento de patente -> Sustentación
```

## 2. El Proyecto

Durante el semestre desarrollarás un **prototipo funcional de Internet de las Cosas** que resuelve un problema técnico real mediante sensores y actuadores conectados a un microcontrolador, con datos que viajan hacia servicios en la nube para su visualización y análisis.

El proyecto debe integrar una arquitectura IoT por capas (percepción, red, procesamiento y aplicación), protocolos de comunicación, persistencia de datos, seguridad y una capa de inteligencia de datos pertinente a la invención. Además, cada equipo redacta el documento técnico de patente (memoria descriptiva, pliego de reivindicaciones y dibujos técnicos numerados) que describe ese mismo prototipo, siguiendo el marco del Programa Patenta del INDECOPI.

El proyecto debe cumplir estas condiciones:

- Delimitar un problema técnico real y ubicar el espacio de novedad frente al estado de la técnica.
- Integrar sensores y actuadores conectados mediante un microcontrolador (Arduino, ESP32, Raspberry Pi u equivalente).
- Aplicar una arquitectura IoT en capas: percepción, red, procesamiento y aplicación.
- Comunicar los dispositivos mediante al menos un protocolo IoT (MQTT, CoAP o HTTP) y una tecnología inalámbrica justificada.
- Persistir los datos de sensores e integrarlos con una plataforma o servicio en la nube.
- Aplicar medidas de seguridad al dispositivo y a la comunicación.
- Incorporar una capa de inteligencia de datos (análisis, machine learning, procesamiento en tiempo real o visión por computadora) pertinente a la invención.
- Elaborar el documento técnico de patente (memoria descriptiva, pliego de reivindicaciones y dibujos técnicos) coherente con el prototipo físico.
- Ser sustentado técnicamente por todos los integrantes del equipo.

No se considera Proyecto Sello:

- Un montaje de sensores sin arquitectura ni flujo de datos definido.
- Un prototipo sin evidencia física correspondiente a lo reivindicado en el pliego.
- Datos simulados o inventados, sin datalogger ni dataset propio.
- Comunicación o integración con la nube sin medidas de seguridad mínimas.
- Una memoria descriptiva copiada, genérica o sin relación con el prototipo construido.
- Un proyecto que el equipo no pueda defender técnicamente ni correlacionar con sus propios dibujos técnicos.

## 3. Evolución del Proyecto

| Unidad | Temas principales | Evolución del proyecto |
|---|---|---|
| Unidad 1: Fundamentos de Internet de las Cosas | Componentes IoT (sensores, actuadores, microcontroladores), arquitectura en capas, protocolos de comunicación y búsqueda de antecedentes en bases de patentes. | Datalogger funcional con sensor definitivo, dataset propio persistido en base de datos y reporte de búsqueda de antecedentes. |
| Unidad 2: Tecnologías y Servicios en Internet de las Cosas | Tecnologías inalámbricas, plataformas y servicios en la nube, seguridad en IoT y gestión remota de dispositivos. | Red de sensores con visualización web, memoria descriptiva y pliego de reivindicaciones en primera versión, y postulación al Programa Patenta. |
| Unidad 3: Aplicaciones y Seguridad en Internet de las Cosas | Análisis de datos, machine learning, procesamiento en tiempo real, visión por computadora y normativas éticas y legales. | Prototipo IoT completo integrando sensores, comunicación, nube e inteligencia de datos, con el documento técnico de patente finalizado. |

```mermaid
flowchart TB
    A[Problema técnico] --> B[Búsqueda de antecedentes]
    B --> C[Arquitectura IoT en capas]
    C --> D[Sensores y actuadores]
    D --> E[Protocolos de comunicación]
    E --> F[Plataforma en la nube]
    F --> G[Seguridad]
    G --> H[Inteligencia de datos]
    H --> I[Documento técnico de patente]
    I --> J[Sustentación]
```

### Alineamiento por sesiones

Este alineamiento muestra cómo cada bloque de sesiones agrega una capacidad IoT verificable al mismo prototipo, mientras el documento técnico de patente se construye en paralelo.

| Sesiones | Contenido central | Avance del proyecto |
|---|---|---|
| S1-S2 | Introducción a IoT, conformación de equipos, componentes fundamentales (sensores, actuadores, microcontroladores) y búsqueda de antecedentes en bases de patentes. | Acuerdo de titularidad y confidencialidad firmado, cuaderno de laboratorio abierto y tres ideas candidatas con su problema técnico. |
| S3-S4 | Arquitectura de referencia en capas, protocolos de comunicación (MQTT, CoAP, HTTP) y declaración de espacio libre de novedad. | Arquitectura del sistema diseñada, cadena sensor-microcontrolador-red-base de datos integrada y ficha de problema técnico aprobada. |
| S5 | Evaluación U1. | Datalogger funcional con sensor definitivo, dataset persistido en base de datos y reporte de búsqueda de antecedentes (Producto U1). |
| S6-S7 | Tecnologías inalámbricas (Wi-Fi, Bluetooth, Zigbee, LoRaWAN, NB-IoT), plataformas y servicios en la nube, y edge computing. | Prototipo con la tecnología inalámbrica seleccionada, esquema de integración con la nube y primer borrador de reivindicaciones y dibujos técnicos. |
| S8-S9 | Seguridad en IoT (autenticación, encriptación, gestión de riesgos) y gestión/administración remota de dispositivos. | Medidas de seguridad integradas al prototipo y al pliego como reivindicaciones dependientes; plataforma de gestión de dispositivos configurada. |
| S10 | Evaluación U2. | Red de sensores con visualización web, memoria descriptiva v1, pliego de reivindicaciones v1, dibujos técnicos y constancia de postulación al Programa Patenta (Producto U2). |
| S11-S12 | Análisis de datos, fundamentos de IA y machine learning aplicado a IoT (clasificación, regresión, clustering). | Dashboard de gestión y análisis de datos, modelo entrenado sobre el dataset propio y redacción del modo de realización preferido. |
| S13-S14 | Procesamiento de datos en tiempo real/edge y visión por computadora (CNN) aplicada a IoT. | Procesamiento en tiempo real construido y memoria descriptiva reescrita según los reportes de viabilidad del INDECOPI. |
| S15-S16 | Normativas, ética y tendencias en IoT; sustentación del proyecto final y evaluación de la Unidad 3. | Prototipo funcional integrando sensores, comunicación, nube e IA, sustentado con el documento técnico de patente finalizado. |

## 4. Cronograma

| Hito | Momento | Producto esperado |
|---|---|---|
| S2 | Brief técnico | Equipos conformados, acuerdo de titularidad y confidencialidad firmado, cuaderno de laboratorio abierto y tres ideas candidatas con su problema técnico. |
| S5 | Producto U1 | Datalogger funcional con sensor definitivo, dataset propio persistido en base de datos y reporte de búsqueda de antecedentes en bases de patentes. |
| S10 | Producto U2 | Red de sensores y dispositivos con visualización web, memoria descriptiva v1, pliego de reivindicaciones v1, dibujos técnicos y constancia de postulación al Programa Patenta. |
| S16 | Producto final | Prototipo IoT funcional integrando sensores, comunicación, nube e inteligencia de datos, con documento técnico de patente finalizado y sustentado. |

## 5. Producto Final

### Repositorio académico y topics

Desde la primera presentación del proyecto, el repositorio debe estar creado y configurado con los topics académicos mínimos. Esta configuración es obligatoria porque permite identificar campus, semestre, línea, tipo de proyecto, curso, sección y grupo.

El detalle oficial del estándar se encuentra en [Estándar transversal de topics para repositorios académicos](https://upeuoficial.github.io/planb/anexos/estandar-topics-repositorios/).

Ejemplo base para IoT:

```text
campus-juliaca
semestre-2026-2
linea-software
tipo-ps
iot
seccion-g1
grupo-<numero>-<nombre-proyecto>
```

Componentes mínimos:

- Prototipo funcional con sensores y actuadores conectados a un microcontrolador (Arduino, ESP32, Raspberry Pi u equivalente).
- Arquitectura IoT en capas: percepción, red, procesamiento y aplicación.
- Comunicación mediante al menos un protocolo IoT (MQTT, CoAP o HTTP) y una tecnología inalámbrica justificada (Wi-Fi, Bluetooth, Zigbee, LoRaWAN o NB-IoT).
- Ingesta y persistencia de datos de sensores en una base de datos o dataset propio.
- Integración con una plataforma o servicio en la nube y visualización en dashboard o aplicación web.
- Medidas de seguridad aplicadas al dispositivo y a la comunicación (autenticación, cifrado, gestión de riesgos).
- Capa de inteligencia de datos (análisis de datos, machine learning, procesamiento en tiempo real o visión por computadora) según lo que requiera la invención.
- Documento técnico de patente: memoria descriptiva, pliego de reivindicaciones y dibujos técnicos numerados, coherentes con el prototipo físico.
- Tabla de correspondencia entre elemento reivindicado, signo de referencia en la figura y evidencia física del prototipo.
- Evidencia de postulación al Programa Patenta - INDECOPI o, en su defecto, de la ruta de aporte de mejora sobre una invención existente.

## 6. Evaluación por competencias

Los criterios se organizan según una matriz común de evaluación de proyectos académicos: problema, funcionalidad, diseño o arquitectura, implementación, datos, integración y calidad, validación y sustentación. Cada criterio se adapta al enfoque de Internet de las Cosas y se verifica mediante evidencias del prototipo, el documento técnico de patente y la demostración.

| Dimensión común | Criterio del PS | Capacidad evaluada | Evidencias esperadas |
|---|---|---|---|
| 1. Problema y alcance | Problema técnico y espacio de novedad | Delimita un problema técnico resoluble mediante IoT y ubica el espacio de novedad frente al estado de la técnica. | Ficha de problema técnico, búsqueda de antecedentes en bases de patentes y declaración de espacio libre de novedad. |
| 2. Requerimientos o funcionalidad esperada | Funcionalidad de la solución IoT | Define sensores, actuadores, flujos de datos y criterios de aceptación del prototipo. | Lista de sensores/actuadores, flujos de datos y criterios de aceptación del datalogger o de la red de sensores. |
| 3. Diseño, modelo o arquitectura | Arquitectura IoT en capas | Diseña la arquitectura de percepción, red, procesamiento y aplicación, y la traduce en reivindicaciones. | Diagrama de arquitectura por capas, pliego de reivindicaciones y dibujos técnicos numerados. |
| 4. Implementación técnica | Implementación del prototipo | Integra sensores, microcontrolador, protocolos de comunicación y seguridad en un prototipo funcional. | Código embebido, configuración de protocolos (MQTT/CoAP/HTTP), medidas de seguridad y evidencia física. |
| 5. Datos, persistencia o procesamiento | Datos e inteligencia aplicada | Persiste datos de sensores y aplica análisis, machine learning o visión por computadora según la invención. | Dataset propio, dashboard, modelo entrenado o procesamiento en tiempo real, según corresponda. |
| 6. Integración del producto y calidad técnica | Integración del prototipo y calidad técnica | Integra sensores, comunicación, nube e inteligencia en un sistema coherente, seguro y reproducible. | Prototipo funcionando end-to-end, plataforma de gestión de dispositivos, documentación y forma de ejecución. |
| 7. Validación, pruebas o resultados | Validación técnica y experimentación | Comprueba el funcionamiento del prototipo con evidencia que respalde la memoria descriptiva. | Pruebas de sensores, capturas, dataset, reportes de viabilidad del INDECOPI y correcciones aplicadas. |
| 8. Sustentación técnica y profesional | Sustentación integral | Defiende técnica y profesionalmente el prototipo y el documento de patente, evidenciando autoría, comprensión y responsabilidad académica. | Demo del prototipo, defensa del pliego de reivindicaciones, aporte individual, repositorio, topics y MkDocs o equivalente. |

### Rúbrica

| Criterios | % | A (20) | B (15) | C (10) | D (5) |
|---|---:|---|---|---|---|
| 1. Problema y alcance | 10% | Problema claro, viable y bien delimitado; el alcance responde al contexto y está justificado. | Problema y alcance comprensibles, con algunos límites o justificaciones por precisar. | Problema poco delimitado o alcance parcialmente viable. | Problema confuso, sin alcance definido o sin relación clara con el producto. |
| 2. Requerimientos o funcionalidad esperada | 10% | Funcionalidades o requerimientos completos, coherentes y verificables según la necesidad planteada. | Funcionalidades principales cubiertas, con detalles menores pendientes o poco precisos. | Funcionalidades incompletas o parcialmente alineadas al problema. | Funcionalidades ausentes, inconexas o sin relación verificable con la necesidad. |
| 3. Diseño, modelo o arquitectura | 10% | Diseño, modelo o arquitectura coherente, aplicado y alineado al producto; muestra estructura y decisiones claras. | Diseño funcional con limitaciones menores o decisiones parcialmente justificadas. | Diseño poco claro, incompleto o aplicado de forma parcial. | No presenta diseño, modelo o arquitectura verificable. |
| 4. Implementación técnica | 10% | Implementación correcta, funcional y alineada a los contenidos centrales del curso. | Implementación funcional con detalles técnicos menores por corregir. | Implementación parcial, con errores o uso limitado de los contenidos del curso. | Implementación insuficiente, no funcional o no relacionada con los contenidos del curso. |
| 5. Datos, persistencia o procesamiento | 10% | Los datos se gestionan, almacenan, consultan o procesan correctamente según el tipo de proyecto. | Gestión de datos funcional con detalles menores de consistencia, estructura o procesamiento. | Gestión de datos parcial, limitada o con errores relevantes. | No hay manejo de datos verificable o este impide el funcionamiento del producto. |
| 6. Integración del producto y calidad técnica | 10% | El producto funciona como sistema integrado, ordenado, documentado y reproducible. | Integración funcional con detalles menores de organización, documentación o reproducibilidad. | Integración parcial; existen componentes aislados, desorden o evidencias incompletas. | Componentes desconectados, sin organización técnica ni evidencia reproducible. |
| 7. Validación, pruebas o resultados | 10% | Presenta pruebas, evidencias o resultados claros que comprueban el funcionamiento y el valor del producto. | Presenta evidencias suficientes, con algunos casos o resultados por completar. | Evidencias limitadas, poco claras o con validación parcial. | No presenta pruebas, evidencias ni resultados verificables. |
| 8. Sustentación técnica y profesional | 30% | Explica y defiende el producto con solvencia; demuestra aporte individual, dominio técnico, comunicación clara, repositorio, documentación y actitud profesional. | Sustentación clara y funcional, con detalles menores en defensa técnica, evidencias, comunicación o documentación. | Sustentación parcial; dominio, evidencias, comunicación o aporte individual insuficientemente demostrados. | No sustenta adecuadamente, no demuestra autoría o no presenta evidencias mínimas del producto. |

### Subaspectos de la sustentación integral

La sustentación integral debe representar como mínimo el 30% de la evaluación del proyecto. Se revisa mediante los siguientes subaspectos:

| Subaspecto | Qué observa |
|---|---|
| 1. Defensa técnica | Explicación del problema técnico, la arquitectura IoT, las reivindicaciones, decisiones, limitaciones y evidencias generadas. |
| 2. Comunicación y orden | Claridad, estructura, tiempo y lenguaje técnico. |
| 3. Presentación personal y actitud | Puntualidad, vestimenta limpia y adecuada, higiene, cabello ordenado, actitud profesional, respeto, honestidad y coherencia con los valores y principios cristianos de la institución. |
| 4. Aporte individual | Cada integrante demuestra lo que hizo. |
| 5. Repositorio y estándares | Topics, organización, commits, documentación y reproducibilidad. |
| 6. MkDocs o equivalente | Documentación publicada, navegable y alineada al producto. |
| 7. Pitch/demo ejecutiva | Introducción clara del problema técnico, la solución IoT y su valor, seguida de una demo funcional del prototipo. |

La sustentación profesional forma parte de la evaluación porque el producto final no solo debe funcionar; también debe ser presentado, explicado y defendido con responsabilidad académica, ética, respeto, honestidad y coherencia con los valores y principios cristianos de la institución.

## 7. Sustentación

La sustentación inicia con un video pitch breve o introducción ejecutiva de 1 a 3 minutos para presentar el problema técnico, la solución IoT, el valor del prototipo y la participación del equipo.

| Momento | Tiempo sugerido | Propósito |
|---|---:|---|
| Exposición técnica | 10 minutos | Presentar el problema técnico, la arquitectura IoT por capas, la solución de seguridad y la capa de inteligencia de datos aplicada. |
| Demostración en vivo | 5 minutos | Ejecutar el prototipo mostrando sensores, comunicación, datos en la nube o dashboard, y medidas de seguridad. |

Cada integrante debe mostrar en vivo la parte que desarrolló o explicar una sección concreta del prototipo o del documento técnico de patente. La defensa es grupal, pero la nota técnica exige aporte individual verificable, incluyendo la correspondencia entre lo reivindicado y la evidencia física del prototipo.

## 8. Resultado Esperado

Al finalizar el curso, el estudiante debe demostrar que puede diseñar, construir y defender un prototipo IoT real, seguro y conectado a la nube, respaldado por un documento técnico de patente coherente con la evidencia física construida.

```text
Problema técnico -> Prototipo (sensores/actuadores) -> Comunicación -> Nube -> Seguridad -> Inteligencia de datos -> Documento de patente -> Sustentación
```

## Anexo. Secuencia sugerida de presentación

La presentación puede organizarse con una secuencia breve de apoyo visual. El video pitch o introducción ejecutiva abre la sustentación y no reemplaza la demo ni la defensa técnica.

| Orden | Slide o momento | Propósito | Competencia evidenciada |
|---:|---|---|---|
| 1 | Título del proyecto y equipo | Identificar el proyecto, integrantes y la invención IoT elegida. | CE024 |
| 2 | Video pitch o introducción ejecutiva | Presentar problema técnico, solución, valor y participación del equipo. | CE024 |
| 3 | 1. Problema y espacio de novedad | Explicar el problema técnico y el estado de la técnica revisado. | CE023 |
| 4 | Arquitectura IoT en capas | Mostrar percepción, red, procesamiento y aplicación del sistema. | CE023 |
| 5 | Sensores, actuadores y comunicación | Explicar el hardware, los protocolos y la tecnología inalámbrica seleccionada. | CE023 |
| 6 | Datos y nube | Mostrar ingesta, persistencia y visualización de los datos de sensores. | CE022 |
| 7 | Seguridad | Evidenciar autenticación, cifrado y gestión de riesgos del dispositivo. | CE024 |
| 8 | Inteligencia de datos | Explicar el análisis, machine learning o visión por computadora aplicado. | CE022 + CE023 |
| 9 | Demo end-to-end del prototipo | Ejecutar el flujo completo del sistema IoT. | CE023 + CE024 |
| 10 | 4. Aporte individual | Indicar qué hizo cada integrante. | CE024 |
| 11 | 5. Repositorio y estándares | Mostrar repositorio, topics, estructura, documentación publicada en MkDocs o equivalente, y el documento técnico de patente. | CE024 |
| 12 | Limitaciones y mejoras | Reconocer límites del prototipo y mejoras posibles. | CE024 |

## Anexo. Plantilla mínima de documentación MkDocs o equivalente

La documentación publicada no reemplaza al informe. Su función es permitir que otra persona comprenda, ejecute, revise y verifique el producto desde el repositorio.

| Página o sección | Contenido mínimo | Evidencia esperada |
|---|---|---|
| Inicio | Nombre del proyecto, problema, solución, curso o cursos, integrantes y enlace al repositorio. | Presentación clara del producto. |
| Instalación o ejecución | Requisitos, dependencias, configuración y comandos para ejecutar el proyecto. | Instrucciones reproducibles. |
| Uso del sistema | Flujo principal, pantallas, comandos, endpoints, notebooks o casos de uso según corresponda. | Guía breve para probar el producto. |
| Arquitectura o estructura | Diagrama, componentes, carpetas principales y decisiones técnicas. | Vista técnica comprensible. |
| Módulos o funcionalidades | Descripción de las funciones principales del producto. | Relación entre funcionalidades y problema. |
| Datos | Modelo, archivos, base de datos, datasets, fuentes o estructura de almacenamiento según el curso. | Evidencia de gestión de datos. |
| Pruebas y evidencias | Casos de prueba, capturas, resultados, métricas, validaciones o salidas generadas. | Verificación del funcionamiento. |
| Equipo y aporte individual | Integrantes, responsabilidades, aportes y evidencias de participación. | Autoría verificable. |
| 5. Repositorio y estándares | Topics académicos, estructura, commits, ramas si aplica y criterios de reproducibilidad. | Cumplimiento de estándares técnicos. |
| Limitaciones y mejoras | Restricciones del producto y mejoras futuras priorizadas. | Cierre reflexivo y realista. |

La documentación debe estar disponible desde las primeras presentaciones y crecer con el proyecto. Para FP puede ser una documentación sencilla; para proyectos integradores y cursos avanzados debe ser más completa y técnica.

## Anexo. Plantilla sugerida de informe del proyecto

El informe debe documentar el producto de manera breve, verificable y alineada a las competencias evaluadas. No reemplaza la demo ni la sustentación; organiza las evidencias del proyecto.

| Sección | Contenido mínimo | Evidencia esperada |
|---|---|---|
| Portada | Nombre del proyecto, curso, sección, integrantes, docente y semestre. | Datos completos del equipo. |
| Resumen del proyecto | Problema técnico, solución IoT y valor de la invención. | Síntesis de 8 a 12 líneas. |
| Competencia y alcance | Competencia/capacidad del proyecto y competencias relacionadas. | CE023, CE022 y CE024 vinculadas al producto. |
| Problema técnico y estado de la técnica | Problema, espacio de novedad y antecedentes en bases de patentes. | Ficha de problema técnico y tabla comparativa de antecedentes. |
| Arquitectura IoT | Capas de percepción, red, procesamiento y aplicación. | Diagrama de arquitectura y componentes. |
| Implementación del prototipo | Sensores, actuadores, protocolos de comunicación y seguridad. | Código, configuración y evidencia física. |
| Datos e inteligencia | Dataset, dashboard, modelo o procesamiento en tiempo real aplicado. | Capturas, resultados y datos de prueba. |
| Validación y pruebas | Pruebas del prototipo y reportes de viabilidad. | Tabla de pruebas y evidencias de ejecución. |
| Documento técnico de patente | Memoria descriptiva, pliego de reivindicaciones y dibujos técnicos. | Extracto del expediente y tabla de correspondencia reivindicación-figura-evidencia. |
| Repositorio y documentación | Repositorio, topics, estructura, instrucciones y documentación publicada. | URL del repositorio y MkDocs o equivalente. |
| 4. Aporte individual | Responsabilidad de cada integrante. | Tabla de tareas, commits o evidencias por integrante. |
| Limitaciones y mejoras | Límites actuales y mejoras posibles. | Lista priorizada y realista. |
