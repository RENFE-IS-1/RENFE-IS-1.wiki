# Memoria del proyecto

Memoria de los Sprints 1 a 5, elaborada a partir de los documentos de cada sprint (planning, review y retrospective), el diario de trabajo y el historial del repositorio. El Sprint 5 sigue en curso (termina el 01/12/2026), así que su apartado recoge el trabajo visible hasta el 29/11/2026.



## 1. Trabajo Realizado

Resumen de las tareas completadas durante cada sprint. Se indica qué historias de usuario se han cerrado completamente y cuáles quedan pendientes.

### Sprint 1 (17/09/2026 – 02/10/2026)

Sprint de puesta en marcha. No se seleccionaron historias de usuario para implementación.

- Se eligió el proyecto: una plataforma de movilidad para Madrid, descrita en la presentación v0.2, con nueve grandes áreas de trabajo y cuatro perfiles (viajeros, responsables de la red, analistas y sistemas que proporcionan datos).
- Primer documento de historias de usuario (Pedro), revisado y reorganizado por Pit y ampliado a la versión 0.2 por Íñigo.
- README y estructura inicial del repositorio (Pedro, Íñigo y Sergio).
- Exploración inicial de los datos GTFS de Cercanías con un script de prueba (Diego).

Resultado: parcialmente cumplido. La validación de las fuentes de datos y la priorización del backlog quedaron para el siguiente sprint.

### Sprint 2 (02/10/2026 – 16/10/2026)

Historias comprometidas: US-003 y la fase inicial de US-001. El objetivo (leer los datos de estaciones y mostrarlos por terminal) se superó: la aplicación de terminal carga el GTFS de Renfe completo, consulta llegadas y busca rutas con trenes reales.

| Historia | Estado al cierre | Hecho |
|---|---|---|
| US-001 Encontrar una ruta entre dos ubicaciones (fase inicial) | Fase inicial terminada | 55 % |
| US-003 Obtener datos de servicios externos | No terminada | 50 % |
| US-004 Consultar las próximas llegadas a una estación | Terminada salvo el criterio 5 | 90 % |
| US-002 Comparar rutas alternativas | En curso | 60 % |
| US-010 Calcular rutas según los horarios (técnica) | En curso | 55 % |
| US-011 Planificar un viaje a una hora determinada | En curso | 55 % |

- Base Java para cargar el GTFS y modelar estaciones, líneas, viajes, horarios y transbordos (Sergio).
- Buscador de rutas con varios transbordos, selección de hora y primer tren real disponible (Sergio, Diego e Íñigo).
- Alternativas de ruta con duraciones reales (Íñigo).

**US-004 — Consultar las próximas llegadas a una estación** (responsable: Íñigo Cueto Hernández)

Estado: completada, con 6 de sus 7 criterios de aceptación cumplidos; el criterio 5 se cumple parcialmente por una limitación de los datos (ver *Problemas encontrados*). La implementación se ha desarrollado con ayuda de un asistente de IA (Claude), según lo acordado por el equipo.

- Carga del calendario de servicios (`calendar.txt` y `calendar_dates.txt`) para saber qué trenes circulan cada día.
- Clase `ConsultaLlegadas`, que devuelve los próximos trenes de una estación a partir de una fecha y hora, con su línea y su destino, e indica si el tren termina en esa estación. También lista las líneas que paran en la estación ese día y sus sentidos.
- Clase `BuscadorEstaciones`, que busca estaciones por ID o por nombre (sin distinguir mayúsculas ni tildes) y se puede reutilizar en US-001.
- Nuevo comando de terminal `llegadas <estación> [línea] [HH:MM] [dd/mm]`, por ejemplo `llegadas atocha`, `llegadas sol c3 08:00` o `llegadas chamartin c4 07:00 10/10`. Indica que los horarios son planificados y el periodo de validez de los datos.
- Verificación de los resultados con los datos reales de Renfe (ver *Decisiones técnicas*).

