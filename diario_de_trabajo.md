# Diario de trabajo del proyecto

## Criterio del diario

Este diario resume los cambios relevantes identificados en los commits visibles. Para esta actualización se ha revisado el historial publicado del repositorio actual y de la wiki hasta el **02/12/2026**. Se conservan también las entradas anteriores basadas en:

- El repositorio anterior `pedrovipo2007-design/proyectoIS1`, desde el 29/09/2026.
- El repositorio actual `RENFE-IS-1/RENFE-IS-1`, desde el 06/10/2026.
- La wiki del proyecto, desde el 24/10/2026.

El diario agrupa cambios relacionados del mismo día, no enumera cada commit y omite correcciones triviales, pruebas temporales y cambios puramente mecánicos. Solo se incluyen commits visibles. No se infieren tareas o acuerdos que no aparezcan en el historial. Las asociaciones entre commits e historias de usuario son orientativas cuando el mensaje del commit no menciona una HU de forma explícita.

---

## 29/09/2026

- **Pedro:** Creó la base del repositorio, el README y el primer documento de historias de usuario.
- **Pit:** Revisó y reorganizó el contenido inicial de las historias de usuario.
- **Íñigo:** Amplió el documento de historias de usuario hasta la versión 0.2.

## 30/09/2026

- **Diego:** Incorporó los primeros datos GTFS de Cercanías y preparó un script inicial para consultar o probar esos datos.

## 01/10/2026

- **Diego:** Preparó la primera subida completa del proyecto con los datos GTFS, la estructura inicial y el script de prueba.

## 02/10/2026

- **Íñigo:** Actualizó el README y preparó materiales para la primera presentación.
- **Sergio:** Reorganizó el proyecto en carpetas y trasladó la documentación a una estructura con memoria y planificación del Sprint 1.

## 04/10/2026

- **Sergio:** Integró datos de horarios de Cercanías, añadió una nota de trabajo sobre esos datos y ajustó el gitignore.

## 06/10/2026

- **Sergio:** Trasladó el proyecto al repositorio actual y creó la base Java para cargar datos GTFS y modelar estaciones, líneas, viajes, horarios y transbordos. Trabajo técnico relacionado con la integración de datos y la planificación de rutas.
- **Íñigo:** Integró los calendarios de servicio y desarrolló la consulta de próximas llegadas de estaciones, incluyendo líneas, sentidos, ausencia de datos y pruebas iniciales. **US-004.**
- **Diego:** Preparó la primera estructura interna para calcular rutas, tramos y comparaciones. Trabajo relacionado con **US-001** y **US-002**.

## 07/10/2026

- **Sergio:** Mejoró la búsqueda de rutas para priorizar resultados y soportar varios transbordos. **US-001 y US-002.**
- **Íñigo:** Añadió alternativas de ruta con duraciones reales. **US-002.**

## 09/10/2026

- **Sergio:** Añadió la selección de hora y el cálculo del primer tren real disponible. **US-011.**
- **Íñigo:** Incorporó la comparación de rutas con trenes reales a partir de la hora indicada. **US-002 y US-011.**

## 18/10/2026

- **Rodrigo:** Reorganizó la estructura del repositorio y separó los archivos Java y los datos para facilitar el mantenimiento.
- **Rodrigo:** Ajustó el gitignore y corrigió la organización de archivos generados o propios del entorno de desarrollo.
- **Pit:** Preparó el uso de Git LFS y documentó la descarga automática de datos y horarios.
- **Pit:** Retiró del repositorio de código la documentación que ya se estaba trasladando a la wiki.

## 22/10/2026

- **Íñigo:** Implementó el backend Spring Boot con API REST, Swagger UI, carga de datos, consultas de estaciones, llegadas y rutas. Trabajo relacionado con **EP-02**, **EP-03** y **EP-01**.
- **Diego:** Añadió una primera versión rudimentaria de la web para el usuario. Trabajo inicial relacionado con la futura **EP-10** de frontend.

## 23/10/2026

