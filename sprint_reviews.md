# Sprint Reviews

**Autor:** Íñigo Cueto Hernández
**Fecha:** 12/12/2026

## Índice

- [1. Sprint 1](#1-sprint-1)
- [2. Sprint 2](#2-sprint-2)
- [3. Sprint 3](#3-sprint-3)
- [4. Sprint 4](#4-sprint-4)
- [5. Sprint 5](#5-sprint-5)
- [6. Sprint 6](#6-sprint-6)
- [7. Evolución del resultado de los sprints](#7-evolución-del-resultado-de-los-sprints)
- [8. Qué aprendimos](#8-qué-aprendimos)

---

## 1. Sprint 1

Documento original: [Sprint 1 Review](sprint_1_review)

<details>
<summary><b>Ver la review completa del Sprint 1</b></summary>

### Sprint Review - Sprint 1

*Fechas del sprint:* 17/09/2026 – 02/10/2026

*Presentación:* [diapositivas del Sprint 1](diapositivas_1)

#### Objetivo del sprint y resultado

*Objetivo:* elegir y definir el proyecto, preparar el backlog inicial y dejar una base común de repositorio y documentación para empezar el desarrollo.

*Resultado: parcialmente cumplido.* Se definió una primera propuesta de proyecto y se prepararon materiales iniciales. La presentación de cierre es todavía un borrador, y deja la validación técnica de las fuentes de datos y la priorización del backlog para la fase siguiente. No se había comprometido ninguna historia de usuario para su implementación.

#### Resultados observables

- **Visión del proyecto:** la presentación v0.2 describe una plataforma de movilidad para Madrid, con planificación de rutas y análisis de cómo se conectan los servicios. Propone nueve grandes áreas de trabajo y cuatro perfiles implicados: viajeros, responsables de la red, analistas y sistemas que proporcionan datos.
- **Historias y lista de trabajo:** el diario registra que Pedro creó el primer documento de historias de usuario, Pedro lo revisó y reorganizó, e Íñigo lo amplió a la versión 0.2.
- **Repositorio e instrucciones:** el diario registra la preparación del archivo de instrucciones (README) y de la estructura inicial del proyecto. Íñigo actualizó las instrucciones y preparó materiales para la presentación, y Sergio organizó las carpetas y la documentación del sprint.
- **Exploración de datos:** el diario registra que Diego incorporó datos iniciales de horarios y preparó un programa sencillo de prueba. Fue una exploración inicial, no una funcionalidad terminada para los usuarios.

#### Historias de usuario

No se seleccionaron historias para implementación en este sprint, según el Planning 1. Por tanto, no se declara ninguna historia funcional como terminada.

#### Pendiente al cierre

- Validar técnicamente las fuentes de datos y las posibles conexiones externas.
- Priorizar el backlog y seleccionar historias concretas para el siguiente sprint.
- Conservar un registro claro de las decisiones sobre alcance y organización del equipo.

#### Feedback recibido

Los artefactos disponibles no registran comentarios concretos del profesor ni de otros grupos durante la review. No se añaden observaciones no documentadas.

#### Trazabilidad de la información

El diario de trabajo atribuye las actividades del 29/09 al 02/10 a cambios del repositorio anterior. El historial local del repositorio actual comienza el 06/10, después de las fechas de este sprint; por eso, los resultados anteriores se describen a partir del diario y de la presentación SR1, no como commits del repositorio actual.

</details>

**Comentario.** Como no había historias comprometidas, la review no puede medir el avance del producto, solo los materiales preparados: presentación v0.2, historias v0.2 y repositorio. No hay feedback registrado. Sirve como punto de partida: 0 historias y 0 pruebas.

---

## 2. Sprint 2

Documento original: [Sprint 2 Review](sprint_2_review)

<details>
<summary><b>Ver la review completa del Sprint 2</b></summary>

### Sprint Review - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

*Fecha de la review:* 18/10/2026 ([presentación](diapositivas_2))

#### Objetivo del sprint y resultado

*Objetivo:* establecer la estructura base del proyecto, configurar el entorno de desarrollo y lograr procesar el archivo de datos de estaciones para mostrar su contenido por terminal.

*Resultado: cumplido y superado.* La aplicación carga el conjunto de datos de Renfe (GTFS: estaciones, líneas, viajes, horarios y calendario) y lo consulta por terminal. Además permite consultar las próximas llegadas a una estación y buscar y comparar rutas con trenes reales a partir de una hora.

#### Historias de usuario

| Historia | Estado |
|---|---|
| US-001 Encontrar una ruta entre dos ubicaciones (fase inicial: identificar estaciones) | Fase inicial terminada |
| US-003 Obtener datos de servicios externos | No terminada |
| US-004 Consultar las próximas llegadas a una estación | Terminada salvo el criterio 5 |
| US-002 Comparar rutas alternativas | En curso |
| US-010 Calcular rutas según los horarios (técnica) | En curso |
| US-011 Planificar un viaje a una hora determinada | En curso |

*Qué falta en las historias empezadas:*

- *US-001:* origen y destino como ubicaciones cualesquiera (2), estaciones cercanas a esas ubicaciones (3) y tramos a pie hasta ellas (5).
- *US-003:* solo hay una fuente, el GTFS de Renfe descargado a mano (1). Falta documentar qué da cada fuente (2), que el lector de horarios no se caiga con datos mal formados (4) y seguir con datos locales si una fuente falla (7).
- *US-004:* fecha de actualización de los datos (5). El archivo GTFS de Renfe no trae fecha de publicación, así que se muestra el periodo de validez.
- *US-002:* indicar la ventaja de cada alternativa (1), tener en cuenta incidencias (4), que el usuario elija el criterio de orden (5) y avisar de qué es estimado (6).
- *US-010:* tiempo mínimo de transbordo configurable (3), otras fuentes como Metro o EMT (4) y pruebas con 5 trayectos comprobados con los horarios oficiales (6).
- *US-011:* elegir la fecha y el modo «llegar antes de» (1, 4), mostrar las esperas en cada transbordo (5) y avisar de que son horarios planificados (7).

#### Problemas e impedimentos

- *Los horarios caducan el 04/11/2026.* El GTFS descargado solo cubre del 06/10 al 04/11, y la C9 no tiene trenes en los datos a partir del 1/11. Hay que descargar datos nuevos antes de esa fecha.
- *Límite para descargar archivos grandes (Git LFS):* 1 GB al mes. Con un archivo de unos 400 MB, da para unas dos descargas completas al mes.
- *Configuración de Eclipse:* hubo problemas con el archivo `.classpath` (configuración del proyecto), la carpeta `data/` y la necesidad de actualizar el proyecto (Refresh) tras cada descarga de cambios (pull). Quedan documentados en el README.
- *Sin pruebas automáticas estables:* se añadieron pruebas con JUnit para US-004, pero se quitaron porque daban problemas en Eclipse.

#### Feedback recibido en la review

No se registraron comentarios concretos en la review.

</details>

**Comentario.** Primera review con producto. El objetivo era leer las estaciones y mostrarlas por terminal, y se superó con rutas y llegadas calculadas con trenes reales. Pero ese éxito está fuera de lo comprometido: US-003 quedó a medias y la historia más avanzada, US-004, terminada salvo un criterio, no estaba en el sprint.

---

## 3. Sprint 3

Documento original: [Sprint 3 Review](sprint_3_review)

<details>
<summary><b>Ver la review completa del Sprint 3</b></summary>

### Sprint Review - Sprint 3

*Fechas del sprint:* 20/10/2026 – 03/11/2026

*Fecha de la review:* 03/11/2026 ([presentación](diapositivas_3))

#### Objetivo del sprint y resultado

*Objetivo:* pasar de la aplicación de terminal a una aplicación web. Para ello, exponer la lógica existente (rutas, llegadas, estaciones) mediante una API REST (servicio que permite a la web consultar la aplicación) y construir una primera interfaz web (frontend) que permita buscar rutas, consultar llegadas, buscar estaciones y explorar la red de líneas. Al mismo tiempo, ordenar el repositorio y la documentación, mantener los horarios actualizados y empezar las pruebas automáticas.

*Resultado: cumplido.* La aplicación funciona en el navegador (http://localhost:8080/) con un servidor Spring Boot (backend) que ofrece la API y la web. Desde la web se pueden:
- buscar rutas entre dos estaciones y ordenarlas por tiempo, precio o transbordos;
- consultar las próximas llegadas a una estación;
- buscar estaciones por nombre;
- ver el mapa de líneas de Cercanías con el recorrido de cada línea.

La API se puede probar con Swagger UI (una página para enviar consultas de prueba). El backend tiene 41 pruebas JUnit (pruebas automáticas del servidor), y los horarios están actualizados hasta el 21/11/2026.

#### Historias de usuario

| Historia | Estado |
|---|---|
| US-019 Acceder a una pantalla principal estructurada | Terminada en el alcance del sprint |
| US-020 Buscar estaciones, paradas y ubicaciones | Terminada en el alcance del sprint (solo estaciones de Cercanías) |
| US-021 Configurar y lanzar una búsqueda de ruta | En curso |
| US-022 Consultar los resultados de una ruta de forma comprensible | En curso |
| US-025 Consultar el detalle de una estación y sus próximas llegadas | En curso |
| US-023 Explorar la red de transporte en un mapa interactivo | En curso |
| US-002 Comparar rutas alternativas (continuación: criterio de orden) | Criterio 5 terminado; la historia sigue en curso |
| US-003 Obtener datos de servicios externos (continuación: datos y cargador) | Criterio 4 terminado y horarios actualizados; la historia sigue en curso |

Además del trabajo en las historias, se hicieron estas tareas técnicas:

- **Backend Spring Boot con API REST y Swagger UI:** direcciones de la API para consultar estaciones, próximas llegadas, rutas y estaciones por línea.
- **Pruebas JUnit:** cargador GTFS, búsqueda de estaciones, próximas llegadas, buscador de rutas y pruebas de integración de la API.
- **Repositorio y wiki:**
  - reorganización del repositorio y Git LFS (herramienta para guardar archivos grandes) para los horarios;
  - documentación en la wiki: diario de trabajo, prioridad y tamaño de las historias, plan de gestión de riesgos y página de pruebas.

#### Problemas e impedimentos

- *Los horarios caducan el 21/11/2026.* Los datos actuales cubren del 23/10 al 21/11. Hay que descargar los nuevos antes del 14/11.
- *Límite de Git LFS:* cada actualización de `stop_times.txt` (unos 270 MB) la descarga cada miembro del equipo, y la cuota de descarga es mensual.
- *Integración en `main`:*
  - El 25/10 se reescribió el historial para eliminar una carpeta de configuración subida por error.
  - El 02/11, una actualización (`pull`) desde una copia antigua mezcló los dos historiales y dejó el archivo principal de la web (`index.html`) con un conflicto sin resolver. La web dejó de funcionar hasta que se restauró la rama principal (`main`) ese mismo día.
- *Código duplicado:* las clases del programa están copiadas en `files/Java` y en `files/backendAPI`, y los cambios de este sprint solo se han hecho en el backend.
- *Tiempo real:* todavía no hay ninguna fuente en tiempo real conectada. Es necesaria para US-012 y US-024.
- *Entorno:* para ejecutar las pruebas hace falta JDK 17 y Maven en Eclipse. Las instrucciones están en el README. `.classpath` es un archivo de configuración de Eclipse.

#### Feedback recibido en la review
- Mirar posibilidad de implementar aplicación en dispositivos móviles.
- Barajar uso de NFC para leer que tipo de tarjeta de transporte tiene el usuario para filtrar/avisar sobre rutas.

</details>

**Comentario.** Objetivo cumplido: se pasa de la terminal a la web con una API REST, y hay 41 pruebas JUnit frente a ninguna en el Sprint 2 (ese sprint vimos las pruebas en clase). Frente a lo planificado, solo 2 de 8 historias están terminadas en su alcance y el resto sigue en curso: el resultado técnico es bueno, pero no se cumplió el compromiso. Es la primera review con feedback registrado (versión móvil y NFC para leer la tarjeta de transporte), que vuelve a aparecer como mejora 10 en la review 4.

---

## 4. Sprint 4

Documento original: [Sprint 4 Review](sprint_4_review)

<details>
<summary><b>Ver la review completa del Sprint 4</b></summary>

### Sprint Review - Sprint 4

*Fechas del sprint:* 03/11/2026 – 17/11/2026

*Fecha de la review:* 17/11/2026

#### Objetivo del sprint y resultado

*Objetivo:* integrar una fuente oficial de datos de Cercanías, completar el mapa interactivo, preparar la visualización de información en tiempo real y permitir que los viajeros se registren e inicien sesión de forma segura.

*Resultado: cumplido parcialmente en el alcance revisado.* El sprint ha dejado una base funcional para la aplicación web y ha completado el mapa, la integración inicial de datos oficiales y la gestión de cuentas. Durante el sprint se decidió retirar US-024 del alcance porque la integración completa de posiciones de trenes, adaptación de los datos a un formato común, cálculo de la posición sobre el mapa y control de antigüedad suponía demasiado trabajo para un único sprint.

La aplicación permite actualmente:

- consultar rutas, estaciones y próximas llegadas mediante la API REST (servicio que conecta la web con el servidor);
- cargar datos GTFS-RT (formato de datos de transporte en tiempo real) de Renfe para posiciones, retrasos e incidencias;
- utilizar horarios planificados de GTFS (formato de horarios) como alternativa cuando la fuente externa no está disponible;
- explorar la red de Cercanías mediante un mapa interactivo con zoom, desplazamiento, buscador, selección de estaciones y filtros;
- utilizar el mapa y los controles principales desde pantallas pequeñas y mediante teclado;
- registrarse como viajero, iniciar y cerrar sesión, conservar la cuenta y gestionar sus datos conforme al alcance previsto de US-013.

#### Historias de usuario

| Historia / trabajo | Estado | Resultado de la review |
|---|---|---|
| **T-API / US-003** Integrar datos de servicios externos | Terminada en el alcance del sprint | Se creó el cliente de Renfe, se incorporó GTFS-RT, se añadieron límites de espera, tratamiento de errores, validación de posiciones, una alternativa con GTFS y pruebas con respuestas simuladas. Quedan mejoras técnicas sobre la hora real de actualización y la documentación de la fuente. |
| **US-023** Explorar la red de transporte en un mapa interactivo | Terminada en el alcance del sprint | El mapa incluye líneas, estaciones, leyenda, servicios CIVIS, zoom, desplazamiento, centrado, búsqueda, selección de estaciones, filtros y adaptación a pantallas pequeñas. También se mejoraron el foco de teclado, las etiquetas accesibles y los mensajes de estado. |
| **US-024** Visualizar trenes en tiempo real sobre el mapa | Retirada del sprint | Se preparó parte de la capa visual y el refresco periódico, pero se retiró del alcance al comprobar que la integración completa requería más trabajo del previsto. Se mantiene como prioridad para el siguiente sprint. |
| **US-013** Registrarse e iniciar sesión | Terminada en el alcance del sprint | Se implementaron el registro público de viajeros, la protección de contraseñas con BCrypt (método de hash para contraseñas), el inicio y cierre de sesión, tokens (credenciales digitales de sesión), roles, cuentas controladas de gestor y analista, perfil y gestión de cuentas. La implementación será revisada y corregida antes de considerarla lista para producción. |

US-024 no se considera trabajo perdido: la capa del mapa y parte del contrato de actualización quedan preparadas para continuarla en el siguiente sprint, pero no se presenta como funcionalidad terminada.

#### Trabajo técnico realizado

- Integración del cliente GTFS-RT de Renfe para posiciones, retrasos e incidencias.
- Normalización inicial de las llegadas para distinguir hora planificada, hora estimada, retraso y origen de la información.
- Validación de coordenadas y descarte de posiciones incompletas o inválidas.
- Pruebas aisladas del cliente externo mediante respuestas simuladas, sin depender de Internet.
- Mapa interactivo con controles de zoom, desplazamiento, filtros, buscador y selección de estaciones.
- Mejoras de accesibilidad: foco visible, navegación por teclado, etiquetas accesibles (ARIA), mensajes de estado y diálogos accesibles.
- Persistencia local de usuarios con JPA y una base de datos H2. Las contraseñas están protegidas mediante BCrypt.
- Direcciones de consulta para autenticación, perfil, favoritos y rutas guardadas.
- Corrección de errores de compilación y actualización de las pruebas de integración de llegadas.

#### Gestión del sprint

- Se actualizó el backlog del producto (lista priorizada de trabajo) para reflejar el estado y las prioridades del proyecto.
- Se revisaron y actualizaron las historias de usuario, sus criterios de aceptación y sus dependencias.
- Se comenzó a utilizar un tablero de Kanban en GitHub Projects para organizar el trabajo y visualizar su estado.
- Se realizaron reuniones diarias de Scrum para compartir avances, detectar bloqueos y coordinar el trabajo del equipo.

#### Problemas e impedimentos

- El alcance inicial de 42 puntos resultó demasiado ambicioso para un sprint de dos semanas.
- US-024 dependía simultáneamente de la fuente externa, del modelo normalizado y del mapa, por lo que se decidió retirarla antes de presentar una funcionalidad incompleta.
- La integración entre la web y el servidor para tiempo real necesita acordar un formato común de datos y una dirección de consulta compartida.
- La hora de actualización y el umbral de obsolescencia de los datos deben modelarse de forma explícita.
- La autenticación funciona como implementación inicial, pero necesita revisión de seguridad, pruebas y una estrategia más robusta para gestionar los tokens (credenciales digitales de sesión).

#### Mejoras propuestas para el siguiente sprint

1. Completar US-024 con una única consulta para el mapa, un formato interno común de datos, el cálculo del tramo de cada tren y actualización automática.
2. Añadir fecha y hora de recepción, un límite de antigüedad y mensajes claros cuando una línea no tenga posiciones disponibles.
3. Incorporar pruebas de autenticación, permisos, sesiones inválidas y errores de persistencia.
4. Revisar los conflictos de integración y mantener una única definición de los formatos compartidos para intercambiar datos.
5. Sustituir las credenciales de demostración y mejorar la caducidad y persistencia de las credenciales de sesión.
6. Documentar la fuente oficial, sus limitaciones, frecuencia de actualización y condiciones de uso.
7. Mantener la visualización de datos planificados y datos en tiempo real claramente diferenciada.
8. Priorizar la fiabilidad y la antigüedad de la información antes de ampliar a otros operadores.
9. Continuar mejorando la accesibilidad del mapa y de los formularios.
10. Valorar en futuros sprints una versión móvil y funcionalidades relacionadas con títulos de transporte, siempre que exista una fuente de datos adecuada.

#### Conclusión

El sprint ha conseguido una mejora importante respecto a la versión anterior: la aplicación dispone de una interfaz más completa, un mapa interactivo, integración inicial con datos oficiales y una base de cuentas de usuario. La retirada de US-024 permite cerrar el sprint con un alcance realista y evita presentar como terminada una funcionalidad que todavía necesita integración y pruebas adicionales.

</details>

**Comentario.** Primera review que cierra la mayor parte de lo comprometido: 3 de 4 elementos terminados en su alcance y 48 pruebas ([evidencias](S4_Tests)). US-024 se retira durante el sprint por sus dependencias, en lugar de presentarse a medias. Añade una sección de gestión del sprint (Kanban y Daily) y diez mejoras concretas que enlazan esta review con el planning 5.

---

## 5. Sprint 5

Documento original: [Sprint 5 Review](sprint_5_review)

<details>
<summary><b>Ver la review completa del Sprint 5</b></summary>

### Sprint Review — Sprint 5

**Período planificado:** 17/11/2026–01/12/2026
**Fecha de esta revisión:** 30/11/2026

#### Objetivo del sprint

Ampliar la plataforma en gestión y personalización de cuentas (EP-08), incidencias y análisis de movilidad (EP-05), acompañando el desarrollo con pruebas, revisión del código, seguimiento del trabajo y coordinación.

#### Resultado

**Objetivo parcialmente alcanzado, con una entrega funcional destacada en incidencias y mejoras relevantes de calidad y disponibilidad de datos.** Se dispone de detección de incidencias restringida al núcleo de Madrid, avisos oficiales, consulta desde la interfaz y declaraciones de viajeros. También se implementaron dos servicios de análisis para analistas y se automatizó la actualización y validación de horarios GTFS.

La cobertura no equivale a completar todas las capacidades propuestas: la suscripción personalizada a líneas (US-016) no está implementada; US-031 no aplica todavía esas suscripciones ni ofrece el flujo completo de detalle y vuelta a rutas; US-008 y US-030 están entregadas como API, sin una interfaz de análisis acreditada en los artefactos revisados. El planning describe un corte recomendado, pero no registra una selección definitiva de historias. Por ello, esta valoración mide los resultados observables frente al objetivo del sprint y no atribuye como compromiso cerrado un conjunto de historias que no está documentado como tal.

#### Historias y resultados observables

| Historia / trabajo | Resultado al corte | Valoración |
|---|---|---|
| **US-017 — Detectar incidencias** | Detección por retrasos cuando se alcanza el umbral de trenes y retraso; registro de avisos oficiales; deduplicación y cierre de incidencias. El 30/11 se unificó la regla de identificación de líneas de Madrid entre detección y análisis, evitando contar trenes de otros núcleos con nombres de línea repetidos. Se añadió una prueba para trenes de otros núcleos. | **Completada en el backend según los criterios registrados.** La corrección de alcance geográfico elimina una fuente conocida de falsos positivos. |
| **US-031 — Consultar avisos dentro de la aplicación** | El backend ofrece incidencias activas y finalizadas recientes con filtro por línea. Se incorporó una pestaña de incidencias que identifica origen y estado, muestra descripción y horas, comunica listas vacías y errores, permite declarar incidencias como viajero y cerrar declaraciones como gestor. | **Parcial.** La consulta ya llega a la interfaz, pero no se personaliza según líneas suscritas porque US-016 no está implementada y no está construido el flujo de abrir una incidencia y volver a resultados de ruta. |
| **US-008 — Analizar zonas mal comunicadas** | `POST /api/analisis/accesibilidad` calcula indicadores por zonas y franjas, explica motivos y supuestos y aplica controles de rol. El commit incorpora pruebas con H2 y comunica 214/214 pruebas OK. | **Implementada en backend; entrega parcial de extremo a extremo.** No hay interfaz de análisis acreditada en los cambios revisados. |
| **US-030 — Evaluar impacto de incidencias** | `GET /api/analisis/incidencias` permite filtrar periodo, línea e incidencias; calcula impacto evitando solapes y distingue datos observados y estimados. Compara con una franja anterior cuando hay histórico. El commit incorpora pruebas con H2 y comunica 193/193 pruebas OK. | **Implementada en backend; entrega parcial de extremo a extremo.** No hay interfaz de análisis acreditada en los cambios revisados. Además, su incorporación amplía el corte recomendado originalmente. |
| **US-016 — Suscribirse a líneas frecuentes** | No se encontró modelo, endpoint ni interfaz para gestionar suscripciones. | **No implementada.** Esto limita la personalización prevista para US-031. |
| **US-014 y US-015 — Favoritos y rutas guardadas** | La aplicación ya contiene estas capacidades en el código antes del inicio planificado del sprint. | **Disponibles en el producto, pero no se contabilizan como nuevo trabajo de Sprint 5.** |
| **US-033 — Vigencia y carga de horarios** | Se automatizó la descarga, validación y sustitución del GTFS, con conservación de la copia válida si falla la fuente, endpoint de estado y avisos. El frontend ahora vuelve a consultar cada 10 segundos mientras faltan datos y se recarga al estar disponibles. | **Mejora técnica implementada**, con pruebas declaradas en el commit de integración. |

#### Mejoras de integración y calidad incorporadas

- El feed de Renfe contiene trenes de varios núcleos. Se corrigió la detección para que retrasos de líneas homónimas de Sevilla o Valencia no generen incidencias de Cercanías Madrid; el mapa también descarta trenes ajenos al núcleo de Madrid. La regla se comparte y cuenta con pruebas de regresión.
- Se resolvió el arranque de la interfaz sin horarios: antes podía quedar sin datos hasta la siguiente actualización, fijada a media hora; ahora pregunta cada 10 segundos y recarga cuando los horarios ya están cargados.
- Se quitó **C8** de los selectores de incidencias porque no existe como línea independiente en los horarios disponibles; sí existen C8a y C8b. La selección anterior podía causar respuestas 400.
- Se actualizó el registro de riesgos a la versión 1.2: R01 se reduce por la actualización automática de GTFS, R09 se cierra al retirar Git LFS y R10 sube a nivel alto por los problemas reales de entorno y versiones detectados el 30/11.
- Los commits de US-008 y US-030 registran respectivamente 214/214 y 193/193 pruebas. La ejecución de `mvnw.cmd test -q` sobre un worktree limpio de `origin/main` en su último commit del 30/11 terminó con 260 pruebas, 0 fallos, 0 errores y 0 omitidas. Los cambios de filtrado por núcleo incluyen pruebas de regresión; el panel se valida aquí como cambio de interfaz visible en código, sin afirmar una prueba manual de aceptación que no esté registrada.

#### Coordinación con otros grupos y alcance del feedback

El objetivo de coordinación cuenta con evidencia concreta en dos revisiones entre grupos realizadas el 30/11:

- **Planificador de Estudios:** Íñigo Cueto Hernández y Diego Bañares Díez revisaron la versión del commit `1654226` y la wiki; el acta documenta 31 observaciones y comprobaciones en navegador y backend, con 203 pruebas reportadas como correctas. El propio PDF identifica las posturas como propuestas y se titula borrador, por lo que se registra la actividad y sus hallazgos, no una decisión final de aceptación del producto revisado.
- **SombrApp:** Pedro y Rodrigo probaron la versión web, ejecutaron la suite del backend (45/45 según el acta) y revisaron código, README, wiki y tablero. El informe destaca el backlog, la interfaz 2D, la arquitectura aislada del módulo nativo y las pruebas; también entrega sugerencias concretas para documentación, estimaciones del backlog, métricas/DoD y seguimiento de retrospectivas y riesgos.

Estas actas documentan revisiones hechas por integrantes de RENFE-IS-1 a otros equipos. No se encontró feedback externo equivalente sobre el producto RENFE, por lo que no se atribuyen comentarios de terceros a esta review.

La selección definitiva del sprint tampoco figura en la wiki; por eso se separan el alcance recomendado y los entregables observables.

#### Conclusión

Sprint 5 deja una mejora sustancial y visible en el ciclo de incidencias, desde su detección hasta su consulta y declaración en la interfaz, y corrige problemas importantes de contaminación entre núcleos, arranque sin datos y líneas inválidas. Los análisis de accesibilidad e impacto y la actualización automática de horarios amplían el valor técnico del producto y están respaldados por pruebas en los commits. El objetivo se considera **parcialmente alcanzado** porque siguen sin estar disponibles la suscripción personal a líneas y el recorrido completo de US-031, mientras que los análisis se entregan como servicios backend y no como experiencia integrada para analistas.

</details>

**Comentario.** Cambia la forma de evaluar: separa backend, interfaz y extremo a extremo, y distingue lo comprometido de lo que se puede comprobar, porque no se registró qué historias entraban en el sprint. Resultado parcial: US-017 está completa en el backend y el ciclo de incidencias ya se ve en la web, US-008 y US-030 solo existen como API y US-016 no se hizo. La calidad mejora: 260 pruebas en verde, ejecutadas sobre una copia limpia de `main`, y correcciones de integración (trenes de otros núcleos, línea C8, arranque sin datos).

---

## 6. Sprint 6

Documento original: [Sprint 6 Review](sprint_6_review)

<details>
<summary><b>Ver la review completa del Sprint 6</b></summary>

### Sprint Review — Sprint 6

**Período:** 01/12/2026–15/12/2026
**Fecha de esta revisión:** 08/12/2026
**Documentos:** [Planning](sprint_6_planning) · [Sprint Backlog](sprint_6_backlog) · [Product Backlog](product_backlog)

#### Objetivo del sprint

Cerrar el proyecto con el estado real de las historias verificado, resolver las correcciones documentales pendientes y entregar una memoria final respaldada por commits, pruebas y diario.

#### Resultado

El trabajo funcional previsto para las historias empezadas está hecho. Quedan sin empezar US-005, US-006, US-007, US-009, US-018 y US-028, por falta de tiempo.

#### Entregado

| Área | Resultado |
|---|---|
| Rutas | Etiquetas en las alternativas (US-002), orden por hora y primer tren disponible (US-011). |
| Búsqueda y mapa | Buscador unificado (US-020); datos de cada tren, hora de Renfe y aviso de datos antiguos (US-003, US-024, US-032). |
| Cuenta y precios | Título de transporte corregido (US-027); precios en configuración (US-034). |
| Análisis e incidencias | Comparación entre periodos (US-029); incidencias declaradas por viajeros recogidas como US-038. |
| Accesibilidad | Contraste, teclado y conexión lenta (US-026): [revisión](revision_accesibilidad). |
| Calidad | Pruebas y comentarios recuperados y tareas de mantenimiento (salvo TT-M.3, descartada). |
| Documentación | Historias v1.4 y posteriores, Product Backlog, [Fuentes de datos](fuentes_de_datos), [riesgos 1.3](gestion_de_riesgos), estimado frente a real y README. |

#### Evidencias

- 404 de 404 pruebas sin servicios externos.
- Tareas: estado en el [Product Backlog](product_backlog#7-recuento-de-tareas) y commits en el [diario](diario_de_trabajo).
- Kanban: US-004, US-010, US-016, US-020, US-027 y US-034 están en Done (D-13).

#### Pendiente y limitaciones

- Historias no empezadas: US-005, US-006, US-007, US-009, US-018 y US-028.
- Por comprobar en la app: T-032.3.
- `Won't`: direcciones y puntos del mapa (US-001, US-020), cinco trayectos comprobados a mano (US-010) y TT-M.3 (contraseñas iniciales en el código).
- No hay horas registradas: el esfuerzo se estima a partir de los commits.

</details>

**Comentario.** Review de cierre: el trabajo de las historias empezadas está hecho, hay 404 pruebas que no dependen de servicios externos y 6 historias pasan a Done en el Kanban. Por primera vez se dice claramente qué se descarta (Won't) y qué no se ha empezado (6 historias).

---

## 7. Evolución del resultado de los sprints

| Sprint | Objetivo | HU terminadas / comprometidas | Fuera de lo previsto | Pruebas automáticas |
|---|---|:-:|---|:-:|
| [1](sprint_1_review) | Parcial | 0 / 0 | — | 0 |
| [2](sprint_2_review) | Superado | Fase inicial de US-001 / 2 | 4 HU trabajadas sin estar en el sprint | 0 |
| [3](sprint_3_review) | Cumplido | 2 / 8 | — | 41 |
| [4](sprint_4_review) | Parcial | 3 / 4 | US-024 retirada; US-012, US-014, US-015 y US-026 trabajadas sin estar en el planning | 48 |
| [5](sprint_5_review) | Parcial | US-017 (backend) / 6 propuestas | US-030 añadida; US-016 sin hacer; US-038 trabajada sin estar en el planning | 260 |
| [6](sprint_6_review) | Cumplido en lo empezado | 6 HU a Done | 6 HU sin empezar | 404 |

Los resultados mejoran en tres aspectos:

1. **Cumplir lo comprometido.** Se pasa de trabajar fuera del sprint (Sprint 2) y de cerrar 2 de 8 historias (Sprint 3) a cerrar 3 de 4 (Sprint 4), aunque se siguió trabajando en historias fuera del planning. En el Sprint 5 no se puede medir porque el compromiso no se registró, que es justo lo que corrige el Sprint 6.
2. **Evaluar con más rigor.** La review 2 da el objetivo por «cumplido y superado» aunque una de las dos historias comprometidas no se terminó. Desde la review 5 se separa backend, interfaz y extremo a extremo, y se dan pruebas de cada afirmación (commits y suite ejecutada sobre una copia limpia). Las reviews dicen menos «terminado», pero lo que dicen es más fiable.
3. **Calidad.** Las pruebas automáticas pasan de 0 a 41, 48, 260 y 404, y desde el Sprint 4 no dependen de Internet.

---

## 8. Qué aprendimos

- Superar el objetivo no es un buen resultado si se consigue con trabajo que no estaba comprometido (Sprint 2).
- Retirar una historia a tiempo (US-024) es mejor que presentarla a medias.
- Separar backend, interfaz y extremo a extremo hace la review más honesta, aunque haya menos historias «terminadas».