| Criterio de US-004 | Estado |
|---|---|
| 1. Seleccionar una estación o parada | Cumplido (por nombre, fragmento o ID; avisa si es ambiguo) |
| 2. Mostrar los servicios que pasan por ella | Cumplido (líneas del día y sus sentidos) |
| 3. Hora prevista de llegada | Cumplido |
| 4. Línea y sentido | Cumplido (el sentido se expresa como estación de destino) |
| 5. Fecha y hora de actualización | Parcial (periodo de validez y fecha de los archivos; el feed no incluye fecha de publicación) |
| 6. Distinguir horarios planificados de tiempo real | Cumplido (aviso explícito en cada consulta) |
| 7. Informar si no hay información | Cumplido (estación inexistente, fecha sin datos, sin trenes o sin datos cargados) |

Fuera de alcance en este sprint: retrasos y cancelaciones en tiempo real, y estaciones de Metro.

### Sprint 3 (20/10/2026 – 03/11/2026)

Objetivo: pasar de la terminal a una aplicación web. Resultado: cumplido. La web funciona en http://localhost:8080/ sobre un backend Spring Boot. Compromiso: 44 puntos.

| Historia | Estado al cierre |
|---|---|
| US-019 Pantalla principal estructurada | Terminada en el alcance del sprint |
| US-020 Buscar estaciones | Terminada en el alcance del sprint (solo Cercanías) |
| US-021 Configurar y lanzar una búsqueda de ruta | En curso |
| US-022 Resultados de ruta comprensibles | En curso |
| US-025 Detalle de una estación y próximas llegadas | En curso |
| US-023 Mapa interactivo | En curso |
| US-002 Comparar rutas (criterio de orden) | Criterio 5 terminado; sigue en curso |
| US-003 Datos externos (cargador y horarios) | Criterio 4 terminado y horarios actualizados; sigue en curso |

- Backend Spring Boot con API REST y Swagger UI: estaciones, llegadas, rutas y estaciones por línea (Íñigo y Sergio).
- Primera web: pestañas, formulario y resultados de rutas, llegadas y directorio de estaciones (Diego); mapa de líneas (Sergio, Íñigo).
- Cargador GTFS más robusto y 41 pruebas JUnit en el backend (Pedro).
- Reorganización del repositorio, Git LFS y paso de la documentación a la wiki (Rodrigo y Pit); épica EP-10 y prioridad y tamaño de todas las historias (Sergio); plan de gestión de riesgos (Íñigo).

### Sprint 4 (03/11/2026 – 17/11/2026)

Objetivo: integrar la fuente oficial de Renfe, completar el mapa, preparar el tiempo real y permitir que los viajeros se registren. Compromiso: 42 puntos. Resultado: cumplido parcialmente en el alcance revisado.

| Historia / trabajo | Estado al cierre |
|---|---|
| T-API / US-003 Integrar datos de servicios externos | Terminada en el alcance del sprint |
| US-023 Mapa interactivo | Terminada en el alcance del sprint |
| US-024 Trenes en tiempo real sobre el mapa | Retirada del sprint |
| US-013 Registrarse e iniciar sesión | Terminada en el alcance del sprint |

- Cliente GTFS-RT de Renfe para posiciones, retrasos y avisos, con límites de espera, validación de posiciones y pruebas con respuestas simuladas (Sergio, Íñigo y Pit).
- Mapa con zoom, desplazamiento, búsqueda, selección de estaciones, filtros y mejoras de accesibilidad (Íñigo y Pit).
- Cuentas de viajero: registro, inicio y cierre de sesión, roles, perfil, favoritos y rutas guardadas (Diego).
- Uso de un tablero Kanban en GitHub Projects y reuniones diarias.

### Sprint 5 (17/11/2026 – 01/12/2026, en curso)