- **Diego:** Continuó el prototipo web del cliente y añadió la primera integración visible de la interfaz. Trabajo relacionado con la futura **EP-10** de frontend.

## 24/10/2026

- **Rodrigo:** Organizó la documentación de la wiki, incorporando la memoria, los documentos de sprint, presentaciones y el documento de historias de usuario.
- **Sergio:** Revisó y reorganizó la documentación del Sprint 3, añadió la **EP-10** de frontend con las historias **US-019 a US-026** y agregó prioridad y tamaño relativo a las historias **US-001 a US-026**.
- **Sergio:** Comenzó una versión provisional del mapa interactivo. Trabajo relacionado con **US-023**.

## 31/10/2026

- **Pedro:** Implementó pruebas sobre funciones básicas.

## 01/11/2026

- **Pedro:** Añadió pruebas del cargador GTFS y del buscador de rutas.
- **Pedro:** Hizo más robusto el cargador GTFS: lectura en UTF-8, campos entre comillas y columnas localizadas por la cabecera. **US-003.**

## 02/11/2026

- **Íñigo:** Redactó el plan de gestión de riesgos del proyecto y lo enlazó desde el menú y la portada de la wiki.

## 03/11/2026

- **Íñigo:** Añadió el SVG del mapa de Cercanías.
- **Rodrigo:** Trasladó la presentación del Sprint 3 del repositorio de código a la wiki; allí se añadió el PDF y se actualizaron las diapositivas.

## 04/11/2026

- **Íñigo:** Corrigió el cálculo de rutas para que un tren que cambia de línea en Chamartín no se cuente como transbordo. También actualizó el mapa con estilo de plano, ramales completos y anillos de zonas tarifarias.
- **Rodrigo y Sergio:** Actualizaron recursos gráficos del mapa y el README con información sobre ejecución de pruebas y gestión de datos.
- **Sergio:** Creó en la wiki el planning del Sprint 4. Rodrigo añadió documentación de recursos del proyecto.

## 06/11/2026

- **Rodrigo:** Actualizó el README, añadió diagramas UML de clases para el backend y reorganizó historias de usuario, Product Backlog y Product Goal en la wiki.

## 09/11/2026

- **Íñigo:** Retiró la versión de terminal del proyecto Java y trasladó los datos GTFS al backend.
- **Rodrigo:** Continuó actualizando el planning del Sprint 4 en la wiki.

## 10/11/2026

- **Sergio:** Incorporó una primera integración de GTFS-RT en el backend, con cliente de Renfe y modelos para datos de horarios, posiciones de trenes y alertas. Los commits de ese día también retiraron archivos generados de datos; esta entrada no implica que la integración quedara cerrada.

## 11/11/2026

- **Íñigo:** Añadió actualización periódica de datos en tiempo real con límites de espera, retrasos por parada y mejoras al mapa interactivo, incluidos zoom, selección de estaciones, filtros y capa de trenes. **US-023**.
- **Diego:** Indicó en el commit que ya funcionaban el tiempo real y los retrasos, y que quedaban pendientes las incidencias.
- **Rodrigo:** Actualizó el planning del Sprint 4 y el Product Backlog en la wiki.

## 12/11/2026

- **Rodrigo:** Ajustó el Product Backlog en la wiki.

## 13/11/2026

- **Diego:** Realizó una primera implementación de la pantalla de inicio de sesión y cambios asociados de configuración y compilación.

## 15/11/2026

- **Pit:** Corrigió problemas de compilación del backend y actualizó la prueba de integración de llegadas.
- **Pit:** Añadió validaciones de posiciones de Renfe y pruebas de fallos de actualización.
- **Pit:** Mejoró la accesibilidad y los estados visibles de la interfaz.

## 16/11/2026

- **Íñigo:** Añadió la visualización de trenes en tiempo real cuando el backend proporciona sus posiciones. **US-024.**
- **Diego:** Incorporó modelos, controladores y servicios iniciales para cuentas, autenticación, estaciones favoritas y rutas guardadas; también ajustó iconos y controles de la interfaz.
- **Rodrigo:** Subió la presentación del Sprint 4 y añadió material inicial de review y retrospective en la wiki.

