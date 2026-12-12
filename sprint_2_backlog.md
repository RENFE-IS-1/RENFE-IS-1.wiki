# Sprint Backlog - Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026 · [Planning](sprint_2_planning) · [Review](sprint_2_review) · [Retrospective](sprint_2_retrospective)

> Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ◐ parcial · ❌ no hecho · `Won't` descartado el 06/12 (D-06).

## US-001 — Encontrar una ruta entre dos lugares · Must, XL · fase inicial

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

## US-003 — Obtener los datos de Renfe · Must, L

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

## US-002 — Comparar rutas alternativas · Should, M · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Hasta 5 rutas distintas, con etiquetas de sus ventajas | T-002.1, .5, .6 | ◐ | ✅ |
| 2 | Duración total de cada ruta | T-002.2 | ✅ | ✅ |
| 3 | Cambios de tren y tramos andando con sus minutos | T-002.3 | ◐ | ✅ |
| 4 | Incidencias activas de las líneas de cada ruta | T-002.8 | ❌ | ✅ |
| 5 | Ordenar por tiempo, precio o cambios | T-002.4 | ❌ | ✅ |
| 6 | Origen del dato en cada ruta | T-002.9 | ❌ | ✅ |

◐: hasta 5 rutas sin etiquetas de ventajas; los cambios de tren sí, sin los minutos andando aparte.

## US-004 — Consultar las próximas llegadas a una estación · Should, M · fuera del planning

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

## US-010 — Calcular rutas con los horarios · Must, XL · técnica · fuera del planning

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Itinerario que llega antes, con trenes reales | TT-010.1 | ✅ | ✅ |
| 2 | Solo trenes que circulan ese día (calendario) | TT-010.2 | ✅ | ✅ |
| 3 | Transbordo mínimo configurable y tiempos de Renfe por estación | TT-010.3 | ◐ | ✅ |
| 4 | Cada búsqueda en menos de 2 s | TT-010.5 | ❌ | ✅ |
| 5 | Pruebas con trayectos reales comprobados a mano | TT-010.6 | ❌ | `Won't` |

◐: transbordo fijo de 2 minutos, no configurable.

## US-011 — Planificar un viaje a una hora concreta · Should, L · fuera del planning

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

## Tareas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| Estructura inicial del repositorio | Proyecto trasladado al repositorio actual el 06/10; código Java y datos en carpetas separadas el 18/10 | ✅ |
| Entorno de desarrollo | Configuración de Eclipse (`.classpath`, carpeta `data/`) documentada en el README; Git LFS para el GTFS, de unos 400 MB | ✅ |
| Documentación inicial | README, memoria y planning del Sprint 1; desde el 18/10 la documentación pasa a la wiki | ✅ |
| Primeras pruebas automáticas | Primera vez que hay pruebas en el proyecto (06/10): pruebas JUnit de US-004, retiradas el mismo día porque fallaban en Eclipse. Las primeras que se quedan llegan en el Sprint 3 | ❌ |

US-002, US-004, US-010 y US-011 se hicieron sin estar en el planning («fuera del planning»); la [retrospectiva](sprint_2_retrospective) lo recoge como uno de los problemas del sprint. Su «Cierre» es lo que hacía la versión de terminal del 09/10.
