# Diario de trabajo del proyecto

## Criterio del diario

Este diario resume, día a día, los cambios relevantes de los commits del proyecto hasta el **13/12/2026**. Recoge:

- El repositorio anterior `pedrovipo2007-design/proyectoIS1`, desde el 29/09/2026.
- El repositorio actual `RENFE-IS-1/RENFE-IS-1`, desde el 06/10/2026.
- La wiki del proyecto, desde el 24/10/2026.

El diario agrupa cambios relacionados del mismo día, no enumera cada commit y omite correcciones triviales, pruebas temporales y cambios puramente mecánicos. Las asociaciones entre commits e historias de usuario son orientativas cuando el mensaje del commit no menciona una HU de forma explícita.

Al final del diario está el [recuento de commits y líneas](#recuento-de-commits-y-líneas) de cada miembro del equipo, sumando el repositorio y la wiki.

---

## 29/09/2026

- **Pedro:** Creó la base del repositorio, el README y el primer documento de historias de usuario.
- **Pedro:** Revisó y reorganizó el contenido inicial de las historias de usuario.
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
- **Pedro:** Preparó el uso de Git LFS y documentó la descarga automática de datos y horarios.
- **Pedro:** Retiró del repositorio de código la documentación que ya se estaba trasladando a la wiki.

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

- **Pedro:** Corrigió problemas de compilación del backend y actualizó la prueba de integración de llegadas.
- **Pedro:** Añadió validaciones de posiciones de Renfe y pruebas de fallos de actualización.
- **Pedro:** Mejoró la accesibilidad y los estados visibles de la interfaz.

## 16/11/2026

- **Íñigo:** Añadió la visualización de trenes en tiempo real cuando el backend proporciona sus posiciones. **US-024.**
- **Diego:** Incorporó modelos, controladores y servicios iniciales para cuentas, autenticación, estaciones favoritas y rutas guardadas; también ajustó iconos y controles de la interfaz.
- **Rodrigo:** Subió la presentación del Sprint 4 y añadió material inicial de review y retrospective en la wiki.

## 17/11/2026

- **Pedro:** Añadió a la wiki una página de documentación de pruebas.

## 20/11/2026

- **Sergio:** Creó y consolidó el planning del Sprint 5, con propuestas para cuentas de usuario, incidencias y análisis de movilidad. El documento dejaba la selección final de historias pendiente de confirmación en el Kanban.

## 22/11/2026

- **Diego:** Añadió pruebas automatizadas para autenticación, gestión de usuarios, preferencias y mapa de trenes en tiempo real. Estos commits registran la incorporación de pruebas, no por sí solos su resultado de ejecución.
- **Íñigo:** Revisó la gestión de cuentas **US-013** y casos límite.
- **Pedro:** Añadió modelos y repositorio para incidencias, una primera lista de incidencias, pruebas y documentación de evidencias del Sprint 4.

## 23/11/2026

- **Pedro:** Añadió servicios de detección y gestión de incidencias y sus pruebas.

## 24/11/2026

- **Pedro:** Añadió una implementación inicial para que usuarios declaren incidencias y para combinar declaraciones mediante un nivel de confianza. El mensaje del commit la presenta como propuesta sujeta a aceptación del equipo.

## 26/11/2026

- **Sergio:** Creó y actualizó el acta de revisión del Grupo de Apuestas, que incluye observaciones sobre la documentación de los sprints; también inició correcciones de planning, review y retrospective de los Sprints 1 y 2.
- **Sergio:** Ajustó el planning del Sprint 4 en la wiki.
- **Diego:** Actualizó enlaces de la página principal de la wiki.

## 27/11/2026

- **Íñigo:** Revisó el servicio de incidencias **US-017** y añadió cobertura de casos límite.
- **Pedro:** Modificó el actualizador de tiempo real y añadió pruebas. El mensaje del commit pide a Íñigo dar seguimiento, pero el autor del cambio es Pedro.
- **Sergio:** Sustituyó el archivo de licencia MIT por Apache License 2.0 y añadió `NOTICE`. También dejó de rastrear la carpeta de la wiki en el repositorio de código, que conserva su propio historial.
- **Sergio:** Aplicó correcciones documentales según las actas: actualizó los documentos de Sprint 1, Sprint 2 y Sprint 4, hizo cambios mínimos en review y retrospective del Sprint 3 y dejó intacto su planning al no requerir cambios.
- **Sergio:** Creó y actualizó el acta de revisión del Grupo Taller. También condensó el planning del Sprint 5 siguiendo la observación del acta de que era demasiado extenso, y actualizó este diario con los commits visibles hasta hoy.

## 28/11/2026

- **Pedro:** Registró los avisos oficiales de Renfe como incidencias de cada línea afectada, sin duplicarlas y cerrándolas cuando desaparecen del feed de alertas; añadió pruebas. **US-017.**

## 29/11/2026

- **Pedro:** Añadió la consulta pública de incidencias activas, con filtro por línea que muestra también las finalizadas en las últimas 24 horas, y sus pruebas. **US-031.**
- **Rodrigo:** Incorporó los análisis de impacto de incidencias y de zonas mal comunicadas, con sus endpoints, informes y pruebas. Los mensajes de los commits indican 193/193 y 214/214 pruebas OK, respectivamente. **US-030 y US-008.**
- **Rodrigo:** Retiró del repositorio los diagramas de clases antiguos (`.puml` y `.png`) y subió un nuevo diagrama UML en PDF.
- **Rodrigo:** Retiró del repositorio de código el documento de evidencias de pruebas del Sprint 4; el mensaje del commit indica que pasa a la wiki. También añadió a la wiki una página de estado de historias y una página de evidencias de pruebas.
- **Sergio:** Actualizó los enlaces y la navegación de la wiki, publicó la checklist de finalización, normalizó la notación de prioridades y tallas y añadió al README del repositorio enlaces a la wiki y al Kanban.

## 30/11/2026

- **Íñigo:** Unificó el filtrado del núcleo de Madrid en la detección y el análisis de incidencias para evitar falsos positivos de líneas homónimas de otros núcleos; añadió una prueba. También limitó el mapa de tiempo real a los trenes de Madrid y añadió una prueba de integración.
- **Íñigo:** Corrigió el selector del panel de incidencias para retirar la línea C8, que no existe como tal en los horarios de Madrid (sí C8a y C8b).
- **Rodrigo:** Implementó US-033 para descargar, validar y sustituir automáticamente el GTFS al arrancar y cada día, conservando la copia válida si falla la fuente; añadió endpoint y avisos de estado y retiró los horarios de Git LFS. El commit informa 258/258 pruebas.
- **Pedro:** Resolvió el estado vacío de la interfaz durante la carga inicial de horarios, reduciendo la consulta de refresco de 30 minutos a 10 segundos y recargando al estar listos los datos. Añadió a la web el panel de incidencias con lista, filtro, declaraciones de viajeros y cierre por gestor.
- **Pedro:** Actualizó el RSGR a la versión 1.2: redujo R01 por la renovación automática de GTFS, cerró R09 al retirar Git LFS y elevó R10 a alto por problemas de entorno y versiones documentados.
- **Íñigo y Diego:** realizaron una revisión técnica formal de Planificador de Estudios; el acta contrasta la versión `1654226` y la wiki, recoge 31 observaciones y reporta 203 pruebas correctas y comprobaciones en Chromium. El documento se identifica como borrador de posturas propuestas, sin registrar decisión final de aceptación.
- **Pedro y Rodrigo:** revisaron SombrApp, probaron la versión web, ejecutaron la suite backend (45/45 según el informe) y redactaron recomendaciones sobre README y documentación, estimaciones del backlog, métricas/DoD y seguimiento de retrospectivas y riesgos.
- **Sergio:** Cerró la actualización de la review y la retrospectiva del Sprint 5 con los cambios visibles del 30/11, y sincronizó la página de estado de historias y este diario. La evaluación distingue las historias implementadas en backend de las que tienen experiencia de usuario completa y no deja la valoración condicionada a actividad futura no registrada.

---

## 01/12/2026

- **Pedro:** Avanzó **US-031** con incidencias de las líneas frecuentes, acceso al detalle desde los resultados de rutas y avisos cuando no hay incidencias o los datos no están actualizados.
- **Pedro:** Ajustó la actualización de datos en tiempo real para consultar al arrancar sin esperar al primer intervalo y continuar después cada 60 segundos.
- **Sergio:** Creó el planning del Sprint 6 y su documento de retrospectiva, y actualizó la portada y la navegación de la wiki.

## 02/12/2026

- **Sergio:** Mejoró la selección de incidencias del análisis **US-030** y compactó sus tarjetas; también hizo desplegables las incidencias mostradas en los resultados de rutas.
- **Sergio:** Corrigió la lectura de las reglas de `transfers.txt` por nombre de columna e incorporó sus tiempos mínimos al cálculo de transbordos, con pruebas para reglas y tiempos GTFS. Trabajo relacionado con **US-010**.
- **Sergio:** Añadió sugerencias al escribir el origen y destino, y tolerancia a erratas en la búsqueda de estaciones; agregó pruebas del endpoint y corrigió la coincidencia para nombres GTFS compuestos como «Madrid-Atocha Cercanías». Trabajo relacionado con **US-020**.
- **Sergio:** Añadió al Product Backlog la historia técnica **US-033** para la actualización automática de GTFS.
- **Sergio:** Actualizó este diario con los commits visibles hasta el 02/12/2026.
- **Íñigo:** Sustituyó el precio provisional de las rutas (1,70 € más 0,05 €/km por tramo, sumado tramo a tramo) por el billete sencillo de Renfe según las zonas atravesadas, con una tabla de zonas de las 95 estaciones y un único billete por viaje. También añadió a la wiki la historia del precio del billete. **US-034.**

## 03/12/2026

- **Sergio:** Incorporó a la búsqueda de rutas los horarios en tiempo real de Renfe, permitió elegir la fecha y la hora de salida, añadió la búsqueda «llegar antes de» y un aviso para fechas pasadas, con pruebas. Trabajo relacionado con **US-011** y **US-022**.
- **Pedro:** Añadió el detalle de una estación con sus próximas llegadas y el motivo cuando no hay ninguna, con pruebas, y corrigió varios fallos al buscar Alcalá de Henares al iniciar la app. **US-025.**
- **Pedro:** Completó el detalle de cada tramo de la ruta (sentido del tren, paradas intermedias y si el dato es de tiempo real) y el motivo cuando no se encuentra ninguna ruta, con pruebas. **US-022.**
- **Diego:** Añadió el indicador de la última actualización del tiempo real y el reintento cuando falla la búsqueda de rutas. **US-032.** También añadió la tarjeta y el título de transporte del viajero con su ámbito zonal. **US-027.**
- **Sergio:** Renumeró en la wiki la historia del precio como **US-034** y añadió la reflexión sobre la estimación a US-008, US-013, US-014, US-015, US-017, US-019, US-031, US-033 y US-034.

## 04/12/2026

- **Sergio:** Actualizó la tabla de miembros y roles de la portada de la wiki.
- **Pedro:** Publicó la versión 1.4 de las historias de usuario, con todas las historias revisadas (criterios sin ambigüedad, épicas, razón de la prioridad y la talla, e INVEST). Rehízo el Product Backlog con las tareas técnicas de cada historia, actualizó el estado de las historias y creó la página «Mejoras y decisiones pendientes» con las decisiones D-01 a D-14.

## 06/12/2026

- **Íñigo:** Corrigió **US-034** para que una ruta con una estación sin zona salga sin precio en lugar de más barata, y pasó al servidor la comprobación de si el título del viajero cubre la ruta, con el primer tramo que queda fuera. **US-027.**
- **Íñigo:** El mapa muestra los datos reales de cada tren (línea, destino, próxima parada y su propio retraso) y avisa cuando las posiciones son antiguas. **US-024** (y la antigua US-012). Añadió las etiquetas «Más rápida», «Más barata», «Menos cambios» y «Sin tramos a pie» a las rutas alternativas. **US-002.**
- **Íñigo:** En la wiki retiró los criterios 6 y 7 de **US-023** por decisión del equipo, fusionó US-012 en US-023 y US-024 (decisión D-01) y reescribió el criterio 1 de **US-002**.
- **Diego:** Optimizó la búsqueda de estaciones y retocó la interfaz. **US-020.** Implementó la comparación de indicadores entre dos periodos para el analista. **US-029.**
- **Sergio:** Si no hay trenes, la búsqueda de rutas propone el primer tren disponible. **US-011.** Recuperó las pruebas unitarias de favoritas y rutas guardadas, que se habían borrado el 03/12 al dejar de compilar. **US-014 y US-015.**
- **Sergio:** Aplicó en la wiki las decisiones D-02 a D-06, D-08, D-11 y D-12: las historias sin empezar se quedan en el Backlog, las posiciones arbitrarias de US-001 y US-020 pasan a `Won't`, se reescribe el criterio 6 de US-011 y se unifican las tallas de US-002 y US-020. Añadió la historia **US-038** y registró la medición del tiempo de cálculo de rutas de **US-010** (8.930 pares de estaciones, media de 0,026 s y máximo de 0,27 s).

## 07/12/2026

- **Sergio:** Ordenó las rutas por hora de llegada al «salir a partir de» y por la salida más tardía al «llegar antes de». **US-011.** Unificó el buscador con sugerencias en Llegadas y en el mapa. **US-020.**
- **Sergio:** El aviso de cambio de horarios del análisis solo sale si el cambio ocurre entre los dos periodos; añadió 8 pruebas. **US-029.**
- **Sergio:** El mapa muestra la hora de los datos de Renfe en vez de la de la descarga, y la web cita «Origen de los datos: Renfe Operadora». **US-003.** El indicador «En vivo» pasa a ámbar con datos de más de 2 minutos. **US-032.**
- **Sergio:** Pasó a archivos de configuración los umbrales de la detección de incidencias (**US-017**) y los precios del billete (**US-034**), y añadió la zona de Vallecas con su código nuevo en los horarios de diciembre, que dejaba sin precio las rutas de la C2 y la C7. Añadió una prueba de que al borrar la cuenta se borran también las líneas frecuentes y el título. **US-013.**
- **Sergio:** Tareas de mantenimiento: las pruebas usan una base de datos en memoria, se borran dos clases sin uso y se recuperan los comentarios borrados el 03/12 (TT-M.2, TT-M.4 y TT-M.6).
- **Pedro:** Corrigió criterios pendientes de las historias revisadas: avisos de la C4 en rutas por C4a y C4b, búsqueda una hora más tarde, avisos junto a cada campo del formulario, origen y hora del dato en todos los tramos, posiciones del mapa cada 20 s y comparación con el periodo anterior en el análisis de incidencias, con pruebas. **US-002, US-011, US-021, US-022, US-024 y US-030**, entre otras.
- **Pedro:** Mejoró la accesibilidad: contraste de los colores, uso con teclado, enlace «Saltar al contenido» y respuestas comprimidas para conexiones lentas. **US-026.**
- **Sergio:** Puso al día en la wiki las tareas del Product Backlog y el recuento de tareas, creó la página «Fuentes de datos» y actualizó este diario con los commits visibles hasta el 07/12/2026.
- **Pedro:** Publicó la revisión de accesibilidad de la app y la prueba de rutas con conexión lenta, y dio por completada **US-026** (T-026.8 y T-026.9).
- **Íñigo:** Redactó los Sprint Backlogs de los sprints 2 a 6: cada historia dividida en funcionalidades con sus criterios, su estado al cierre y hoy, y las tareas que no son historias.
- **Sergio:** Creó el Sprint 1 Backlog y marcó en los demás cuándo aparecen por primera vez las pruebas, los riesgos, las estimaciones y la definición de terminado. Guardó en la wiki las imágenes de la portada, con su origen. Pasó a Done las tarjetas del acta del grupo Taller ya resueltas.

## 08/12/2026

- **Rodrigo:** Actualizó el RSGR a la versión 1.3: bajó R02 de intolerable a medio por la fuente en tiempo real conectada, R01 y R06 a bajo, cerró R05 al quitar `files/Java`, recalculó la proporción de Pareto y nombró en el Sprint 5 Planning el riesgo de cada punto, como pedía el acta del grupo Taller.
- **Rodrigo:** Comparó la talla estimada de las 11 historias completadas con el esfuerzo que se ve en los commits (no hay horas registradas): 5 bien estimadas, 5 cortas (US-014, US-015, US-038, US-017 y US-033) y 1 alta (US-032). Añadió a cada una el apartado «Estimada frente a real» y la sección «Calibración de las tallas» en las historias de usuario.
- **Rodrigo:** Reescribió el README del repositorio: nombre, requisitos (Java 17 y Spring Boot 4.1.1), comandos para arrancar y probar, pruebas, licencia y origen de los datos.
- **Diego:** Escribió la Sprint 6 Review y la Sprint 6 Retrospective, con la actualización de riesgos; añadió a la checklist de finalización su historial y la comprobación al cierre; cerró las decisiones D-07 y D-13, y creó la página «Archivo» con los documentos que salen del índice.
- **Sergio:** Completó el archivo y el índice de Home, pasó el diagrama de clases y el mapa SVG antiguo del repositorio a la wiki, limpió el repositorio (`.claude` y `.gitignore`) y actualizó este diario hasta el 08/12/2026.

## 09/12/2026

- **Sergio:** Añadió al final del diario el recuento de commits y líneas de cada persona, sumando el repositorio de código y la wiki.

## 11/12/2026

- **Rodrigo:** Actualizó la portada y la checklist de finalización, subió la respuesta del grupo Sombras y creó la «Guía de la wiki», enlazada en la barra lateral.
- **Rodrigo:** Empezó la memoria final con las páginas de Introducción, Equipo y funcionamiento Scrum, Uso de GitHub y Limitaciones y trabajo futuro, enlazadas en la portada y en la barra lateral, y las completó con capturas de la app, los canales de Discord y lo que mejoró el equipo a lo largo del proyecto.

## 12/12/2026

- **Íñigo:** Escribió las páginas de Sprint Reviews, Sprint Retrospectives y Sprint Plannings de la memoria, con el contenido de cada sprint y su análisis, y las enlazó en la barra lateral y en la portada.
- **Sergio:** Escribió las páginas de Historias de usuario, Product Backlog, Sprint Backlogs, Kanban y Trabajo de cada miembro de la memoria. Amplió la estimada frente a real con las historias completadas después del 08/12 (calibración con 28 historias) y puso los estados del Kanban a 12/12 en las historias de usuario y en el Product Backlog.
- **Sergio:** Revisó los Sprint Plannings y los Sprint Backlogs originales, pasó a MoSCoW las prioridades de R07 y R08 en la gestión de riesgos, ordenó el menú lateral con el desplegable «Memoria» en el orden del PDF de la entrega y creó la página «Notas para fusionar la memoria».
- **Pedro:** Escribió la página Código y pruebas de la memoria (herramientas, organización del código, estrategia, cobertura y evolución de las pruebas, problemas y qué aprendimos) y el primer borrador de Uso de IA.

## 13/12/2026

- **Pedro:** Completó Uso de IA con las respuestas del equipo y la reorganizó según las instrucciones de la entrega: modo de empleo, partes del código generadas con IA, diseño de los prompts y diálogos del plano de Cercanías. Añadió a Código y pruebas capturas, la gráfica de la evolución de las pruebas y cómo se usaban durante el desarrollo, completó su sección y su reflexión en Trabajo de cada miembro y unificó el recuento de commits del diario, Uso de GitHub y Uso de IA.
- **Diego:** Escribió las páginas de Gestión de riesgos y Revisiones técnicas formales de la memoria, enlazadas en la barra lateral, y añadió su reflexión en Trabajo de cada miembro y en Uso de IA.
- **Íñigo:** Añadió su reflexión en Trabajo de cada miembro y en Uso de IA.
- **Rodrigo:** Añadió su reflexión en Trabajo de cada miembro y en Uso de IA y actualizó Limitaciones y trabajo futuro.
- **Sergio:** Completó las notas para fusionar la memoria con los pasos y el texto de la release, ajustó en la gestión de riesgos las estrategias de R03 y R07 y contó los commits de código por sprint en Uso de GitHub con el mismo criterio que en Uso de IA.

---

## Observaciones

- Las fechas corresponden a la fecha de los commits visibles, no necesariamente al momento exacto en que se hizo cada push.
- Un commit puede representar varios cambios realizados durante el mismo periodo de trabajo.
- Las HUs indicadas expresamente en los mensajes de commit se han asociado directamente. En los demás casos se ha usado una asociación orientativa basada en los archivos modificados y el contenido del commit.

---

## Recuento de commits y líneas

*Actualizado el 14/12/2026.*

Sacado del historial de git de los dos repositorios (código, último commit `9f36c1e`; wiki, `5cf0aab`, del 13/12/2026). Incluye a Sergio, cuyas contribuciones no aparecen ahora en la página de estadísticas de GitHub. Cuenta también los commits de fusión (*merge*), con el mismo criterio que [Uso de GitHub](uso_de_github) y [Uso de IA](uso_de_ia); las líneas no incluyen los archivos binarios.

### Commits

| Persona | Código | Wiki | Total |
|---|--:|--:|--:|
| Sergio | 56 | 227 | 283 |
| Rodrigo | 30 | 97 | 127 |
| Pedro | 41 | 55 | 96 |
| Íñigo | 28 | 37 | 65 |
| Diego | 26 | 20 | 46 |
| **Total** | **181** | **436** | **617** |

### Líneas añadidas y quitadas

| Persona | Código, todo (añadidas / quitadas) | Código sin datos GTFS ni CSV (añadidas / quitadas) | Wiki (añadidas / quitadas) |
|---|--:|--:|--:|
| Sergio | 456.116 / 411.886 | 5.199 / 578 | 9.711 / 2.337 |
| Rodrigo | 254.354 / 264.540 | 5.037 / 1.336 | 2.871 / 1.370 |
| Pedro | 8.358 / 1.300 | 8.351 / 1.293 | 4.015 / 821 |
| Íñigo | 8.214 / 3.582 | 7.071 / 2.876 | 2.496 / 471 |
| Diego | 19.853 / 15.244 | 19.852 / 15.243 | 1.317 / 407 |

La columna «todo» es la que da GitHub: incluye los horarios GTFS (`.txt`), que se subían y se quitaban enteros con cada actualización, así que no mide trabajo. La columna sin datos es la más fiel al código escrito.
