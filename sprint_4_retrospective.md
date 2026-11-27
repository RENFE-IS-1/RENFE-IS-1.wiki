# Sprint Retrospective - Sprint 4

*Fechas del sprint:* 03/11/2026 – 17/11/2026

## Resumen

El sprint ha supuesto un avance importante en el mapa, la integración inicial de datos oficiales y la gestión de usuarios. También ha servido para detectar que el alcance planificado era demasiado amplio: la integración completa de posiciones en tiempo real se retiró de US-024 para no presentar como terminada una funcionalidad incompleta.

La comunicación mejoró mucho respecto a sprints anteriores, aunque todavía hay margen para coordinar mejor las dependencias, revisar el código y distribuir el trabajo desde el inicio.

## Qué ha funcionado bien

- La comunicación dentro del equipo mejoró considerablemente una vez detectados los problemas iniciales.
- El equipo consiguió avanzar en paralelo en frontend, backend, datos externos, autenticación y pruebas.
- Se incorporaron pruebas con respuestas simuladas para no depender siempre de la conexión con Renfe.
- Se mejoró la accesibilidad y la interacción del mapa.
- Se tomó una decisión realista al retirar US-024 del alcance cuando se comprobó que requería demasiado trabajo para un único sprint.
- El equipo identificó mejor las dependencias entre la fuente externa, el backend y el mapa.

## Qué no ha funcionado bien

### Planificación y estimación

- El sprint acumulaba demasiado trabajo para dos semanas.
- US-024 dependía de varias piezas todavía inestables y debería haberse dividido en tareas más pequeñas.
- Las dependencias entre T-API, US-023 y US-024 no se reflejaron suficientemente en la planificación inicial.
- La gestión del trabajo y el seguimiento del estado de las tareas podrían haber sido más constantes.
- La documentación debe ser útil y suficiente, pero hay que evitar convertirla en un trabajo infinito que reste tiempo al desarrollo y a la validación del producto.

### Comunicación y coordinación

- Al inicio del sprint faltó comunicación entre las personas que trabajaban en partes relacionadas.
- Algunos cambios se integraron tarde, lo que provocó conflictos y trabajo duplicado.
- Habría sido conveniente acordar antes los contratos de los DTOs y de los endpoints compartidos.

### Calidad y pruebas

- La gestión de riesgos prevista no se llevó a cabo con la regularidad necesaria.
- Parte del código necesitaba una revisión conjunta para comprobar que estaba entendido y correctamente documentado.
- Las pruebas se incorporaron después de desarrollar algunas funcionalidades, en vez de acompañar a cada entrega.
- La autenticación requiere una revisión específica de seguridad antes de considerarse lista para producción.

### Uso de herramientas de IA

- Se utilizó IA de forma útil para explorar soluciones y acelerar tareas, pero en algunos casos de manera excesiva.
- Todo código generado con IA debe ser revisado, explicado por el equipo y cubierto por pruebas antes de integrarse.
- Las decisiones de diseño y los criterios de aceptación no deben delegarse en la herramienta.

## Aprendizajes

1. Una historia con varias dependencias externas debe dividirse en entregables verticales y verificables.
2. Antes de implementar una integración, hay que acordar el formato de datos, los errores posibles y la estrategia de fallback.
3. El estado de una historia debe representar una funcionalidad integrada, no solo una parte visual o una clase aislada.
4. La revisión de riesgos debe hacerse durante todo el sprint, no únicamente al planificarlo.
5. El equipo debe reservar tiempo para integrar y probar antes de cerrar el sprint.
6. Para ser fieles a los métodos ágiles, la documentación debe mantenerse actualizada y aportar valor, sin buscar una documentación infinita o más detallada de lo necesario.


## Compromiso del equipo

Para el siguiente sprint, el equipo se compromete a mantener el Kanban actualizado, revisar las historias antes de comenzar el desarrollo, dividir las funcionalidades grandes y validar las dependencias y los riesgos durante el sprint. También se revisará conjuntamente el código que afecte a varias partes del sistema antes de integrarlo en la rama principal.


## Actualización de riesgos

El RSGR disponible está en su versión 1.1, fechada el 02/11/2026, antes del inicio de este sprint. No se encontró una actualización formal posterior, así que no se asignan retrospectivamente nuevos niveles de probabilidad o impacto. Durante Sprint 4 sí quedaron documentados el exceso de alcance, la retirada de US-024 por sus dependencias y la necesidad de revisar con más regularidad los riesgos, la integración y las pruebas. Estos puntos se dejan como asuntos a revisar en la planificación siguiente.

## Notas para el siguiente sprint

- Mantener actualizado el tablero Kanban y revisar el README, el vocabulario y las historias de usuario.
- Revisar los riesgos en cada reunión de seguimiento y acordar los contratos necesarios antes de programar.
- Escribir pruebas junto con cada funcionalidad.
- Revisar y comentar el código generado o asistido por IA antes de integrarlo.
