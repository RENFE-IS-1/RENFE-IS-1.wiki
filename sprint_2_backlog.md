# Sprint Backlog - Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026 · [Planning](sprint_2_planning) · [Review](sprint_2_review) · [Retrospective](sprint_2_retrospective)

> Redactado a posteriori (07/12/2026). Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ❌ no hecho · `Won't` descartado el 06/12 (D-06).

## US-001 — Encontrar una ruta entre dos lugares · Must, XL · fase inicial, 55 % al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Elegir estación de origen y destino | T-001.1, .2 | ✅ | ✅ |
| 2 | Origen o destino que no son estación | T-001.5, .8 | ❌ | `Won't` |
| 3 | Proponer estaciones a 1 km o menos | T-001.6 | ❌ | `Won't` |
| 4 | Calcular la ruta con datos de Cercanías Madrid | T-001.1 | ✅ | ✅ |
| 5 | Tramo andando hasta la estación | T-001.7, .9 | ❌ | `Won't` |
| 6 | Avisar cuando no hay ruta, con el motivo | T-001.3 | ? | ✅ |
| 7 | Mostrar todos los tramos de la ruta | T-001.4 | ? | ✅ |

«?» = la review da el 55 % de la historia y no detalla qué criterios son parciales.

## US-003 — Obtener los datos de Renfe · Must, L · 50 % al cierre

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

## Tareas del planning sin historia

| # | Tarea | Cierre |
|:-:|---|:-:|
| 1 | Estructura inicial de carpetas y repositorio | ✅ |
| 2 | Entorno de desarrollo en los equipos del grupo (problemas de Eclipse y Git LFS) | ✅ |
| 3 | README, memoria y documentación inicial de la wiki | ✅ |

Fuera del sprint backlog (retrospectiva): US-004, US-002, US-010 y US-011.
