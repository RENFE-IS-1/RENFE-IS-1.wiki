# Sprint Review - Sprint 3

*Fechas del sprint:* 20/10/2026 – 03/11/2026

*Fecha de la review:* 03/11/2026 ([presentación](diapositivas_3))

## Objetivo del sprint y resultado

*Objetivo:* pasar de la aplicación de terminal a una aplicación web. Para ello, exponer la lógica existente (rutas, llegadas, estaciones) mediante una API REST y construir un primer frontend que permita buscar rutas, consultar llegadas, buscar estaciones y explorar la red de líneas. Al mismo tiempo, ordenar el repositorio y la documentación, mantener los horarios actualizados y empezar las pruebas automáticas.

*Resultado: cumplido.* La aplicación funciona en el navegador (http://localhost:8080/) con un backend Spring Boot que sirve la API REST y la web. Desde la web se pueden:
- buscar rutas entre dos estaciones y ordenarlas por tiempo, precio o transbordos;
- consultar las próximas llegadas a una estación;
- buscar estaciones por nombre;
- ver el mapa de líneas de Cercanías con el recorrido de cada línea.

La API se puede probar con Swagger UI (`/swagger-ui.html`). El backend tiene 41 pruebas JUnit, y los horarios están actualizados hasta el 21/11/2026.

## Historias de usuario

| Historia | Estado |
|---|---|
| US-019 Acceder a una pantalla principal estructurada | Terminada en el alcance del sprint |
| US-020 Buscar estaciones, paradas y ubicaciones | Terminada en el alcance del sprint (solo estaciones de Cercanías) |
| US-021 Configurar y lanzar una búsqueda de ruta | En curso |
| US-022 Consultar los resultados de una ruta de forma comprensible | En curso |
| US-025 Consultar el detalle de una estación y sus próximas llegadas | En curso |
| US-023 Explorar la red de transporte en un mapa interactivo | En curso |
| US-002 Comparar rutas alternativas (continuación: criterio de orden) | Criterio 5 terminado; la historia sigue en curso |
| US-003 Obtener datos de servicios externos (continuación: datos y cargador) | Criterio 4 terminado y horarios actualizados; la historia sigue en curso |

Además del trabajo en las historias, se hicieron estas tareas técnicas:

- **Backend Spring Boot con API REST y Swagger UI:** endpoints de estaciones, próximas llegadas, rutas y estaciones por línea.
- **Pruebas JUnit:** cargador GTFS, búsqueda de estaciones, próximas llegadas, buscador de rutas y pruebas de integración de la API.
- **Repositorio y wiki:**
  - reorganización del repositorio y Git LFS para los horarios;
  - documentación en la wiki: diario de trabajo, prioridad y tamaño de las historias, plan de gestión de riesgos y página de pruebas.

*Qué falta en las historias empezadas:*

- *US-019:* revisar que la distribución se adapta bien a móvil y tableta (6).
- *US-020:*
  - buscar direcciones y ubicaciones, no solo estaciones (1);
  - mostrar sugerencias mientras se escribe en los campos de origen y destino (2). Ahora solo aparecen cuando el nombre es ambiguo.
- *US-021:*
  - elegir fecha y hora de salida y el modo «llegar antes de» (2, 3). La API ya acepta la hora de salida, pero la web todavía no la pide;
  - indicar junto a cada campo qué falta o qué hay que corregir (4).
- *US-022:*
  - distinguir la información planificada de la de tiempo real (5);
  - mostrar los tramos a pie (2);
  - explicar el motivo cuando no hay ruta (7).
- *US-025:*
  - indicar que las llegadas son horarios planificados y mostrar la hora de actualización (3, 4). La web titula ahora el panel «en tiempo real», y no es correcto;
  - acceder al mapa o a una búsqueda de ruta desde la estación (6).
- *US-023:*
  - controles de zoom y desplazamiento (2);
  - buscar una estación desde el mapa (4);
  - filtros de líneas (5);
  - que C8a y C8b se puedan seleccionar también desde el mapa general.
- *US-002:* indicar la ventaja de cada alternativa (1), tener en cuenta incidencias (4) y avisar de qué es estimado (6).
- *US-003:*
  - conectar fuentes en tiempo real (1);
  - documentar qué da cada fuente (2);
  - registrar la fecha de actualización (5);
  - seguir con datos locales si una fuente falla (7).

## Problemas e impedimentos

- *Los horarios caducan el 21/11/2026.* Los datos actuales cubren del 23/10 al 21/11. Hay que descargar los nuevos antes del 14/11.
- *Límite de Git LFS:* cada actualización de `stop_times.txt` (unos 270 MB) la descarga cada miembro del equipo, y la cuota de descarga es mensual.
- *Integración en `main`:*
  - El 25/10 se reescribió el historial para eliminar una carpeta de configuración subida por error.
  - El 02/11, un `pull` desde una copia antigua mezcló los dos historiales y dejó `index.html` con un conflicto sin resolver. La web dejó de funcionar hasta que se restauró `main` ese mismo día.
- *Código duplicado:* las clases del programa están copiadas en `files/Java` y en `files/backendAPI`, y los cambios de este sprint solo se han hecho en el backend.
- *Tiempo real:* todavía no hay ninguna fuente en tiempo real conectada. Es necesaria para US-012 y US-024.
- *Entorno:* para las pruebas hace falta JDK 17 y Maven en Eclipse. Está documentado en el README.

## Feedback recibido en la review

[Completar con los comentarios del profesor y del equipo en la review del 03/11.]