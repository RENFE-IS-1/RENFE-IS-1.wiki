# Sprint Backlog - Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026
**Relacionado:** [Planning](sprint_2_planning) · [Review](sprint_2_review) · [Retrospective](sprint_2_retrospective) · [Historias de usuario](historiasdeusuario) · [Product Backlog](product_backlog)

> Redactado a posteriori (07/12/2026): el equipo no llevó un sprint backlog durante este sprint. Cada historia se divide en funcionalidades y cada una se enlaza con los criterios de aceptación de la v1.4 de [Historias de usuario](historiasdeusuario) y con las tareas técnicas del [Product Backlog](product_backlog). El estado al cierre es el de la [review](sprint_2_review); el estado actual, el del Product Backlog a 07/12.

## 1. Historias seleccionadas

| Historia | Prioridad / talla (v1.4) | Alcance comprometido en el planning | Hecho al cierre (review) |
|---|---|---|---|
| 🔗 **US-003** Obtener los datos de Renfe | Must / L | Disponer de datos de transporte y procesar el archivo inicial de estaciones | 50 % |
| 👤 **US-001** Encontrar una ruta entre dos lugares | Must / XL | Solo la fase inicial: identificar estaciones | 55 % |

El planning no daba prioridad ni talla; son los valores actuales. US-003 es un elemento técnico vinculado, no una historia de usuario.

## 2. Funcionalidades por historia

### US-003 — Obtener los datos de Renfe

| Funcionalidad | Criterio | Tarea técnica | Al cierre del sprint | Estado actual |
|---|:-:|---|---|---|
| Cargar los horarios oficiales (GTFS) y consultar las estaciones por terminal | 1 (horarios) | — | ✅ Descargados a mano | ✅ |
| Convertir el GTFS a objetos de la app: estaciones, líneas, viajes, horarios y transbordos | 3 | — | ✅ Base Java (06/10) | ✅ |
| Datos en tiempo real: posiciones, retrasos y avisos | 1 (segunda fuente) | TT-003.1 | ❌ Solo había una fuente | ✅ |
| Documentar cada fuente: dirección, datos, frecuencia y condiciones | 2 | TT-003.2 | ❌ | ✅ [Fuentes de datos](fuentes_de_datos) (07/12) |
| No caerse con datos mal formados o si Renfe no responde | 4 | TT-003.4 | ❌ | ✅ |
| Seguir con los datos locales si falla una fuente | 7 | TT-003.8 | ❌ | ✅ |
| Guardar la hora de la última actualización y marcar «Horario previsto» o «Tiempo real» | 5, 6 | TT-003.5, TT-003.7 | ❌ Fuera del alcance del sprint | ✅ |

### US-001 — Encontrar una ruta entre dos lugares

| Funcionalidad | Criterio | Tarea técnica | Al cierre del sprint | Estado actual |
|---|:-:|---|---|---|
| Identificar y elegir la estación de origen y la de destino, avisando si hay varias parecidas | 1 | T-001.1, T-001.2 | ✅ Fase inicial | ✅ |
| Calcular la ruta solo con los datos de Cercanías Madrid cargados | 4 | T-001.1 | ✅ | ✅ |
| Avisar cuando no hay ruta y explicar el motivo | 6 | T-001.3 | Sin detalle en la review | ✅ |
| Mostrar todos los tramos: línea, estaciones, horas y duración | 7 | T-001.4 | Sin detalle en la review | ✅ |
| Origen o destino que no son una estación (dirección o punto del mapa) | 2 | T-001.5, T-001.8 | ❌ | `Won't` (D-06, 06/12) |
| Proponer las estaciones a 1 km o menos | 3 | T-001.6 | ❌ | `Won't` (D-06) |
| Añadir el tramo andando hasta la estación | 5 | T-001.7, T-001.9 | ❌ | `Won't` (D-06) |

La review da el 55 % de US-001 sin detallar qué criterios son parciales. Por eso los criterios 6 y 7 no se marcan como cumplidos al cierre.

## 3. Tareas del planning sin historia

| Tarea | Al cierre del sprint |
|---|---|
| Preparar la estructura inicial de carpetas y del repositorio | ✅ |
| Configurar el entorno para ejecutar el proyecto en los equipos del grupo | ✅ Con problemas de Eclipse y límite de Git LFS (review) |
| Redactar el README, la memoria y la documentación inicial de la wiki | ✅ |

Las tareas 4 y 5 del planning (descargar y limpiar el archivo de estaciones; leerlo y mostrarlo por terminal) son las dos primeras funcionalidades de US-003.

## 4. Fuera del sprint backlog

Trabajo hecho sin estar comprometido, según la [retrospectiva](sprint_2_retrospective): US-004 (90 %), US-002 (60 %), US-010 (55 %) y US-011 (55 %).
