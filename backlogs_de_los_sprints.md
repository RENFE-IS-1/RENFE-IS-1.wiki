# Sprint Backlogs

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

Los Sprint Backlogs de los seis sprints del proyecto. Cada uno recoge las historias que se comprometieron en su planning, divididas en funcionalidades con el criterio de aceptación al que corresponden y su tarea del [Product Backlog](backlog_del_producto), y las tareas que no son de ninguna historia. Para cada funcionalidad se indica si estaba hecha al cierre del sprint y si lo está hoy. Los del Sprint 2 al 6 los redactó Íñigo y el del Sprint 1, Sergio. El contenido está copiado de las páginas de cada sprint en la wiki.

## Índice

- [Primeras veces](#primeras-veces)
- [Sprint 1](#sprint-1)
  - [Relación con el planning](#relación-con-el-planning)
  - [Tareas sin historia](#tareas-sin-historia)
- [Sprint 2](#sprint-2)
  - [Relación con el planning](#relación-con-el-planning-1)
  - [US-001 — Encontrar una ruta entre dos lugares · Must, XL · fase inicial](#us-001--encontrar-una-ruta-entre-dos-lugares--must-xl--fase-inicial)
  - [US-003 — Obtener los datos de Renfe · Must, L](#us-003--obtener-los-datos-de-renfe--must-l)
  - [US-002 — Comparar rutas alternativas · Should, M · fuera del planning](#us-002--comparar-rutas-alternativas--should-m--fuera-del-planning)
  - [US-004 — Consultar las próximas llegadas a una estación · Should, M · fuera del planning](#us-004--consultar-las-próximas-llegadas-a-una-estación--should-m--fuera-del-planning)
  - [US-010 — Calcular rutas con los horarios · Must, XL · técnica · fuera del planning](#us-010--calcular-rutas-con-los-horarios--must-xl--técnica--fuera-del-planning)
  - [US-011 — Planificar un viaje a una hora concreta · Should, L · fuera del planning](#us-011--planificar-un-viaje-a-una-hora-concreta--should-l--fuera-del-planning)
  - [Tareas sin historia](#tareas-sin-historia-1)
- [Sprint 3](#sprint-3)
  - [Relación con el planning](#relación-con-el-planning-2)
  - [US-002 — Comparar rutas alternativas · Should, M · continuación](#us-002--comparar-rutas-alternativas--should-m--continuación)
  - [US-003 — Obtener los datos de Renfe · Must, L · continuación](#us-003--obtener-los-datos-de-renfe--must-l--continuación)
  - [US-019 — Pantalla principal organizada · Must, M](#us-019--pantalla-principal-organizada--must-m)
  - [US-020 — Buscar estaciones y direcciones · Must, M](#us-020--buscar-estaciones-y-direcciones--must-m)
  - [US-021 — Formulario de búsqueda de ruta · Must, M · historia en curso al cierre](#us-021--formulario-de-búsqueda-de-ruta--must-m--historia-en-curso-al-cierre)
  - [US-022 — Ver los resultados de una ruta de forma comprensible · Must, M · historia en curso al cierre](#us-022--ver-los-resultados-de-una-ruta-de-forma-comprensible--must-m--historia-en-curso-al-cierre)
  - [US-023 — Explorar la red en un mapa interactivo · Should, L · historia en curso al cierre](#us-023--explorar-la-red-en-un-mapa-interactivo--should-l--historia-en-curso-al-cierre)
  - [US-025 — Ver el detalle de una estación · Should, M · historia en curso al cierre](#us-025--ver-el-detalle-de-una-estación--should-m--historia-en-curso-al-cierre)
  - [Tareas técnicas sin historia](#tareas-técnicas-sin-historia)
- [Sprint 4](#sprint-4)
  - [Relación con el planning](#relación-con-el-planning-3)
  - [US-003 — Obtener los datos de Renfe · Must, L · T-API, terminada en el alcance del sprint](#us-003--obtener-los-datos-de-renfe--must-l--t-api-terminada-en-el-alcance-del-sprint)
  - [US-013 — Crear una cuenta e iniciar sesión · Should, XL · terminada en el alcance del sprint](#us-013--crear-una-cuenta-e-iniciar-sesión--should-xl--terminada-en-el-alcance-del-sprint)
  - [US-023 — Explorar la red en un mapa interactivo · Should, L · terminada en el alcance del sprint](#us-023--explorar-la-red-en-un-mapa-interactivo--should-l--terminada-en-el-alcance-del-sprint)
  - [US-024 — Ver los trenes en tiempo real en el mapa · Should, L · retirada del sprint](#us-024--ver-los-trenes-en-tiempo-real-en-el-mapa--should-l--retirada-del-sprint)
  - [US-012 — Ver la red y los trenes en un mapa · Should, XL · fuera del planning](#us-012--ver-la-red-y-los-trenes-en-un-mapa--should-xl--fuera-del-planning)
  - [US-014 — Guardar estaciones favoritas · Could, S · fuera del planning](#us-014--guardar-estaciones-favoritas--could-s--fuera-del-planning)
  - [US-015 — Guardar rutas habituales · Could, S · fuera del planning](#us-015--guardar-rutas-habituales--could-s--fuera-del-planning)
  - [US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Must, L · fuera del planning](#us-026--usar-la-app-en-cualquier-dispositivo-y-con-ayudas-de-accesibilidad--must-l--fuera-del-planning)
  - [Tareas técnicas sin historia](#tareas-técnicas-sin-historia-1)
- [Sprint 5](#sprint-5)
  - [Relación con el planning](#relación-con-el-planning-4)
  - [US-008 — Identificar zonas mal comunicadas · Could, L · backend hecho, entrega parcial al cierre](#us-008--identificar-zonas-mal-comunicadas--could-l--backend-hecho-entrega-parcial-al-cierre)
  - [US-014 — Guardar estaciones favoritas · Could, S · ya existía antes del sprint](#us-014--guardar-estaciones-favoritas--could-s--ya-existía-antes-del-sprint)
  - [US-015 — Guardar rutas habituales · Could, S · ya existía antes del sprint](#us-015--guardar-rutas-habituales--could-s--ya-existía-antes-del-sprint)
  - [US-016 — Elegir mis líneas frecuentes · Could, M · no implementada al cierre](#us-016--elegir-mis-líneas-frecuentes--could-m--no-implementada-al-cierre)
  - [US-017 — Detectar incidencias en las líneas · Should, L · técnica, completada en el backend](#us-017--detectar-incidencias-en-las-líneas--should-l--técnica-completada-en-el-backend)
  - [US-030 — Ver cómo afectan las incidencias al servicio · Should, M · añadida al corte, backend hecho](#us-030--ver-cómo-afectan-las-incidencias-al-servicio--should-m--añadida-al-corte-backend-hecho)
  - [US-031 — Ver avisos de incidencias dentro de la app · Should, L · parcial al cierre](#us-031--ver-avisos-de-incidencias-dentro-de-la-app--should-l--parcial-al-cierre)
  - [US-038 — Avisar de una incidencia que estoy viendo · Could, S · fuera del planning](#us-038--avisar-de-una-incidencia-que-estoy-viendo--could-s--fuera-del-planning)
  - [Tareas técnicas sin historia](#tareas-técnicas-sin-historia-2)
- [Sprint 6](#sprint-6)
  - [Relación con el planning](#relación-con-el-planning-5)
  - [US-001 — Encontrar una ruta entre dos lugares · Must, XL](#us-001--encontrar-una-ruta-entre-dos-lugares--must-xl)
  - [US-002 — Comparar rutas alternativas · Should, M](#us-002--comparar-rutas-alternativas--should-m)
  - [US-003 — Obtener los datos de Renfe · Must, L](#us-003--obtener-los-datos-de-renfe--must-l-1)
  - [US-004 — Consultar las próximas llegadas a una estación · Should, M](#us-004--consultar-las-próximas-llegadas-a-una-estación--should-m)
  - [US-008 — Identificar zonas mal comunicadas · Could, L](#us-008--identificar-zonas-mal-comunicadas--could-l)
  - [US-010 — Calcular rutas con los horarios · Must, XL · técnica](#us-010--calcular-rutas-con-los-horarios--must-xl--técnica)
  - [US-011 — Planificar un viaje a una hora concreta · Should, L](#us-011--planificar-un-viaje-a-una-hora-concreta--should-l)
  - [US-012 — Ver la red y los trenes en un mapa · Should, XL](#us-012--ver-la-red-y-los-trenes-en-un-mapa--should-xl)
  - [US-020 — Buscar estaciones y direcciones · Must, M](#us-020--buscar-estaciones-y-direcciones--must-m-1)
  - [US-021 y US-022 — Formulario y resultados de ruta · Must, M](#us-021-y-us-022--formulario-y-resultados-de-ruta--must-m)
  - [US-023 — Explorar la red en un mapa interactivo · Should, L](#us-023--explorar-la-red-en-un-mapa-interactivo--should-l)
  - [US-024 — Ver los trenes en tiempo real en el mapa · Should, L](#us-024--ver-los-trenes-en-tiempo-real-en-el-mapa--should-l)
  - [US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Must, L](#us-026--usar-la-app-en-cualquier-dispositivo-y-con-ayudas-de-accesibilidad--must-l)
  - [US-032 — Entender los errores, los resultados vacíos y los datos antiguos · Must, L](#us-032--entender-los-errores-los-resultados-vacíos-y-los-datos-antiguos--must-l)
  - [US-016 y US-031 — Reexaminadas por el planning · Could, M · Should, L](#us-016-y-us-031--reexaminadas-por-el-planning--could-m--should-l)
  - [Trabajo adicional de las historias](#trabajo-adicional-de-las-historias)
  - [Tareas del planning sin historia](#tareas-del-planning-sin-historia)
- [Resumen](#resumen)

---

## Primeras veces

En cada backlog están marcadas las tareas que aparecen por primera vez en el proyecto. Aquí se reúnen para que se vea cómo fue creciendo el trabajo de cada sprint:

| Qué | Primera vez | Después |
|---|---|---|
| Historias de usuario | [Sprint 1](#sprint-1) (29/09): versión 0.2, con criterios de aceptación | — |
| Pruebas automáticas | [Sprint 2](#sprint-2) (06/10): pruebas JUnit de US-004, retiradas el mismo día | [Sprint 3](#sprint-3) (31/10 y 01/11): 41 pruebas que ya se quedan |
| Gestión de riesgos | [Sprint 3](#sprint-3) (24/10): tabla de riesgos en el planning | Plan de gestión de riesgos v1.0 (02/11) |
| Estimaciones | [Sprint 3](#sprint-3) (24/10): prioridad P0–P2 y puntos Fibonacci | [Sprint 5](#sprint-5) (29/11): MoSCoW y tallas con horas |
| Definición de terminado | [Sprint 3](#sprint-3) (24/10): apartado del planning | [Sprint 5](#sprint-5) (29/11): página propia, la Checklist de finalización |
| Kanban y reuniones diarias | [Sprint 4](#sprint-4) | — |

---

## Sprint 1

**Fechas del sprint:** 17/09/2026 – 02/10/2026 · [Planning](sprint_1_planning) · [Review](sprint_1_review) · [Retrospective](sprint_1_retrospective)

> Sprint de puesta en marcha: el planning no selecciona historias de usuario, así que el backlog solo tiene tareas sin historia. Las fechas salen del [Diario de trabajo](diario_de_trabajo), que para este sprint se basa en el repositorio anterior (`pedrovipo2007-design/proyectoIS1`); el repositorio y la wiki actuales empiezan el 06/10. «Cierre» es el estado según la review. ✅ hecho · ◐ parcial · ❌ no hecho.

### Relación con el planning

El [planning](sprint_1_planning) no seleccionaba historias de usuario. Preveía cuatro tareas de puesta en marcha (definir el proyecto, organizar el equipo, preparar el Product Backlog y crear el repositorio), y las cuatro están en el backlog. Se añaden dos que surgieron al empezar: explorar los horarios GTFS, para saber con qué datos se iba a trabajar, y la presentación del sprint.

Quedaron a medias la definición del proyecto y la presentación, que dependían de validar las fuentes de datos y de fijar las prioridades, dos cosas que el propio planning dejaba para más adelante. También la organización del equipo, porque el reparto de tareas no quedó documentado.

### Tareas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| Definir el proyecto | Elegir la propuesta y acordar el alcance: plataforma de movilidad para Madrid con planificación de rutas y análisis de cómo se conectan los servicios (presentación v0.2) | ◐ |
| Organizar el equipo | Acordar los grupos de trabajo; el reparto de tareas no quedó documentado | ◐ |
| Primeras historias de usuario | Documento de historias v0.2 (29/09): creado y revisado por Pit y ampliado por Íñigo. Ya agrupa el trabajo en nueve áreas, que serán las épicas EP-01 a EP-09, y cada historia tiene criterios de aceptación | ✅ |
| Repositorio inicial | Base del repositorio y README (29/09), primera subida completa (01/10) y carpetas con memoria y planificación del Sprint 1 (02/10) | ✅ |
| Explorar los datos | Primeros horarios GTFS de Cercanías y un programa de prueba para consultarlos (30/09 y 01/10); exploración, no funcionalidad | ✅ |
| Presentación del Sprint 1 | Presentación v0.2 en borrador, con la validación de las fuentes y la prioridad del backlog para más adelante | ◐ |

Fuera del sprint (planning): implementar funcionalidades, cerrar prioridades y estimaciones y validar las fuentes de datos externas.

---

## Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026 · [Planning](sprint_2_planning) · [Review](sprint_2_review) · [Retrospective](sprint_2_retrospective)

> Criterios de [Historias de usuario](historias_de_usuario) (v1.4) y tareas del [Product Backlog](backlog_del_producto). «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ◐ parcial · ❌ no hecho · `Won't` descartado el 06/12 (D-06).

### Relación con el planning

El [planning](sprint_2_planning) seleccionaba dos historias con un alcance acotado: de US-003, tener los primeros datos y leer el archivo de estaciones; de US-001, solo la fase inicial de localizar estaciones. El backlog desglosa las dos por criterios. Lo comprometido estaba hecho al cierre, y en US-001 se llegó más lejos de lo previsto: ya se calculaba la ruta (criterio 4), que el planning no comprometía. El resto de criterios pasó a los sprints siguientes.

Las tareas de estructura, entorno y documentación del planning están en las tareas sin historia. Las primeras pruebas automáticas no estaban previstas. Además se trabajó en cuatro historias que no estaban en el planning: US-002, US-004, US-010 y US-011. Aparecen como «fuera del planning», con los mismos criterios que las planificadas, y la [retrospectiva](sprint_2_retrospective) lo recoge como uno de los problemas del sprint.

### US-001 — Encontrar una ruta entre dos lugares · Must, XL · fase inicial

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Elegir estación de origen y destino | T-001.1, .2 | ✅ | ✅ |
| 2 | Origen o destino que no son estación | T-001.5, .8 | ❌ | `Won't` |
| 3 | Proponer estaciones a 1 km o menos | T-001.6 | ❌ | `Won't` |
| 4 | Calcular la ruta con datos de Cercanías Madrid | T-001.1 | ✅ | ✅ |
| 5 | Tramo andando hasta la estación | T-001.7, .9 | ❌ | `Won't` |
| 6 | Avisar cuando no hay ruta, con el motivo | T-001.3 | ? | ✅ |
| 7 | Mostrar todos los tramos de la ruta | T-001.4 | ? | ✅ |

«?» = la review no detalla si estos criterios estaban hechos.

### US-003 — Obtener los datos de Renfe · Must, L

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Cargar los horarios GTFS y consultar estaciones por terminal | — | ✅ | ✅ |
| 1 | Datos en tiempo real (posiciones, retrasos, avisos) | TT-003.1 | ❌ | ✅ |
| 2 | Documentar cada fuente | TT-003.2 | ❌ | ✅ |
| 3 | Convertir el GTFS a objetos de la app | — | ✅ | ✅ |
| 4 | Tolerar datos mal formados y caídas de Renfe | TT-003.4 | ❌ | ✅ |
| 5 | Guardar la hora de actualización de los datos | TT-003.5 | ❌ | ✅ |
| 6 | Marcar «Horario previsto» o «Tiempo real» | TT-003.7 | ❌ | ✅ |
| 7 | Seguir con datos locales si falla una fuente | TT-003.8 | ❌ | ✅ |

### US-002 — Comparar rutas alternativas · Should, M · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Hasta 5 rutas distintas, con etiquetas de sus ventajas | T-002.1, .5, .6 | ◐ | ✅ |
| 2 | Duración total de cada ruta | T-002.2 | ✅ | ✅ |
| 3 | Cambios de tren y tramos andando con sus minutos | T-002.3 | ◐ | ✅ |
| 4 | Incidencias activas de las líneas de cada ruta | T-002.8 | ❌ | ✅ |
| 5 | Ordenar por tiempo, precio o cambios | T-002.4 | ❌ | ✅ |
| 6 | Origen del dato en cada ruta | T-002.9 | ❌ | ✅ |

◐: hasta 5 rutas sin etiquetas de ventajas; los cambios de tren sí, sin los minutos andando aparte.

### US-004 — Consultar las próximas llegadas a una estación · Should, M · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Elegir la estación por su nombre | T-004.1 | ✅ | ✅ |
| 2 | Próximos trenes agrupados por línea | T-004.1 | ◐ | ✅ |
| 3 | Hora prevista y retraso | T-004.1 | ◐ | ✅ |
| 4 | Línea y estación final de cada tren | T-004.2 | ✅ | ✅ |
| 5 | Hora de consulta y de actualización de los datos | T-004.3 | ❌ | ✅ |
| 6 | Un tren sin datos de Renfe nunca sale como tiempo real | T-004.4, .5 | ✅ | ✅ |
| 7 | Motivo cuando no hay llegadas | T-004.6 | ◐ | ✅ |

◐: lista de próximos trenes con las líneas de la estación aparte, hora prevista sin retraso y aviso sin datos o fuera de fechas, pero no los cuatro motivos.

### US-010 — Calcular rutas con los horarios · Must, XL · técnica · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Itinerario que llega antes, con trenes reales | TT-010.1 | ✅ | ✅ |
| 2 | Solo trenes que circulan ese día (calendario) | TT-010.2 | ✅ | ✅ |
| 3 | Transbordo mínimo configurable y tiempos de Renfe por estación | TT-010.3 | ◐ | ✅ |
| 4 | Cada búsqueda en menos de 2 s | TT-010.5 | ❌ | ✅ |
| 5 | Pruebas con trayectos reales comprobados a mano | TT-010.6 | ❌ | `Won't` |

◐: transbordo fijo de 2 minutos, no configurable.

### US-011 — Planificar un viaje a una hora concreta · Should, L · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | «Salir a partir de» o «Llegar antes de», con fecha y hora | T-011.1 a .3 | ◐ | ✅ |
| 2 | Origen y destino con el buscador de estaciones | T-011.4 | ✅ | ✅ |
| 3 | Al salir, hasta 5 rutas por hora de llegada | T-011.5, .6 | ✅ | ✅ |
| 4 | Al llegar, hasta 5 rutas de la que sale más tarde a la que sale antes | T-011.2, .6 | ❌ | ✅ |
| 5 | Salida, llegada, trenes, cambios, esperas y tramos andando | T-011.7 | ◐ | ✅ |
| 6 | Sin trenes, el primero disponible en 7 días con botón para buscarlo | T-011.8 | ◐ | ✅ |
| 7 | «Horario previsto» o «Tiempo real» junto a las horas | T-011.9 | ❌ | ✅ |

◐: solo hora de salida, sin fecha ni «Llegar antes de»; cada ruta enseña salida, llegada, trenes y cambios, sin esperas; sin trenes cerca de la hora se avisa y se da el primero, sin botón y solo hasta el día siguiente.

### Tareas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| Estructura inicial del repositorio | Proyecto trasladado al repositorio actual el 06/10; código Java y datos en carpetas separadas el 18/10 | ✅ |
| Entorno de desarrollo | Configuración de Eclipse (`.classpath`, carpeta `data/`) documentada en el README; Git LFS para el GTFS, de unos 400 MB | ✅ |
| Documentación inicial | README, memoria y planning del Sprint 1; desde el 18/10 la documentación pasa a la wiki | ✅ |
| Primeras pruebas automáticas | Primera vez que hay pruebas en el proyecto (06/10): pruebas JUnit de US-004, retiradas el mismo día porque fallaban en Eclipse. Las primeras que se quedan llegan en el Sprint 3 | ❌ |

US-002, US-004, US-010 y US-011 se hicieron sin estar en el planning («fuera del planning»); la [retrospectiva](sprint_2_retrospective) lo recoge como uno de los problemas del sprint. Su «Cierre» es lo que hacía la versión de terminal del 09/10.

---

## Sprint 3

**Fechas del sprint:** 20/10/2026 – 03/11/2026 · [Planning](sprint_3_planning) · [Review](sprint_3_review) · [Retrospective](sprint_3_retrospective)

> Criterios de [Historias de usuario](historias_de_usuario) (v1.4) y tareas del [Product Backlog](backlog_del_producto). Solo se listan las funcionalidades del alcance que fija el planning; el resto de criterios de cada historia no se comprometió. «Cierre» es el estado de la funcionalidad según la review, que recoge lo que la app hacía al terminar el sprint (rutas ordenables, llegadas, búsqueda de estaciones y mapa de líneas); «Hoy», el del Product Backlog. ✅ hecho · `Won't` descartado el 06/12 (D-06).

### Relación con el planning

El [planning](sprint_3_planning) es el primero con prioridad, tamaño y reparto por persona: ocho historias (44 puntos), cada una con el alcance concreto de este sprint. El backlog lista solo los criterios de ese alcance, y todos estaban hechos al cierre. Por eso US-021, US-022, US-023 y US-025 aparecen «en curso»: el sprint solo comprometía una parte de sus criterios.

Las tareas del reparto que no son de una historia (backend Spring Boot, primeras pruebas, repositorio, wiki, prioridades y tamaños, definición de terminado y plan de riesgos) también están todas. Lo que el planning dejaba fuera se respetó: US-024 y US-013 pasaron al Sprint 4 y US-026 se trabajó cuando el frontend ya estaba estable.

### US-002 — Comparar rutas alternativas · Should, M · continuación

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 5 | Ordenar las rutas por tiempo, precio o transbordos | T-002.4 | ✅ | ✅ |

### US-003 — Obtener los datos de Renfe · Must, L · continuación

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 4 | Cargador GTFS robusto: UTF-8, campos entre comillas y columnas por cabecera | — | ✅ | ✅ |
| — | Actualizar los horarios GTFS | — | ✅ | ✅ (automático, US-033) |

### US-019 — Pantalla principal organizada · Must, M

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Pestañas de navegación: rutas, llegadas, estaciones y mapa | T-019.1 | ✅ | ✅ (seis pestañas) |

### US-020 — Buscar estaciones y direcciones · Must, M

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Buscar por nombre sin distinguir tildes ni mayúsculas | T-020.1 | ✅ | ✅ (direcciones `Won't`) |
| 2 | Sugerencias de estaciones mientras se escribe | T-020.3 | ✅ | ✅ |
| 3 | Distinguir nombres parecidos cuando el nombre es ambiguo | T-020.6 | ✅ | ✅ |
| 8 | Tolerar erratas de una letra | T-020.2 | ✅ | ✅ |

### US-021 — Formulario de búsqueda de ruta · Must, M · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Origen y destino con botón para intercambiarlos | T-021.1 | ✅ | ✅ |
| 3 | Elegir el criterio de orden en el formulario | T-021.3 | ✅ | ✅ |

### US-022 — Ver los resultados de una ruta de forma comprensible · Must, M · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 2 | Tramos en orden, con sentido y esperas en cada cambio | T-022.2 | ✅ | ✅ |
| 3 | Línea con nombre escrito y tramo andando distinguido | T-022.3 | ✅ | ✅ |
| 4 | Duración, precio y cambios juntos en cada ruta | T-022.4 | ✅ | ✅ |

### US-023 — Explorar la red en un mapa interactivo · Should, L · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Mapa de líneas con el recorrido y las estaciones de cada línea | T-023.1 | ✅ | ✅ |

### US-025 — Ver el detalle de una estación · Should, M · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 2 | Pestaña de llegadas con filtro por línea y número de trenes | T-025.2 | ✅ | ✅ |

### Tareas técnicas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| Backend Spring Boot | API REST y Swagger UI (22/10): estaciones, llegadas, rutas y estaciones por línea; la red se carga una sola vez al arrancar | ✅ |
| Primeras pruebas del backend | Primeras pruebas que se quedan en el proyecto: 41 pruebas JUnit (31/10 y 01/11) del cargador GTFS, estaciones, llegadas, buscador de rutas e integración de la API | ✅ |
| Primera gestión de riesgos | Primera vez que se tratan los riesgos: tabla de riesgos del sprint en el planning (24/10) y plan de gestión de riesgos RSGR v1.0 (02/11), enlazado desde la wiki; la v1.1 baja R06 de alto a medio gracias a las pruebas | ✅ |
| Primeras estimaciones | Primera vez que las historias tienen prioridad y tamaño (24/10): prioridad P0–P2 y tamaño en puntos (3, 5, 8, 13) para US-001 a US-026 | ✅ |
| Primera definición de terminado | Apartado «Definición de terminado» del planning (24/10): criterios cumplidos, funciona en la web con datos reales, subido a `main` y probado por otra persona | ✅ |
| Documentación en la wiki | Memoria, sprints, presentaciones e historias movidos a la wiki (18/10); épica de frontend EP-10 (US-019 a US-026); diario de trabajo (24/10); Product Backlog y Product Goal (02/11) | ✅ |
| Repositorio | Reorganización de carpetas, instrucciones de instalación en el README y Git LFS para los horarios | ✅ |

Fuera del sprint (planning): US-012 y US-024 pasan al Sprint 4, US-013 y US-014 no entran (P2) y US-026 se deja para cuando el frontend esté estable.

---

## Sprint 4

**Fechas del sprint:** 03/11/2026 – 17/11/2026 · [Planning](sprint_4_planning) · [Review](sprint_4_review) · [Retrospective](sprint_4_retrospective)

> Criterios de [Historias de usuario](historias_de_usuario) (v1.4) y tareas del [Product Backlog](backlog_del_producto). «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ◐ parcial · ❌ no hecho ·`Retirada` criterio quitado por el equipo el 06/12.

### Relación con el planning

El [planning](sprint_4_planning) seleccionaba cuatro elementos (42 puntos): la integración de la fuente oficial de Renfe (T-API), el mapa (US-023), los trenes en tiempo real (US-024) y las cuentas (US-013). En el backlog, T-API aparece dentro de US-003, que es la historia a la que pertenece ese trabajo. US-003, US-023 y US-013 se terminaron en el alcance del sprint.

US-024 se retiró durante el sprint: dependía a la vez de la fuente, del formato común de los datos y del mapa, y su integración necesitaba más trabajo del previsto. La capa del mapa y el refresco quedaron preparados, y la historia se terminó en el Sprint 6.

Las tareas sin historia salen del reparto del planning: lo que se encargó a Pit (pruebas, datos desactualizados, accesibilidad y evidencias para la review) y la persistencia que necesitaban las cuentas. Se añaden el paso a MoSCoW y el Kanban, que empiezan en este sprint. Fuera del planning se trabajó en cuatro historias, que aparecen con sus criterios como el resto: US-012, que el planning no estimaba aparte porque se solapa con el mapa y los trenes; US-014 y US-015, porque la persistencia de las cuentas ya incluía favoritas y rutas guardadas (por eso en el Sprint 5 aparecen como ya existentes), y US-026, la accesibilidad que el planning encargaba a Pit sin seleccionar la historia.

### US-003 — Obtener los datos de Renfe · Must, L · T-API, terminada en el alcance del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Cliente de Renfe con datos en tiempo real (posiciones, retrasos y avisos) | TT-003.1 | ✅ | ✅ |
| 2 | Documentar cada fuente | TT-003.2 | ❌ | ✅ |
| 3 | Convertir los datos de Renfe a clases propias | TT-003.3 | ✅ | ✅ |
| 4 | Límites de espera y tratamiento de errores, con pruebas sin Internet | TT-003.4 | ✅ | ✅ |
| 5 | Guardar la hora real de actualización de los datos | TT-003.5, .6 | ◐ | ✅ |
| 6 | Marcar «Horario previsto» o «Tiempo real» | TT-003.7 | ✅ | ✅ |
| 7 | Seguir con los horarios GTFS si falla el tiempo real | TT-003.8 | ✅ | ✅ |

### US-013 — Crear una cuenta e iniciar sesión · Should, XL · terminada en el alcance del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Registro público de viajeros | T-013.1 | ✅ | ✅ |
| 2 | Contraseñas guardadas con BCrypt | T-013.2 | ✅ | ✅ |
| 3 | Inicio de sesión con un único mensaje de error | T-013.3 | ✅ | ✅ |
| 4 | Cierre de sesión y sesiones que caducan | T-013.4 | ✅ | ✅ |
| 5 | Tipos de cuenta viajero, gestor y analista | T-013.5 | ✅ | ✅ |
| 6 | Gestor y analista no se crean desde el registro público | T-013.6 | ✅ | ✅ |
| 7 | Aceptar la política de privacidad | T-013.7 | ❌ | ✅ |
| 8 | Borrar la cuenta y sus datos | T-013.8 | ❌ | ✅ |

### US-023 — Explorar la red en un mapa interactivo · Should, L · terminada en el alcance del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Mapa con líneas, estaciones y leyenda | T-023.1 | ✅ | ✅ |
| 2 | Zoom, desplazamiento, centrado y «ver todo» | T-023.2 | ✅ | ✅ |
| 3 | Ficha de estación con sus líneas | T-023.3 | ✅ | ✅ |
| 4 | Buscar una estación desde el mapa | T-023.4 | ✅ | ✅ |
| 5 | Filtrar las líneas visibles | T-023.5 | ✅ | ✅ |
| 6 | Marcar las estaciones con incidencia | T-023.6 | ❌ | `Retirada` |
| 7 | Rendimiento con toda la red visible | T-023.8 | ❌ | `Retirada` |

### US-024 — Ver los trenes en tiempo real en el mapa · Should, L · retirada del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Trenes en el mapa con símbolo propio | T-024.1 | ◐ | ✅ |
| 2 | Destino de cada tren | T-024.2 | ❌ | ✅ |
| 3 | Refresco automático y hora de la última actualización | T-024.3 | ◐ | ✅ |
| 4 | Atenuar los trenes con datos de más de 2 minutos | T-024.4 | ❌ | ✅ |
| 5 | Ficha del tren: línea, próxima parada y retraso | T-024.5 | ❌ | ✅ |
| 6 | Botón para mostrar u ocultar los trenes | T-024.6 | ❌ | ✅ |
| 7 | Leyenda «sin tiempo real» en las líneas sin datos | T-024.7 | ❌ | ✅ |

◐ en US-024: según la review, la capa visual y el refresco periódico quedaron preparados.

### US-012 — Ver la red y los trenes en un mapa · Should, XL · fuera del planning

El planning no la estimaba aparte porque se solapa con US-023 y US-024. Se fusionó con ellas el 06/12 (D-01).

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Líneas con su color oficial y estaciones | T-012.1 | ✅ | ✅ |
| 2 | Nombre y líneas al pulsar una estación | T-012.2 | ✅ | ✅ |
| 3 | Trenes en su posición según el último dato | T-012.3 | ✅ | ✅ |
| 4 | Refresco cada 30 s sin recargar la página | T-012.4 | ✅ | ✅ |
| 5 | Datos de más de 2 minutos marcados, con la hora real del dato | T-012.5 | ◐ | ✅ |
| 6 | Líneas sin posiciones indicadas en la leyenda | T-012.6 | ❌ | ✅ |
| 7 | Mapa en menos de 3 s y a 360 px | T-012.7 | ❌ | No se traslada |

◐ en el criterio 5: la web ya marcaba los datos antiguos, pero el servidor no lo calculaba.

### US-014 — Guardar estaciones favoritas · Could, S · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 4 | Añadir y quitar favoritas | T-014.1, .4 | ✅ | ✅ |
| 2, 3 | Lista en «Mi cuenta» y acceso a sus llegadas | T-014.2, .3 | ✅ | ✅ |
| 5, 6 | Guardado en el servidor e invitación a iniciar sesión | T-014.5, .6 | ✅ | ✅ |

### US-015 — Guardar rutas habituales · Could, S · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 2 | Guardar origen, destino y criterio con un nombre | T-015.1, .2 | ✅ | ✅ |
| 3, 4 | Recalcular al elegirla, renombrar y borrar | T-015.3, .4 | ✅ | ✅ |
| 5 | Invitar a iniciar sesión | T-015.5 | ✅ | ✅ |

### US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Must, L · fuera del planning

El planning encargaba a Pit la accesibilidad, pero no seleccionaba la historia.

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Sin desplazamiento lateral a 360, 768 y 1280 px | T-026.1 | ✅ | ✅ |
| 2 | Todo se usa solo con teclado | T-026.2 | ✅ | ✅ |
| 3 | Nombres para el lector de pantalla | T-026.3 | ✅ | ✅ |
| 4 | Revisión con la norma WCAG 2.1 AA | T-026.4, .5, .9 | ❌ | ✅ |
| 5 | Texto además de color en líneas, incidencias y errores | T-026.6 | ✅ | ✅ |
| 6 | Lista de estaciones como alternativa al mapa | T-026.7 | ✅ | ✅ |
| 7 | Rutas en menos de 10 s con «3G lenta» | T-026.8 | ❌ | ✅ |

### Tareas técnicas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| Validación de datos de Renfe | Descartar posiciones incompletas o con coordenadas inválidas; pruebas de fallos de actualización sin Internet | ✅ |
| Normalización de llegadas | Distinguir hora planificada, estimada, retraso y origen del dato | ✅ |
| Persistencia de usuarios | JPA con H2 y consultas de perfil, favoritos y rutas guardadas | ✅ |
| Accesibilidad de la interfaz | Foco visible, teclado, etiquetas ARIA, mensajes de estado y diálogos accesibles | ✅ |
| Evidencias de pruebas | Suite del backend ejecutada y recogida en la página [Evidencias de pruebas del Sprint 4](S4_Tests) (15/11) | ✅ |
| Prioridad MoSCoW | Las prioridades P0–P2 pasan a Must, Should, Could y Won't (06/11) | ✅ |
| Gestión del sprint | Primera vez con Kanban en GitHub Projects y reuniones diarias; diagramas UML de clases del backend (06/11); retirada de la versión de terminal (09/11) | ✅ |

Fuera del sprint (planning): favoritos, rutas guardadas, títulos y alertas, recuperación de contraseña, eliminación de cuenta, otros operadores y análisis de movilidad. De ellos, las favoritas y las rutas guardadas (US-014 y US-015) se hicieron igualmente, con la persistencia de las cuentas; junto con US-012 y US-026 aparecen como «fuera del planning».

---

## Sprint 5

**Fechas del sprint:** 17/11/2026 – 01/12/2026 · [Planning](sprint_5_planning) · [Review](sprint_5_review) · [Retrospective](sprint_5_retrospective)

> Criterios de [Historias de usuario](historias_de_usuario) (v1.4) y tareas del [Product Backlog](backlog_del_producto). El planning propuso un corte recomendado, no una selección confirmada: se listan sus historias más US-030, que se añadió. «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ❌ no hecho.

### Relación con el planning

El [planning](sprint_5_planning) no cerraba la selección: proponía un corte (US-014, US-015, US-016, US-017, US-031 y US-008 o, como alternativa, US-007, además de US-027 como otra alternativa) y encargaba a Pit y a Rodrigo confirmarlo en el Kanban. El backlog recoge el corte que se hizo: US-008 en lugar de US-007, sin US-027 y con US-030 añadida al bloque de incidencias.

US-014 y US-015 ya existían antes del sprint, así que no cuentan como trabajo nuevo. US-016 no se implementó, y por eso US-031 quedó parcial: sus criterios 1 y 3 dependían de ella.

Las responsabilidades del planning (pruebas con cada funcionalidad, riesgos en las reuniones, documentación, checklist de terminado y revisiones cruzadas) están en las tareas sin historia. Fuera del planning se añaden la actualización automática de horarios, que después sería US-033, como respuesta al riesgo R01, y tres arreglos de la web: el filtro por núcleo de Madrid, el arranque sin horarios y los selectores de incidencias. También se hizo, fuera del planning, la declaración de incidencias por los viajeros, que el 06/12 pasó a ser la historia US-038; aparece con sus criterios como las demás.

### US-008 — Identificar zonas mal comunicadas · Could, L · backend hecho, entrega parcial al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Análisis de accesibilidad solo para analistas | T-008.1 | ✅ | ✅ |
| 2, 3 | Indicadores por zona: estaciones, líneas, trenes por hora y tiempo hasta el destino | T-008.2 | ✅ | ✅ |
| 4 | Marcar las zonas mal comunicadas con el umbral que incumplen | T-008.3 | ✅ | ✅ |
| 5 | Comparar zonas y franjas | T-008.4 | ✅ | ✅ |
| 6, 7 | Explicar indicadores, umbrales y supuestos | T-008.5 | ✅ | ✅ |
| 8 | Pantalla del analista | T-008.6 | ✅ | ✅ |

### US-014 — Guardar estaciones favoritas · Could, S · ya existía antes del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 4 | Añadir y quitar favoritas | T-014.1, .4 | ✅ | ✅ |
| 2, 3 | Lista en «Mi cuenta» y acceso a sus llegadas | T-014.2, .3 | ✅ | ✅ |
| 5, 6 | Guardado en el servidor e invitación a iniciar sesión | T-014.5, .6 | ✅ | ✅ |

### US-015 — Guardar rutas habituales · Could, S · ya existía antes del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 2 | Guardar origen, destino y criterio con un nombre | T-015.1, .2 | ✅ | ✅ |
| 3, 4 | Recalcular al elegirla, renombrar y borrar | T-015.3, .4 | ✅ | ✅ |
| 5 | Invitar a iniciar sesión | T-015.5 | ✅ | ✅ |

### US-016 — Elegir mis líneas frecuentes · Could, M · no implementada al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Guardar las líneas frecuentes del usuario | T-016.1, .2 | ❌ | ✅ |
| 2, 3 | Activar avisos con consentimiento | T-016.3 | ❌ | ✅ |
| 4 | Verlas en «Mi cuenta» | T-016.4 | ❌ | ✅ |

### US-017 — Detectar incidencias en las líneas · Should, L · técnica, completada en el backend

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Registrar los avisos oficiales de Renfe como incidencias de línea | TT-017.1 | ✅ | ✅ |
| 2 | Detectar incidencias por retrasos (umbral de trenes y retraso) | TT-017.2 | ✅ | ✅ |
| 3, 4 | No duplicar incidencias y cerrarlas cuando dejan de detectarse | TT-017.3, .4 | ✅ | ✅ |
| 5 | Guardar línea, tipo, descripción, origen, inicio y fin | TT-017.5 | ✅ | ✅ |
| 1, 2 | Contar solo trenes del núcleo de Madrid (corregido el 30/11) | TT-017.6 | ✅ | ✅ |

### US-030 — Ver cómo afectan las incidencias al servicio · Should, M · añadida al corte, backend hecho

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Análisis filtrable por periodo, línea e incidencias | T-030.1 | ✅ | ✅ |
| 2 | Indicadores por línea sin contar dos veces los solapes | T-030.2 | ✅ | ✅ |
| 3 | Comparar con el periodo anterior | T-030.3 | ✅ | ✅ |
| 4 | Líneas y estaciones afectadas y cobertura de datos | T-030.4 | ✅ | ✅ |
| 5 | Marcar OBSERVADO o ESTIMADO y escribir las limitaciones | T-030.5 | ✅ | ✅ |
| — | Pantalla del analista | T-030.6 | ✅ | ✅ |

### US-031 — Ver avisos de incidencias dentro de la app · Should, L · parcial al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Incidencias de las líneas del usuario | T-031.1 | ❌ | ✅ |
| 2 | Aviso con línea, descripción, inicio y última actualización | T-031.2 | ✅ | ✅ |
| 3 | Abrir el detalle y volver donde estaba el usuario | T-031.3 | ❌ | ✅ |
| 4 | Separar incidencias activas y finalizadas | T-031.4 | ✅ | ✅ |
| 5 | Mensaje si no hay incidencias o no se pudieron consultar | T-031.5 | ✅ | ✅ |

Los criterios 1 y 3 quedaron sin hacer porque dependían de US-016 y del flujo de volver a los resultados de ruta.

### US-038 — Avisar de una incidencia que estoy viendo · Could, S · fuera del planning

Se hizo el 24/11 sin estar en el planning ni en las historias; la historia se escribió el 06/12 a partir de lo que ya hacía la app.

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 2 | Formulario «Declarar incidencia» solo para viajeros | T-038.1 | ✅ | ✅ |
| 3 | Sumar declaraciones iguales y subir el nivel de confianza | T-038.2 | ✅ | ✅ |
| 4 | Etiqueta «Declarada por viajeros» | T-038.3 | ✅ | ✅ |
| 5 | Solo un gestor puede cerrarla | T-038.4 | ✅ | ✅ |

### Tareas técnicas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| US-033: horarios al día | Descarga, validación y sustitución automática del GTFS, con copia válida si falla la fuente y endpoint de estado | ✅ |
| Filtro por núcleo de Madrid | Misma regla en la detección de incidencias y en el mapa; ya no cuentan trenes de Sevilla o Valencia con líneas homónimas | ✅ |
| Arranque sin horarios | La web consulta cada 10 s y se recarga al estar listos (antes esperaba media hora) | ✅ |
| Selectores de incidencias | Quitar C8, que no existe como línea; sí existen C8a y C8b | ✅ |
| Pruebas automáticas | Autenticación, gestión de usuarios, preferencias y mapa de trenes; revisión del código de cuentas (US-013) | ✅ |
| Gestión de riesgos | RSGR v1.2 (30/11): R01 baja por la actualización automática de horarios, R09 se cierra al dejar Git LFS y R10 sube a alto por los problemas de entorno | ✅ |
| Checklist de finalización | La definición de terminado, que existe desde el Sprint 3, pasa a su propia página [Checklist de finalización](checklist_dod) (29/11) y el planning la enlaza | ✅ |
| Tallas con horas | Tallas S, M, L y XL con su equivalencia en puntos y en horas, y límite de 14 h para dividir una historia (29/11) | ✅ |
| Riesgos en las retrospectivas | Apartado «Actualización de riesgos» añadido a las retrospectivas (27/11) | ✅ |
| Actas y documentación | Actas de revisión de los grupos Apuestas y Taller; UML nuevo; licencia Apache 2.0 | ✅ |

Fuera del corte: US-007 (alternativa a US-008) y US-027 (alternativa en el planning).

---

## Sprint 6

**Fechas del sprint:** 01/12/2026 – 15/12/2026 (en curso) · [Planning](sprint_6_planning) · [Estado de las historias](estado_historias)

> El código está cerrado desde el 07/12/2026: en lo que queda de sprint solo se trabaja en la memoria y en los cambios que salgan de ella. El planning no elige historias nuevas: manda auditar las historias parciales y cerrar las que se puedan. Se listan los criterios que estaban pendientes o se resolvieron en el sprint, con los criterios de [Historias de usuario](historias_de_usuario) (v1.4) y las tareas del [Product Backlog](backlog_del_producto). «Hoy» es el estado a 07/12 según el Product Backlog. ✅ hecho · ❌ pendiente · `Won't` descartado (decisión del equipo) · `Retirada` criterio quitado.

### Relación con el planning

El [planning](sprint_6_planning) no elegía historias nuevas. Mandaba auditar las historias parciales (US-001 a US-004, US-008, US-010 a US-012, US-020 a US-026 y US-030 a US-032), cerrar las que se pudieran y revisar de nuevo US-016 y US-031. El backlog sigue esa lista: cada historia aparece con los criterios que tenía pendientes al empezar. US-025 y US-030 no aparecen porque la auditoría no les encontró criterios pendientes.

Las seis áreas de trabajo del planning (historias y Kanban, cierre funcional, actas, memoria, estimaciones y calidad) están en las tareas sin historia. Lo que no estaba en el planning va en «Trabajo adicional de las historias»: criterios de otras historias, como US-034, que entró en este sprint, la historia US-038 y el mantenimiento que salió de la auditoría. El código se cerró el 07/12; desde entonces solo queda la memoria.

### US-001 — Encontrar una ruta entre dos lugares · Must, XL

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 2, 3, 5 | Origen o destino que no son estación, estaciones cercanas y tramo andando | T-001.5 a .9 | `Won't` (D-06, 06/12) |

### US-002 — Comparar rutas alternativas · Should, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 1 | Etiquetas de ventaja de cada alternativa | T-002.5, .6 | ✅ 06/12 |
| 4 | Incidencias activas de las líneas de cada alternativa | T-002.7, .8 | ✅ 02/12 |

### US-003 — Obtener los datos de Renfe · Must, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 2 | Página de la wiki con cada fuente de datos | TT-003.2 | ✅ 07/12 |
| 5 | Guardar la hora real de las posiciones de los trenes | TT-003.6 | ✅ 07/12 |

### US-004 — Consultar las próximas llegadas a una estación · Should, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 1 a 7 | Todos los criterios cumplidos  | T-004.1 a .6 | ✅ 03/12 |

### US-008 — Identificar zonas mal comunicadas · Could, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 8 | Análisis completo desde la pestaña «Análisis» | T-008.6 | Por comprobar |

### US-010 — Calcular rutas con los horarios · Must, XL · técnica

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 4 | Tiempo de cálculo: 8.930 pares de estaciones, máximo 0,27 s | TT-010.5 | ✅ 06/12 |
| 5 | Cinco trayectos reales comprobados a mano | TT-010.6 | `Won't` (06/12) |

### US-011 — Planificar un viaje a una hora concreta · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 3, 4 | No reordenar por duración: orden por hora de llegada o de salida | T-011.6 | ✅ 07/12 |
| 6 | Sin trenes: primer tren disponible y botón «1 hora más tarde» | T-011.8 | ✅ |

### US-012 — Ver la red y los trenes en un mapa · Should, XL

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| — | Fusionada en US-023 y US-024 (D-01, 06/12) | T-012.7 | No se traslada |

### US-020 — Buscar estaciones y direcciones · Must, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 1, 2 | Buscar direcciones con un servicio de direcciones | T-020.4 | `Won't` (D-06) |
| 3 | Líneas en cada sugerencia para distinguir nombres parecidos | T-020.6 | ✅ 07/12 |
| 6 | Borrar el campo de búsqueda | T-020.9 | ✅ 07/12 (D-09) |
| 7 | Mismo buscador en origen, destino, llegadas y mapa | T-020.10 | ✅ 07/12 |
| 8 | Tolerar erratas de una letra | T-020.2 | ✅ 02/12 |

### US-021 y US-022 — Formulario y resultados de ruta · Must, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 21 · 7 | Conservar los datos y «Reintentar» si falla; mensaje de error del servidor | T-021.7, .8 | ✅ 03/12 |
| 22 · 1 a 7 | Todos los criterios cumplidos | T-022.1 a .7 | ✅ 03/12 |

### US-023 — Explorar la red en un mapa interactivo · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 6 | Marcar estaciones con incidencia | T-023.6 | `Retirada` (06/12) |
| 7 | Rendimiento con toda la red visible | T-023.8 | `Retirada` (06/12) |

### US-024 — Ver los trenes en tiempo real en el mapa · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 2, 5, 7 | Destino, ficha del tren (próxima parada y retraso) y leyenda sin tiempo real | T-024.2, .5, .7 | ✅ 06/12 |
| 3, 4 | Hora de los datos de Renfe y atenuado de datos de más de 2 minutos | T-024.3, .4 | ✅ 07/12 |

### US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Must, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 4 | Revisión con la norma de accesibilidad (WCAG 2.1 AA) | T-026.5, .9 | ✅ 07/12 |
| 7 | Prueba de rutas con «Slow 3G» | T-026.8 | ✅ 07/12 |

### US-032 — Entender los errores, los resultados vacíos y los datos antiguos · Must, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 3 | «Sin resultados» y «fallo» distintos en todas las pestañas | T-032.3 | Por comprobar |
| — | Indicador «En vivo» en ámbar si el dato tiene más de 2 minutos | T-032.5 | ✅ 07/12 |

### US-016 y US-031 — Reexaminadas por el planning · Could, M · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 016 · 1 a 4 | Líneas frecuentes y avisos con consentimiento | T-016.1 a .5 | ✅ 30/11  |
| 031 · 1, 3 | Incidencias de mis líneas y volver al punto de partida | T-031.1, .3 | ✅ |

### Trabajo adicional de las historias

| Historia | Funcionalidad | Tarea | Hoy |
|---|---|---|:-:|
| US-013 · 8 | Borrar la cuenta borra también líneas, favoritas y título | T-013.8 | ✅ 07/12 |
| US-017 | Umbrales de detección en `application.properties` | TT-017.7 | ✅ 07/12 |
| US-027 · 2, 5, 6, 8 | Título de transporte corregido con 18 pruebas nuevas | T-027.10 | ✅ 06/12 |
| US-029 · 4 | Avisar si los horarios cambiaron entre dos periodos | T-029.4 | ✅ 07/12 |
| US-034 · 5 | «Precio no disponible» sin zona; precios en un archivo de configuración | T-034.6, .7 | ✅ 07/12 |
| US-038 | Avisar de una incidencia que estoy viendo (añadida ya hecha) | — | ✅ 06/12 |
| Mantenimiento | Pruebas con base en memoria, clases sin uso, comentarios y pruebas recuperadas | TT-M.1 a .8 | ✅ 07/12 |
| Mantenimiento | Contraseñas iniciales fuera del código | TT-M.3 | `Won't` (07/12) |

### Tareas del planning sin historia

| Tarea | Detalle | Hoy |
|---|---|:-:|
| Auditoría de historias | Contrastar cada historia con sus criterios, el código y las pruebas, y reflejarlo en [Estado de las historias](estado_historias) | ✅ 04/12, actualizado hasta el 07/12 |
| Kanban | Contrastar el Kanban con el repositorio y actualizar los estados solo cuando estén justificados | ✅ 07/12 |
| INVEST y estimaciones | Cada historia con su comprobación INVEST, razón de la prioridad y de la talla (04/12) y reflexión sobre la estimación con los commits (03/12) | ✅ |
| Actas de Apuestas y Taller | Resolver cada observación (claridad, INVEST, riesgos, backlog, roles) o justificar que no aplica | ✅ |
| Memoria final | Resultados, decisiones, pruebas y limitaciones; porcentaje de trabajo y horas por integrante, distinguiendo lo medido de lo estimado | En curso |
| Estimaciones y esfuerzo | Comparar la talla inicial de cada historia con el esfuerzo observable y proponer una calibración | ✅ |
| Calidad y cierre | Suite completa sobre la versión integrada, flujos principales y checklist de finalización (DoD) | ✅ |

La suite de pruebas pasaba 375 de 375 el 06/12 (ver [Estado de las historias](estado_historias)) y 404 de 404 el 07/12.

---

## Resumen

Los Sprint Backlogs muestran cómo fue cambiando nuestra forma de planificar. El Sprint 1 solo tenía tareas de puesta en marcha. En el Sprint 2 hubo dos historias con un alcance pequeño, pero se trabajó en otras cuatro que no estaban en el planning. Desde el Sprint 3 cada historia entra con el alcance concreto del sprint, su prioridad y su tamaño, y lo comprometido se cumplió: en el Sprint 3, entero; en el Sprint 4, todo salvo US-024, que se retiró a tiempo en lugar de darla por terminada a medias, y en el Sprint 5, todo salvo US-016 y la parte de US-031 que dependía de ella. El trabajo fuera del planning no desapareció del todo (cuatro historias en el Sprint 4 y una en el Sprint 5), pero dejó de ser trabajo sin control: está recogido con sus criterios igual que el planificado. Muchas historias quedaron parciales de un sprint a otro porque cada sprint solo comprometía una parte de sus criterios; el Sprint 6 se dedicó a auditarlas y a cerrar las que se podían, y el código quedó cerrado el 07/12.
