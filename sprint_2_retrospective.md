# Sprint Retrospective - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

## Qué ha funcionado bien

- *Se superó el objetivo del sprint.* Se pedía leer los datos de estaciones y mostrarlos por terminal. Al final del sprint hay consultas de llegadas y un buscador de rutas con trenes reales.
- *Los errores se detectaron y corrigieron rápido.* El primer buscador no encontraba rutas con dos o más transbordos (por ejemplo, Puerto de Navacerrada → Humanes). Se detectó y se corrigió el mismo día (07/10).
- *Se comprobaron los resultados con los datos reales.* Las llegadas y las rutas se contrastaron con cálculos independientes sobre los archivos GTFS, no solo a ojo.
- *Se documentó lo hecho.* README con los pasos de instalación y, desde el 18/10, la wiki y los datos en el repositorio con Git LFS.

## Qué ha fallado

- *No se planteo bien la división de trabajo.*
- *No se respetó el sprint backlog.* El sprint comprometía US-001 (fase inicial) y US-003. Se trabajó además en US-002, US-004, US-010 y US-011, mientras US-003 quedó a medias. El ritmo de avance no es sostenible: a dos meses del final, buena parte de las historias ya está empezada.
- *La planificación no asignaba responsables.* La página de planificación lista tareas genéricas (estructura de carpetas, README, lectura del archivo) sin decir quién hace qué ni a qué historia pertenecen.
- *El trabajo se concentró en tres días.* Todos los commits del sprint son del 6, 7 y 9 de octubre. Del 10 al 17 no hubo ninguno.
- *Hubo trabajo duplicado.* El 07/10, dos personas reescribieron a la vez el buscador de rutas (ServicioBuscadorRutas) con soluciones distintas, y una de las dos se descartó.
- *Mucho código en poco tiempo, en parte generado con IA.* Se avanzó deprisa, pero eso dificulta que todo el equipo entienda el código y que el trabajo se pueda repartir.
- *El entorno dio problemas.* Hubo errores de Eclipse con el .classpath y la carpeta data/, había que hacer Refresh tras cada pull y al principio los datos no estaban en el repositorio. Las pruebas JUnit se quitaron por estos problemas.
- *La documentación de los sprints está desordenada.* La página sprint_1_planning tiene las fechas de este sprint (el 2) y la página del sprint 2 solo contiene un aviso.

## Actualización de riesgos

El RSGR formal disponible, versión 1.1, está fechado el 02/11/2026, después de este sprint. Su análisis posterior relaciona evidencias de Sprint 2 con riesgos de reparto desigual (R03), integración y trabajo duplicado (R04), pruebas insuficientes (R06), alcance excesivo (R07), cuota de Git LFS (R09), problemas del entorno (R10) y comprensión del código (R11). No consta una reevaluación formal de esos riesgos durante el sprint.