## 17/11/2026

- **Pit:** Añadió a la wiki una página de documentación de pruebas.

## 20/11/2026

- **Sergio:** Creó y consolidó el planning del Sprint 5, con propuestas para cuentas de usuario, incidencias y análisis de movilidad. El documento dejaba la selección final de historias pendiente de confirmación en el Kanban.

## 22/11/2026

- **Diego:** Añadió pruebas automatizadas para autenticación, gestión de usuarios, preferencias y mapa de trenes en tiempo real. Estos commits registran la incorporación de pruebas, no por sí solos su resultado de ejecución.
- **Íñigo:** Revisó la gestión de cuentas **US-013** y casos límite.
- **Pit:** Añadió modelos y repositorio para incidencias, una primera lista de incidencias, pruebas y documentación de evidencias del Sprint 4.

## 23/11/2026

- **Pit:** Añadió servicios de detección y gestión de incidencias y sus pruebas.

## 24/11/2026

- **Pit:** Añadió una implementación inicial para que usuarios declaren incidencias y para combinar declaraciones mediante un nivel de confianza. El mensaje del commit la presenta como propuesta sujeta a aceptación del equipo.

## 26/11/2026

- **Sergio:** Creó y actualizó el acta de revisión del Grupo de Apuestas, que incluye observaciones sobre la documentación de los sprints; también inició correcciones de planning, review y retrospective de los Sprints 1 y 2.
- **Sergio:** Ajustó el planning del Sprint 4 en la wiki.
- **Diego:** Actualizó enlaces de la página principal de la wiki.

## 27/11/2026

- **Íñigo:** Revisó el servicio de incidencias **US-017** y añadió cobertura de casos límite.
- **Pit:** Modificó el actualizador de tiempo real y añadió pruebas. El mensaje del commit pide a Íñigo dar seguimiento, pero el autor del cambio es Pit.
- **Sergio:** Sustituyó el archivo de licencia MIT por Apache License 2.0 y añadió `NOTICE`. También dejó de rastrear la carpeta de la wiki en el repositorio de código, que conserva su propio historial.
- **Sergio:** Aplicó correcciones documentales según las actas: actualizó los documentos de Sprint 1, Sprint 2 y Sprint 4, hizo cambios mínimos en review y retrospective del Sprint 3 y dejó intacto su planning al no requerir cambios.
- **Sergio:** Creó y actualizó el acta de revisión del Grupo Taller. También condensó el planning del Sprint 5 siguiendo la observación del acta de que era demasiado extenso, y actualizó este diario con los commits visibles hasta hoy.

## 28/11/2026

- **Pit:** Registró los avisos oficiales de Renfe como incidencias de cada línea afectada, sin duplicarlas y cerrándolas cuando desaparecen del feed de alertas; añadió pruebas. **US-017.**

## 29/11/2026

- **Pit:** Añadió la consulta pública de incidencias activas, con filtro por línea que muestra también las finalizadas en las últimas 24 horas, y sus pruebas. **US-031.**
- **Rodrigo:** Incorporó los análisis de impacto de incidencias y de zonas mal comunicadas, con sus endpoints, informes y pruebas. Los mensajes de los commits indican 193/193 y 214/214 pruebas OK, respectivamente. **US-030 y US-008.**
- **Rodrigo:** Retiró del repositorio los diagramas de clases antiguos (`.puml` y `.png`) y subió un nuevo diagrama UML en PDF.
- **Rodrigo:** Retiró del repositorio de código el documento de evidencias de pruebas del Sprint 4; el mensaje del commit indica que pasa a la wiki. También añadió a la wiki una página de estado de historias y una página de evidencias de pruebas.
- **Sergio:** Actualizó los enlaces y la navegación de la wiki, publicó la checklist de finalización, normalizó la notación de prioridades y tallas y añadió al README del repositorio enlaces a la wiki y al Kanban.

## 30/11/2026

