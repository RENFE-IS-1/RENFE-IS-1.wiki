# Sprint Retrospective - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

## Qué ha funcionado bien

- Se alcanzó el objetivo técnico básico de leer los datos de estaciones y trabajar con ellos desde la terminal.
- El equipo amplió el resultado con próximas llegadas y búsqueda de rutas, incluidas alternativas y viajes a partir de una hora indicada.
- El problema de rutas con varios transbordos se detectó y se corrigió durante el trabajo del 07/10.
- La retrospectiva y la review registran comprobaciones con los horarios reales, además de las funciones implementadas.

## Qué ha fallado o quedó poco definido

- **Se amplió demasiado el alcance.** El planning seleccionaba US-001 en su fase inicial y US-003, pero también se empezó US-002, US-004, US-010 y US-011. US-003 quedó al 50 %.
- **El reparto no estaba acordado desde el principio.** El planning enumeraba tareas generales sin asignar responsables. La presentación de la review también señaló una carga desigual, con dos personas ocupadas principalmente en reorganizar el proyecto y preparar las diapositivas.
- **La actividad visible se concentró al principio.** El historial del repositorio actual muestra commits los días 06, 07 y 09/10 y ninguno del 10 al 17/10. El diario registra además trabajo de Sergio el 04/10 en el repositorio anterior, por lo que conviene consultar ambos registros para reconstruir el sprint.
- **Hubo solapamiento en el buscador de rutas.** La retrospectiva registra que el 07/10 se trabajó en paralelo sobre el mismo componente con soluciones distintas y se descartó una de ellas.
- **El entorno bloqueó la automatización.** Los problemas de configuración de Eclipse y de la carpeta `data/` llevaron a retirar pruebas JUnit, en vez de dejar una forma estable de ejecutarlas.
- **Comprensión del código.** La retrospectiva original advierte que parte del código se generó con ayuda de IA y que el ritmo de trabajo podía dificultar que todo el equipo lo entendiera y pudiera repartirlo; no detalla qué partes ni cuánto código.
- **La documentación no era fácil de seguir.** El planning de Sprint 2 se guardó con el título “Sprint 1” y las páginas de la review y la retrospectiva se incorporaron a la wiki después del cierre.

## Aprendizajes

1. El sprint backlog debe limitar el trabajo en curso; si aparece una tarea nueva, hay que acordar qué se pospone.
2. Cada historia necesita un responsable y tareas acotadas, además de criterios claros para comprobar su cierre.
3. Antes de cambiar un componente compartido, conviene coordinar quién lo está modificando para evitar soluciones paralelas incompatibles.
4. Los problemas del entorno deben resolverse con una configuración reproducible, no eliminando las pruebas.
5. El diario, la wiki y los mensajes de commit deben mantenerse al día para que el equipo pueda reconstruir avances y bloqueos.

## Acciones para el siguiente sprint

- Seleccionar un alcance realista y revisar el sprint backlog antes de empezar historias adicionales.
- Asignar responsables y equilibrar el trabajo desde la planificación.
- Hacer una reunión breve semanal y acordar un único canal para avisar de bloqueos.
- Coordinar los cambios en archivos compartidos antes de trabajar en paralelo.
- Resolver la configuración del proyecto y mantener pruebas automáticas ejecutables para todo el equipo.
- Actualizar la wiki al cerrar tareas y escribir commits descriptivos.
