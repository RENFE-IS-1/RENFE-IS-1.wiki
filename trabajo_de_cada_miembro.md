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
| Sergio | Developer y Product Owner | Base del proyecto, horarios y tiempo real de Renfe, rutas y búsqueda de estaciones; historias, backlog, Kanban, revisiones recibidas, wiki, diario y organización de la memoria |
| Rodrigo | Developer y Scrum Master | Repositorio, README y UML; análisis de US-008 y US-030; actualización automática de horarios (US-033); riesgos y estimaciones |
| Pit | Developer | Pruebas automáticas; incidencias (US-017, US-031, US-038); líneas frecuentes (US-016); accesibilidad (US-026); versión 1.4 de las historias |
| Íñigo | Developer | Backend Spring Boot; llegadas, mapa y tiempo real; precio del billete (US-034); plan de riesgos y Sprint Backlogs |
| Diego | Developer | Primera web; cuentas de usuario (US-013, US-014, US-015); título de transporte (US-027); comparación de periodos (US-029); review y retrospectiva del Sprint 6 |

## 2. Sergio Vázquez Fernández

**Rol:** Developer y Product Owner.

**Código**
- **Base del proyecto (Sprint 2):** el primer proyecto Java, con la lectura de los horarios GTFS y el modelo de estaciones, líneas, viajes y transbordos, sobre el que empezó a trabajar el resto del equipo. Ayudó a los demás a clonar el repositorio y a ponerlo en marcha.
- **Rutas (Sprints 2 y 3):** búsqueda con varios transbordos y prioridad de resultados (US-001, US-002) y elección de la hora con el primer tren real (US-011).
- **Mapa (Sprints 3 y 4):** primera versión del mapa de líneas en el Sprint 3 (US-023). El mapa definitivo lo diseñó con Íñigo en el Sprint 4, e Íñigo lo implementó con su supervisión.
- **Spring Boot (Sprint 3):** empezó el paso de la versión de terminal a Spring Boot; lo terminó Íñigo.
- **Tiempo real (Sprint 4):** lectura de la API GTFS-RT de Renfe: horarios, posiciones de los trenes y avisos (US-003).
- **Cierre (Sprint 6):**
  - tiempos mínimos de transbordo de Renfe en el cálculo de rutas (US-010);
  - sugerencias al escribir y tolerancia a erratas en la búsqueda de estaciones, y un solo buscador en rutas, llegadas y mapa (US-020);
  - tiempo real en las rutas, fecha y hora de salida, «llegar antes de», primer tren disponible y orden de los resultados (US-011, US-022);
  - selección de incidencias en el análisis (US-030) y aviso de cambio de horarios (US-029);
  - decisiones de diseño de la web, como los colores, y hora real de los datos de Renfe en el mapa (US-003, US-032);
  - umbrales de incidencias y precios en archivos de configuración y zona de Vallecas (US-017, US-034);
  - pruebas de favoritas y rutas guardadas recuperadas (US-014, US-015) y tareas de mantenimiento (TT-M).

**Product Owner**

Su papel de Product Owner se reflejó, entre otras cosas, en su proactividad a lo largo de todo el trabajo: propuso funcionalidades, detectó lo que faltaba en el producto y lo llevó al backlog.

- Propuso varias funcionalidades del producto:
  - estaciones y rutas favoritas, en las primeras historias (Sprint 1; US-014, US-015);
  - guardar la tarjeta de transporte en la cuenta, a partir de la recomendación del profesor en la review del Sprint 3 (Sprint 4; US-027);
  - el precio del billete, que detectó que faltaba y encargó a Íñigo (Sprint 6; US-034).
- Épica de frontend EP-10, con US-019 a US-026 (Sprint 3).
- Primera estimación de todas las historias, con prioridades P0, P1… y puntos Fibonacci (Sprint 3), y el paso a MoSCoW y tallas (Sprints 4 y 5).
- US-033 y US-038 en el backlog y las decisiones sobre qué se terminaba, qué quedaba en Backlog y qué pasaba a `Won't` (Sprint 6).

