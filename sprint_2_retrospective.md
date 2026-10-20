# Sprint Retrospective - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

## Qué ha funcionado bien

- *Se superó el objetivo del sprint.* Se pedía leer los datos de estaciones y mostrarlos por terminal. Al final del sprint hay consultas de llegadas y un buscador de rutas con trenes reales.
- *Los errores se detectaron y corrigieron rápido.* El primer buscador no encontraba rutas con dos o más transbordos (por ejemplo, Puerto de Navacerrada → Humanes). Se detectó y se corrigió el mismo día (07/10).
- *Se comprobaron los resultados con los datos reales.* Las llegadas y las rutas se contrastaron con cálculos independientes sobre los archivos GTFS, no solo a ojo.
- *Se documentó lo hecho.* Hay apartado en la memoria para US-004, README con los pasos de instalación y, desde el 18/10, la wiki y los datos en el repositorio con Git LFS.

## Qué ha fallado

- *No se planteo bien la división de trabajo.*
- *No se respetó el sprint backlog.* El sprint comprometía US-001 (fase inicial) y US-003. Se trabajó además en US-002, US-004, US-010 y US-011, mientras US-003 quedó al 50 %. El ritmo de avance no es sostenible: a dos meses del final, buena parte de las historias ya está empezada.
- *La planificación no asignaba responsables.* La página de planificación lista tareas genéricas (estructura de carpetas, README, lectura del archivo) sin decir quién hace qué ni a qué historia pertenecen.
- *El trabajo se concentró en tres días.* Todos los commits del sprint son del 6, 7 y 9 de octubre. Del 10 al 17 no hubo ninguno.
- *Hubo trabajo duplicado.* El 07/10, dos personas reescribieron a la vez el buscador de rutas (ServicioBuscadorRutas) con soluciones distintas, y una de las dos se descartó.
- *Mucho código en poco tiempo, en parte generado con IA.* Se avanzó deprisa, pero eso dificulta que todo el equipo entienda el código y que el trabajo se pueda repartir.
- *El entorno dio problemas.* Hubo errores de Eclipse con el .classpath y la carpeta data/, había que hacer Refresh tras cada pull y al principio los datos no estaban en el repositorio. Las pruebas JUnit se quitaron por estos problemas.
- *La documentación de los sprints está desordenada.* La página sprint_1_planning tiene las fechas de este sprint (el 2) y la página del sprint 2 solo contiene un aviso.

## Acciones de mejora para el sprint 3

| Acción | Cómo sabremos que se cumple | Responsable |
|---|---|---|
| En la planificación, cada historia y cada tarea tiene un responsable, y todos tienen al menos una tarea | La página de planificación del sprint 3 tiene una tabla historia · tarea · responsable | [a acordar] |
| Trabajar solo en las historias del sprint. Si se terminan antes, se acuerda en el grupo qué añadir | Al cerrar el sprint, todo lo hecho pertenece a historias del sprint backlog o se acordó en el grupo | Todo el equipo |
| Una reunión breve cada semana y un único canal para avisar de bloqueos | Al menos una reunión por semana, con un resumen de lo acordado en la wiki | [a acordar] |
| Avisar antes de modificar código de otro y trabajar en ramas con pull request revisado por otro miembro | Cada cambio en main llega por un pull request revisado | Todo el equipo |
| Quien sube código generado con ayuda de IA lo explica al resto (en el pull request o en la reunión semanal) | Cualquiera del equipo puede explicar qué hace cada parte en la review | Autor de cada cambio |
| Repartir el trabajo a lo largo del sprint, no en pocos días | Commits en cada semana del sprint, de todos los miembros | Todo el equipo |
| Recuperar las pruebas automáticas, empezando por los 5 trayectos de US-010 comprobados con los horarios oficiales | Las pruebas se ejecutan en Eclipse sin errores | [a acordar] |
| Descargar horarios nuevos antes del 04/11 y documentar el límite de Git LFS | La aplicación funciona con fechas posteriores al 04/11 | [a acordar] |
| Ordenar las páginas de los sprints en la wiki (numeración y contenido de cada una) | Cada sprint tiene su página de planificación, review y retrospectiva | [a acordar] |