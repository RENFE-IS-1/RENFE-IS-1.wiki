# Sprint Backlog - Sprint 5

**Fechas del sprint:** 17/11/2026 – 01/12/2026 · [Planning](sprint_5_planning) · [Review](sprint_5_review) · [Retrospective](sprint_5_retrospective)

> Redactado a posteriori (07/12/2026). Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). El planning propuso un corte recomendado, no una selección confirmada: se listan sus historias más US-030, que se añadió. «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ❌ no hecho · `?` la review no lo detalla.

## US-008 — Identificar zonas mal comunicadas · Could, L · backend hecho, entrega parcial al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Análisis de accesibilidad solo para analistas | T-008.1 | ✅ | ✅ |
| 2, 3 | Indicadores por zona: estaciones, líneas, trenes por hora y tiempo hasta el destino | T-008.2 | ✅ | ✅ |
| 4 | Marcar las zonas mal comunicadas con el umbral que incumplen | T-008.3 | ✅ | ✅ |
| 5 | Comparar zonas y franjas | T-008.4 | ✅ | ✅ |
| 6, 7 | Explicar indicadores, umbrales y supuestos | T-008.5 | ✅ | ✅ |
| 8 | Pantalla del analista | T-008.6 | ? | ✅ |

## US-014 — Guardar estaciones favoritas · Could, S · ya existía antes del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 4 | Añadir y quitar favoritas | T-014.1, .4 | ✅ | ✅ |
| 2, 3 | Lista en «Mi cuenta» y acceso a sus llegadas | T-014.2, .3 | ✅ | ✅ |
| 5, 6 | Guardado en el servidor e invitación a iniciar sesión | T-014.5, .6 | ✅ | ✅ |

## US-015 — Guardar rutas habituales · Could, S · ya existía antes del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 2 | Guardar origen, destino y criterio con un nombre | T-015.1, .2 | ✅ | ✅ |
| 3, 4 | Recalcular al elegirla, renombrar y borrar | T-015.3, .4 | ✅ | ✅ |
| 5 | Invitar a iniciar sesión | T-015.5 | ✅ | ✅ |

## US-016 — Elegir mis líneas frecuentes · Could, M · no implementada al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Guardar las líneas frecuentes del usuario | T-016.1, .2 | ❌ | ✅ |
| 2, 3 | Activar avisos con consentimiento | T-016.3 | ❌ | ✅ |
| 4 | Verlas en «Mi cuenta» | T-016.4 | ❌ | ✅ |

La review no encontró modelo, endpoint ni interfaz. El Kanban sigue con US-016 en Pendiente, aunque el código la cumple desde el commit del 30/11.

## US-017 — Detectar incidencias en las líneas · Should, L · técnica, completada en el backend

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Registrar los avisos oficiales de Renfe como incidencias de línea | TT-017.1 | ✅ | ✅ |
| 2 | Detectar incidencias por retrasos (umbral de trenes y retraso) | TT-017.2 | ✅ | ✅ |
| 3, 4 | No duplicar incidencias y cerrarlas cuando dejan de detectarse | TT-017.3, .4 | ✅ | ✅ |
| 5 | Guardar línea, tipo, descripción, origen, inicio y fin | TT-017.5 | ✅ | ✅ |
| 1, 2 | Contar solo trenes del núcleo de Madrid (corregido el 30/11) | TT-017.6 | ✅ | ✅ |

## US-030 — Ver cómo afectan las incidencias al servicio · Should, M · añadida al corte, backend hecho

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Análisis filtrable por periodo, línea e incidencias | T-030.1 | ✅ | ✅ |
| 2 | Indicadores por línea sin contar dos veces los solapes | T-030.2 | ✅ | ✅ |
| 3 | Comparar con el periodo anterior | T-030.3 | ✅ | ✅ |
| 4 | Líneas y estaciones afectadas y cobertura de datos | T-030.4 | ✅ | ✅ |
| 5 | Marcar OBSERVADO o ESTIMADO y escribir las limitaciones | T-030.5 | ✅ | ✅ |
| — | Pantalla del analista | T-030.6 | ? | ✅ |

## US-031 — Ver avisos de incidencias dentro de la app · Should, L · parcial al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Incidencias de las líneas del usuario | T-031.1 | ❌ | ✅ |
| 2 | Aviso con línea, descripción, inicio y última actualización | T-031.2 | ✅ | ✅ |
| 3 | Abrir el detalle y volver donde estaba el usuario | T-031.3 | ❌ | ✅ |
| 4 | Separar incidencias activas y finalizadas | T-031.4 | ✅ | ✅ |
| 5 | Mensaje si no hay incidencias o no se pudieron consultar | T-031.5 | ✅ | ✅ |

Los criterios 1 y 3 quedaron sin hacer porque dependían de US-016 y del flujo de volver a los resultados de ruta.

## Tareas técnicas sin historia

| Tarea | Cierre |
|---|:-:|
| US-033: descarga, validación y sustitución automática del GTFS, con copia válida si falla la fuente | ✅ |
| Filtrar por núcleo de Madrid en la detección y en el mapa | ✅ |
| Arranque de la web sin horarios: consulta cada 10 s y se recarga al estar listos | ✅ |
| Quitar C8 de los selectores de incidencias (existen C8a y C8b) | ✅ |
| Registro de riesgos v1.2 | ✅ |

Fuera del corte: US-007 (alternativa a US-008) y US-027 (alternativa en el planning).