Objetivo: gestión y personalización de cuentas (EP-08), incidencias y análisis de movilidad (EP-05). El planning propone US-014, US-015, US-016, US-017, US-031 y US-008 (o US-007), con la selección final en el Kanban.

Trabajo visible hasta el 29/11/2026:

- Pruebas automáticas de autenticación, gestión de usuarios, preferencias y mapa de trenes (Diego).
- Revisión del código de cuentas de usuario, US-013 (Íñigo).
- US-017: detección de incidencias por retrasos, avisos oficiales de Renfe registrados como incidencias por línea y revisión de casos límite (Pit e Íñigo).
- Declaración de incidencias por los viajeros con nivel de confianza, presentada como propuesta pendiente de aceptación del equipo (Pit).
- US-031: consulta pública de incidencias por línea en la API (Pit). La web todavía no la muestra.
- Cambio de licencia a Apache 2.0 y actas de revisión de los grupos Apuestas y Taller (Sergio).
- Sustitución de los diagramas UML antiguos por uno nuevo (Rodrigo).

Sin trabajo visible en el repositorio todavía: US-016 y la historia de análisis de movilidad (US-008 o US-007).




## 2. Decisiones Técnicas

Explicación de por qué se han tomado ciertas decisiones (por ejemplo, justificar la elección del formato de los datos o de las estructuras de datos utilizadas para almacenar las estaciones).

**Datos: GTFS de Renfe (Sprints 1 y 2)**

- Se usa el GTFS oficial de Renfe Cercanías porque es un formato estándar con estaciones, líneas, viajes, horarios y calendarios, y permite calcular rutas con trenes reales en lugar de tiempos medios.
- Los datos se guardan con Git LFS (desde el 18/10) porque `stop_times.txt` ocupa cientos de MB.

**US-004 (Sprint 2)**

- **Uso del calendario GTFS.** Los horarios de Renfe cubren un mes completo, así que `stop_times.txt` mezcla los trenes de todos los días. Cada viaje tiene un `service_id`, y `calendar.txt` indica qué días circula. Sin cargarlo, una consulta en domingo mostraría también los trenes de los días laborables. Se ha creado la clase `ServicioCalendario`, que aplica primero las excepciones de `calendar_dates.txt` (por ejemplo, un festivo), después el rango de fechas y por último el día de la semana, que es el orden que marca el estándar GTFS.
- **Horas posteriores a las 24:00.** En GTFS, un tren del lunes que pasa a las 00:05 del martes figura como `24:05:00` con el calendario del lunes. Por eso, una consulta en la fecha D revisa los días de servicio D−1, D y D+1, y cada hora se convierte a fecha y hora reales (inicio del día de servicio más los segundos indicados). Así aparecen los trenes que cruzan la medianoche, y se pueden mostrar trenes del día siguiente cuando ya no quedan más ese día.
- **Sentido de circulación.** El campo `trip_headsign` viene vacío en el GTFS de Renfe, así que el sentido se calcula como la última parada del viaje (la de mayor `stop_sequence`). Se guarda en caché por viaje para no recalcularlo.
- **Filtro por línea.** `C4` incluye los ramales `C4a` y `C4b`, pero `C1` no incluye `C10`: solo se acepta un prefijo si lo que sigue es una letra.
- **Lectura del calendario por cabecera.** A diferencia del resto del cargador, las columnas de `calendar.txt` y `calendar_dates.txt` se localizan por el nombre de la cabecera y no por su posición, para no depender del orden de columnas de cada fuente.
- **Búsqueda de estaciones reutilizable.** La búsqueda por nombre estaba dentro de `Main`. Se ha extraído a `BuscadorEstaciones` para usarla en US-004 y en US-001, sin modificar la búsqueda original para no interferir con el trabajo de otros miembros.
- **Verificación.** Los resultados de Atocha y las líneas que paran en ella se contrastaron con un cálculo independiente hecho directamente sobre los archivos GTFS originales. Además, se revisaron consultas en Sol, Chamartín, Parla (estación terminal) y Villaverde Alto (trenes que cruzan la medianoche). De momento no hay pruebas automáticas (JUnit); quedan pendientes para un próximo sprint.

