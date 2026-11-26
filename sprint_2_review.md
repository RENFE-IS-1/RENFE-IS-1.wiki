# Sprint Review - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

*Fecha de la review:* 18/10/2026 ([presentación de Sprint 2](diapositivas_2))

## Objetivo del sprint y resultado

*Objetivo:* preparar la estructura y el entorno del proyecto, leer los datos de estaciones y mostrarlos desde la terminal.

*Resultado:* el objetivo técnico inicial se alcanzó y el equipo amplió el producto con consultas de llegadas y búsqueda de rutas con horarios reales. Sin embargo, las dos historias seleccionadas no quedaron cerradas: **US-003 alcanzó el 50 %** y **US-001 el 55 %** según los criterios contabilizados en la review.

## Trabajo realizado según el diario y los commits

- **04/10 — Sergio:** el diario registra la integración de datos de horarios de Cercanías y un ajuste del `.gitignore` en el repositorio anterior.
- **06/10 — Sergio, Íñigo y Diego:** se creó la base del proyecto en el repositorio actual; se incorporaron la lectura de datos y los calendarios de servicio, la consulta de próximas llegadas y la estructura inicial para calcular rutas.
- **07/10 — Sergio e Íñigo:** se ampliaron las búsquedas para priorizar rutas, permitir varios transbordos y mostrar alternativas con duraciones reales.
- **09/10 — Sergio e Íñigo:** se añadió la selección de hora y la comparación de rutas con trenes disponibles a partir de esa hora.

La reconstrucción del 04/10 procede del diario, que sitúa ese trabajo en el repositorio anterior. Los cambios del 06, 07 y 09/10 aparecen en el historial del repositorio actual.

## Historias de usuario

El porcentaje indica la proporción de criterios de aceptación cumplidos; un criterio parcial cuenta como medio criterio.

| Historia | Estaba en el alcance inicial | Estado al cierre | Criterios cumplidos |
|---|---|---|---:|
| **US-001** Encontrar una ruta entre dos ubicaciones, fase inicial | Sí | Fase inicial de identificación terminada; la historia continúa | 55 % |
| **US-003** Obtener datos de servicios externos de transporte | Sí | En curso, no terminada | 50 % |
| **US-004** Consultar las próximas llegadas a una estación | No | Terminada salvo el criterio de fecha de publicación de los datos | 90 % |
| **US-002** Comparar rutas alternativas | No | En curso | 60 % |
| **US-010** Calcular rutas según los horarios, historia técnica | No | En curso | 55 % |
| **US-011** Planificar un viaje a una hora determinada | No | En curso | 55 % |

Los criterios que la review original identifica como pendientes son:

- **US-001:** permitir origen y destino en ubicaciones cualesquiera (criterio 2), buscar estaciones cercanas (3) y contemplar tramos a pie (5).
- **US-003:** incorporar más de una fuente (1), documentar qué aporta cada fuente (2), tolerar datos mal formados (4) y continuar con datos locales si falla una fuente (7).
- **US-004:** informar de la fecha de actualización/publicación de los datos (criterio 5); el GTFS disponible no incluye esa fecha y se muestra su periodo de validez.
- **US-002:** explicar la ventaja de cada alternativa (1), considerar incidencias (4), permitir elegir el criterio de orden (5) y marcar las estimaciones (6).
- **US-010:** hacer configurable el tiempo mínimo de transbordo (3), incorporar otras fuentes como Metro o EMT (4) y comprobar cinco trayectos con horarios oficiales (6).
- **US-011:** elegir la fecha y el modo «llegar antes de» (criterios 1 y 4), mostrar las esperas en transbordos (5) e indicar que se trata de horarios planificados (7).

## Problemas e impedimentos

- **Vigencia de los horarios:** los datos usados cubrían del 06/10 al 04/11/2026. La línea C9 no tenía trenes publicados en los datos desde el 01/11.
- **Límite de Git LFS:** el archivo de horarios rondaba los 400 MB frente a una cuota mensual de descarga de 1 GB, lo que limitaba las clonaciones del equipo.
- **Configuración del entorno:** hubo problemas de Eclipse con `.classpath` y la carpeta `data/`; tras algunos `pull` era necesario actualizar el proyecto desde el IDE.
- **Pruebas:** se añadieron pruebas JUnit para la consulta de llegadas, pero se retiraron por problemas del entorno. Al cierre no había una batería de pruebas automáticas estable.

## Observaciones y propuestas presentadas en la review

La presentación de SR2 recoge propuestas del equipo, no comentarios externos identificados:

- Mantener una reunión breve semanal y un canal único para comunicar bloqueos.
- Repartir historias y responsables desde la planificación, procurando equilibrar la carga. La presentación señala que dos personas se quedaron principalmente con la reorganización del proyecto y la preparación de las diapositivas.
- Actualizar la página del sprint conforme se cierren tareas y usar mensajes de commit que expliquen el cambio.

La presentación también planteó como propuesta para Sprint 3 completar US-010 y US-011, continuar con US-003 y US-004 y mejorar el proceso de trabajo; indicaba que aún debía confirmarlo el equipo.

## Cambios de repositorio posteriores al cierre

La presentación incluye un repositorio más ordenado, ajustes del `.gitignore`, documentación en la wiki y Git LFS. El diario fecha esas tareas el **18/10**, después del cierre del sprint, por lo que se registran como mantenimiento realizado al preparar la review y no como trabajo dentro de las fechas del Sprint 2.

## Trazabilidad

El historial del repositorio actual muestra actividad de código los días 06, 07 y 09/10, y no muestra commits entre el 10 y el 17/10. El diario añade una actividad del 04/10 en el repositorio anterior. Las páginas de planificación, review y retrospectiva se incorporaron a la wiki después del sprint, así que este documento organiza retrospectivamente la evidencia disponible.
