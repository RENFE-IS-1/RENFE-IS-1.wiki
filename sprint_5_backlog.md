# Sprint Backlog - Sprint 5

**Fechas del sprint:** 17/11/2026 – 01/12/2026 · [Planning](sprint_5_planning) · [Review](sprint_5_review) · [Retrospective](sprint_5_retrospective)

> Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). El planning propuso un corte recomendado, no una selección confirmada: se listan sus historias más US-030, que se añadió. «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ❌ no hecho.

## US-008 — Identificar zonas mal comunicadas · Could, L · backend hecho, entrega parcial al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Análisis de accesibilidad solo para analistas | T-008.1 | ✅ | ✅ |
| 2, 3 | Indicadores por zona: estaciones, líneas, trenes por hora y tiempo hasta el destino | T-008.2 | ✅ | ✅ |
| 4 | Marcar las zonas mal comunicadas con el umbral que incumplen | T-008.3 | ✅ | ✅ |
| 5 | Comparar zonas y franjas | T-008.4 | ✅ | ✅ |
| 6, 7 | Explicar indicadores, umbrales y supuestos | T-008.5 | ✅ | ✅ |
| 8 | Pantalla del analista | T-008.6 | ✅ | ✅ |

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
| — | Pantalla del analista | T-030.6 | ✅ | ✅ |

## US-031 — Ver avisos de incidencias dentro de la app · Should, L · parcial al cierre

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Incidencias de las líneas del usuario | T-031.1 | ❌ | ✅ |
| 2 | Aviso con línea, descripción, inicio y última actualización | T-031.2 | ✅ | ✅ |
| 3 | Abrir el detalle y volver donde estaba el usuario | T-031.3 | ❌ | ✅ |
| 4 | Separar incidencias activas y finalizadas | T-031.4 | ✅ | ✅ |
| 5 | Mensaje si no hay incidencias o no se pudieron consultar | T-031.5 | ✅ | ✅ |

Los criterios 1 y 3 quedaron sin hacer porque dependían de US-016 y del flujo de volver a los resultados de ruta.

## US-038 — Avisar de una incidencia que estoy viendo · Could, S · fuera del planning

Se hizo el 24/11 sin estar en el planning ni en las historias; la historia se escribió el 06/12 a partir de lo que ya hacía la app.

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1, 2 | Formulario «Declarar incidencia» solo para viajeros | T-038.1 | ✅ | ✅ |
| 3 | Sumar declaraciones iguales y subir el nivel de confianza | T-038.2 | ✅ | ✅ |
| 4 | Etiqueta «Declarada por viajeros» | T-038.3 | ✅ | ✅ |
| 5 | Solo un gestor puede cerrarla | T-038.4 | ✅ | ✅ |

## Tareas técnicas sin historia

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