**Paso a la web (Sprint 3)**

- **Spring Boot con API REST.** La lógica existente se expone mediante una API para que la web sea solo la interfaz. Swagger UI permite probar la API sin la web.
- **La red se carga una sola vez al arrancar**, para no leer los archivos GTFS en cada consulta.
- **Cargador GTFS robusto:** lectura en UTF-8, campos entre comillas y columnas localizadas por la cabecera, para no depender del orden de columnas de cada fuente.
- **Cambio de línea en Chamartín:** un tren que cambia de nombre de línea sin que el viajero se baje no se cuenta como transbordo.

**Tiempo real y cuentas (Sprint 4)**

- **GTFS-RT de Renfe** como fuente oficial de posiciones, retrasos y avisos. Si la fuente no responde, se usan los horarios planificados del GTFS y no se simulan posiciones.
- **Pruebas con respuestas simuladas**, para que las pruebas automáticas no dependan de Internet.
- **Persistencia con JPA y H2** para usuarios, favoritos y rutas guardadas.
- **Contraseñas con BCrypt**, nunca en texto claro. El registro público solo crea viajeros; las cuentas de gestor y analista son controladas.
- **Consultas públicas:** rutas, estaciones y llegadas siguen disponibles sin iniciar sesión.

**Incidencias (Sprint 5)**

- **Incidencia por retraso** cuando al menos 3 trenes de una línea acumulan 10 minutos o más de retraso (criterio 2 de US-017).
- **Avisos oficiales:** cada aviso de Renfe se guarda como una incidencia por línea afectada, no se duplica si sigue en el feed y se cierra cuando desaparece. Si falla la descarga de alertas no se cierra nada, para no confundir un fallo de la API con el fin de un aviso.
- **Declaraciones de viajeros:** el nivel de confianza sube con el número de viajeros distintos que declaran lo mismo (1 baja, 2 media, 3 o más alta).
- **Consulta de incidencias por línea:** muestra las activas y las finalizadas en las últimas 24 horas, para distinguirlas (criterio 4 de US-031).




## 3. Problemas Encontrados y Soluciones

Documentación de los errores técnicos que han surgido y cómo los ha resuelto el equipo.

**US-004 (Sprint 2)**

- **No hay fecha oficial de publicación de los datos.** El GTFS de Renfe no incluye `feed_info.txt`, así que no se puede mostrar cuándo se publicaron los horarios (criterio 5). Como aproximación se muestran el periodo de validez del calendario y la fecha del archivo `stop_times.txt`, aunque esta última cambia si se copia el archivo.
- **Validez limitada de los horarios.** El GTFS descargado solo cubre del 06/10/2026 al 04/11/2026. Si se consulta una fecha fuera de ese periodo, la aplicación lo indica y recomienda descargar datos nuevos. Habrá que actualizar los datos antes de que caduquen.
- **Formatos GTFS distintos.** El GTFS del Consorcio que había en `data/` tiene otro orden de columnas que el de Renfe, y el cargador actual (que usa posiciones fijas) no lo interpreta bien. Por eso las partes nuevas leen las columnas por la cabecera.
- **Carpeta `src/Java/data` ausente al clonar.** El `.classpath` del proyecto la declara como carpeta de código, pero `.gitignore` también ignora su `.gitkeep`, así que no existe tras clonar y Eclipse da un error de compilación. Solución provisional: crearla a mano. Además, `Main` busca ahora los datos también en `data/horarios_cercanias/`, para no tener que duplicarlos.

**Sprint 2**

