# Trabajo de cada miembro

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

Esta página describe qué ha hecho cada miembro del equipo a lo largo del proyecto y cuál ha sido su contribución. Sale del [diario de trabajo](diario_de_trabajo), del historial de commits del repositorio y de la wiki, de los plannings y de las páginas de la memoria. No se registraron horas, así que no se dan horas ni porcentajes. Cada persona añade a su sección una reflexión sobre su trabajo, escrita por ella misma. El [recuento de commits y líneas](diario_de_trabajo#recuento-de-commits-y-líneas) de cada persona está al final del diario; sirve de indicador, pero no mide por sí solo cuánto ha trabajado cada uno.

## Índice

- [1. Resumen](#1-resumen)
- [2. Sergio Vázquez Fernández](#2-sergio-vázquez-fernández)
- [3. Rodrigo Antequera Díaz](#3-rodrigo-antequera-díaz)
- [4. Pit (Pedro Vicente Polo)](#4-pit-pedro-vicente-polo)
- [5. Íñigo Cueto Hernández](#5-íñigo-cueto-hernández)
- [6. Diego Bañares Díez](#6-diego-bañares-díez)
- [7. Cómo se repartió el trabajo](#7-cómo-se-repartió-el-trabajo)

## 1. Resumen

Todos hemos sido developers: todos hemos programado y documentado. Además, Sergio ha sido Product Owner y Rodrigo, Scrum Master ([Equipo y funcionamiento Scrum](equipo_y_scrum)).

| Persona | Rol | Trabajo principal |
|---|---|---|
| Sergio | Developer y Product Owner | Rutas y horarios, tiempo real de Renfe y búsqueda de estaciones; historias, backlog, Kanban, wiki y diario |
| Rodrigo | Developer y Scrum Master | Repositorio, README y UML; análisis de US-008 y US-030; actualización automática de horarios (US-033); riesgos y estimaciones |
| Pit | Developer | Pruebas automáticas; incidencias (US-017, US-031, US-038); accesibilidad (US-026); versión 1.4 de las historias |
| Íñigo | Developer | Backend Spring Boot; llegadas, mapa y tiempo real; precio del billete (US-034); plan de riesgos y Sprint Backlogs |
| Diego | Developer | Primera web; cuentas de usuario (US-013, US-014, US-015); título de transporte (US-027); comparación de periodos (US-029); review y retrospectiva del Sprint 6 |

## 2. Sergio Vázquez Fernández

**Rol:** Developer y Product Owner.

**Código**
- **Sprint 2:** trasladó el proyecto al repositorio actual y creó la base Java que carga los horarios GTFS y modela estaciones, líneas, viajes y transbordos. Mejoró la búsqueda de rutas con varios transbordos y prioridad de resultados (US-001, US-002) y añadió la elección de hora con el primer tren real (US-011).
- **Sprint 3:** primera versión del mapa de líneas (US-023).
- **Sprint 4:** primera integración del tiempo real de Renfe (GTFS-RT): horarios, posiciones de los trenes y avisos (US-003).
- **Sprint 6:**
  - tiempos mínimos de transbordo de Renfe en el cálculo de rutas (US-010);
  - sugerencias y tolerancia a erratas en la búsqueda de estaciones, y un solo buscador en rutas, llegadas y mapa (US-020);
  - tiempo real en las rutas, fecha y hora de salida, «llegar antes de», primer tren disponible y orden de los resultados (US-011, US-022);
  - mejoras del análisis de incidencias (US-030) y del aviso de cambio de horarios (US-029);
  - hora real de los datos de Renfe en el mapa (US-003, US-032);
  - umbrales de incidencias y precios en archivos de configuración y zona de Vallecas (US-017, US-034);
  - recuperar las pruebas de favoritas y rutas guardadas (US-014, US-015) y tareas de mantenimiento (TT-M).

**Gestión y documentación**
- Como Product Owner: épica de frontend EP-10 con US-019 a US-026, primera prioridad y tamaño de todas las historias (Sprint 3), notación MoSCoW y de tallas (Sprint 5), US-033 y US-038 en el backlog y las decisiones del Sprint 6 sobre qué se queda fuera.
- Plannings de los Sprints 4, 5 y 6.
- Recibió las dos revisiones técnicas formales internas, de los grupos Apuestas y Taller, las pasó a la wiki y coordinó sus correcciones.
- Kanban: lo llevó casi entero, desde que cada historia pasó a ser una issue hasta el cierre ([Kanban](kanban)).
- Wiki: navegación, portada, Archivo, Checklist de finalización, Fuentes de datos; diario de trabajo y recuento de commits; licencia Apache 2.0.
- Sprint 1 Backlog y las marcas de «primera vez» en los demás.
- Memoria: [Historias de usuario](historias_de_usuario), [Product Backlog](backlog_del_producto), [Sprint Backlogs](backlogs_de_los_sprints), [Kanban](kanban) y esta página.

**Reflexión**

Ser Product Owner y developer a la vez me ha obligado a mirar el proyecto desde dos lados: decidir qué era más importante para el usuario sin dejar de programar mi parte. Al principio el Product Backlog era sobre todo una lista de historias, y me costó entender cómo mantenerlo vivo. Las dos revisiones técnicas que recibimos, de los grupos Apuestas y Taller, me ayudaron mucho: nos enseñaron a escribir criterios que se cumplen o no se cumplen, a dividir las historias grandes, a quitar dependencias entre historias y a priorizar con MoSCoW. A partir de ellas implementamos y mejoramos la especificación técnica de cada historia, y eso me dio una forma clara de decidir qué entraba en cada sprint y qué se quedaba fuera.

También aprendí que el Kanban solo sirve si refleja la realidad. Lo llevé casi entero, y cuando cada historia pasó a ser una tarjeta con su talla, sus puntos y su prioridad, el estado del proyecto se podía ver de un vistazo y comparar con el código. Si empezara de nuevo, usaría el Kanban desde el primer sprint, registraría en él qué historias entran en cada sprint y escribiría los criterios comprobables desde la primera versión de las historias. Me llevo, sobre todo, la importancia de recoger bien lo que piden el cliente y las revisiones: muchas de las mejores decisiones del backlog salieron de ahí.

## 3. Rodrigo Antequera Díaz

**Rol:** Developer y Scrum Master.

**Código**
- **Sprint 3:** reorganizó el repositorio (código Java y datos separados), el `.gitignore` y las instrucciones de instalación del README.
- **Sprint 5:** análisis de zonas mal comunicadas (US-008) y del impacto de las incidencias (US-030), con sus endpoints, informes y pruebas; actualización automática de los horarios GTFS (US-033), que dejó de necesitar Git LFS.
- **Sprint 6:** reescribió el README del repositorio (requisitos, comandos, pruebas, licencia y origen de los datos).

**Gestión y documentación**
- Como Scrum Master, cuidó que hubiera planning, review y retrospectiva y que la wiki estuviera al día.
- Organizó la wiki en el Sprint 3 (memoria, sprints, presentaciones e historias) y subió las presentaciones de los Sprints 3 y 4.
- Diagramas UML de clases del backend (Sprints 4 y 5).
- Gestión de riesgos versión 1.3 (Sprint 6).
- Estimada frente a real de las historias completadas y la calibración de las tallas.
- RTF al grupo SombrApp, con Pit.
- Memoria: [Introducción](introduccion), [Equipo y funcionamiento Scrum](equipo_y_scrum), [Uso de GitHub](uso_de_github) y [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro), además de la Guía de la wiki.

## 4. Pit (Pedro Vicente Polo)

**Rol:** Developer.

**Código**
- **Sprint 1:** base del primer repositorio, README y primer documento de historias de usuario.
- **Sprint 3:** Git LFS para los horarios; las primeras pruebas automáticas que se quedaron en el proyecto (41 pruebas JUnit del cargador, estaciones, llegadas, rutas y API) y un cargador GTFS más robusto (US-003).
- **Sprint 4:** validación de las posiciones de Renfe y pruebas de fallos de actualización; primeras mejoras de accesibilidad.
- **Sprint 5:** todo el bloque de incidencias: detección (US-017), avisos oficiales de Renfe por línea, consulta en la app (US-031), declaración por los viajeros (US-038) y panel de incidencias; arreglo del arranque sin horarios.
- **Sprint 6:** detalle de estación con sus llegadas (US-025), detalle de cada tramo de la ruta (US-022), criterios pendientes de varias historias y la accesibilidad completa con su revisión (US-026).

**Gestión y documentación**
- Versión 1.4 de las historias de usuario (criterios sin ambigüedad, INVEST, razón de prioridad y talla) y el Product Backlog dividido en tareas técnicas, a partir de las actas.
- Página «Mejoras y decisiones», evidencias de pruebas del Sprint 4 y gestión de riesgos versión 1.2.
- RTF al grupo SombrApp, con Rodrigo.
- Memoria: [Código y pruebas](codigo_y_pruebas) y [Uso de IA](uso_de_ia).

## 5. Íñigo Cueto Hernández

**Rol:** Developer.

**Código**
- **Sprint 2:** calendario de servicios y consulta de próximas llegadas (US-004); alternativas de ruta con trenes reales (US-002, US-011).
- **Sprint 3:** backend Spring Boot con API REST y Swagger UI, que es la base de toda la web.
- **Sprint 4:** mapa de Cercanías con estilo de plano, zonas tarifarias, zoom, filtros y capa de trenes (US-023, US-024); tiempo real con retrasos por parada; retirada de la versión de terminal.
- **Sprint 5:** revisión del código de cuentas (US-013) y de incidencias (US-017); filtro del núcleo de Madrid en incidencias y mapa.
- **Sprint 6:** precio del billete por zonas (US-034), comprobación del título de transporte (US-027), datos reales de cada tren en el mapa (US-024) y etiquetas de ventajas en las rutas (US-002).

**Gestión y documentación**
- Plan de gestión de riesgos (versión 1.0, Sprint 3).
- Sprint Backlogs de los Sprints 2 a 6.
- Decisiones sobre US-012, US-023 y US-002 en las historias.
- RTF al grupo Planificador de Estudios, con Diego.
- Memoria: [Sprint Plannings](sprint_plannings), [Sprint Reviews](sprint_reviews) y [Sprint Retrospectives](sprint_retrospectives).

## 6. Diego Bañares Díez

**Rol:** Developer.

**Código**
- **Sprint 1:** primeros datos GTFS de Cercanías y un programa para consultarlos.
- **Sprint 2:** primera estructura interna para calcular rutas, tramos y comparaciones (US-001, US-002).
- **Sprint 3:** primera versión de la web para el usuario: pestañas, rutas, llegadas y estaciones (US-019, US-021, US-022, US-025).
- **Sprint 4:** cuentas de usuario, inicio de sesión, estaciones favoritas y rutas guardadas (US-013, US-014, US-015).
- **Sprint 5:** pruebas automáticas de autenticación, usuarios, preferencias y mapa de trenes.
- **Sprint 6:** aviso de la última actualización del tiempo real y reintento de búsqueda (US-032), tarjeta y título de transporte (US-027), búsqueda de estaciones más rápida (US-020) y comparación de indicadores entre dos periodos (US-029).

**Gestión y documentación**
- Sprint 6 Review y Sprint 6 Retrospective, con la actualización de riesgos.
- Historial de la Checklist de finalización, decisiones D-07 y D-13 y la página Archivo.
- RTF al grupo Planificador de Estudios, con Íñigo.

## 7. Cómo se repartió el trabajo

- **Sprints 1 y 2:** no había reparto, y en el Sprint 2 dos personas rehicieron a la vez el buscador de rutas.
- **Sprints 3 a 5:** el planning asignaba tareas a cada persona, como medida temporal contra el riesgo [R03](gestion_de_riesgos#33-r03--reparto-desigual-y-dependencia-de-personas-clave-h) (reparto desigual del trabajo).
- **Sprint 6:** el equipo se autoorganizó y cada uno cogió del Kanban lo pendiente.

El código lo han escrito los cinco y cada parte grande de la app tiene más de un autor: las rutas son de Sergio, Íñigo y Diego; el mapa, de Sergio e Íñigo; las cuentas, de Diego, con revisión de Íñigo; las incidencias, de Pit, con revisión de Íñigo; y el análisis, de Rodrigo, Pit, Diego y Sergio. La memoria se repartió por apartados, y cada uno firma las páginas que ha escrito.