- **Íñigo:** Unificó el filtrado del núcleo de Madrid en la detección y el análisis de incidencias para evitar falsos positivos de líneas homónimas de otros núcleos; añadió una prueba. También limitó el mapa de tiempo real a los trenes de Madrid y añadió una prueba de integración.
- **Íñigo:** Corrigió el selector del panel de incidencias para retirar la línea C8, que no existe como tal en los horarios de Madrid (sí C8a y C8b).
- **Rodrigo:** Implementó US-033 para descargar, validar y sustituir automáticamente el GTFS al arrancar y cada día, conservando la copia válida si falla la fuente; añadió endpoint y avisos de estado y retiró los horarios de Git LFS. El commit informa 258/258 pruebas.
- **Pit:** Resolvió el estado vacío de la interfaz durante la carga inicial de horarios, reduciendo la consulta de refresco de 30 minutos a 10 segundos y recargando al estar listos los datos. Añadió a la web el panel de incidencias con lista, filtro, declaraciones de viajeros y cierre por gestor.
- **Pit:** Actualizó el RSGR a la versión 1.2: redujo R01 por la renovación automática de GTFS, cerró R09 al retirar Git LFS y elevó R10 a alto por problemas de entorno y versiones documentados.
- **Íñigo y Diego:** realizaron una revisión técnica formal de Planificador de Estudios; el acta contrasta la versión `1654226` y la wiki, recoge 31 observaciones y reporta 203 pruebas correctas y comprobaciones en Chromium. El documento se identifica como borrador de posturas propuestas, sin registrar decisión final de aceptación.
- **Pedro y Rodrigo:** revisaron SombrApp, probaron la versión web, ejecutaron la suite backend (45/45 según el informe) y redactaron recomendaciones sobre README y documentación, estimaciones del backlog, métricas/DoD y seguimiento de retrospectivas y riesgos.
- **Sergio:** Cerró la actualización de la review y la retrospectiva del Sprint 5 con los cambios visibles del 30/11, y sincronizó la página de estado de historias y este diario. La evaluación distingue las historias implementadas en backend de las que tienen experiencia de usuario completa y no deja la valoración condicionada a actividad futura no registrada.

---

## 01/12/2026

- **Pit:** Avanzó **US-031** con incidencias de las líneas frecuentes, acceso al detalle desde los resultados de rutas y avisos cuando no hay incidencias o los datos no están actualizados.
- **Pit:** Ajustó la actualización de datos en tiempo real para consultar al arrancar sin esperar al primer intervalo y continuar después cada 60 segundos.
- **Sergio:** Creó el planning del Sprint 6 y su documento de retrospectiva, y actualizó la portada y la navegación de la wiki.

## 02/12/2026

- **Sergio:** Mejoró la selección de incidencias del análisis **US-030** y compactó sus tarjetas; también hizo desplegables las incidencias mostradas en los resultados de rutas.
- **Sergio:** Corrigió la lectura de las reglas de `transfers.txt` por nombre de columna e incorporó sus tiempos mínimos al cálculo de transbordos, con pruebas para reglas y tiempos GTFS. Trabajo relacionado con **US-010**.
- **Sergio:** Añadió sugerencias al escribir el origen y destino, y tolerancia a erratas en la búsqueda de estaciones; agregó pruebas del endpoint y corrigió la coincidencia para nombres GTFS compuestos como «Madrid-Atocha Cercanías». Trabajo relacionado con **US-020**.
- **Sergio:** Añadió al Product Backlog la historia técnica **US-033** para la actualización automática de GTFS.
- **Sergio:** Actualizó este diario con los commits visibles hasta el 02/12/2026.

---

## Observaciones

- Las fechas corresponden a la fecha de los commits visibles, no necesariamente al momento exacto en que se hizo cada push.
- Un commit puede representar varios cambios realizados durante el mismo periodo de trabajo.
- Las HUs indicadas expresamente en los mensajes de commit se han asociado directamente. En los demás casos se ha usado una asociación orientativa basada en los archivos modificados y el contenido del commit.
