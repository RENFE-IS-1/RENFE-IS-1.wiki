# Sprint Backlog - Sprint 6

**Fechas del sprint:** 01/12/2026 – 15/12/2026 (en curso) · [Planning](sprint_6_planning) · [Estado de las historias](estado_historias)

> El código está cerrado desde el 07/12/2026: en lo que queda de sprint solo se trabaja en la memoria y en los cambios que salgan de ella. El planning no elige historias nuevas: manda auditar las historias parciales y cerrar las que se puedan. Se listan los criterios que estaban pendientes o se resolvieron en el sprint, con los criterios de [Historias de usuario](historiasdeusuario) (v1.4) y las tareas del [Product Backlog](product_backlog). «Hoy» es el estado a 07/12 según el Product Backlog. ✅ hecho · ❌ pendiente · `?` no verificado · `Won't` descartado (decisión del equipo) · `Retirada` criterio quitado.

## US-001 — Encontrar una ruta entre dos lugares · Must, XL

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 2, 3, 5 | Origen o destino que no son estación, estaciones cercanas y tramo andando | T-001.5 a .9 | `Won't` (D-06, 06/12) |

## US-002 — Comparar rutas alternativas · Should, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 1 | Etiquetas de ventaja de cada alternativa | T-002.5, .6 | ✅ 06/12 |
| 4 | Incidencias activas de las líneas de cada alternativa | T-002.7, .8 | ✅ 02/12 |

## US-003 — Obtener los datos de Renfe · Must, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 2 | Página de la wiki con cada fuente de datos | TT-003.2 | ✅ 07/12 |
| 5 | Guardar la hora real de las posiciones de los trenes | TT-003.6 | ✅ 07/12 |

## US-004 — Consultar las próximas llegadas a una estación · Must, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 1 a 7 | Todos los criterios cumplidos  | T-004.1 a .6 | ✅ 03/12 |

## US-008 — Identificar zonas mal comunicadas · Could, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 8 | Análisis completo desde la pestaña «Análisis» | T-008.6 | Por comprobar |

## US-010 — Calcular rutas con los horarios · Must, XL · técnica

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 4 | Tiempo de cálculo: 8.930 pares de estaciones, máximo 0,27 s | TT-010.5 | ✅ 06/12 |
| 5 | Cinco trayectos reales comprobados a mano | TT-010.6 | `Won't` (06/12) |

## US-011 — Planificar un viaje a una hora concreta · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 3, 4 | No reordenar por duración: orden por hora de llegada o de salida | T-011.6 | ✅ 07/12 |
| 6 | Sin trenes: primer tren disponible y botón «1 hora más tarde» | T-011.8 | ✅ |

## US-012 — Ver la red y los trenes en un mapa · XL

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| — | Fusionada en US-023 y US-024 (D-01, 06/12) | T-012.7 | No se traslada |

## US-020 — Buscar estaciones y direcciones · Must, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 1, 2 | Buscar direcciones con un servicio de direcciones | T-020.4 | `Won't` (D-06) |
| 3 | Líneas en cada sugerencia para distinguir nombres parecidos | T-020.6 | ✅ 07/12 |
| 6 | Borrar el campo de búsqueda | T-020.9 | ✅ 07/12 (D-09) |
| 7 | Mismo buscador en origen, destino, llegadas y mapa | T-020.10 | ✅ 07/12 |
| 8 | Tolerar erratas de una letra | T-020.2 | ✅ 02/12 |

## US-021 y US-022 — Formulario y resultados de ruta · Must, M

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 21 · 7 | Conservar los datos y «Reintentar» si falla; mensaje de error del servidor | T-021.7, .8 | ✅ 03/12 |
| 22 · 1 a 7 | Todos los criterios cumplidos | T-022.1 a .7 | ✅ 03/12 |

## US-023 — Explorar la red en un mapa interactivo · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 6 | Marcar estaciones con incidencia | T-023.6 | `Retirada` (06/12) |
| 7 | Rendimiento con toda la red visible | T-023.8 | `Retirada` (06/12) |

## US-024 — Ver los trenes en tiempo real en el mapa · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 2, 5, 7 | Destino, ficha del tren (próxima parada y retraso) y leyenda sin tiempo real | T-024.2, .5, .7 | ✅ 06/12 |
| 3, 4 | Hora de los datos de Renfe y atenuado de datos de más de 2 minutos | T-024.3, .4 | ✅ 07/12 |

## US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 4 | Revisión con la norma de accesibilidad (WCAG 2.1 AA) | T-026.5, .9 | ✅ 07/12 |
| 7 | Prueba de rutas con «Slow 3G» | T-026.8 | ✅ 07/12 |

## US-032 — Entender los errores, los resultados vacíos y los datos antiguos · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 3 | «Sin resultados» y «fallo» distintos en todas las pestañas | T-032.3 | Por comprobar |
| — | Indicador «En vivo» en ámbar si el dato tiene más de 2 minutos | T-032.5 | ✅ 07/12 |

## US-016 y US-031 — Reexaminadas por el planning · Could, M · Should, L

| Criterio | Funcionalidad | Tarea | Hoy |
|:-:|---|---|:-:|
| 016 · 1 a 4 | Líneas frecuentes y avisos con consentimiento | T-016.1 a .5 | ✅ 30/11  |
| 031 · 1, 3 | Incidencias de mis líneas y volver al punto de partida | T-031.1, .3 | ✅ |

## Trabajo adicional de las historias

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

## Tareas del planning sin historia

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
