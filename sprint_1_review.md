# Sprint Review - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

*Fecha de la review:* 18/10/2026 ([presentación](diapositivas_2))

## Objetivo del sprint y resultado

*Objetivo:* establecer la estructura base del proyecto, configurar el entorno de desarrollo y lograr procesar el archivo de datos de estaciones para mostrar su contenido por terminal.

*Resultado: cumplido y superado.* La aplicación carga el GTFS de Renfe (estaciones, líneas, viajes, horarios y calendario) y lo consulta por terminal. Además permite consultar las próximas llegadas a una estación y buscar y comparar rutas con trenes reales a partir de una hora.

## Historias de usuario

El porcentaje es la parte de los criterios de aceptación cumplidos (un criterio parcial cuenta ½).

| Historia | Planificada | Estado | Hecho | Responsable |
|---|---|---|---|---|
| US-001 Encontrar una ruta entre dos ubicaciones (fase inicial: identificar estaciones) | Sí | Fase inicial terminada | 55 % de la historia completa | Diego, Sergio |
| US-003 Obtener datos de servicios externos | Sí | No terminada | 50 % | Sergio |
| US-004 Consultar las próximas llegadas a una estación | No (añadida en la planificación) | Terminada salvo el criterio 5 | 90 % | Íñigo |
| US-002 Comparar rutas alternativas | No | En curso | 60 % | Diego, Sergio, Íñigo |
| US-010 Calcular rutas según los horarios (técnica) | No | En curso | 55 % | Sergio, Íñigo |
| US-011 Planificar un viaje a una hora determinada | No | En curso | 55 % | Sergio, Íñigo |

*Qué falta en las historias empezadas:*

- *US-001:* origen y destino como ubicaciones cualesquiera (2), estaciones cercanas a esas ubicaciones (3) y tramos a pie hasta ellas (5).
- *US-003:* solo hay una fuente, el GTFS de Renfe descargado a mano (1). Falta documentar qué da cada fuente (2), que el cargador no se caiga con datos mal formados (4) y seguir con datos locales si una fuente falla (7).
- *US-004:* fecha de actualización de los datos (5). El GTFS de Renfe no trae fecha de publicación, así que se muestra el periodo de validez.
- *US-002:* indicar la ventaja de cada alternativa (1), tener en cuenta incidencias (4), que el usuario elija el criterio de orden (5) y avisar de qué es estimado (6).
- *US-010:* tiempo mínimo de transbordo configurable (3), otras fuentes como Metro o EMT (4) y pruebas con 5 trayectos comprobados con los horarios oficiales (6).
- *US-011:* elegir la fecha y el modo «llegar antes de» (1, 4), mostrar las esperas en cada transbordo (5) y avisar de que son horarios planificados (7).

## Incremento: qué se puede ver funcionando

La aplicación se ejecuta por terminal (Main). Consultas para la demo:

| Comando | Qué enseña |
|---|---|
| estaciones, linea C3 | Datos del GTFS cargados: estaciones con sus líneas y recorrido de una línea en orden |
| llegadas atocha | Próximos trenes de una estación con línea y destino, solo los que circulan ese día (US-004) |
| llegadas sol c3 08:00 | Filtro por línea y hora |
| comparar → Atocha → Chamartín, 08:00 | Varias rutas con trenes reales, ordenadas por hora de llegada (US-002, US-010, US-011) |
| comparar → Puerto de Navacerrada → Humanes | Ruta con 3 transbordos (C9 › C8b › C3 › C5) |
| comparar → Aranjuez → Alcalá de Henares, 23:40 | Aviso de que de noche no hay conexión y primer viaje de la mañana siguiente |

*Comprobaciones hechas:*

- Las llegadas de Atocha se contrastaron con un cálculo independiente sobre los archivos GTFS originales.
- El buscador de rutas se probó con las 8.930 combinaciones de estaciones: todas tienen ruta.
- La asignación de trenes reales se comprobó por fuerza bruta en 1.485 consultas aleatorias de días y horas distintos.
- No hay pruebas automáticas (JUnit) en el repositorio.

## Datos del sprint

- 23 commits en el repositorio actual durante el sprint: Sergio 10, Íñigo 7, Diego 5, Rodrigo 1. El historial anterior al 06/10 está en el repositorio anterior y no aparece aquí.
- Todo el trabajo se concentró en tres días (6, 7 y 9 de octubre). No hubo ningún commit del 10 al 17 de octubre.
- Después del sprint (18/10), Rodrigo y Pedro reorganizaron el repositorio, pasaron la documentación a la wiki y subieron los datos con Git LFS.

## Problemas e impedimentos

- *Los horarios caducan el 04/11/2026.* El GTFS descargado solo cubre del 06/10 al 04/11, y la C9 no tiene trenes en los datos a partir del 1/11. Hay que descargar datos nuevos antes de esa fecha.
- *Límite de Git LFS:* 1 GB de descarga al mes. Con un archivo de unos 400 MB, da para unas dos clonaciones al mes.
- *Configuración de Eclipse:* hubo problemas con el .classpath, la carpeta data/ y la necesidad de hacer Refresh tras cada pull. Quedan documentados en el README.
- *Sin pruebas automáticas:* se añadieron pruebas JUnit para US-004, pero se quitaron porque daban problemas en Eclipse.

## Feedback recibido en la review

[Completar con los comentarios del profesor y del equipo en la review del 18/10.]

## Cambios en el product backlog y propuesta para el sprint 3

La presentación de la review proponía US-004 para el sprint 3. Ya está terminada en este sprint, así que no hace falta incluirla. Propuesta:

1. *US-003 — Fuentes externas.* Es la historia comprometida que quedó a medias, y de ella dependen US-012 (tiempo real) y US-017 (incidencias). Incluye actualizar los horarios antes del 04/11.
2. *US-010 y US-011 — Planificación a una hora.* Pruebas con horarios oficiales, transbordo configurable, elegir la fecha y el modo «llegar antes de».
3. *US-001 — Ubicaciones arbitrarias.* Origen y destino fuera de las estaciones, y tramos a pie.
4. *US-002 — Comparar rutas.* Etiquetas de ventaja y elección del criterio de orden.

Cada historia del sprint 3 debería tener responsable desde la planificación (ver la retrospectiva).