**Scrum y gestión**
- Seguimiento de los plannings, reviews y retrospectivas de todos los sprints:
  - los documentos de los Sprints 3 y 4 los hizo enteros con Íñigo;
  - creó los plannings de los Sprints 4, 5 y 6;
  - tras las revisiones técnicas, reescribió los documentos de los Sprints 1, 2 y 4 (Sprint 5).
- Pasó la definición de terminado a su propia página, la [Checklist de finalización](checklist_dod) (Sprint 5), y redactó los Sprint Backlogs con Íñigo (Sprint 6).
- [Kanban](kanban): creó la mayoría de las tarjetas y llevó el estado del tablero desde el Sprint 5 hasta el cierre.
- Recibió las dos revisiones técnicas formales internas, de los grupos Apuestas y Taller, las pasó a la wiki (Sprint 5) y se encargó de sus correcciones (Sprints 5 y 6): hizo la mayoría y repartió y organizó el resto.
- Organizó el trabajo del Sprint 6.
- Relación con los profesores: consultó al profesor sobre la licencia (Sprint 5), escribió a la profesora de IS2 sobre la continuidad del proyecto e hizo la mitad de las exposiciones en clase.

**Repositorio y documentación**
- Estructura inicial del repositorio y primer README del repositorio actual (Sprint 2); licencia MIT (Sprint 2) y, después, Apache 2.0 (Sprint 5).
- Wiki: navegación, portada, Archivo, Checklist de finalización, Fuentes de datos y orden general (Sprints 5 y 6).
- [Diario de trabajo](diario_de_trabajo) desde el Sprint 3 y recuento de commits (Sprint 6).
- Sprint 1 Backlog y las marcas de «primera vez» en los demás (Sprint 6).
- Memoria (Sprint 6): la organizó, la dividió en apartados y repartió los apartados con el acuerdo de cada uno. Escribió [Historias de usuario](historias_de_usuario), [Product Backlog](backlog_del_producto), [Sprint Backlogs](backlogs_de_los_sprints), [Kanban](kanban) y esta página.

**Reflexión**

Mi papel ha sido doble: programar y, como Product Owner, decidir qué se hacía y en qué orden. En los primeros sprints me centré sobre todo en el código: la base del proyecto, la lectura de los horarios y del tiempo real de Renfe y las rutas. A partir del Sprint 5 me fui moviendo hacia la gestión, porque vi que el proyecto lo necesitaba: el backlog, el Kanban y la wiki no reflejaban bien lo que estábamos haciendo. En el Sprint 6 me encargué de organizar el cierre y de terminar los criterios que quedaban.

He usado la IA como herramienta de trabajo, no para que pensara por mí: dedicaba mucho tiempo a decidir qué quería, lo hablaba con ella, le pedía que lo implementara y después probaba la web o leía la wiki para corregir lo que no se ajustaba a lo que buscaba.

Lo que más me llevo es una lección sobre mi propia forma de trabajar. Cuando un proyecto me importa, tiendo a implicarme en todo y a querer tenerlo todo controlado, y a veces eso me ha llevado a asumir más tareas de las necesarias. He aprendido que repartir bien es tan importante como hacer bien la parte propia: que cada uno lleve lo suyo de principio a fin hace al equipo más fuerte y reparte el conocimiento del proyecto. En el próximo proyecto quiero delegar antes, confiar más en el trabajo de los demás y usar el Kanban para que el trabajo de todos se vea, no solo para seguirlo yo.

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

**Reflexión**

Creo que nuestro trabajo ha sido un éxito si nos fijamos en los objetivos cumplidos. Hemos creado una aplicacion desde 0, hemos tratado con bases de datos enormes de RENFE y hemos implementado muchas funcionalidades para tratar de cubrir las necesidades de los viajeros.

Hemos aprendido mucho sobre gestión de proyectos, y hemos ido mejorando a lo largo de los Sprints. La comunicación, la gestión de riesgos, los tests, la documentación... han sido desafíos que hemos superado a lo largo de este cuatrimestre.

