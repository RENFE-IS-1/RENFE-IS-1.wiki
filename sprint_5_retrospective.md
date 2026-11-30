# Sprint Retrospective - Sprint 5

*Fechas del sprint:* 17/11/2026 – 01/12/2026

*Fecha de elaboración:* 30/11/2026. Retrospectiva provisional basada en commits hasta el 29/11; el sprint aún no ha llegado a su fecha final prevista.

## Resumen

En el periodo revisado se avanzó en la detección y consulta de incidencias y se incorporaron dos servicios de análisis de movilidad. Los commits muestran pruebas asociadas a esos cambios y una actividad importante de mantenimiento de la wiki, el backlog, la checklist de finalización y los diagramas.

La planificación disponible no confirma el corte definitivo de historias en el Kanban. Además, parte de la documentación de estado no recoge todavía los últimos cambios del 29/11. Por ello, las conclusiones describen la evidencia del repositorio y no sustituyen la conversación del equipo al cierre del sprint.

## Qué ha funcionado bien

- La detección de incidencias avanzó desde el análisis de retrasos hasta el registro de avisos oficiales de Renfe, evitando duplicados y cerrando automáticamente los avisos que dejan de recibirse.
- Se añadieron pruebas de controlador, repositorio y servicio para la consulta de incidencias de US-031, incluyendo el filtro por línea y las finalizadas recientemente.
- Los cambios de US-008 y US-030 se acompañaron de pruebas con H2. Los mensajes de los commits indican 214/214 y 193/193 pruebas OK, respectivamente; es evidencia registrada, aunque no se ha repetido la ejecución para esta retrospectiva.
- El trabajo de análisis produjo contratos de API y resultados diferenciados: accesibilidad por zona y franja, e impacto de incidencias por línea con comparación histórica cuando existe información.
- La wiki incorporó una checklist común de finalización, un índice y enlaces corregidos, una página de estado de historias y evidencias de pruebas del Sprint 4.
- Los cambios documentales más recientes actualizaron también la notación de prioridades y tallas y trasladaron el acceso a la wiki y al Kanban al README del repositorio.

## Qué no ha funcionado bien

### Planificación y trazabilidad

- El planning dejó la selección definitiva de historias pendiente de confirmación en el Kanban. Sin ese corte no se puede separar con certeza el trabajo comprometido del trabajo añadido durante el sprint.
- US-030 aparece en commits como una nueva implementación, pero no figura en el corte recomendado del planning. La desviación puede ser valiosa, aunque debe acordarse y reflejarse en el tablero para que el alcance siga siendo verificable.
- Al contrastar la página `estado_historias.md` con los commits del 29/11, aparece desfasada: todavía marca US-008 y US-030 como pendientes y sin implementación.

### Integración y calidad

- US-031 permite consultar incidencias desde el backend, pero la página de estado indica que la interfaz no consume todavía ese endpoint. La consulta no equivale por sí sola a una notificación visible al viajero.
- El estado de historias señala que el feed de incidencias no se filtra a Madrid y que el GTFS caducó el 21/11. Son limitaciones de cobertura y frescura que deben resolverse o explicarse antes de presentar los datos como actuales.
- Aunque los mensajes de commit informan resultados positivos de pruebas, no se volvió a ejecutar la suite integrada al preparar estos documentos ni se encontró evidencia de una demo que cubra los criterios de aceptación de extremo a extremo.

### Cierre y feedback

- La fecha prevista de cierre es el 01/12 y la evidencia revisada llega al 29/11. Todavía falta incorporar lo que se complete el último día y los comentarios de la review.

## Aprendizajes

1. La selección del sprint debe quedar registrada en el Kanban antes de empezar; si cambia, hay que anotar el cambio y su motivo.
2. Un endpoint con pruebas no equivale a una historia terminada si falta integrarlo en la interfaz o comprobar todos los criterios de aceptación.
3. La documentación de estado debe actualizarse junto con la integración del código para no contradecir los commits recientes.
4. Las fuentes de tiempo real requieren límites geográficos y de antigüedad explícitos, además de pruebas con datos válidos, antiguos y ausentes.
5. Los mensajes de commit detallados facilitan la trazabilidad, pero la review también necesita una demostración integrada y feedback de las personas interesadas.

## Seguimiento de acuerdos del planning

- El planning pedía mantener actualizado el Kanban; los documentos revisados no permiten confirmar que se registrara allí una selección final.
- También proponía pruebas junto con cada funcionalidad. Los commits visibles incluyen pruebas para incidencias y análisis, pero su presencia no sustituye a comprobar su ejecución tras integrar los cambios.
- La planificación pedía revisar los riesgos durante el sprint; el historial wiki consultado no muestra una actualización formal del RSGR posterior a su versión 1.1.
- No se encontraron actas o commits que documenten el resultado de las revisiones cruzadas previstas ni feedback recibido de otros grupos.

## Compromisos para el cierre y el siguiente sprint

- Confirmar en el Kanban qué historias se seleccionaron realmente para Sprint 5 y actualizar el estado de US-008, US-030 y US-031 según la integración comprobada.
- Completar o planificar la conexión de US-031 con la interfaz y definir cómo se muestran las incidencias activas y finalizadas.
- Filtrar a la red objetivo los avisos de incidencias y documentar el origen, cobertura y antigüedad de los datos.
- Ejecutar las pruebas después de integrar los cambios y comprobar manualmente ejemplos representativos de los informes de accesibilidad e impacto.
- Revisar el registro de riesgos y añadir a la review los comentarios reales recibidos, sin reconstruirlos de memoria.

## Actualización de riesgos

No se encontró en los historiales consultados una actualización formal del registro de riesgos posterior a la versión 1.1, fechada el 02/11/2026. No se asignan retrospectivamente niveles nuevos. La evidencia de este corte deja como asuntos a revisar el alcance sin confirmar, la integración incompleta de US-031, la cobertura geográfica del feed y la caducidad de los datos GTFS.

## Notas para el cierre

La retrospectiva debe contrastarse con el equipo después del cierre previsto del 01/12/2026. En ese momento conviene confirmar qué se demostró, qué historias cumplieron sus criterios, qué feedback se recibió y qué acciones se trasladan al siguiente sprint.
