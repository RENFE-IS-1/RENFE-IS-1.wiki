# Sprint Review - Sprint 4

*Fechas del sprint:* 03/11/2026 – 17/11/2026

*Fecha de la review:* 17/11/2026

## Objetivo del sprint y resultado

*Objetivo:* integrar una fuente oficial de datos de Cercanías, completar el mapa interactivo, preparar la visualización de información en tiempo real y permitir que los viajeros se registren e inicien sesión de forma segura.

*Resultado: cumplido parcialmente en el alcance revisado.* El sprint ha dejado una base funcional para la aplicación web y ha completado el mapa, la integración inicial de datos oficiales y la gestión de cuentas. Durante el sprint se decidió retirar US-024 del alcance porque la integración completa de posiciones de trenes, adaptación de los datos a un formato común, cálculo de la posición sobre el mapa y control de antigüedad suponía demasiado trabajo para un único sprint.

La aplicación permite actualmente:

- consultar rutas, estaciones y próximas llegadas mediante la API REST (servicio que conecta la web con el servidor);
- cargar datos GTFS-RT (formato de datos de transporte en tiempo real) de Renfe para posiciones, retrasos e incidencias;
- utilizar horarios planificados de GTFS (formato de horarios) como alternativa cuando la fuente externa no está disponible;
- explorar la red de Cercanías mediante un mapa interactivo con zoom, desplazamiento, buscador, selección de estaciones y filtros;
- utilizar el mapa y los controles principales desde pantallas pequeñas y mediante teclado;
- registrarse como viajero, iniciar y cerrar sesión, conservar la cuenta y gestionar sus datos conforme al alcance previsto de US-013.

## Historias de usuario

| Historia / trabajo | Estado | Resultado de la review |
|---|---|---|
| **T-API / US-003** Integrar datos de servicios externos | Terminada en el alcance del sprint | Se creó el cliente de Renfe, se incorporó GTFS-RT, se añadieron límites de espera, tratamiento de errores, validación de posiciones, una alternativa con GTFS y pruebas con respuestas simuladas. Quedan mejoras técnicas sobre la hora real de actualización y la documentación de la fuente. |
| **US-023** Explorar la red de transporte en un mapa interactivo | Terminada en el alcance del sprint | El mapa incluye líneas, estaciones, leyenda, servicios CIVIS, zoom, desplazamiento, centrado, búsqueda, selección de estaciones, filtros y adaptación a pantallas pequeñas. También se mejoraron el foco de teclado, las etiquetas accesibles y los mensajes de estado. |
| **US-024** Visualizar trenes en tiempo real sobre el mapa | Retirada del sprint | Se preparó parte de la capa visual y el refresco periódico, pero se retiró del alcance al comprobar que la integración completa requería más trabajo del previsto. Se mantiene como prioridad para el siguiente sprint. |
| **US-013** Registrarse e iniciar sesión | Terminada en el alcance del sprint | Se implementaron el registro público de viajeros, la protección de contraseñas con BCrypt (método de hash para contraseñas), el inicio y cierre de sesión, tokens (credenciales digitales de sesión), roles, cuentas controladas de gestor y analista, perfil y gestión de cuentas. La implementación será revisada y corregida antes de considerarla lista para producción. |

US-024 no se considera trabajo perdido: la capa del mapa y parte del contrato de actualización quedan preparadas para continuarla en el siguiente sprint, pero no se presenta como funcionalidad terminada.

## Trabajo técnico realizado

- Integración del cliente GTFS-RT de Renfe para posiciones, retrasos e incidencias.
- Normalización inicial de las llegadas para distinguir hora planificada, hora estimada, retraso y origen de la información.
- Validación de coordenadas y descarte de posiciones incompletas o inválidas.
- Pruebas aisladas del cliente externo mediante respuestas simuladas, sin depender de Internet.
- Mapa interactivo con controles de zoom, desplazamiento, filtros, buscador y selección de estaciones.
- Mejoras de accesibilidad: foco visible, navegación por teclado, etiquetas accesibles (ARIA), mensajes de estado y diálogos accesibles.
- Persistencia local de usuarios con JPA y una base de datos H2. Las contraseñas están protegidas mediante BCrypt.
- Direcciones de consulta para autenticación, perfil, favoritos y rutas guardadas.
- Corrección de errores de compilación y actualización de las pruebas de integración de llegadas.

## Gestión del sprint

- Se actualizó el backlog del producto (lista priorizada de trabajo) para reflejar el estado y las prioridades del proyecto.
- Se revisaron y actualizaron las historias de usuario, sus criterios de aceptación y sus dependencias.
- Se comenzó a utilizar un tablero de Kanban en GitHub Projects para organizar el trabajo y visualizar su estado.
- Se realizaron reuniones diarias de Scrum para compartir avances, detectar bloqueos y coordinar el trabajo del equipo.

## Problemas e impedimentos

- El alcance inicial de 42 puntos resultó demasiado ambicioso para un sprint de dos semanas.
- US-024 dependía simultáneamente de la fuente externa, del modelo normalizado y del mapa, por lo que se decidió retirarla antes de presentar una funcionalidad incompleta.
- La integración entre la web y el servidor para tiempo real necesita acordar un formato común de datos y una dirección de consulta compartida.
- La hora de actualización y el umbral de obsolescencia de los datos deben modelarse de forma explícita.
- La autenticación funciona como implementación inicial, pero necesita revisión de seguridad, pruebas y una estrategia más robusta para gestionar los tokens (credenciales digitales de sesión).

## Mejoras propuestas para el siguiente sprint

1. Completar US-024 con una única consulta para el mapa, un formato interno común de datos, el cálculo del tramo de cada tren y actualización automática.
2. Añadir fecha y hora de recepción, un límite de antigüedad y mensajes claros cuando una línea no tenga posiciones disponibles.
3. Incorporar pruebas de autenticación, permisos, sesiones inválidas y errores de persistencia.
4. Revisar los conflictos de integración y mantener una única definición de los formatos compartidos para intercambiar datos.
5. Sustituir las credenciales de demostración y mejorar la caducidad y persistencia de las credenciales de sesión.
6. Documentar la fuente oficial, sus limitaciones, frecuencia de actualización y condiciones de uso.
7. Mantener la visualización de datos planificados y datos en tiempo real claramente diferenciada.
8. Priorizar la fiabilidad y la antigüedad de la información antes de ampliar a otros operadores.
9. Continuar mejorando la accesibilidad del mapa y de los formularios.
10. Valorar en futuros sprints una versión móvil y funcionalidades relacionadas con títulos de transporte, siempre que exista una fuente de datos adecuada.

## Conclusión

El sprint ha conseguido una mejora importante respecto a la versión anterior: la aplicación dispone de una interfaz más completa, un mapa interactivo, integración inicial con datos oficiales y una base de cuentas de usuario. La retirada de US-024 permite cerrar el sprint con un alcance realista y evita presentar como terminada una funcionalidad que todavía necesita integración y pruebas adicionales.