Aún así, como he dicho en [Uso de IA](uso_de_ia#6-qué-aprendimos), hay cosas que desconocemos de nuestra propia aplicación. Sé que el objetivo no era aprender a programar una app, pero hay muchas cosas que he echado de menos, como que se nos guiase más (ya que es nuestro primer proyecto), se nos explicara más el tema de los tests, el uso de Git o nos ayudaran con la estructura del código, aunque lo hiciera la IA.

Personalmente he descubierto lo potente que es la IA, así como lo complicado que es trabajar en grupo cuando cada uno tiene unos objetivos y a veces la comunicación no es la mejor. También hemos sido muy optimistas con el tiempo, y dejábamos las cosas para los últimos días del sprint (yo el primero).

Sé que no he hecho demasiado código, en un primer momento me centré en la documentación (luego lo corregí) ya que pensé que era prioritario, al ser la IA la que desarrollaba el código. Aún así creo que tanto los commits como las lineas de código no son representativas del esfuerzo que hemos hecho ni de las horas dedicadas.

A pesar de todo, mi experiencia ha sido positiva ya que nos acerca al mundo real.

## 4. Pit (Pedro Vicente Polo)

**Rol:** Developer.

**Código**
- **Sprint 1:** base del primer repositorio, README y primer documento de historias de usuario.
- **Sprint 3:** Git LFS para los horarios; las primeras pruebas automáticas que se quedaron en el proyecto (41 pruebas JUnit del cargador, estaciones, llegadas, rutas y API), para lo que tuvo que preparar el entorno con el JDK 17 y Maven; y un cargador GTFS más robusto (US-003).
- **Sprint 4:** arreglo de la compilación del backend y de la prueba de integración de llegadas antes de la review; validación de las posiciones de Renfe y pruebas de fallos de actualización; primeras mejoras de accesibilidad.
- **Sprint 5:**
  - todo el bloque de incidencias: detección (US-017), avisos oficiales de Renfe por línea, consulta en la app (US-031), declaración por los viajeros con un nivel de confianza (US-038), que propuso él mismo, y panel de incidencias;
  - líneas frecuentes del usuario, con su controlador, su repositorio y sus pruebas (US-016);
  - pantallas del analista para el impacto de las incidencias (US-030) y las zonas mal comunicadas (US-008);
  - actualización del tiempo real con sus pruebas y arreglo del arranque sin horarios: la web dejó de quedarse vacía mientras se cargaban los datos.
- **Sprint 6:** criterios de US-031 (incidencias de las líneas frecuentes, detalle desde los resultados de rutas y avisos sin datos); detalle de estación con sus llegadas (US-025) y corrección de los fallos al buscar Alcalá de Henares al arrancar; detalle de cada tramo de la ruta (US-022); criterios pendientes de varias historias; y la accesibilidad completa con su revisión y la prueba con conexión lenta (US-026).

**Gestión y documentación**
- **Sprint 1:** redactó gran parte de las historias de usuario en el primer repositorio del proyecto, del que después se migraron los primeros documentos porque su licencia no era la que pedía el profesor.
- **Sprint 2:** reorganizó las carpetas, preparó la presentación e hizo gran parte de la Sprint Review.
- **Sprint 3:** creó la primera barra lateral (*sidebar*) de la wiki, con la estructura de desplegables y enlaces, y fue el único que la mantuvo hasta principios de noviembre; pasó la documentación del repositorio de código a la wiki, organizó la wiki de los sprints, creó en ella la Sprint 1 Review y el Sprint 2 Planning y la página de la presentación del Sprint 3.
- Versión 1.4 de las historias de usuario (criterios sin ambigüedad, INVEST, razón de prioridad y talla) y el Product Backlog dividido en tareas técnicas, a partir de las actas.
- Página «Mejoras y decisiones», evidencias de pruebas del Sprint 4 y gestión de riesgos versión 1.2.
- RTF al grupo SombrApp, con Rodrigo.
- Memoria: [Código y pruebas](codigo_y_pruebas) y [Uso de IA](uso_de_ia).

**Reflexión**

Mi trabajo en el proyecto ha girado en torno a dos ejes: la calidad del código, a través de las pruebas, y las incidencias. Empecé en el Sprint 1 redactando gran parte de las historias de usuario en el primer repositorio del proyecto, del que más tarde migramos esos documentos porque su licencia no era la que pedía el profesor. En el Sprint 2 reorganicé las carpetas, preparé la presentación e hice gran parte de una Sprint Review que, vista ahora, tenía muchos errores y reflejaba mi inexperiencia en la gestión de proyectos y en Scrum. En el Sprint 3, cuando el proyecto ya tenía mucho código y ninguna prueba, me encargué de escribir las primeras pruebas automáticas que se quedaron en el proyecto: 41 pruebas JUnit sobre métodos que ya estaban implementados. Para hacerlo tuve que preparar mi entorno con el JDK 17 y Maven y, sobre todo, entender a fondo partes del código que no había escrito yo. Ese mismo sprint creé la primera barra lateral de la wiki, con su estructura de desplegables y enlaces, y durante varias semanas fui el único que la mantenía. En el Sprint 4 arreglé la compilación del backend antes de la review, añadí validaciones a las posiciones de los trenes y di los primeros pasos en accesibilidad.

El Sprint 5 fue el de más carga para mí. Desarrollé de principio a fin el bloque de incidencias: la detección automática, los avisos oficiales de Renfe por línea, la consulta en la app, el panel de gestión y la posibilidad de que los propios viajeros declaren incidencias. Esta última la propuse por mi cuenta, combinando las declaraciones con un nivel de confianza, y el equipo la acabó incorporando como US-038. Además hice las líneas frecuentes del usuario y las pantallas del analista. En el Sprint 6 cerré el detalle de cada estación y de cada tramo de la ruta, corregí los criterios pendientes de varias historias y terminé la accesibilidad con su revisión y la prueba con conexión lenta. En la documentación, reescribí las historias de usuario en su versión 1.4, dividí el Product Backlog en tareas técnicas, actualicé la gestión de riesgos y, en esta memoria, escribí los apartados de [Código y pruebas](codigo_y_pruebas) y [Uso de IA](uso_de_ia).

He utilizado la IA en la mayor parte de mi código y también para entender, a grandes rasgos, cómo funcionaba el código que habían escrito otros. Con las pruebas, en cambio, quise asegurarme de que entendía lo que pasaba por debajo: las primeras las escribí yo mismo, sin ayuda, para aprender cómo funcionaban antes de apoyarme en la herramienta. Como cuento en [Uso de IA](uso_de_ia#6-qué-aprendimos), la IA multiplica la productividad, pero ese aumento trae consigo una pérdida de control: el proyecto puede avanzar más rápido de lo que uno tarda en entender lo que han hecho los demás. Lo que mejor nos funcionó para recuperar ese control fue llevar un diario de trabajo más claro y mejorar la comunicación dentro del equipo.

También he cometido errores. En el Sprint 1 empecé a trabajar el último día, y eso me impidió hacer las cosas como era debido; desde entonces he aprendido a repartir mi trabajo a lo largo de todo el sprint. Escribí las pruebas siempre después del código, sin TDD, y ahora veo que eso pudo dejar pasar fallos que unas pruebas escritas antes habrían detectado. Pero el error que más me ha enseñado fue la comunicación, que también fue uno de los mayores problemas del grupo. Es en lo que más creo haber mejorado, y espero haber ayudado a que otros mejoraran también.

Lo que más me llevo es cómo evolucionó el equipo. Al principio cada uno trabajaba por su cuenta y nos costaba hablar para repartir el trabajo. Con el tiempo, gracias a la Daily, a Discord y al Kanban, aprendimos a hablar antes de ponernos a programar, a decidir entre todos quién hacía qué y a avisar de lo que estábamos tocando. Esa mejora en la comunicación es, para mí, el mayor avance que hemos hecho como equipo y lo que más valoraré en mis próximos proyectos.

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

**Reflexión**

Mi trabajo ha tenido dos partes: el backend y el seguimiento del proceso. En el Sprint 2 hice la consulta de próximas llegadas (US-004) y las alternativas de ruta, y en el Sprint 3 monté el backend con Spring Boot y su API REST, la base sobre la que se construyó toda la web. En el Sprint 4 me centré en el mapa de Cercanías y en el tiempo real. A partir del Sprint 5 mi papel cambió y pasé de construir a revisar: el código de cuentas y de incidencias, y el filtro del núcleo de Madrid. En el Sprint 6 cerré el precio del billete, el título de transporte y los datos reales de cada tren en el mapa. En la gestión, me encargué del plan de riesgos, de los Sprint Backlogs y, en la memoria, del análisis de los plannings, reviews y retrospectivas.

Como cuento en [Uso de IA](uso_de_ia#6-qué-aprendimos), escribí casi todo mi código con IA. Me permitió aprender tecnologías que no conocía, como Spring Boot o la API de tiempo real de Renfe, pero también me enseñó que es fácil dejarse llevar por ella e implementar cosas que no estaban previstas.

Mi mayor aprendizaje tiene que ver precisamente con eso. En el Sprint 2 trabajé en US-004 aunque no estaba en el sprint; salió bien, pero contribuyó a que lo que sí estaba comprometido se quedara a medias. Analizar todas las retrospectivas para la memoria me ha hecho ver ese patrón con perspectiva: lo que mejor nos funcionó no fue avanzar más rápido, sino comprometernos a menos, terminar lo comprometido y comprobar en cada retrospectiva si habíamos cumplido lo que nos propusimos. A partir de ahora intentaré ceñirme al sprint backlog, avisar antes de abrir trabajo nuevo y apuntar las horas para poder comparar lo estimado con lo real.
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

**Reflexión**

**Reflexión**

Mi trabajo ha estado, sobre todo desde el tercer sprint, enfocado en el frontend (lo que ve el usuario). Anteriormente, como todos, habia empezado a crear el código sobre el que funciona la web y, en el sprint 3, hice el primer prototipo de la web para poder ver las cosas que íbamos implementando en el código, que luego fue ampliándose hasta la versión actual. En el Sprint 4 me encargué de las cuentas de usuario: registro, inicio de sesión, estaciones favoritas y rutas guardadas. Y en el sprint 5 realicé varias pruebas unitarias. En el Sprint 6 cerré varias historias: el aviso de la última actualización, la tarjeta de transporte y una búsqueda de estaciones más rápida, entre otras. Fuera del código, hice con mi compañero Íñigo la revisión técnica al grupo del Planificador de Estudios, la review y la retrospectiva del Sprint 6 y los apartados de gestión de riesgos y revisiones técnicas de esta memoria. También he cometido errores. Al principio no usaba bien Git: subía archivos desde la web de GitHub, con mensajes poco claros. Además, las pruebas de las cuentas de usuario las escribí un sprint después de programarlas, cuando lo correcto habría sido hacerlas a la vez.

Como cuento en el apartado [Uso de IA](uso_de_ia#6-qué-aprendimos), he usado la IA para programar la práctica totalidad de mi código y los test, aunque no ha dejado de ser unas imple herramienta. Cada vez que la usaba para crear algo, después revisaba a mano y probaba lo que se acababa de implementar y sus posibles conflictos con partes anteriores.

El hecho de hacer este trabajo en equipo ha sido una experiencia enriquecedora para mí, sobre todo al tratarse de una situación que posiblemente me sea útil en el futuro. Estaba acostumbrado a tener que hacer gran parte de los trabajos en grupo yo mismo, pero he de decir que en este caso no ha sido así, creo que el reparto, que al principio fue desigual, mejoró mucho a lo largo del proyecto., lo que me alegra bastante.

## 7. Cómo se repartió el trabajo

- **Sprints 1 y 2:** no había reparto, y en el Sprint 2 dos personas rehicieron a la vez el buscador de rutas.
- **Sprints 3 a 5:** el planning asignaba tareas a cada persona, como medida temporal contra el riesgo [R03](gestion_de_riesgos#33-r03--reparto-desigual-y-dependencia-de-personas-clave-h) (reparto desigual del trabajo).
- **Sprint 6:** el equipo se autoorganizó y cada uno cogió del Kanban lo pendiente.

El código lo han escrito los cinco y cada parte grande de la app tiene más de un autor: las rutas son de Sergio, Íñigo y Diego; el mapa, de Sergio e Íñigo; las cuentas, de Diego, con revisión de Íñigo; las incidencias, de Pit, con revisión de Íñigo; y el análisis, de Rodrigo, Pit, Diego y Sergio. La memoria se repartió por apartados, y cada uno firma las páginas que ha escrito.
