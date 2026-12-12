# Sprint Plannings

**Autor:** Íñigo Cueto Hernández
**Fecha:** 12/12/2026

## Índice

- [1. Sprint 1](#1-sprint-1)
- [2. Sprint 2](#2-sprint-2)
- [3. Sprint 3](#3-sprint-3)
- [4. Sprint 4](#4-sprint-4)
- [5. Sprint 5](#5-sprint-5)
- [6. Sprint 6](#6-sprint-6)
- [7. Evolución de la planificación y de la estimación](#7-evolución-de-la-planificación-y-de-la-estimación)
- [8. Qué aprendimos](#8-qué-aprendimos)

---

## 1. Sprint 1

Documento original: [Sprint 1 Planning](sprint_1_planning)

<details>
<summary><b>Ver el planning completo del Sprint 1</b></summary>

### Sprint Planning - Sprint 1

**Fechas del sprint:** 17/09/2026 – 02/10/2026

---

#### Objetivo del sprint

Definir el proyecto y el modo de trabajo del equipo antes de comprometer funcionalidades: elegir el proyecto y los grupos de trabajo, empezar el Product Backlog y preparar una estructura inicial de repositorio y documentación.

##### Sprint Goal (reconstruido a partir del objetivo original)

> Al terminar el sprint, el equipo habrá acordado una primera visión y alcance del proyecto, creado un borrador del Product Backlog y dejado preparado un repositorio con documentación inicial para comenzar el desarrollo en una iteración posterior.

El documento original no formula un Sprint Goal separado; esta frase sintetiza su objetivo y las tareas previstas, no es una cita literal.

Este es un sprint de puesta en marcha y adaptación a Scrum. No se plantea cerrar una funcionalidad completa de cara a los usuarios.

---

#### Historias de usuario seleccionadas

**No se seleccionan historias de usuario para implementación.** El trabajo se centra en elegir y definir el proyecto, preparar el backlog inicial y organizar el trabajo del equipo.

La creación y revisión inicial de historias forma parte de las tareas de preparación, pero no equivale a comprometerse a implementar una historia durante este sprint.

---

#### Trabajo previsto

1. **Definir el proyecto:** elegir la propuesta, describir su objetivo y acordar un alcance inicial.
2. **Organizar el equipo:** acordar los grupos de trabajo necesarios para preparar el proyecto.
3. **Preparar el Product Backlog:** redactar las primeras historias de usuario y ordenar la información disponible.
4. **Crear el repositorio inicial:** dejar disponible una base común para continuar el trabajo en la siguiente iteración.

##### Asignación

La planificación original no asigna responsables individuales a estas tareas. Por ello, se consideran trabajo del equipo y no se atribuyen retrospectivamente responsables que no constan en el planning.

---

#### Resultados esperados

- Una primera descripción compartida del proyecto y de su alcance.
- Un borrador inicial del Product Backlog y de las historias de usuario.
- Un repositorio inicial disponible para que el equipo pueda continuar el trabajo.

#### Fuera del alcance

- Implementar y dar por terminada una funcionalidad completa para viajeros.
- Cerrar prioridades y estimaciones definitivas de todas las historias.
- Dar por validada la conexión con fuentes externas o los datos en tiempo real.

La presentación inicial deja la validación técnica de las fuentes y la priorización del backlog como trabajo posterior.

</details>

**Comentario.** Al ser el primer sprint, fue distinto del resto: se dedicó a poner en marcha el proyecto y no hubo historias de usuario comprometidas ni estimaciones, ni una forma de comprobar los resultados. Por eso la review solo pudo darlo por «parcialmente cumplido». Tareas: [Sprint 1 Backlog](sprint_1_backlog).

---

## 2. Sprint 2

Documento original: [Sprint 2 Planning](sprint_2_planning)

<details>
<summary><b>Ver el planning completo del Sprint 2</b></summary>

### Sprint Planning - Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026

---

#### Objetivo del sprint

Establecer la estructura inicial del proyecto, preparar el entorno de desarrollo y procesar un archivo de datos de estaciones para poder consultarlo desde la terminal.

##### Sprint Goal (reconstruido a partir del objetivo original)

> Dejar una primera base de la aplicación capaz de leer los datos disponibles de Cercanías y mostrarlos desde la terminal, con el repositorio y la documentación preparados para continuar el desarrollo.

El planning original no formula un Sprint Goal separado; esta frase resume el objetivo y el alcance previsto, no es una cita literal.

---

#### Historias de usuario seleccionadas

| Historia | Alcance previsto en este sprint |
|---|---|
| **US-003 — Obtener datos de servicios externos de transporte** | Empezar a disponer de datos de transporte y procesar el archivo inicial de estaciones. La selección no especifica todavía varias fuentes ni una actualización automática. |
| **US-001 — Encontrar una ruta entre dos ubicaciones** | Fase inicial: identificar o localizar estaciones. No se compromete todavía el cálculo completo de rutas entre ubicaciones cualesquiera. |

El documento original no recoge prioridades, estimaciones ni criterios de aceptación detallados para este corte; no se añaden valores que no estén documentados.

---

#### Trabajo previsto

1. Preparar la estructura inicial de carpetas y del repositorio.
2. Configurar el entorno para que el proyecto se pueda ejecutar desde los equipos del grupo.
3. Redactar y mantener el README, la memoria y la documentación inicial de la wiki.
4. Descargar y limpiar el archivo inicial de datos de estaciones.
5. Implementar la lectura del archivo y mostrar la información desde la terminal.

##### Asignación

La planificación original enumera estas tareas, pero no asigna responsables individuales. El reparto que se puede reconstruir a partir del diario y de los commits se documenta en la Review, no se presenta como una asignación previa.

---

#### Resultados esperados

- Un repositorio y una estructura de proyecto con los que el equipo pueda continuar trabajando.
- Un entorno de desarrollo configurado y unas instrucciones iniciales de uso.
- Un archivo de estaciones que pueda cargarse y consultarse desde la terminal.
- Una primera fase de identificación de estaciones para US-001.

#### Fuera del alcance comprometido

- Completar el cálculo de rutas y la comparación de alternativas.
- Consultar llegadas o planificar viajes a una hora determinada.
- Conectar datos en tiempo real o entregar una aplicación web.

Estas funcionalidades aparecen en el trabajo y las propuestas posteriores, pero no forman parte de las dos historias seleccionadas en este planning.

</details>

**Comentario.** Fue el primer sprint con historias: US-003 y la fase inicial de US-001, todavía sin prioridad, estimación ni criterios de aceptación para ese corte. De las cinco acciones de la [retrospectiva 1](sprint_1_retrospective) solo se aplicó una, trabajar con los datos reales de Renfe. Seguía sin haber responsables ni una forma acordada de comprobar si algo estaba terminado. Sin esos límites, el equipo trabajó en cuatro historias que no estaban en el sprint (US-002, US-004, US-010 y US-011) y US-003 se quedó al 50 %. Tareas: [Sprint 2 Backlog](sprint_2_backlog).

---

## 3. Sprint 3

Documento original: [Sprint 3 Planning](sprint_3_planning)

<details>
<summary><b>Ver el planning completo del Sprint 3</b></summary>

### Sprint Planning - Sprint 3

**Fecha de inicio:** 20/10/2026

**Fecha de fin:** 03/11/2026

---

#### Objetivo del sprint

Pasar de la aplicación de terminal a una **aplicación web**:

- exponer la lógica que ya existe (rutas, llegadas, estaciones) mediante una **API REST**;
- construir un **primer frontend** que permita buscar rutas, consultar llegadas, buscar estaciones y explorar la red de líneas.

Al mismo tiempo, ordenar el repositorio y la documentación (wiki, Git LFS), mantener los horarios actualizados y empezar las **pruebas automáticas**.

---

#### Historias de usuario seleccionadas

Las prioridades `P0`/`P1`/`P2` y los puntos siguientes se conservan como constaban en el planning de este sprint. Son notación histórica: como equivalencia orientativa, P0 = Must, P1 = Should, P2 = Could y 3/5/8/13 puntos = S/M/L/XL. La notación vigente se define en `historiasdeusuario.md` y `product_backlog.md`.

| Historia | Prioridad (original) | Tamaño (puntos originales) | Alcance en este sprint |
|---|:-:|:-:|---|
| **US-019** Acceder a una pantalla principal estructurada | P0 | 3 | Página principal con navegación por pestañas: rutas, llegadas, estaciones y mapa |
| **US-020** Buscar estaciones, paradas y ubicaciones | P0 | 5 | Búsqueda de estaciones por nombre, sin distinguir tildes ni mayúsculas, con tolerancia a erratas y sugerencias cuando el nombre es ambiguo. Solo estaciones de Cercanías |
| **US-021** Configurar y lanzar una búsqueda de ruta | P0 | 5 | Formulario de origen y destino, con intercambio de estaciones y elección del criterio de orden, conectado a la API |
| **US-022** Consultar los resultados de una ruta de forma comprensible | P0 | 5 | Lista de rutas con sus tramos, líneas, horas, duración y transbordos |
| **US-025** Consultar el detalle de una estación y sus próximas llegadas | P1 | 5 | Pestaña de llegadas con filtro por línea y número de trenes |
| **US-023** Explorar la red de transporte en un mapa interactivo | P1 | 8 | Mapa de líneas de Cercanías Madrid y recorrido de cada línea con sus estaciones |
| **US-002** Comparar rutas alternativas *(continuación)* | P1 | 5 | Que el usuario elija el criterio de orden: tiempo, precio o transbordos (criterio 5) |
| **US-003** Obtener datos de servicios externos de transporte *(continuación)* | P0 | 8 | Actualizar los horarios GTFS y hacer que el cargador no falle con datos mal formados (criterio 4) |

**Total comprometido:** 44 puntos.

US-002 y US-003 vienen del sprint 2, donde quedaron a medias. Aquí solo se abordan los criterios indicados.

##### Fuera de este sprint

- **US-012 y US-024 (trenes en tiempo real):** dependen de conectar una fuente en tiempo real (US-003), que aún no se ha investigado. Pasan al sprint 4.
- **US-013 y US-014 (cuentas y favoritos):** prioridad P2. No entran mientras el flujo principal de la web no esté terminado.
- **US-026 (responsive y accesibilidad):** se tiene en cuenta al construir la web, pero la revisión completa se deja para cuando el frontend esté estable.

---

#### Tareas y asignación

##### Backend e integración

- **Íñigo:** proyecto Spring Boot con API REST y Swagger UI (`files/backendAPI`):
  - endpoints de estaciones, próximas llegadas y rutas, que sirven de base a US-020, US-021, US-022 y US-025;
  - carga de la red una sola vez al arrancar.
- **Diego:**
  - búsqueda de estaciones por nombre en la API, con tolerancia a erratas y aviso de ambigüedad (US-020);
  - parámetro de criterio de orden en `/api/rutas` (US-002).
- **Sergio:**
  - endpoint de estaciones por línea (US-023);
  - actualización de los horarios GTFS (US-003).
- **Pit:** cargador GTFS más robusto (US-003, criterio 4):
  - lectura en UTF-8;
  - campos entre comillas;
  - columnas localizadas por la cabecera.

##### Frontend

- **Diego:** primera versión de la web de cara al usuario:
  - pantalla principal y pestañas (US-019);
  - formulario y resultados de rutas (US-021, US-022);
  - llegadas (US-025);
  - directorio de estaciones (US-020).
- **Sergio:** pestaña de mapa de líneas con el recorrido de cada línea (US-023).

##### Pruebas

- **Pit:** primeras pruebas JUnit del backend:
  - cargador GTFS;
  - búsqueda de estaciones y próximas llegadas;
  - buscador de rutas;
  - pruebas de integración de la API.

##### Repositorio y documentación

- **Rodrigo:**
  - reorganización del repositorio (`files/Java`, datos separados del código);
  - instrucciones de instalación en el README;
  - organización de la wiki y páginas de los sprints.
- **Pit:**
  - Git LFS para los horarios;
  - paso de la documentación del repositorio a la wiki;
  - README con los requisitos (JDK 17, Maven).
- **Sergio:**
  - épica de frontend (EP-10, US-019 a US-026);
  - prioridad y tamaño de todas las historias;
  - diario de trabajo.
- **Íñigo:** plan de gestión de riesgos.

---

#### Definición de terminado

Una historia se considera terminada cuando:

1. Cumple los criterios de aceptación incluidos en el alcance de este sprint.
2. Funciona en la web conectada a la API, con los horarios reales del GTFS.
3. Está subida a `main` y el proyecto compila y arranca para todo el equipo.
4. Otra persona del equipo la ha probado.

---

#### Riesgos principales del sprint

Ver [Gestión de riesgos](gestion_de_riesgos). Los que más afectan a este sprint:

- **Caducidad de los horarios:** los datos de este sprint caducan el 21/11.
- **Integración conflictiva:** todos trabajan sobre `main` a la vez.
- **Código duplicado:** las clases están en `files/Java` y en `files/backendAPI`.

</details>

**Comentario.** Es el planning que más cambia respecto al anterior, y se debe a la [retrospectiva 2](sprint_2_retrospective). Cada tarea tiene responsable y cada historia tiene prioridad (P0–P2) y tamaño en puntos Fibonacci, 44 en total. Hay también una Definición de terminado de cuatro puntos y una sección de riesgos, que aparece por primera vez porque ese sprint vimos la gestión de riesgos en clase. Las historias que venían del sprint 2 (US-002 y US-003) se limitan a un criterio concreto en vez de reabrirse enteras. Lo que no se corrigió fue el volumen: se comprometieron 8 historias y solo 2 se terminaron en el alcance del sprint. Tareas: [Sprint 3 Backlog](sprint_3_backlog).

---

## 4. Sprint 4

Documento original: [Sprint 4 Planning](sprint_4_planning)

<details>
<summary><b>Ver el planning completo del Sprint 4</b></summary>

### Sprint Planning - Sprint 4

**Fechas:** 3–17 de noviembre de 2026
**Base de la planificación:** Daily Scrum del 4 de noviembre de 2026
**Documento relacionado:** `historiasdeusuario.md`

#### Objetivo del sprint

##### Sprint Goal

Completar el mapa de Cercanías e integrar la fuente oficial de datos en la aplicación. Mostrar posiciones de trenes solo si la fuente las proporciona y permite consultarlas. Implementar el registro, inicio y cierre de sesión de viajeros, manteniendo públicas las consultas de transporte.

La disponibilidad y las condiciones de uso de la fuente debían confirmarse al inicio. Si no hubiera un feed accesible, los horarios planificados no se presentarían como posiciones en tiempo real.

#### Historias y trabajo seleccionado

Las prioridades y tallas de esta tabla siguen MoSCoW y la escala de camiseta. La columna de puntos y el total reflejan la estimación original del planning y se conservan solo por trazabilidad. Para el tamaño vigente prevalece la talla indicada en `historiasdeusuario.md` o `product_backlog.md`.

| Historia o trabajo | Prioridad | Talla | Estimación original (puntos) | Objetivo del sprint |
|---|---:|---:|---:|---|
| **T-API**, integración de la fuente oficial | Must | XL | 13 puntos | Integrar los datos disponibles y gestionar los casos en que falten o no sean válidos. Es trabajo técnico: US-003 no figura en la versión actual de `historiasdeusuario.md`. |
| **US-023**, mapa interactivo | Should | L | 8 puntos | Completar el mapa, sus líneas, estaciones, leyenda y controles. |
| **US-024**, trenes en tiempo real | Should | L | 8 puntos | Mostrar posiciones oficiales disponibles y su estado de actualización. Depende de T-API y US-023. |
| **US-013**, registro e inicio de sesión | Should | XL | 13 puntos | Implementar el alcance mínimo de cuentas de viajeros y proteger sus credenciales. |

**Estimación inicial seleccionada:** 42 puntos. US-013 tenía alcance parcial previsto, por lo que no se consideraría terminada si quedaban criterios de aceptación pendientes. US-012 se solapa con US-023 y US-024 y no se estima por duplicado.

#### Dependencias y límites

- Confirmar el acceso, formato y condiciones de uso de la fuente oficial. Si no ofrece posiciones, documentar el bloqueo y mantener diferenciados los horarios planificados.
- US-024 depende de la fuente y del mapa. US-013 puede avanzar en paralelo.
- Las consultas de rutas, estaciones y llegadas deben seguir disponibles sin iniciar sesión. El registro público solo crea cuentas de viajeros.
- Quedan fuera: favoritos, rutas guardadas, títulos y alertas, recuperación de contraseña, eliminación de cuenta, otros operadores y análisis de movilidad.

#### Reparto orientativo

- **Sergio:** investigar e integrar la fuente oficial, coordinar el formato de datos con Diego y documentar sus limitaciones.
- **Diego:** implementar las cuentas de usuario y coordinar la revisión de seguridad con Pedro.
- **Íñigo:** completar el mapa y coordinar con Diego los formularios de registro, inicio y cierre de sesión.
- **Rodrigo:** trabajo de US-024 sobre posiciones y actualización. La planificación indica que la documentación ya estaba hecha y que el reparto de la implementación quedaba pendiente; coordinaría con Sergio e Íñigo.
- **Pedro:** pruebas, revisión de errores y datos desactualizados, accesibilidad y evidencias para la review.

El reparto era orientativo. El equipo debía revisar al inicio el trabajo de T-API y US-013 y redistribuirlo si aparecían bloqueos.

#### Definition of Done (criterios de terminado)

- Cumple los criterios de aceptación acordados para el alcance del sprint y está integrado en la aplicación.
- Se han probado el flujo normal y los errores relevantes, sin depender de la conexión externa para las pruebas automáticas.
- Se distingue la información planificada de las posiciones en tiempo real y se indica cuándo los datos están desactualizados.
- Las contraseñas no se guardan en texto claro y las funciones restringidas no quedan abiertas al público.
- Otra persona del equipo lo ha revisado y hay documentación y evidencias para la sprint review.

#### Riesgos principales

- **Fuente oficial inaccesible o limitada:** confirmar su disponibilidad al principio y acordar una alternativa sin simular posiciones reales.
- **Datos incompletos o desactualizados:** mostrar solo la información recibida e indicar su vigencia.
- **Alcance y dependencias de US-024:** priorizar entregas pequeñas y no presentarla como terminada si falta su integración con la fuente y el mapa.
- **Coordinación entre mapa, datos y cuentas:** acordar el reparto y revisar los cambios compartidos antes de integrarlos.
- **Privacidad y seguridad de las cuentas:** limitar los datos guardados y no permitir que el registro público cree cuentas con permisos especiales.

</details>

**Comentario.** Se planificó a partir del Daily Scrum del 04/11, el primero registrado. El compromiso baja de 8 a 4 elementos (3 historias y la tarea técnica T-API), pero el tamaño casi no cambia (42 puntos frente a 44). Se usan dos formas de medir: talla de camiseta y puntos. El planning ya tiene en cuenta que US-024 depende de T-API y de US-023 y dice que no se presente como terminada si falta esa integración. Es justo la regla que se aplicó al retirarla. La DoD añade pruebas sin conexión externa, contraseñas cifradas y revisión por otra persona. Tareas: [Sprint 4 Backlog](sprint_4_backlog).

---

## 5. Sprint 5

Documento original: [Sprint 5 Planning](sprint_5_planning)

<details>
<summary><b>Ver el planning completo del Sprint 5</b></summary>

### Sprint Planning - Sprint 5

**Inicio del sprint:** 17 de noviembre de 2026 (planificación consolidada el 20 de noviembre de 2026) --> **Final del sprint:** 1 de diciembre de 2026

**Documentos relacionados:** `historiasdeusuario.md`, `product_backlog.md`, `sprint_3_planning.md`, `sprint_4_planning.md`

---

#### 1. Sprint Goal

> Ampliar la plataforma en tres áreas: gestión y personalización de cuentas (EP-08), detección y notificación de incidencias y análisis de movilidad (EP-05), acompañando el desarrollo con pruebas, revisión del código, seguimiento del trabajo y coordinación con los otros grupos.

#### 2. Alcance propuesto

El planning recoge un corte recomendado, no una selección final confirmada. **Pedro y Rodrigo deben acordar las historias y reflejar la selección definitiva en el Kanban.** Las estimaciones siguientes son orientativas:

| Área | Historias propuestas | Tallas estimadas |
|---|---|---|
| Usuarios (EP-08) | US-014 (S), US-015 (S), US-016 (M) | S, S, M |
| Incidencias | US-017 (L), US-031 (L) | L, L |
| Análisis de movilidad (EP-05) | US-008 (L) o, como alternativa, US-007 (XL) | L o XL |
| **Total del corte recomendado** | Con US-008 / con US-007 | No se suman tallas |

US-027 también figura como alternativa en el planning original. Si se elige, hay que revisar dependencias y ajustar el corte en el Kanban, no sumarla automáticamente al alcance recomendado. Los criterios de aceptación y dependencias de cada historia se mantienen en `historiasdeusuario.md` y `product_backlog.md`. Las tallas corresponden a la convención vigente de `historiasdeusuario.md`. El planning original sumaba 35/40 puntos para estos cortes; se conserva esa cifra solo como referencia histórica, ya que las tallas no se suman.

#### 3. Responsabilidades

- **Sergio:** mantener Kanban, documentación y glosario; revisar riesgos en las reuniones; coordinar las revisiones externas; documentar decisiones y aprendizajes del proyecto; revisar con el equipo la licencia y titularidad antes de cualquier contacto externo.
- **Diego e Íñigo:** desarrollar con pruebas; revisar y documentar el código asistido por IA; realizar la revisión cruzada al grupo de estudio.
- **Pedro y Rodrigo:** confirmar el alcance de historias en el Kanban, coordinar su desarrollo con el equipo y realizar la revisión cruzada al grupo de sombras.

#### 4. Acuerdos de trabajo y calidad

- Preparar pruebas automáticas junto con cada funcionalidad, incluidos casos normales y de error.
- Revisar manualmente y comentar el código asistido por IA antes de integrarlo, comprobando su propósito, supuestos y casos límite.
- Mantener actualizado el Kanban y registrar allí el estado real del trabajo.
- Coordinar las revisiones entre grupos con tiempo para incorporar el feedback al backlog.
- Actualizar el seguimiento de riesgos en las reuniones del sprint. Documentar también las decisiones y qué habría recomendado Scrum frente a lo realizado.

#### 5. Definition of Done

La checklist común de terminado se mantiene en la página [Checklist de finalización](checklist_dod).

#### 6. Riesgos principales

- **Alcance disperso (R07):** confirmar un corte asumible en el Kanban y posponer lo que exceda la capacidad.
- **Dependencias o fuentes de datos no disponibles (R01 y R02):** comprobar su estado y disponer de datos locales o *fixtures* como alternativa.
- **Errores en código asistido por IA (R11):** revisión humana y pruebas de casos límite antes de integrar.
- **Revisiones cruzadas tardías (riesgo propio del sprint, no está en el plan de riesgos):** acordar un intercambio intermedio para dejar margen a correcciones.
- **Datos insuficientes para el análisis de movilidad (relacionado con R02):** distinguir datos observados de estimaciones y documentar origen y supuestos.

</details>

**Comentario.** Sigue lo propuesto en la [retrospectiva 4](sprint_4_retrospective): sus cuatro «Notas para el siguiente sprint» pasan casi literalmente a los acuerdos de trabajo (pruebas con cada funcionalidad, revisión del código asistido por IA, Kanban al día y riesgos en cada reunión). La DoD pasa a ser una página propia, la [Checklist de finalización](checklist_dod). Las tallas dejan de sumarse; el planning original sumaba 35 o 40 puntos (dependiendo de si se hacía US-008 o US-007). Un punto flojo es que solo propone un corte y deja la selección final para el Kanban, donde nunca se registró. Por eso la review y la retro del Sprint 5 no pueden comparar lo comprometido con lo terminado. Tareas: [Sprint 5 Backlog](sprint_5_backlog).

---

## 6. Sprint 6

Documento original: [Sprint 6 Planning](sprint_6_planning)

<details>
<summary><b>Ver el planning completo del Sprint 6</b></summary>

### Sprint Planning - Sprint 6

**Fechas del sprint:** 1–15 de diciembre de 2026
**Documentos relacionados:** `historiasdeusuario.md`, `product_backlog.md`, `estado_historias.md`, `diario_de_trabajo.md`, `memoria.md`, `gestion_de_riesgos.md`, `checklist_dod.md`

---

#### 1. Sprint Goal

> Cerrar el proyecto con el estado real de las historias verificado en el producto y el Kanban, resolver las correcciones documentales pendientes y entregar una memoria final respaldada por commits, pruebas y diario de trabajo.

#### 2. Trabajo planificado

| Área | Trabajo del sprint | Resultado esperado |
|---|---|---|
| **Historias y Kanban** | Revisar todas las HUs contra sus criterios de aceptación, implementación, pruebas y evidencia. Contrastar el Kanban con el repositorio y actualizar los estados solo cuando estén justificados. | Kanban y `estado_historias.md` reflejan el mismo estado verificable, con evidencia y criterios pendientes por HU. |
| **Cierre funcional** | Tras la auditoría, completar las HUs parciales cuyo trabajo restante permita terminar sus criterios y ejecutar sus pruebas. Revisar en particular las HUs parciales registradas en el estado del 30/11: US-001, 002, 003, 004, 008, 010, 011, 012, 020–026 y 030–032. Reexaminar US-016 y US-031 a la luz de los commits del 1/12; comprobar también las pantallas recientes de US-008 y US-030. | Historias cerradas de extremo a extremo cuando cumplan el DoD. Las demás quedan con criterios faltantes descritos, no marcadas como terminadas por tener código parcial. |
| **Correcciones de actas** | Resolver las observaciones pendientes de las actas de los grupos Apuestas y Taller: claridad, tamaño y criterios de las HUs, INVEST, alcance de las épicas, riesgos, backlog, roles e inconsistencias de documentación. Registrar la resolución de cada punto. | Acciones aplicadas y reflejadas en la wiki, o justificadas como no aplicables. |
| **Memoria y documentación** | Completar `memoria.md` como memoria final del proyecto. Incorporar resultados, decisiones, pruebas, limitaciones y aprendizajes. Desglosar para los cinco integrantes el porcentaje de trabajo y las horas dedicadas a wiki/documentación y producto, además de valorar calidad, correcciones y retrabajo, basándose en commits y diario. Actualizar diario, estado de HUs y review/retrospective del Sprint 5 con los cambios posteriores al 30/11. | Documentación de cierre coherente con el repositorio y el Kanban. Las horas no registradas se presentan como estimaciones y se distinguen de los datos observables. |
| **Estimaciones y esfuerzo** | Comparar la talla inicial de cada HU con el tiempo registrado, los cambios de código, pruebas, documentación y retrabajo observables. Conservar la estimación original y documentar desviaciones y una calibración para futuros trabajos. | Comparativa trazable. Las horas sin registro se identifican como estimadas, no como medidas; las líneas de código se usan solo como indicador auxiliar. |
| **Calidad y cierre** | Ejecutar la suite completa en la versión integrada, probar los flujos principales de las HUs que se cierren y verificar la [Checklist de finalización](checklist_dod). Comprobar enlaces, navegación de la wiki, README y sincronía entre documentación, Kanban y repositorio. | Pruebas y revisión registradas, incidencias de cierre corregidas y artefactos de entrega consistentes. |

La fotografía de `estado_historias.md` con fecha 30/11 registra 5 HUs completas, 18 parciales y 9 pendientes. Es solo el punto de partida: los cambios del 1/12 y la auditoría de criterios pueden cambiar el recuento. El objetivo es determinar y documentar el estado real, no alcanzar un número predeterminado de HUs completadas.

#### 3. Acuerdos de trabajo y calidad

- El Kanban recoge todas las tareas de este planning y se actualiza conforme se completa cada una. No se requiere acordar un corte adicional para empezar el trabajo.
- El equipo se autoorganiza y puede redistribuir las tareas según avance el sprint; no se fijan asignaciones individuales en este planning.
- Cada HU que se cierre debe tener criterios satisfechos, pruebas relevantes, revisión e integración, con evidencia enlazada o documentada.
- En el análisis de esfuerzo se separan horas registradas de aproximaciones. El recuento de commits o líneas de código no se interpreta por sí solo como productividad.
- Las incidencias, decisiones y limitaciones que afecten al cierre se registran en el Kanban, el diario o la memoria, según corresponda.

#### 4. Definition of Done

Se aplica la [Checklist de finalización](checklist_dod). Para el cierre documental, además, memoria, diario, Kanban y estado de HUs deben ser coherentes entre sí y estar respaldados por la evidencia disponible.

#### 5. Riesgos principales

- **Diferencia entre Kanban y producto:** contrastar cada HU con criterios y evidencia antes de actualizar su estado.
- **Alcance de cierre mayor que el tiempo disponible (R07):** priorizar memoria, auditoría completa y correcciones que permitan cerrar HUs casi terminadas; dejar explícito el trabajo que siga pendiente.
- **Falta de registro horario:** no inventar horas; presentar claramente las estimaciones y sus límites.
- **Documentación desactualizada respecto a los últimos commits:** revisar el trabajo del 1/12 y repetir las pruebas sobre la versión integrada antes de cerrar.
- **Riesgos del proyecto sin sincronizar:** mantener las acciones y estado de riesgos alineados con [Gestión de riesgos](gestion_de_riesgos).

</details>

**Comentario.** Al ser el sprint de cierre, se cambia el enfoque: no se compromete un número de historias, sino comprobar el estado real de cada una contra sus criterios y cerrar las que estaban casi terminadas. Aplica tres aprendizajes de la [retrospectiva 5](sprint_5_retrospective): el Kanban contiene todas las tareas del planning, una historia solo se cierra de extremo a extremo y con evidencia, y se compara la talla estimada con el esfuerzo real. También es el primer planning sin asignaciones individuales, porque el equipo se autoorganiza ([Equipo y funcionamiento Scrum](equipo_y_scrum#5-lo-que-teníamos-que-mejorar-y-cuánto-hemos-mejorado)). Tareas: [Sprint 6 Backlog](sprint_6_backlog).

---

## 7. Evolución de la planificación y de la estimación

| Sprint | Técnica de estimación | Compromiso | HU comprometidas | HU terminadas en el alcance del sprint | Qué cambió por la review o retro anterior |
|---|---|---|:-:|---|---|
| [1](sprint_1_planning) | Ninguna | Tareas de preparación | 0 | 0 | — |
| [2](sprint_2_planning) | Ninguna | 2 HU, una solo en fase inicial | 2 | Fase inicial de US-001; US-003 al 50 % | Trabajar con los datos reales |
| [3](sprint_3_planning) | Puntos Fibonacci (3/5/8/13) y prioridad P0–P2 | 44 puntos | 8 | 2 (US-019, US-020) y un criterio de US-002 y de US-003 | Responsables, DoD, riesgos, continuaciones acotadas |
| [4](sprint_4_planning) | Talla de camiseta, puntos y MoSCoW | 42 puntos | 4 | 3 (T-API, US-023, US-013); US-024 retirada | Daily, dependencias explícitas, DoD ampliada |
| [5](sprint_5_planning) | Tallas, sin sumarlas | Corte propuesto, sin selección registrada | 6 propuestas | US-017 en backend; US-031, US-008 y US-030 parciales; US-016 sin hacer | Acuerdos de pruebas, IA, Kanban y riesgos; Checklist de finalización |
| [6](sprint_6_planning) | Tallas y calibración estimada frente a real | Auditoría y cierre, sin número fijo de HU | — | 6 HU pasan a Done en el Kanban | Corte en el Kanban, cierre de extremo a extremo, calibración |

La planificación pasó por tres fases:

1. **Sin estimar (Sprints 1 y 2).** No había ni tamaño ni criterio de terminado, así que el plan no ponía límites al trabajo. En el Sprint 2 se avanzó en seis historias y solo dos eran del sprint.
2. **Puntos (Sprints 3 y 4).** Estimar en puntos dejó ver que nos comprometíamos a demasiado: 44 y 42 puntos en dos semanas. En el Sprint 4 se pasó de 8 a 4 elementos y se terminaron 3 de 4, frente a 2 de 8. El tamaño total casi no bajó, así que la mejora vino de tener menos piezas en paralelo y de ver las dependencias, no de comprometer menos.
3. **Tallas y calibración (Sprints 5 y 6).** En el Sprint 5 se dejaron de sumar las tallas y, con ellas, la única medida de capacidad que teníamos. La [calibración de las tallas](historiasdeusuario#calibración-de-las-tallas) del 08/12/2026 corrige esto a posteriori: en las 11 historias completadas se estimaron 75 puntos y el esfuerzo visto en Git equivale a 88 (+17 %). 5 historias estaban bien estimadas, 5 se quedaron cortas y 1 fue alta. De ahí salen reglas para próximos trabajos: una historia que necesita servidor, pantalla y sesión es como mínimo M, un elemento técnico que dependa de los datos de Renfe empieza en XL, y hay que dejar un margen del 15–20 % para correcciones.

**Límite del análisis:** no se registraron horas, así que no se puede calcular la velocidad real. Las cifras de esfuerzo son estimaciones hechas a partir de los commits.

---

## 8. Qué aprendimos

- Un planning sin responsables ni forma de comprobar el resultado no pone límites al trabajo: en el Sprint 2 se trabajó en cuatro historias que no estaban comprometidas.
- Comprometer menos historias no basta si el tamaño total sigue igual. Lo que hizo fallar los Sprints 3 y 4 fueron las dependencias entre historias: en el Sprint 3 no se tuvieron en cuenta y en el 4 se vieron, pero US-024 no se dividió a tiempo.
- Al dejar de sumar tallas perdimos la medida de capacidad. La calibración final (+17 %) demuestra que habría que haber medido desde el principio y apuntado las horas.
- El compromiso hay que registrarlo en el Kanban en el momento en que se acuerda. Si no, la review no puede comparar nada. Además, cuando se termina una US, también hay que registrarlo en el Kanban, si no, no se puede saber cómo avanza el sprint mientras está en curso.
