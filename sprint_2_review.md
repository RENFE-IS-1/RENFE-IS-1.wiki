# Sprint Review - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

*Fecha de la review:* 18/10/2026 ([presentación](diapositivas_2))

## Objetivo del sprint y resultado

*Objetivo:* establecer la estructura base del proyecto, configurar el entorno de desarrollo y lograr procesar el archivo de datos de estaciones para mostrar su contenido por terminal.

*Resultado: cumplido y superado.* La aplicación carga el conjunto de datos de Renfe (GTFS: estaciones, líneas, viajes, horarios y calendario) y lo consulta por terminal. Además permite consultar las próximas llegadas a una estación y buscar y comparar rutas con trenes reales a partir de una hora.

## Historias de usuario

El porcentaje es la parte de los criterios de aceptación cumplidos (un criterio parcial cuenta ½).

| Historia | Estado | Hecho |
|---|---|---|
| US-001 Encontrar una ruta entre dos ubicaciones (fase inicial: identificar estaciones) | Fase inicial terminada | 55 % |
| US-003 Obtener datos de servicios externos | No terminada | 50 % |
| US-004 Consultar las próximas llegadas a una estación | Terminada salvo el criterio 5 | 90 % |
| US-002 Comparar rutas alternativas | En curso | 60 % |
| US-010 Calcular rutas según los horarios (técnica) | En curso | 55 % |
| US-011 Planificar un viaje a una hora determinada | En curso | 55 % |

*Qué falta en las historias empezadas:*

- *US-001:* origen y destino como ubicaciones cualesquiera (2), estaciones cercanas a esas ubicaciones (3) y tramos a pie hasta ellas (5).
- *US-003:* solo hay una fuente, el GTFS de Renfe descargado a mano (1). Falta documentar qué da cada fuente (2), que el lector de horarios no se caiga con datos mal formados (4) y seguir con datos locales si una fuente falla (7).
- *US-004:* fecha de actualización de los datos (5). El archivo GTFS de Renfe no trae fecha de publicación, así que se muestra el periodo de validez.
- *US-002:* indicar la ventaja de cada alternativa (1), tener en cuenta incidencias (4), que el usuario elija el criterio de orden (5) y avisar de qué es estimado (6).
- *US-010:* tiempo mínimo de transbordo configurable (3), otras fuentes como Metro o EMT (4) y pruebas con 5 trayectos comprobados con los horarios oficiales (6).
- *US-011:* elegir la fecha y el modo «llegar antes de» (1, 4), mostrar las esperas en cada transbordo (5) y avisar de que son horarios planificados (7).

## Problemas e impedimentos

- *Los horarios caducan el 04/11/2026.* El GTFS descargado solo cubre del 06/10 al 04/11, y la C9 no tiene trenes en los datos a partir del 1/11. Hay que descargar datos nuevos antes de esa fecha.
- *Límite para descargar archivos grandes (Git LFS):* 1 GB al mes. Con un archivo de unos 400 MB, da para unas dos descargas completas al mes.
- *Configuración de Eclipse:* hubo problemas con el archivo `.classpath` (configuración del proyecto), la carpeta `data/` y la necesidad de actualizar el proyecto (Refresh) tras cada descarga de cambios (pull). Quedan documentados en el README.
- *Sin pruebas automáticas estables:* se añadieron pruebas con JUnit para US-004, pero se quitaron porque daban problemas en Eclipse.

## Feedback recibido en la review

[Completar con los comentarios del profesor y del equipo en la review del 18/10.]