- **Rutas con varios transbordos.** El primer buscador no encontraba rutas con dos o más transbordos (por ejemplo, Puerto de Navacerrada → Humanes). Se corrigió el mismo día (07/10).
- **Trabajo duplicado.** El 07/10 dos personas reescribieron a la vez el buscador de rutas; una de las versiones se descartó.
- **Entorno Eclipse.** Errores con el `.classpath` y la carpeta `data/`, y necesidad de hacer Refresh tras cada pull. Las pruebas JUnit se quitaron por estos problemas. Se documentó en el README.
- **Límite de Git LFS:** 1 GB de descarga al mes, unas dos descargas completas de los horarios.

**Sprint 3**

- **Caducidad de los horarios.** Los datos del sprint 2 terminaban el 04/11 y se sustituyeron a tiempo por otros válidos hasta el 21/11/2026.
- **Información sensible en el repositorio.** Se subió la carpeta `.metadata` de Eclipse. Se eliminó del historial y se añadió al `.gitignore`.
- **Merge roto el 02/11.** Un pull desde una copia antigua dejó `index.html` con un conflicto sin resolver; la rama principal se restauró ese mismo día.
- **Código duplicado** en `files/Java` y `files/backendAPI`. Se resolvió el 09/11 retirando la versión de terminal y dejando los datos solo en el backend.
- **Llegadas presentadas como «en tiempo real»** cuando eran horarios planificados.

**Sprint 4**

- **Alcance excesivo.** Los 42 puntos resultaron demasiados; US-024 se retiró porque dependía a la vez de la fuente, del modelo de datos y del mapa.
- **Errores de compilación del backend**, corregidos el 15/11 junto con la prueba de integración de llegadas.
- **Formatos de datos compartidos.** Algunos cambios se integraron tarde y causaron conflictos; hay que acordar antes los DTOs y endpoints.
- **Autenticación inicial.** Funciona, pero necesita revisión de seguridad, pruebas y sustituir las credenciales de demostración.

**Sprint 5 (hasta el 29/11)**

- **Los horarios GTFS del repositorio caducaron el 21/11/2026** (último día de `calendar.txt`). Están pendientes de actualizar.
- **Documentación de los sprints.** Las actas de los grupos Apuestas y Taller pidieron corregir documentos de sprint, riesgos, diario y memoria; se aplicaron correcciones el 26 y 27/11.




## 4. Retrospectiva

* Qué ha funcionado bien en el trabajo en equipo.
  - Avance rápido: en cinco sprints se pasó de una propuesta a una web con rutas, llegadas, mapa, tiempo real, cuentas e incidencias.
  - Comprobación de resultados con los datos reales de Renfe y recuperación de las pruebas automáticas desde el Sprint 3.
  - Decisiones realistas de alcance, como retirar US-024 en el Sprint 4 en lugar de presentarla incompleta.
  - Mejor comunicación y uso del Kanban y de reuniones diarias desde el Sprint 4.

* Qué ha fallado en la coordinación.
  - Plannings sin responsables ni criterios de cierre en los Sprints 1 y 2, y trabajo fuera del sprint backlog.
  - Trabajo concentrado en pocos días y trabajo duplicado.
  - Todos trabajando sobre `main` a la vez, lo que provocó conflictos y un merge roto.
  - Mensajes de commit que no explican el cambio ni la historia.
  - Uso excesivo de IA en algunos casos, que dificulta que todo el equipo entienda el código.
  - Gestión de riesgos poco regular.

* Acciones de mejora para el siguiente sprint.
  - Mantener el Kanban actualizado y revisar las historias antes de empezar a programar.
  - Dividir las historias grandes en entregas pequeñas y verificables.
  - Escribir las pruebas junto con cada funcionalidad.
  - Revisar y comentar el código asistido por IA antes de integrarlo.
  - Revisar los riesgos en cada reunión y acordar los contratos de datos antes de programar.
  - Actualizar los horarios GTFS antes de que caduquen.
