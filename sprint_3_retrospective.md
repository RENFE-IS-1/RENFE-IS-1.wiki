# Sprint Retrospective - Sprint 3

*Fechas del sprint:* 20/10/2026 – 03/11/2026

## Qué ha funcionado bien

- *Se dio el salto a la web.* En dos semanas la aplicación pasó de la terminal a una web con API REST, búsqueda de rutas, llegadas, directorio de estaciones y mapa de líneas.
- *Se recuperaron las pruebas automáticas.* En el sprint 2 se quitaron por problemas con Eclipse. Ahora hay 41 pruebas JUnit en el backend y está documentado cómo ejecutarlas.
- *Los horarios se actualizaron antes de caducar.* Los datos del sprint 2 terminaban el 04/11. Se sustituyeron a tiempo por unos que llegan al 21/11.
- *Todo el equipo aportó.* Hubo trabajo de todos los miembros en código, pruebas, repositorio y documentación.
- *La documentación está más ordenada.* La wiki tiene páginas para cada sprint, diario de trabajo, prioridad y tamaño de las historias, plan de gestión de riesgos y página de pruebas.
- *Los problemas graves se resolvieron rápido.* La carpeta de configuración subida por error se eliminó del historial y se añadió al `.gitignore`. La web rota por el merge del 02/11 se restauró el mismo día.

## Qué ha fallado

- *Faltó coordinación al trabajar todos sobre `main`.*
  - Se reescribió el historial sin que todos actualizaran su copia.
  - Un `pull` desde una copia antigua acabó en un merge con conflictos sin resolver que rompió la web.
  - Varias personas cambiaron los mismos archivos (la API e `index.html`) en pocos días, sin un reparto claro de quién tocaba qué.
- *Se subió información sensible a un repositorio público.* La carpeta `.metadata` de Eclipse incluía datos del navegador interno.
- *El trabajo volvió a concentrarse en pocos días.* La mayoría de los commits son del 22 al 25/10 y del 31/10 al 01/11, y del 26 al 30/10 no hubo ninguno.
- *El código sigue duplicado.* Las clases están en `files/Java` y en `files/backendAPI`, y ya no coinciden.
- *Los mensajes de commit no explican los cambios.* Mensajes como «Cambios», «mas tests» o «c» no dicen qué se ha hecho ni a qué historia pertenece.
- *La web muestra información incorrecta.* El panel de llegadas se presenta «en tiempo real», pero son horarios planificados. Nadie lo revisó antes de subirlo.

## Actualización de riesgos

El RSGR disponible al cierre del sprint es la versión 1.1, fechada el 02/11/2026. En ella se documenta que las pruebas JUnit incorporadas entre el 31/10 y el 01/11 permitieron bajar R06 de alto a medio, y que la planificación temporal se trasladó al Sprint 4. El mismo registro recoge problemas ya observados de integración y código duplicado, además de los riesgos de caducidad de horarios y disponibilidad de datos en tiempo real. Esta sección refleja el registro fechado, sin asignar valoraciones retrospectivas nuevas.