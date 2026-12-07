# Sprint Backlog - Sprint 3

**Fechas del sprint:** 20/10/2026 – 03/11/2026 · [Planning](sprint_3_planning) · [Review](sprint_3_review) · [Retrospective](sprint_3_retrospective)

> Redactado a posteriori (07/12/2026). Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). Solo se listan las funcionalidades del alcance que fija el planning; el resto de criterios de cada historia no se comprometió. «Cierre» es el estado de la funcionalidad según la review, que recoge lo que la app hacía al terminar el sprint (rutas ordenables, llegadas, búsqueda de estaciones y mapa de líneas); «Hoy», el del Product Backlog. ✅ hecho · `Won't` descartado el 06/12 (D-06).

## US-002 — Comparar rutas alternativas · Should, M · continuación

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 5 | Ordenar las rutas por tiempo, precio o transbordos | T-002.4 | ✅ | ✅ |

## US-003 — Obtener los datos de Renfe · Must, L · continuación

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 4 | Cargador GTFS robusto: UTF-8, campos entre comillas y columnas por cabecera | — | ✅ | ✅ |
| — | Actualizar los horarios GTFS | — | ✅ | ✅ (automático, US-033) |

## US-019 — Pantalla principal organizada · Must, M

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Pestañas de navegación: rutas, llegadas, estaciones y mapa | T-019.1 | ✅ | ✅ (seis pestañas) |

## US-020 — Buscar estaciones y direcciones · Must, M

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Buscar por nombre sin distinguir tildes ni mayúsculas | T-020.1 | ✅ | ✅ (direcciones `Won't`) |
| 2 | Sugerencias de estaciones mientras se escribe | T-020.3 | ✅ | ✅ |
| 3 | Distinguir nombres parecidos cuando el nombre es ambiguo | T-020.6 | ✅ | ✅ |
| 8 | Tolerar erratas de una letra | T-020.2 | ✅ | ✅ |

## US-021 — Formulario de búsqueda de ruta · Must, M · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Origen y destino con botón para intercambiarlos | T-021.1 | ✅ | ✅ |
| 3 | Elegir el criterio de orden en el formulario | T-021.3 | ✅ | ✅ |

## US-022 — Ver los resultados de una ruta de forma comprensible · Must, M · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 2 | Tramos en orden, con sentido y esperas en cada cambio | T-022.2 | ✅ | ✅ |
| 3 | Línea con nombre escrito y tramo andando distinguido | T-022.3 | ✅ | ✅ |
| 4 | Duración, precio y cambios juntos en cada ruta | T-022.4 | ✅ | ✅ |

## US-023 — Explorar la red en un mapa interactivo · Should, L · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Mapa de líneas con el recorrido y las estaciones de cada línea | T-023.1 | ✅ | ✅ |

## US-025 — Ver el detalle de una estación · Should, M · historia en curso al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 2 | Pestaña de llegadas con filtro por línea y número de trenes | T-025.2 | ✅ | ✅ |

## Tareas técnicas sin historia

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
