# Sprint Review - Sprint 5

*Fechas del sprint:* 17/11/2026 – 01/12/2026

*Fecha de elaboración:* 30/11/2026. Revisión provisional con commits disponibles hasta el 29/11; el cierre previsto del sprint es el 01/12.

## Objetivo del sprint y resultado

*Objetivo:* ampliar la plataforma en la gestión y personalización de cuentas (EP-08), la detección y notificación de incidencias y el análisis de movilidad (EP-05), acompañando el desarrollo con pruebas, revisión del código, seguimiento del trabajo y coordinación con otros grupos.

*Resultado: parcialmente cumplido en el corte revisado.* Los commits registran trabajo de detección y consulta de incidencias, además de dos servicios de análisis de movilidad. También se actualizaron la documentación de calidad, la wiki y los diagramas del proyecto. No se puede confirmar que el alcance propuesto se seleccionara íntegramente: el planning deja la selección definitiva pendiente de acordar y reflejar en el Kanban. Como el sprint termina el 01/12, este documento no presenta el corte del 29/11 como cierre definitivo.

## Historias y trabajo revisado

| Historia / trabajo | Resultado observable en los commits | Estado de la review |
|---|---|---|
| **US-017** Detectar incidencias en las líneas | Se incorporaron avisos oficiales de Renfe por línea, deduplicación, cierre automático y detección por retrasos; se añadieron pruebas. | Implementación ampliada; quedan limitaciones de cobertura geográfica y de validación funcional completa. |
| **US-031** Consultar avisos de incidencias | Se añadió la consulta de incidencias activas, filtro por línea y consulta de las finalizadas recientemente, con pruebas de controlador, repositorio y servicio. | Parcial: el estado real de historias indica que la web aún no consume esta consulta. |
| **US-008** Analizar zonas mal comunicadas | El commit del 29/11 añade `POST /api/analisis/accesibilidad`, indicadores y motivos por zona, comparación por franjas y pruebas con H2. El mensaje del commit informa 214/214 pruebas OK. | Trabajo implementado según el commit; falta reconciliar el estado de la historia y comprobar el resultado integrado frente a todos sus criterios. |
| **US-030** Analizar el impacto de incidencias | El commit del 29/11 añade `GET /api/analisis/incidencias`, filtros e indicadores por línea, comparación con la semana anterior cuando hay histórico y pruebas con H2. El mensaje del commit informa 193/193 pruebas OK. | Trabajo registrado fuera del corte recomendado del planning; no consta que se acordara como parte del alcance definitivo. |

En el área de cuentas, `estado_historias.md` marca US-014 y US-015 como completadas y US-016 como pendiente. No se atribuyen US-014 ni US-015 a Sprint 5: en el historial revisado no se encontró evidencia clara de que su implementación se realizara durante este sprint.

## Detalle de resultados técnicos

- **US-017:** además de los avisos oficiales, los commits registran detección de retrasos cuando varios trenes de una misma línea superan el umbral definido, prevención de duplicados y finalización automática cuando una incidencia deja de detectarse.
- **US-031:** la consulta del backend puede filtrar por línea y mostrar incidencias activas junto con las finalizadas recientemente. Esto todavía no demuestra una notificación personalizada ni la integración con la interfaz.
- **US-008:** el servicio recibe zonas y radios y puede considerar fecha, franjas horarias, destino y umbrales; devuelve indicadores de acceso y motivos para señalar zonas con peor cobertura. El commit también describe el tratamiento de fechas fuera de la cobertura del GTFS.
- **US-030:** el análisis permite filtrar el periodo, la línea y el tipo de incidencias; calcula minutos afectados sin sumar solapes, porcentaje de tiempo afectado y declaraciones, y puede compararlo con la misma franja de la semana anterior.
- Los dos servicios de análisis se describen como exclusivos del rol ANALISTA, con respuestas diferenciadas para falta de sesión y rol no autorizado. La review no ha validado esos permisos ejecutando la aplicación.

Los resultados de pruebas anteriores se citan tal como aparecen en los mensajes de commit; no se han vuelto a ejecutar durante la preparación de esta review. La selección de historias en el Kanban tampoco se ha podido confirmar con los artefactos revisados.

## Trabajo técnico y documental

- Se ampliaron los servicios de incidencias para registrar avisos oficiales de Renfe y ofrecer una consulta pública de incidencias, con pruebas asociadas.
- Se incorporaron servicios y modelos de análisis para accesibilidad e impacto de incidencias, junto con pruebas unitarias y de controlador.
- Se añadió a la wiki una página de estado real de historias y evidencias de pruebas del Sprint 4; el documento de evidencias se retiró del repositorio de código.
- Se actualizaron la portada, el índice y los enlaces de la wiki; se publicó la checklist común de finalización y se normalizaron las prioridades y tallas en las historias y el backlog.
- Se retiraron diagramas de clases antiguos y se añadió un nuevo diagrama UML en PDF.

## Gestión del sprint

- El planning consolidado el 20/11 propone un corte de historias, pero deja la decisión final y su actualización en el Kanban a Pedro y Rodrigo.
- La página de estado real de historias se añadió el 29/11 para contrastar la wiki con el código; los commits recientes de análisis muestran por qué hay que mantener esa comparación actualizada.
- La evidencia de pruebas de Sprint 4 se trasladó a la wiki y se quitó su copia del repositorio de código, que dejó de rastrear la carpeta de la wiki para conservar el historial independiente.
- Los commits de código y de documentación muestran actividad de varias personas, pero el historial por sí solo no permite confirmar cómo se repartieron o coordinaron las tareas.

## Problemas e impedimentos

- El planning del Sprint 5 presenta un corte recomendado, no una selección confirmada. La selección final debía registrarse en el Kanban.
- La página `estado_historias.md` no refleja todavía los commits posteriores del 29/11 para US-008 y US-030; debe actualizarse para no contradecir el código incorporado.
- US-031 dispone de consulta en el backend, pero la página de estado indica que la interfaz todavía no la utiliza.
- La página de estado señala que los avisos de US-017 no se filtran a Madrid y que el GTFS había caducado el 21/11, lo que deja dudas sobre la cobertura y la utilidad actual de algunas consultas.
- No se encontró en los commits revisados un registro de feedback formal de una review de Sprint 5.
- El sprint aún tiene como fecha final prevista el 01/12; falta contrastar el Kanban, la demo y los resultados del último día antes de cerrar el acta.

## Feedback recibido en la review

Los artefactos y commits consultados no registran comentarios concretos del profesor ni de otros grupos para una review de Sprint 5. No se atribuye feedback no documentado.

## Conclusión

En el corte disponible se observa avance técnico en incidencias y análisis de movilidad, acompañado por pruebas y mejoras de documentación. La evidencia no basta para declarar terminado todo el alcance propuesto ni para atribuir las historias a un compromiso confirmado del sprint. La valoración final queda pendiente de revisar el Kanban, comprobar la integración y recoger el feedback de la review al cierre previsto del 01/12/2026.
