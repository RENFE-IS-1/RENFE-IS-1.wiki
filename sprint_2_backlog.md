# Sprint Backlog - Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026 · [Planning](sprint_2_planning) · [Review](sprint_2_review) · [Retrospective](sprint_2_retrospective)

> Redactado a posteriori (07/12/2026). Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ❌ no hecho · `Won't` descartado el 06/12 (D-06).

## US-003 — Obtener los datos de Renfe · Must, L · 50 % al cierre

| Funcionalidad | Criterio | Tarea | Cierre | Hoy |
|---|:-:|---|:-:|:-:|
| Cargar los horarios GTFS y consultar estaciones por terminal | 1 | — | ✅ | ✅ |
| Convertir el GTFS a objetos de la app | 3 | — | ✅ | ✅ |
| Datos en tiempo real (posiciones, retrasos, avisos) | 1 | TT-003.1 | ❌ | ✅ |
| Documentar cada fuente | 2 | TT-003.2 | ❌ | ✅ |
| Tolerar datos mal formados y caídas de Renfe | 4 | TT-003.4 | ❌ | ✅ |
| Seguir con datos locales si falla una fuente | 7 | TT-003.8 | ❌ | ✅ |
| Hora de actualización y «Horario previsto» / «Tiempo real» | 5, 6 | TT-003.5, .7 | ❌ | ✅ |

## US-001 — Encontrar una ruta entre dos lugares · Must, XL · fase inicial, 55 % al cierre

| Funcionalidad | Criterio | Tarea | Cierre | Hoy |
|---|:-:|---|:-:|:-:|
| Elegir estación de origen y destino | 1 | T-001.1, .2 | ✅ | ✅ |
| Calcular la ruta con datos de Cercanías Madrid | 4 | T-001.1 | ✅ | ✅ |
| Avisar cuando no hay ruta, con el motivo | 6 | T-001.3 | ? | ✅ |
| Mostrar todos los tramos de la ruta | 7 | T-001.4 | ? | ✅ |
| Origen o destino que no son estación | 2 | T-001.5, .8 | ❌ | `Won't` |
| Proponer estaciones a 1 km o menos | 3 | T-001.6 | ❌ | `Won't` |
| Tramo andando hasta la estación | 5 | T-001.7, .9 | ❌ | `Won't` |

«?» = la review da el 55 % de la historia y no detalla qué criterios son parciales.

## Tareas del planning sin historia

| Tarea | Cierre |
|---|:-:|
| Estructura inicial de carpetas y repositorio | ✅ |
| Entorno de desarrollo en los equipos del grupo (problemas de Eclipse y Git LFS) | ✅ |
| README, memoria y documentación inicial de la wiki | ✅ |

Fuera del sprint backlog (retrospectiva): US-004, US-002, US-010 y US-011.
