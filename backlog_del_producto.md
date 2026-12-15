# Product Backlog

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

El Product Backlog es la lista ordenada de todo el trabajo del producto: las historias de usuario, los elementos técnicos que las hacen posibles y las tareas técnicas en que se divide cada una. Esta página recoge el backlog final y cómo ha ido cambiando a lo largo del proyecto. El contenido está copiado del [Product Backlog](product_backlog) de la wiki; las historias completas están en [Historias de usuario](historias_de_usuario).

## Índice

- [Tipos de elemento y cómo se numeran](#tipos-de-elemento-y-cómo-se-numeran)
- [Backlog final ordenado](#backlog-final-ordenado)
- [Evolución del backlog](#evolución-del-backlog)
  - [Sprint 1 (17/09 – 02/10): las historias originales](#sprint-1-1709--0210-las-historias-originales)
  - [Sprint 2 (02/10 – 16/10): primeras historias en desarrollo](#sprint-2-0210--1610-primeras-historias-en-desarrollo)
  - [Sprint 3 (20/10 – 03/11): la web](#sprint-3-2010--0311-la-web)
  - [Sprint 4 (03/11 – 17/11): la tarjeta de transporte y el análisis](#sprint-4-0311--1711-la-tarjeta-de-transporte-y-el-análisis)
  - [Sprint 5 (17/11 – 01/12): las revisiones](#sprint-5-1711--0112-las-revisiones)
  - [Sprint 6 (01/12 – 15/12): especificación técnica y cierre](#sprint-6-0112--1512-especificación-técnica-y-cierre)
  - [Cuándo se hizo cada historia](#cuándo-se-hizo-cada-historia)
  - [Registro de cambios de las historias](#registro-de-cambios-de-las-historias)
- [Tareas técnicas de cada historia de usuario](#tareas-técnicas-de-cada-historia-de-usuario)
  - [EP-01 · Planificación de viajes y consulta de horarios](#ep-01--planificación-de-viajes-y-consulta-de-horarios)
    - [US-001 — Encontrar una ruta entre dos lugares · Kanban: Completada](#us-001--encontrar-una-ruta-entre-dos-lugares--kanban-completada)
    - [US-002 — Comparar rutas alternativas · Kanban: Completada](#us-002--comparar-rutas-alternativas--kanban-completada)
    - [US-011 — Planificar un viaje a una hora concreta · Kanban: Completada](#us-011--planificar-un-viaje-a-una-hora-concreta--kanban-completada)
    - [US-028 — Buscar rutas que se ajusten a mis necesidades de accesibilidad · Kanban: Pendiente](#us-028--buscar-rutas-que-se-ajusten-a-mis-necesidades-de-accesibilidad--kanban-pendiente)
    - [US-004 — Consultar las próximas llegadas a una estación · Kanban: Completada](#us-004--consultar-las-próximas-llegadas-a-una-estación--kanban-completada)
    - [US-034 — Ver el precio del billete de una ruta · Kanban: Completada](#us-034--ver-el-precio-del-billete-de-una-ruta--kanban-completada)
  - [EP-04 · Administración de la red de transporte](#ep-04--administración-de-la-red-de-transporte)
    - [US-005 — Añadir líneas y estaciones · Kanban: Pendiente](#us-005--añadir-líneas-y-estaciones--kanban-pendiente)
    - [US-006 — Modificar y retirar estaciones y conexiones · Kanban: Pendiente](#us-006--modificar-y-retirar-estaciones-y-conexiones--kanban-pendiente)
  - [EP-05 · Análisis y mejora de la movilidad](#ep-05--análisis-y-mejora-de-la-movilidad)
    - [US-007 — Analizar los viajes más buscados · Kanban: Pendiente](#us-007--analizar-los-viajes-más-buscados--kanban-pendiente)
    - [US-008 — Identificar zonas mal comunicadas · Kanban: Completada](#us-008--identificar-zonas-mal-comunicadas--kanban-completada)
    - [US-009 — Estudiar una parada nueva · Kanban: Pendiente](#us-009--estudiar-una-parada-nueva--kanban-pendiente)
    - [US-029 — Comparar indicadores entre dos periodos · Kanban: Completada](#us-029--comparar-indicadores-entre-dos-periodos--kanban-completada)
    - [US-030 — Ver cómo afectan las incidencias al servicio · Kanban: Completada](#us-030--ver-cómo-afectan-las-incidencias-al-servicio--kanban-completada)
  - [EP-07 · Interfaz de movilidad y seguimiento en tiempo real](#ep-07--interfaz-de-movilidad-y-seguimiento-en-tiempo-real)
    - [👤 US-012 — Ver la red y los trenes en un mapa · Fusionada el 06/12/2026 en US-023 y US-024](#-us-012--ver-la-red-y-los-trenes-en-un-mapa--fusionada-el-06122026-en-us-023-y-us-024)
    - [US-019 — Pantalla principal organizada · Kanban: Completada](#us-019--pantalla-principal-organizada--kanban-completada)
    - [US-020 — Buscar estaciones y direcciones · Kanban: Completada](#us-020--buscar-estaciones-y-direcciones--kanban-completada)
    - [US-021 — Formulario de búsqueda de ruta · Kanban: Completada](#us-021--formulario-de-búsqueda-de-ruta--kanban-completada)
    - [US-022 — Ver los resultados de una ruta de forma comprensible · Kanban: Completada](#us-022--ver-los-resultados-de-una-ruta-de-forma-comprensible--kanban-completada)
    - [US-023 — Explorar la red en un mapa interactivo · Kanban: Completada](#us-023--explorar-la-red-en-un-mapa-interactivo--kanban-completada)
    - [US-024 — Ver los trenes en tiempo real en el mapa · Kanban: Completada](#us-024--ver-los-trenes-en-tiempo-real-en-el-mapa--kanban-completada)
    - [US-025 — Ver el detalle de una estación · Kanban: Completada](#us-025--ver-el-detalle-de-una-estación--kanban-completada)
    - [US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Kanban: Completada](#us-026--usar-la-app-en-cualquier-dispositivo-y-con-ayudas-de-accesibilidad--kanban-completada)
    - [US-031 — Ver avisos de incidencias dentro de la app · Kanban: Completada](#us-031--ver-avisos-de-incidencias-dentro-de-la-app--kanban-completada)
    - [US-032 — Entender los errores, los resultados vacíos y los datos antiguos · Kanban: Completada](#us-032--entender-los-errores-los-resultados-vacíos-y-los-datos-antiguos--kanban-completada)
    - [US-038 — Avisar de una incidencia que estoy viendo · Kanban: Completada](#us-038--avisar-de-una-incidencia-que-estoy-viendo--kanban-completada)
  - [EP-08 · Cuentas, personalización y alertas](#ep-08--cuentas-personalización-y-alertas)
    - [US-013 — Crear una cuenta e iniciar sesión · Kanban: Completada](#us-013--crear-una-cuenta-e-iniciar-sesión--kanban-completada)
    - [US-014 — Guardar estaciones favoritas · Kanban: Completada](#us-014--guardar-estaciones-favoritas--kanban-completada)
    - [US-015 — Guardar rutas habituales · Kanban: Completada](#us-015--guardar-rutas-habituales--kanban-completada)
    - [US-027 — Indicar mi tarjeta y mi título de transporte · Kanban: Completada](#us-027--indicar-mi-tarjeta-y-mi-título-de-transporte--kanban-completada)
    - [US-016 — Elegir mis líneas frecuentes · Kanban: Completada](#us-016--elegir-mis-líneas-frecuentes--kanban-completada)
    - [US-018 — Recibir un email cuando hay una incidencia en mis líneas · Kanban: Pendiente](#us-018--recibir-un-email-cuando-hay-una-incidencia-en-mis-líneas--kanban-pendiente)
- [Tareas de mantenimiento](#tareas-de-mantenimiento)
- [Recuento de tareas](#recuento-de-tareas)
- [Fallos que se arreglaron primero](#fallos-que-se-arreglaron-primero)
- [Glosario de términos técnicos](#glosario-de-términos-técnicos)
- [Resumen](#resumen)

---

## Tipos de elemento y cómo se numeran

| Marca | Tipo | Qué es | Línea obligatoria | Ejemplo |
|---|---|---|---|---|
| 👤 | **Historia de usuario** | Lo que quiere un actor (viajero, analista o gestor). Está en [Historias de usuario](historias_de_usuario). | **Se apoya en (backlog técnico):** el elemento técnico que necesita, si lo hay | US-001 |
| 🔗 | **Elemento técnico vinculado a historias** | Trabajo técnico sin actor que **una o varias historias necesitan** para cumplir sus criterios. No es una historia. | **Da soporte a:** las historias que lo necesitan | US-003, US-010, US-017 |
| ⚙️ | **Elemento técnico solo de backlog** | Trabajo técnico que **ninguna historia pide**: nace de un riesgo, una decisión del equipo o mantenimiento. | **Origen:** riesgo, decisión o mantenimiento | US-033, TT-M.1 |

**Numeración**

- Los elementos técnicos existentes conservan su número `US-0XX` porque el Kanban, los commits y los documentos de los sprints ya lo usan. La marca 🔗 o ⚙️ en el título evita confundirlos con historias.
- Los elementos técnicos **nuevos** usarán el prefijo `TEC-` con su propia numeración (TEC-001, TEC-002…). El prefijo `US-` queda solo para historias de usuario. Así no vuelve a pasar lo de US-033 (técnica) y US-034 (historia).
- **Tareas técnicas:**
  - `T-0XX.n`: tarea número *n* de la historia de usuario US-0XX (por ejemplo, `T-004.3`).
  - `TT-0XX.n`: tarea número *n* del elemento técnico US-0XX (por ejemplo, `TT-033.2`).
  - `TT-M.n`: tarea de mantenimiento sin historia ni elemento técnico.

**Estado de cada tarea** (comprobado leyendo el código de la rama principal; el código está cerrado desde el 07/12/2026, así que es el estado final):

- ✅ **Hecha:** está en el código y se ha visto dónde.
- ⬜ **Falta:** no hay código para ella, o el código no hace lo que pide el criterio.
- 🔍 **Comprobar:** hay código, pero solo se puede confirmar abriendo la app (anchos de pantalla, tiempos, teclado…).

Cuando dos historias necesitan el mismo trabajo, la tarea aparece en las dos con la nota «misma tarea que T-0XX.n». No es una dependencia: es trabajo que basta con hacer una vez.

---

## Backlog final ordenado

El orden es el del backlog en el momento del cierre: primero lo que sostiene la app (datos y cálculo de rutas), después las historias `Must`, `Should` y `Could`. El estado es el del [Kanban](https://github.com/orgs/RENFE-IS-1/projects/1) a 12/12/2026. Los elementos técnicos enlazan a su descripción completa en [Historias de usuario](historias_de_usuario#historias-solo-en-el-product-backlog).

| Orden | ID | Título | Tipo | Prioridad | Talla | Estado (Kanban) | Se apoya en / Da soporte a |
|---|---|---|---|---|---|---|---|
| 1 | [US-033](historias_de_usuario#us-033--mantener-los-horarios-siempre-al-día-técnico-solo-de-backlog) | Mantener los horarios siempre al día | ⚙️ Solo backlog | Must | L | Completada | Origen: riesgo R01 |
| 2 | [US-003](historias_de_usuario#us-003--obtener-los-datos-de-renfe-técnico-vinculado) | Obtener los datos de Renfe | 🔗 Vinculado | Must | L | Completada | Da soporte a US-004, 012, 023, 024, 025, 032 |
| 3 | [US-010](historias_de_usuario#us-010--calcular-rutas-con-los-horarios-técnico-vinculado) | Calcular rutas con los horarios | 🔗 Vinculado | Must | XL | Completada | Da soporte a US-001, 002, 011, 022, 027, 028, 034 |
| 4 | US-001 | Encontrar una ruta entre dos lugares | 👤 Historia | Must | XL | Completada | Se apoya en US-010 |
| 5 | US-020 | Buscar estaciones y direcciones | 👤 Historia | Must | M | Completada | — |
| 6 | US-021 | Formulario de búsqueda de ruta | 👤 Historia | Must | M | Completada | — |
| 7 | US-022 | Ver los resultados de una ruta de forma comprensible | 👤 Historia | Must | M | Completada | Se apoya en US-010 |
| 8 | US-026 | Usar la app en cualquier dispositivo y con ayudas de accesibilidad | 👤 Historia | Must | L | Completada | — |
| 9 | US-019 | Pantalla principal organizada | 👤 Historia | Must | M | Completada | — |
| 10 | US-032 | Entender los errores, los resultados vacíos y los datos antiguos | 👤 Historia | Must | L | Completada | Se apoya en US-003 |
| 11 | US-011 | Planificar un viaje a una hora concreta | 👤 Historia | Should | L | Completada | Se apoya en US-010 |
| 12 | US-002 | Comparar rutas alternativas | 👤 Historia | Should | M | Completada | Se apoya en US-010 |
| 13 | US-004 | Consultar las próximas llegadas a una estación | 👤 Historia | Should | M | Completada | Se apoya en US-003 |
| 14 | US-023 | Explorar la red en un mapa interactivo | 👤 Historia | Should | L | Completada | Se apoya en US-003 y US-017 |
| 15 | US-024 | Ver los trenes en tiempo real en el mapa | 👤 Historia | Should | L | Completada | Se apoya en US-003 |
| 16 | US-012 | Ver la red y los trenes en un mapa | 👤 Historia | Should | XL | Fusionada | Fusionada el 06/12/2026 en US-023 y US-024 (D-01); no suma puntos |
| 17 | US-034 | Ver el precio del billete de una ruta | 👤 Historia | Should | S | Completada | Se apoya en US-010 |
| 18 | US-027 | Indicar mi tarjeta y mi título de transporte | 👤 Historia | Should | L | Completada | Se apoya en US-010 |
| 19 | US-025 | Ver el detalle de una estación | 👤 Historia | Should | M | Completada | Se apoya en US-003 y US-017 |
| 20 | US-030 | Ver cómo afectan las incidencias al servicio | 👤 Historia | Should | M | Completada | Se apoya en US-017 |
| 21 | [US-017](historias_de_usuario#us-017--detectar-incidencias-en-las-líneas-técnico-vinculado) | Detectar incidencias en las líneas | 🔗 Vinculado | Should | L | Completada | Da soporte a US-018, 023, 025, 029, 030, 031 |
| 22 | US-031 | Ver avisos de incidencias dentro de la app | 👤 Historia | Should | L | Completada | Se apoya en US-017 |
| 23 | US-013 | Crear una cuenta e iniciar sesión | 👤 Historia | Should | XL | Completada | — |
| 24 | US-029 | Comparar indicadores entre dos periodos | 👤 Historia | Should | L | Completada | Se apoya en US-017 |
| 25 | US-028 | Buscar rutas que se ajusten a mis necesidades de accesibilidad | 👤 Historia | Should | M | Pendiente | Se apoya en US-010 |
| 26 | US-016 | Elegir mis líneas frecuentes | 👤 Historia | Could | M | Completada | — |
| 27 | US-018 | Recibir un email cuando hay una incidencia en mis líneas | 👤 Historia | Could | M | Pendiente | Se apoya en US-017 |
| 28 | US-008 | Identificar zonas mal comunicadas | 👤 Historia | Could | L | Completada | — |
| 29 | US-014 | Guardar estaciones favoritas | 👤 Historia | Could | S | Completada | — |
| 30 | US-015 | Guardar rutas habituales | 👤 Historia | Could | S | Completada | — |
| 31 | US-005 | Añadir líneas y estaciones | 👤 Historia | Could | L | Pendiente | — (no completada por falta de tiempo; D-02) |
| 32 | US-006 | Modificar y retirar estaciones y conexiones | 👤 Historia | Could | L | Pendiente | — (no completada por falta de tiempo; D-02) |
| 33 | US-007 | Analizar los viajes más buscados | 👤 Historia | Could | XL | Pendiente | — (no completada por falta de tiempo; D-03) |
| 34 | US-009 | Estudiar una parada nueva | 👤 Historia | Could | XL | Pendiente | — (no completada por falta de tiempo; D-04) |
| 35 | US-038 | Avisar de una incidencia que estoy viendo | 👤 Historia | Could | S | Completada | Se apoya en US-017 |
| 36 | TT-M.1 a TT-M.8 | Tareas de mantenimiento | ⚙️ Solo backlog | Should | — | Sin tarjeta | Origen: revisión del código del 04/12 |

---

## Evolución del backlog

Las historias de usuario cambiaron mucho durante el proyecto, y con ellas el backlog. Este apartado cuenta, sprint a sprint, qué entró, qué salió, qué cambió y por qué. Las fechas salen del [diario de trabajo](diario_de_trabajo) y del historial de la wiki; las historias de cada sprint están en sus [plannings](sprint_1_planning) y [Sprint Backlogs](backlogs_de_los_sprints).

### Sprint 1 (17/09 – 02/10): las historias originales

El primer sprint consistió sobre todo en definir el proyecto y escribir las historias, sin implementar ninguna. En una primera discusión salieron las nueve primeras (US-001 a US-009: rutas, llegadas, datos de Renfe, administración de la red y análisis de la movilidad) y en una segunda otras nueve (US-010 a US-018: rutas por horario, planificar a una hora, mapa en tiempo real, cuentas, favoritos y alertas), con las que se cerraron las historias originales (versiones 0.1 y 0.2 del 29/09). Pedro redactó y ordenó el primer documento, e Íñigo lo amplió.

### Sprint 2 (02/10 – 16/10): primeras historias en desarrollo

Se eligieron US-003 (datos de Renfe) y la primera fase de US-001 (encontrar las estaciones). El backlog no cambió.

### Sprint 3 (20/10 – 03/11): la web

Al terminar la especificación técnica general nos dimos cuenta de que las historias no amparaban bien la implementación de la web, que era de lo que iba a tratar el sprint. El 24/10 entraron **US-019 a US-026** en una épica nueva para la web (EP-10: pantalla principal, buscador, formulario, resultados, mapa, trenes en tiempo real, detalle de estación y accesibilidad). Ese mismo día las historias US-001 a US-026 recibieron por primera vez prioridad (P0, P1, P2) y tamaño en puntos.

### Sprint 4 (03/11 – 17/11): la tarjeta de transporte y el análisis

- **US-027 (03/11).** En la review del Sprint 3 el profesor recomendó tener en cuenta la tarjeta de transporte del usuario para filtrar las rutas o avisar sobre ellas. Ese mismo día entró US-027, «Indicar mi tarjeta y mi título de transporte».
- **US-028 a US-032 (05/11).** Con la parte técnica más o menos terminada, dimos paso al objetivo principal del proyecto: diferenciarnos con el análisis. Los mapas comerciales ya calculan rutas, así que nuestra apuesta era que la app ofreciera algo que ellos no tienen. Entraron el análisis entre dos periodos (US-029) y el impacto de las incidencias (US-030), junto con historias que hacían la app más completa: rutas accesibles (US-028), avisos de incidencias dentro de la app (US-031) y errores comprensibles (US-032).
- **Las historias técnicas salen de la lista (05/11).** Obtener los datos de Renfe (US-003), calcular rutas con los horarios (US-010) y detectar incidencias (US-017) no tenían como objetivo al usuario sino al desarrollador. Pasaron a ser elementos técnicos del backlog. En la misma revisión se fusionaron las épicas que tenían muy pocas historias (versiones 1.2 y 1.3; ver [Cómo han ido cambiando las historias](historias_de_usuario#cómo-han-ido-cambiando-las-historias)).

### Sprint 5 (17/11 – 01/12): las revisiones

Hasta las revisiones de los grupos Apuestas y Taller (26 y 27/11) no entendíamos bien el uso del Product Backlog. La información la teníamos de forma interna, en el Kanban y en los plannings, pero no supimos cómo reflejarla bien en el backlog. Por eso, entre mediados de noviembre y las revisiones, el backlog casi no cambia aunque el desarrollo siguió.

A raíz de las revisiones, el 29/11 las prioridades pasaron a MoSCoW (`Must`, `Should`, `Could`, `Won't`) y los tamaños a tallas de camiseta con su equivalencia en horas y un límite de 14 horas para dividir una historia. La prioridad y la talla de cada historia, con su justificación, el uso de Fibonacci y la comparación con el esfuerzo real, se discuten en detalle en [Historias de usuario](historias_de_usuario) y su [Calibración de las tallas](historias_de_usuario#calibración-de-las-tallas).

### Sprint 6 (01/12 – 15/12): especificación técnica y cierre

- **US-033 (02/12), gestión de un riesgo.** Los horarios de Renfe solo cubren un mes, y si caducan la app deja de encontrar trenes: es el riesgo **R01** del [plan de gestión de riesgos](gestion_de_riesgos), uno de los más graves del proyecto durante noviembre. La forma de mitigarlo fue que la app descargara y validara los horarios sola al arrancar y cada día, en lugar de subirlos a mano (ver [R01](gestion_de_riesgos#31-r01--caducidad-de-los-horarios-gtfs-l-desde-el-0812-in-hasta-el-3011)). Como no lo pide ningún usuario, entró como elemento técnico solo de backlog, con el riesgo como origen.
- **US-034 (02–03/12), el precio del billete.** Al principio la app usaba precios inventados (1,70 € más 0,05 € por kilómetro) para poder ir probando las rutas, y el precio no tenía historia propia: era un criterio dentro de otras. Al preparar el cierre del código volvimos a ese tema y creímos que debía tener su historia, en parte por lo que pedían las actas de dividir las historias. Íñigo la añadió el 02/12 con el número US-033, que ya tenía el elemento técnico de los horarios, y el 03/12 se renumeró como US-034.
- **Especificación técnica de cada historia (04/12).** El acta del grupo Apuestas pidió transformar cada historia en funcionalidades técnicas para guiar el desarrollo. Tras el acta se implementó y mejoró la especificación técnica de las historias: cada una se dividió en tareas técnicas numeradas (`T-0XX.n`) con el criterio que cumplen y dónde están en el código, los elementos técnicos tienen las suyas (`TT-0XX.n`) y se añadieron las tareas de mantenimiento y el glosario. Es la [sección de tareas técnicas](#tareas-técnicas-de-cada-historia-de-usuario) de esta página. Al hacerlo salieron cinco fallos que se pusieron por delante de todo lo demás ([Fallos que se arreglaron primero](#fallos-que-se-arreglaron-primero)). Ese mismo día se publicó la versión 1.4 de las historias, que se cuenta en [Lo que nos dijeron las revisiones](historias_de_usuario#lo-que-nos-dijeron-las-revisiones).
- **Decisiones finales (06/12).** Para cerrar el proyecto en condiciones: US-012 se fusionó en US-023 y US-024 (D-01); las seis historias sin empezar se quedan en el backlog (D-02 a D-04); salieron el criterio 4 de US-010 (D-05) y los criterios de direcciones de US-001 y US-020, que pasaron a `Won't` (D-06); y entró **US-038**, que ya estaba hecha en el código sin historia que la cubriera. Las historias que se propusieron en esa revisión y no entraron están en [Historias propuestas que no entraron](historias_de_usuario#historias-propuestas-que-no-entraron). Todas las decisiones están en [Mejoras y decisiones](mejoras_y_decisiones).
- **Cierre (07/12).** Se actualizaron todas las tareas y el recuento, y se arreglaron los fallos.

### Cuándo se hizo cada historia

Por el mal manejo del Kanban y del backlog, hasta el Sprint 6 no fuimos conscientes de cuántas historias estaban a medias. Sabíamos que algunas lo estaban, pero no cuántas: al empezar el Sprint 6 el recuento era de 5 completas, 18 parciales y 9 pendientes ([Sprint 6 Planning](sprint_6_planning)). Una causa fueron los criterios de aceptación ambiguos, que permitían dar una historia por hecha «a medias» (ver [Criterios que se cumplen o no se cumplen](historias_de_usuario#criterios-que-se-cumplen-o-no-se-cumplen)).

Terminar las parciales se fue posponiendo. A medida que avanzaba el curso aparecían tareas nuevas que aumentaban el trabajo de cada sprint (la gestión de riesgos, las pruebas, las estimaciones, las revisiones), y a eso se sumaba que queríamos seguir añadiendo funcionalidades. Hasta las actas y el cierre del proyecto no se le dio la prioridad debida: en el Sprint 6, después de reescribir los criterios (04/12), se terminaron casi todas en dos días.

Por eso cada historia tiene tres fechas:

- **Entrada:** el día del primer commit de la historia.
- **Salida:** el día del último commit de su desarrollo, sin contar el cierre. Muchas veces coincide con la entrada.
- **Cierre:** los días en que se terminaron sus criterios pendientes en el Sprint 6 (06 y 07/12), si hizo falta.

Las fechas salen del historial de git y del [diario de trabajo](diario_de_trabajo). Un commit que toca varias historias cuenta para todas.

| Historia | Entrada | Salida | Cierre |
|---|---|---|---|
| US-001 | 06/10 | 07/10 | — |
| US-002 | 06/10 | 09/10 | 06–07/12 |
| 🔗 US-003 | 06/10 | 01/12 | 07/12 |
| US-004 | 06/10 | 06/10 | — |
| US-008 | 29/11 | 30/11 | 07/12 |
| 🔗 US-010 | 06/10 | 02/12 | 06/12 |
| US-011 | 09/10 | 03/12 | 06–07/12 |
| US-012 | 11/11 | 16/11 | Fusionada el 06/12 en US-023 y US-024 |
| US-013 | 13/11 | 22/11 | 07/12 |
| US-014 | 16/11 | 16/11 | 06/12 |
| US-015 | 16/11 | 16/11 | 06–07/12 |
| US-016 | 30/11 | 30/11 | — |
| 🔗 US-017 | 22/11 | 30/11 | 07/12 |
| US-019 | 22/10 | 23/10 | 07/12 |
| US-020 | 22/10 | 02/12 | 06–07/12 |
| US-021 | 22/10 | 23/10 | 07/12 |
| US-022 | 22/10 | 03/12 | 07/12 |
| US-023 | 24/10 | 11/11 | — |
| US-024 | 11/11 | 16/11 | 06–07/12 |
| US-025 | 22/10 | 03/12 | — |
| US-026 | 15/11 | 15/11 | 07/12 |
| US-027 | 03/12 | 03/12 | 06/12 |
| US-029 | 06/12 | 07/12 | — |
| US-030 | 29/11 | 02/12 | 07/12 |
| US-031 | 29/11 | 01/12 | 07/12 |
| US-032 | 03/12 | 03/12 | 07/12 |
| ⚙️ US-033 | 30/11 | 30/11 | — |
| US-034 | 02/12 | 02/12 | 06–07/12 |
| US-038 | 24/11 | 24/11 | 07/12 |

US-005, US-006, US-007, US-009, US-018 y US-028 no tienen fechas porque no se empezaron.

> **Nota para la evaluación de IS1** *(es una reflexión académica; si el repositorio se publica, se quita)*. Somos conscientes de que esta forma de llevar las historias no fue la óptima, pero de eso trata la asignatura. No empezamos sabiendo gestionar un proyecto de forma ideal: su propio avance nos enseñó a dar prioridad a cosas que creíamos secundarias, como mantener el backlog y el Kanban al día o cerrar una historia antes de empezar otra. Es lo que aplicaremos en el segundo cuatrimestre.

### Registro de cambios de las historias

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 2026-09-29 | Creación del borrador inicial |
| 0.2 | 2026-09-29 | Añadidas US-010 a US-018 y las épicas EP-07 a EP-09: planificación por hora, mapa en tiempo real, cuentas de usuario y alertas de incidencias |
| 1.1 | 2026-11-03 | Añadida US-027 para registrar la tarjeta o el título de transporte y comprobar la validez zonal de las rutas |
| 1.2 | 2026-11-05 | Revisados los actores; reclasificadas las historias técnicas como elementos del Product Backlog; unificadas EP-05 y EP-06; ampliado el alcance de EP-08 para incluir la personalización de la cuenta |
| 1.3 | 2026-11-05 | Fusionadas EP-01 con EP-03, EP-07 con EP-10 y EP-08 con EP-09; retirada EP-02 de esta copia; añadidas historias de accesibilidad de rutas, análisis temporal e impacto de incidencias, avisos dentro de la aplicación y estados de error y actualización |
| 1.4 | 2026-12-04 | Se registran cambios anteriores que no estaban en esta tabla: US-034 (precio del billete), escala de tallas con horas y reflexiones sobre la estimación. Revisión de todas las historias: criterios sin ambigüedad (se responden con sí o no), sin palabras técnicas en el texto de la historia, razón de la prioridad y de la talla, crítica (ambigüedad y longitud) y justificación INVEST de cada una. Épicas con definición formal. Definiciones comunes. «Dependencias» sustituidas por «Épica» y «Se apoya en (backlog técnico)». US-019 a US-026, US-031 y US-032 colocadas en EP-07, y US-034 en EP-01. Estado de cada historia tomado del Kanban. Correcciones de texto que no cambian el estado: US-011 «hasta 5 opciones» y US-002 ordenar por precio. Títulos de US-001, US-007, US-009, US-012, US-019, US-020, US-022, US-023, US-024, US-025, US-026, US-029, US-030, US-031, US-032, US-013, US-015, US-027, US-016 y US-018 simplificados. Las propuestas de cambio de alcance están en [Mejoras y decisiones pendientes](mejoras_y_decisiones) |
| 1.5 | 2026-12-06 | US-023: se retiran los criterios 6 (incidencias en el mapa) y 7 (tiempos de carga y respuesta) por decisión del equipo. US-012 se fusiona en US-023 y US-024 (decisión D-01). US-002: criterio 1 reescrito para que se pueda cumplir siempre |
| 1.6 | 2026-12-06 | US-011: criterio 6 reescrito para indicar el primer tren disponible en lugar de los botones «desde las 06:00» y «día siguiente» (decisión D-08) |
| 1.7 | 2026-12-06 | Nueva US-038 (avisar de una incidencia que estoy viendo), talla S, en EP-07. Ya estaba hecha en el código sin historia que la cubriera |
| 1.8 | 2026-12-06 | US-001 (criterios 2, 3 y 5) y US-020 (direcciones de los criterios 1 y 2): `Won't` por la decisión D-06; las historias quedan para estaciones |
| 1.9 | 2026-12-08 | Talla estimada frente a esfuerzo real en las historias completadas («Estimada frente a real») y nueva sección [Calibración de las tallas](historias_de_usuario#calibración-de-las-tallas). Las tallas originales no cambian |
| 1.10 | 2026-12-12 | «Estimada frente a real» y filas de la [Calibración de las tallas](historias_de_usuario#calibración-de-las-tallas) para las 17 historias y elementos técnicos completados después del 08/12 (US-001, 002, 003, 004, 010, 011, 016, 020 a 025, 027, 029, 030 y 034) |
| 1.11 | 2026-12-12 | «Estado en el Kanban» de cada historia actualizado al Kanban a 12/12/2026 (antes, a 04/12/2026) |
| 1.12 | 2026-12-12 | Cuestiones pendientes que ya responde el código o una decisión (D-06, D-09), marcadas como resueltas en 16 historias y elementos técnicos; las preguntas sobre funciones futuras siguen abiertas |

---

## Tareas técnicas de cada historia de usuario

Cada historia se divide en tareas técnicas con el criterio de aceptación que cumplen y el sitio del código donde están. Las tareas de los elementos técnicos están en su descripción, en [Historias de usuario](historias_de_usuario#historias-solo-en-el-product-backlog).

Las tareas de una historia que el código ya cumple salen todas ✅. Las de una historia a la que le falta algo dejan ⬜ justo en lo que falta. Las de una historia pendiente son las mínimas para cumplir sus criterios. El estado de la historia lo marca el Kanban, no esta tabla.

### EP-01 · Planificación de viajes y consulta de horarios
<details>
<summary><b>Ver las historias de usuario de EP-01</b></summary>

#### US-001 — Encontrar una ruta entre dos lugares · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-001.1 | `GET /api/rutas?origen=&destino=` con el nombre de la estación | 1, 4 | ✅ | `RutasController.rutas` |
| T-001.2 | Pasar el nombre escrito a una estación y avisar si hay varias parecidas | 1 | ✅ | `RutasController.estacion` |
| T-001.3 | Explicar el motivo cuando no hay ruta | 6 | ✅ | `GET /api/rutas/motivo-sin-ruta` |
| T-001.4 | Enseñar todos los tramos: línea, estación de subida y de bajada, horas y duración | 7 | ✅ | Tramos en `index.html` |
| T-001.5 | Aceptar coordenadas como origen o destino (`origenLat`, `origenLon`, `destinoLat`, `destinoLon`) | 2 | `Won't` | D-06 |
| T-001.6 | Buscar las 3 estaciones más cercanas a un punto a 1 km o menos | 3 | `Won't` | D-06 |
| T-001.7 | Añadir un tramo andando al principio y al final (minutos = metros / 75, unos 4,5 km/h) | 5 | `Won't` | D-06 |
| T-001.8 | En la web, elegir el punto tocando el mapa **o** con la ubicación del dispositivo (basta una) | 2 | `Won't` | D-06 |
| T-001.9 | Prueba: desde un punto a 300 m de una estación conocida sale un tramo andando más el tren | 2, 3, 5 | `Won't` | D-06 |

#### US-002 — Comparar rutas alternativas · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-002.1 | Devolver hasta 5 alternativas | 1 | ✅ | `MAX_OPCIONES` en `ServicioBuscadorRutas` |
| T-002.2 | Calcular la duración total de cada alternativa | 2 | ✅ | `Ruta` |
| T-002.3 | Enseñar cambios y tramos andando en cada tarjeta | 3 | ✅ | `index.html` |
| T-002.4 | Ordenar por tiempo, precio o cambios | 5 | ✅ | `ComparadoresRuta` |
| T-002.5 | Calcular en el servidor las ventajas de cada alternativa: «Más rápida», «Más barata», «Menos cambios», «Sin tramos a pie» (campo `ventajas` en `Ruta`) | 1 | ✅ | `ServicioComparadorRutas.marcarVentajas` (`868f38f`); `VentajasRutaTest` |
| T-002.6 | Pintar esas ventajas como etiquetas con texto en cada tarjeta | 1 | ✅ | `htmlVentajasRuta` en `index.html` |
| T-002.7 | Sumar los retrasos en tiempo real y las esperas de los cambios a la duración | 4 | ✅ | Prueba `aplicaRetrasosRenfeAlSeleccionarElTrenYMostrarLaRuta` |
| T-002.8 | Enseñar en cada alternativa las incidencias activas de sus líneas | 4 | ✅ | `mostrarIncidenciasEnRutas` (02/12) |
| T-002.9 | Etiquetar cada alternativa como «Horario previsto» o «Tiempo real» con su hora | 6 | ✅ | Misma tarea que T-022.5 |
| T-002.10 | *Mejora opcional:* ordenar también por minutos andando | — | ⬜ | |
| T-002.11 | Si dos rutas empatan en el criterio elegido, va primero la que llega antes | — | ✅ | La lista se ordena primero por llegada y el segundo orden lo respeta |

#### US-011 — Planificar un viaje a una hora concreta · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-011.1 | Parámetro `salida` (fecha y hora) en `/api/rutas`; si no viene, la hora actual | 1 | ✅ | `RutasController.rutas` |
| T-011.2 | Parámetro `modo=salida` o `modo=llegada` y búsqueda «llegar antes de» | 1, 4 | ✅ | `buscarRutasLlegadaAntes` |
| T-011.3 | Campos de fecha, hora y «salir / llegar» en el formulario | 1 | ✅ | `fechaRuta`, `horaRuta`, `modoBusquedaRuta` |
| T-011.4 | Origen y destino con el buscador del formulario de rutas | 2 | ✅ | Formulario de rutas |
| T-011.5 | Mostrar como máximo 5 opciones (criterio corregido de 3 a 5 en la v1.4) | 3, 4 | ✅ | `MAX_OPCIONES = 5` |
| T-011.6 | **No reordenar por duración:** al salir, por hora de llegada; al llegar, de la salida más tardía a la más temprana | 3, 4 | ✅ | 07/12 (`58d0a55`): `ComparadoresRuta.para`; pruebas en `ComparadoresRutaTest` |
| T-011.7 | Cada opción enseña salida, llegada, trenes, cambios, esperas y tramos andando | 5 | ✅ | Tarjetas de US-022 |
| T-011.8 | Si no hay trenes, indicar el primer tren disponible en 7 días, con botón para buscarlo, y botón «1 hora más tarde» (criterio reescrito el 06/12, D-08) | 6 | ✅ | `buscarPrimeraSalidaDisponible` y `/api/rutas/motivo-sin-ruta` (`e441fea`, con pruebas). Comprobado el 07/12 a las 23:55: Atocha → Alcalá propone el primer tren de la mañana (05:14) y, sin ruta, el motivo trae la primera salida disponible |
| T-011.9 | Texto «Horario previsto» o «Tiempo real» junto a las horas | 7 | ✅ | Misma tarea que T-022.5 |
| T-011.10 | Pruebas del controlador con `modo=llegada` y con un modo no válido (error 400) | 1 | ✅ | `RutasControllerIntegrationTest` |

#### US-028 — Buscar rutas que se ajusten a mis necesidades de accesibilidad · Kanban: Pendiente

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-028.1 | Investigación de 2 h como máximo: confirmar que `stops.txt` trae `wheelchair_boarding` (la revisión del 03/12 contó 588 estaciones sí y 559 no) y apuntarlo en la wiki | 2 | ⬜ |
| T-028.2 | Leer ese campo al cargar los horarios y guardarlo en `Estacion` como SÍ / NO / DESCONOCIDO | 2 | ⬜ |
| T-028.3 | Parámetros `soloAccesibles` y `maxMinutosAPie` (5, 10 o 15) en `/api/rutas` | 1 | ⬜ |
| T-028.4 | Descartar rutas con alguna estación NO o DESCONOCIDO cuando se pide `soloAccesibles` | 3 | ⬜ |
| T-028.5 | Si ninguna ruta cumple, mensaje «Ninguna ruta cumple tus opciones» y botón «Quitar opciones» | 4 | ⬜ |
| T-028.6 | Casillas en el formulario, etiqueta por estación y pruebas de los tres valores | 1–4 | ⬜ |

#### US-004 — Consultar las próximas llegadas a una estación · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-004.1 | `GET /api/estaciones/{id}/llegadas` con las próximas llegadas | 1, 2, 3 | ✅ | `RutasController.llegadas` |
| T-004.2 | Línea y destino en cada llegada | 4 | ✅ | `LlegadaDTO` |
| T-004.3 | Hora de consulta y de actualización de los datos | 5 | ✅ | `ultimaActualizacion`, «Consultado a las…» |
| T-004.4 | Marcar como tiempo real solo si Renfe manda datos de ese tren | 6 | ✅ | `ConsultaLlegadas` |
| T-004.5 | Prueba: una llegada sin datos de Renfe sale como horario previsto | 6 | ✅ | `ConsultaLlegadasTest.soloEsTiempoRealElTrenConDatosDeRenfe` |
| T-004.6 | Si no hay llegadas, decir por qué (cuatro motivos) | 7 | ✅ | `MotivoSinLlegadas` |

#### US-034 — Ver el precio del billete de una ruta · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-034.1 | Tabla oficial de precios por número de zonas | 1 | ✅ | `TarifasCercanias` |
| T-034.2 | Contar todas las zonas atravesadas, también las de en medio, y enseñarlas junto al precio | 2 | ✅ | `TarifasCercanias`, `zonas_cercanias.csv` |
| T-034.3 | Un solo precio para todo el viaje aunque haya cambios | 3 | ✅ | Prueba `precioDeUnaRutaConTransbordo_unSoloBilletePorZonas` |
| T-034.4 | Billete de Zona Verde (8,70 €) sumado si el viaje usa la C9 | 4 | ✅ | `PRECIO_ZONA_VERDE` |
| T-034.5 | Sin ninguna zona conocida, «Precio no disponible» y al final al ordenar por precio | 5 | ✅ | Prueba `sinZonasConocidas_laRutaNoTienePrecio` |
| T-034.6 | *Mejora:* poner también los precios en un archivo de configuración (las zonas ya están en `zonas_cercanias.csv`) | — | ✅ | 07/12 (`c906d98`): `tarifas/precios_cercanias.csv`; prueba `preciosLeidosDelArchivo` |
| T-034.7 | **Volver a devolver «Precio no disponible» cuando alguna estación del viaje no tiene zona** (fallo del 03/12) | 5 | ✅ | `TarifasCercanias.calcular` hace `if (zona == null) continue;`; arreglado el 06/12 (`aba945a`); pasa `TarifasCercaniasTest.estacionSinZona_sinPrecio` |
</details>

### EP-04 · Administración de la red de transporte
<details>
<summary><b>Ver las historias de usuario de EP-04</b></summary>

#### US-005 — Añadir líneas y estaciones · Kanban: Pendiente

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-005.1 | Tipo de cuenta gestor y cuentas de gestor creadas fuera del registro público | 1, 7 | ✅ (hecho en US-013) |
| T-005.2 | Tablas `LineaGestionada` y `EstacionGestionada` (código, nombre, coordenadas, color) | 2 | ⬜ |
| T-005.3 | `POST /api/gestion/lineas` y `POST /api/gestion/estaciones` solo para gestores (401 sin sesión, 403 con otro tipo de cuenta) | 1 | ⬜ |
| T-005.4 | Asociar estaciones a una línea en orden de recorrido | 3 | ⬜ |
| T-005.5 | Validar código repetido (409), campos vacíos (400) y estaciones que no existen | 4, 5 | ⬜ |
| T-005.6 | Estado BORRADOR / PUBLICADO y `POST …/publicar` | 6 | ⬜ |
| T-005.7 | Formulario mínimo para gestores y pruebas | 1–6 | ⬜ |

#### US-006 — Modificar y retirar estaciones y conexiones · Kanban: Pendiente

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-006.1 | `PUT` para cambiar nombre, ubicación y líneas de una estación | 1 | ⬜ |
| T-006.2 | Tabla de cambios andando entre estaciones con sus minutos | 2 | ⬜ |
| T-006.3 | `DELETE` que marca como retirada (no borra) y la excluye de rutas y mapa | 3 | ⬜ |
| T-006.4 | Antes de retirar, contar líneas, conexiones y rutas guardadas afectadas y pedir confirmación | 4 | ⬜ |
| T-006.5 | Tabla de cambios (quién, cuándo, valor anterior) y vista de los últimos 50 | 5 | ⬜ |
| T-006.6 | Control de acceso solo para gestores y pruebas | 1–6 | ⬜ |
</details>

### EP-05 · Análisis y mejora de la movilidad
<details>
<summary><b>Ver las historias de usuario de EP-05</b></summary>

#### US-007 — Analizar los viajes más buscados · Kanban: Pendiente

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-007.1 | Guardar cada búsqueda de ruta **sin datos del usuario** (origen, destino, fecha y hora) | 1 | ⬜ |
| T-007.2 | `GET /api/analisis/desplazamientos?desde=&hasta=&franja=`, solo analistas | 2, 3, 5 | ⬜ |
| T-007.3 | Los 10 pares más buscados con su número de búsquedas y duración media según el horario previsto | 3, 4 | ⬜ |
| T-007.4 | Total de búsquedas del periodo y aviso de muestra pequeña (menos de 30) | 6 | ⬜ |
| T-007.5 | Texto fijo sobre duraciones del horario previsto | 7 | ⬜ |
| T-007.6 | Añadir a la política de privacidad que se guardan búsquedas sin datos personales | 8 | ⬜ |
| T-007.7 | Tabla en la pestaña «Análisis» y pruebas | 2–7 | ⬜ |

#### US-008 — Identificar zonas mal comunicadas · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-008.1 | `POST /api/analisis/accesibilidad`, solo analistas | 1 | ✅ | `AnalisisController` |
| T-008.2 | Estaciones y líneas en el radio, minutos andando, trenes por hora y tiempo hasta el destino | 2, 3 | ✅ | `ServicioAccesibilidadZonas` |
| T-008.3 | Marcar zonas mal comunicadas con el umbral que incumplen | 4 | ✅ | `InformeAccesibilidadZonas` |
| T-008.4 | Comparar zonas y franjas | 5 | ✅ | |
| T-008.5 | Explicar indicadores, umbrales y supuestos en la respuesta | 6, 7 | ✅ | |
| T-008.6 | Pantalla del analista | 8 | ✅ | Pestaña «Análisis» de `index.html` (30/11) |
| T-008.7 | Pruebas con base de datos en memoria | — | ✅ | `ServicioAccesibilidadZonasTest` (21 pruebas) |

#### US-009 — Estudiar una parada nueva · Kanban: Pendiente

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-009.1 | Escenario: copia en memoria de la red con una parada propuesta, sin tocar la red real | 1, 2 | ⬜ |
| T-009.2 | Repetir los indicadores de zonas sobre el escenario (reutilizar `ServicioAccesibilidadZonas`) | 3 | ⬜ |
| T-009.3 | Tabla antes / después por zona | 4 | ⬜ |
| T-009.4 | Texto fijo «Resultado aproximado…» | 5 | ⬜ |
| T-009.5 | Pantalla y pruebas | 1–5 | ⬜ |

#### US-029 — Comparar indicadores entre dos periodos · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-029.1 | Aceptar dos periodos e indicador en `GET /api/analisis/comparacion` (minutos con incidencia por línea o trenes por hora por zona) | 1 | ✅ |
| T-029.2 | Devolver el valor de cada periodo y la diferencia en número y en % | 2 | ✅ |
| T-029.3 | Días con datos de cada periodo y aviso si falta alguno | 3 | ✅ |
| T-029.4 | Avisar si los horarios oficiales cambiaron entre los dos periodos. 07/12 (`f2b3d55`): solo si el inicio de validez o la descarga de los horarios cae entre los dos periodos. **Limitación:** la app solo conoce los horarios cargados ahora, no guarda los anteriores | 4 | ✅ |
| T-029.5 | Tabla comparativa con el texto fijo, control de acceso y pruebas (`ServicioComparacionPeriodosTest`, 8 pruebas) | 5, 6 | ✅ |

#### US-030 — Ver cómo afectan las incidencias al servicio · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-030.1 | `GET /api/analisis/incidencias` con filtros de fechas, línea e incidencias | 1 | ✅ | `AnalisisController` |
| T-030.2 | Indicadores por línea sin contar dos veces los solapes | 2 | ✅ | `ServicioAnalisisIncidencias` |
| T-030.3 | Comparar con el periodo anterior de la misma duración | 3 | ✅ | `ServicioAnalisisIncidencias` |
| T-030.4 | Líneas y estaciones afectadas y cobertura de datos | 4 | ✅ | `InformeImpactoIncidencias` |
| T-030.5 | Marcar OBSERVADO / ESTIMADO y escribir limitaciones | 5 | ✅ | |
| T-030.6 | Pantalla del analista y pruebas | 1–5 | ✅ | Pestaña «Análisis»; `ServicioAnalisisIncidenciasTest` (29 pruebas) |
</details>

### EP-07 · Interfaz de movilidad y seguimiento en tiempo real
<details>
<summary><b>Ver las historias de usuario de EP-07</b></summary>

#### 👤 US-012 — Ver la red y los trenes en un mapa · Fusionada el 06/12/2026 en US-023 y US-024

> Las tareas se conservan como registro. T-012.5 y T-012.6 quedaron hechas el 06/12 con T-024.4 (commit `2ebf614`). T-012.7 no se traslada.

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-012.1 | Mapa con líneas de color oficial y estaciones | 1 | ✅ | `cercanias-madrid.svg` |
| T-012.2 | Al pulsar una estación, nombre y líneas | 2 | ✅ | Ficha del mapa |
| T-012.3 | Trenes en su posición según el último dato | 3 | ✅ | `GET /api/trenes/mapa` |
| T-012.4 | Refrescar cada 30 s sin recargar la página | 4 | ✅ | `INTERVALO_TRENES_MS = 30000` |
| T-012.5 | Calcular en el servidor si el dato tiene más de 2 min (`obsoleto`) y devolver la hora real del dato | 5 | ✅ | Hecho con T-024.4 (`2ebf614`) |
| T-012.6 | Indicar en la leyenda las líneas sin posiciones | 6 | ✅ | Hecho con US-024 criterio 7 (`2ebf614`) |
| T-012.7 | Medir que el mapa responde en menos de 3 s y probarlo a 360 px | 7 | — | No se traslada (ver US-012 en Historias de usuario) |

#### US-019 — Pantalla principal organizada · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-019.1 | Pestañas «Comparar Rutas», «Llegadas», «Estaciones», «Mapa de líneas», «Incidencias» y «Análisis» | 1 | ✅ |
| T-019.2 | Icono más texto en cada pestaña | 2 | ✅ |
| T-019.3 | Botón «Buscar Rutas» destacado en rojo | 3 | ✅ |
| T-019.4 | Pestaña abierta marcada y anunciada como seleccionada | 4 | ✅ |
| T-019.5 | Cambiar de pestaña sin perder lo escrito | 5 | ✅ |
| T-019.6 | Comprobar a 360, 768 y 1280 px con las seis pestañas | 6 | ✅ |

#### US-020 — Buscar estaciones y direcciones · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-020.1 | `GET /api/estaciones?nombre=` sin importar tildes ni mayúsculas | 1 | ✅ | `BuscadorEstaciones` |
| T-020.2 | Aceptar erratas de una letra en el nombre | 8 | ✅ | Commits del 02/12 |
| T-020.3 | Sugerencias mientras se escribe en origen, destino y mapa | 2 | ✅ | `mostrarSugerenciasRuta` |
| T-020.4 | Buscar direcciones con un servicio gratuito de direcciones (por ejemplo, CartoCiudad) | 1 | `Won't` | D-06 |
| T-020.5 | Indicar el tipo de cada sugerencia | 2 | ✅ | Pone «Estación de Cercanías»; la parte de «Dirección» es `Won't` (D-06) |
| T-020.6 | Enseñar las líneas en cada sugerencia para distinguir nombres parecidos | 3 | ✅ | Revisado el 07/12: no hay dos estaciones con el mismo nombre y cada sugerencia enseña el nombre completo (por ejemplo, «Alcalá de Henares» y «Alcalá de Henares-Universidad»). D-09: se mantienen los criterios de la v1.4 |
| T-020.7 | Elegir sugerencia con ratón, dedo o teclado (flechas, Enter, Esc) | 4 | ✅ | `manejarTeclasSugerenciasRuta` |
| T-020.8 | Mensaje «sin resultados» sin salir de la pantalla | 5 | ✅ | «No se encontraron estaciones. Prueba otra búsqueda.» |
| T-020.9 | Botón «✕» para borrar el campo | 6 | ✅ | Revisado el 07/12: se borra o cambia escribiendo y el resto del formulario se conserva. D-09: no se añade botón «✕» |
| T-020.10 | Usar el mismo buscador en origen, destino, llegadas y mapa | 7 | ✅ | 07/12 (`73796b7`): `activarSugerenciasEstacion` en origen, destino, llegadas y mapa |

#### US-021 — Formulario de búsqueda de ruta · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-021.1 | Origen y destino diferenciados y botón de intercambiar | 1 | ✅ | |
| T-021.2 | Selector «salir a partir de / llegar antes de» | 2 | ✅ | `modoBusquedaRuta` |
| T-021.3 | Fecha, hora y criterio de orden en el mismo formulario | 3 | ✅ | |
| T-021.4 | Avisos debajo del campo que falla | 4 | ✅ | `aria-invalid`, `errorFechaRuta`, `errorHoraRuta` |
| T-021.5 | Botones desactivados mientras se calcula, para no enviar dos veces | 5 | ✅ | `botonBuscar.disabled = true` y `aria-busy` |
| T-021.6 | Los resultados conservan los criterios usados | 6 | ✅ | `ultimaBusquedaRutas` |
| T-021.7 | Si falla, conservar los datos y ofrecer reintentar | 7 | ✅ | Botón «Reintentar» (03/12) |
| T-021.8 | *Mejora:* que el mensaje de error sea el del servidor y no uno genérico | 7 | ✅ | Misma tarea que TT-M.1 (`3713661`) |

#### US-022 — Ver los resultados de una ruta de forma comprensible · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-022.1 | Cabecera con origen, destino, hora pedida y número de rutas | 1 | ✅ | |
| T-022.2 | Tramos en orden con sentido, paradas intermedias y espera en cada cambio | 2 | ✅ | `Tramo.sentido`, `ParadaIntermedia` |
| T-022.3 | Línea con nombre escrito y tramo andando con otro icono y borde discontinuo | 3 | ✅ | |
| T-022.4 | Duración, precio y cambios juntos en cada ruta | 4 | ✅ | |
| T-022.5 | Etiqueta «Tiempo real a las HH:MM» u «Horario previsto» en cada tramo y ruta | 5 | ✅ | `Tramo.tiempoReal`, `Ruta.ultimaActualizacionTiempoReal`; prueba `tramoSeMarcaComoTiempoRealSoloSiRenfeTraeDatosDeEseTren` |
| T-022.6 | Tramos desplegables dentro de la tarjeta | 6 | ✅ | |
| T-022.7 | Motivo cuando no hay ruta y botones para cambiar la búsqueda | 7 | ✅ | `MotivoSinRuta`, `ACCIONES_SIN_RUTA`; prueba `explicaElMotivoCuandoNoHayRuta` |

#### US-023 — Explorar la red en un mapa interactivo · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-023.1 | Mapa con líneas, estaciones y leyenda | 1 | ✅ | |
| T-023.2 | Acercar, alejar, mover y «ver todo» con botones y gestos | 2 | ✅ | |
| T-023.3 | Ficha de estación con líneas y acceso a llegadas | 3 | ✅ | |
| T-023.4 | Buscar estación desde el mapa | 4 | ✅ | |
| T-023.5 | Mostrar u ocultar cada línea | 5 | ✅ | |
| T-023.6 | Al abrir el mapa, pedir `GET /api/incidencias` y marcar las estaciones de las líneas afectadas con un símbolo ⚠ y el texto «Incidencia» en la ficha | 6 | `Retirada` | El equipo quitó el criterio 6 el 06/12/2026 (ver US-023 en Historias de usuario) |
| T-023.7 | Si los horarios han caducado, marcar el mapa con un aviso de texto | — | ✅ | El aviso de horarios caducados de US-033 sale encima de todas las pestañas, también la del mapa |
| T-023.8 | Medir con toda la red visible: aparece en menos de 3 s y responde en menos de 1 s | 7 | `Retirada` | El equipo quitó el criterio 7 el 06/12/2026 |

#### US-024 — Ver los trenes en tiempo real en el mapa · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-024.1 | `GET /api/trenes/mapa` y trenes con símbolo distinto de las estaciones, solo de Madrid | 1 | ✅ | |
| T-024.2 | Rellenar el destino del tren con `trip_headsign` o la última parada de su viaje | 2 | ✅ | `destino` = última parada del viaje; prueba `getTrenesMapa_trenConRetraso_incluyeSuRetrasoDestinoProximaParadaYColor` |
| T-024.3 | Refresco automático y hora de la última actualización | 3 | ✅ | La hora es la de los datos de Renfe (TT-003.6, 07/12) |
| T-024.4 | Calcular `obsoleto` (dato de más de 2 min) en el servidor y atenuar los trenes | 4 | ✅ | `obsoleto` en `obtenerTrenesParaMapa`; la web atenúa los trenes. Desde el 07/12 cuenta desde la hora de los datos de Renfe (TT-003.6) |
| T-024.5 | Al pulsar un tren, ver línea, próxima parada y retraso | 5 | ✅ | Ficha del tren (`mostrarFichaTren`) con línea, destino, próxima parada y retraso |
| T-024.6 | Botón para mostrar u ocultar los trenes | 6 | ✅ | `btnToggleTrenes` |
| T-024.7 | Leyenda «sin tiempo real» para las líneas sin datos | 7 | ✅ | `mostrarLineasSinTrenes` |
| T-024.8 | Pruebas de `obsoleto` y `destino` en `MapaTrenesUnitTest` | 2, 4 | ✅ | `MapaTrenesUnitTest` (destino, próxima parada, datos antiguos y hora de los datos) |

#### US-025 — Ver el detalle de una estación · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-025.1 | `GET /api/estaciones/{id}/detalle` con nombre, ubicación y líneas | 1 | ✅ | `DetalleEstacion` |
| T-025.2 | Llegadas agrupadas y filtrables por línea | 2 | ✅ | `htmlLlegadasPorLinea` |
| T-025.3 | Etiqueta de origen del dato en cada llegada | 3 | ✅ | Mismo dato que T-004.4 |
| T-025.4 | Hora de consulta y botón «Actualizar» con bloqueo entre pulsaciones | 4 | ✅ | `btnActualizarDetalle` |
| T-025.5 | Incidencias de sus líneas en un recuadro aparte | 5 | ✅ | `htmlIncidenciasDetalle` |
| T-025.6 | Botones «Ver en el mapa», «Ruta desde aquí», «Ruta hasta aquí» y favorita | 6 | ✅ | |
| T-025.7 | Si no hay llegadas, decir si es por falta de servicio o de datos | 7 | ✅ | `MotivoSinLlegadas` con causas `SIN_DATOS` y `SIN_SERVICIO` |

#### US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad · Kanban: Completada

Resultados en [Revisión de accesibilidad](revision_accesibilidad).

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-026.1 | Diseño adaptable sin barra horizontal a 360, 768 y 1280 px | 1 | ✅ |
| T-026.2 | Uso con teclado y foco dentro de las ventanas emergentes | 2 | ✅ |
| T-026.3 | Etiquetas para lectores de pantalla (ARIA) | 3 | ✅ |
| T-026.4 | Fijar en la wiki el objetivo WCAG 2.1 nivel AA | 4 | ✅ |
| T-026.5 | Pasar Lighthouse (o axe) por las 6 pestañas y arreglar contrastes menores de 4,5:1 | 4 | ✅ |
| T-026.6 | Revisar que líneas, incidencias y errores no se distingan solo por el color | 5 | ✅ |
| T-026.7 | Lista de texto como alternativa al mapa (pestaña «Estaciones») | 6 | ✅ |
| T-026.8 | Probar con «3G lenta» en el navegador y en pantalla táctil | 7 | ✅ |
| T-026.9 | Publicar los resultados de la revisión en la wiki | 4 | ✅ |

#### US-031 — Ver avisos de incidencias dentro de la app · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-031.1 | `GET /api/incidencias/mis-lineas` con las incidencias de las líneas del usuario | 1 | ✅ | `IncidenciasController` |
| T-031.2 | Cada aviso con línea, descripción, inicio y última actualización | 2 | ✅ | |
| T-031.3 | `GET /api/incidencias/{id}` y volver a donde estaba el usuario | 3 | ✅ | `modalIncidencia`; Esc vuelve a donde estaba |
| T-031.4 | Separar activas de finalizadas | 4 | ✅ | |
| T-031.5 | Mensaje cuando no hay incidencias o no se pudieron consultar | 5 | ✅ | `/api/incidencias/estado` |

#### US-032 — Entender los errores, los resultados vacíos y los datos antiguos · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-032.1 | Cada error con un mensaje y un botón «Reintentar» en rutas y llegadas | 1 | ✅ | Botón «Reintentar» (03/12) |
| T-032.2 | Conservar lo escrito tras un error | 2 | ✅ | El formulario no se vacía |
| T-032.3 | Distinguir «sin resultados» de «fallo» con una función común en todas las pestañas | 3 | 🔍 | En rutas y llegadas se distingue; mapa e incidencias lo hacen a su manera |
| T-032.4 | Aviso amarillo si los horarios van a caducar y rojo si han caducado | 4 | ✅ | Aviso de US-033 |
| T-032.5 | *Mejora:* que el indicador de tiempo real cambie de color si el dato tiene más de 2 min | — | ✅ | «En vivo · hace N s» seguía en verde aunque pasaran horas. 07/12 (`eac697d`): con más de 2 min pasa a ámbar y dice «Datos en vivo antiguos» |
| T-032.6 | Mensajes leídos por lectores de pantalla (`role="alert"` o `aria-live`) | 5 | ✅ | 23 usos en `index.html` |
| T-032.7 | *Mejora:* que lleguen los mensajes reales del servidor | 1 | ✅ | Misma tarea que TT-M.1 (`3713661`) |

#### US-038 — Avisar de una incidencia que estoy viendo · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-038.1 | Formulario «Declarar incidencia» con línea, tipo, «¿Qué ocurre?» (200 caracteres) y comentario; mensajes sin sesión y con cuenta que no es de viajero | 1, 2 | ✅ | Pestaña «Incidencias» de `index.html` |
| T-038.2 | `POST /api/incidencias` solo para viajeros; agrupar por línea y tipo y subir el nivel de confianza con cada viajero distinto | 2, 3 | ✅ | `ServicioIncidencias`, `NivelConfianza` |
| T-038.3 | Etiqueta «Declarada por viajeros» en la lista | 4 | ✅ | `index.html` |
| T-038.4 | `PUT /api/incidencias/{id}/finalizar` solo para gestores, y pruebas | 5 | ✅ | `IncidenciasControllerTest` (10) y `ServicioIncidenciasTest` (15) |
</details>

### EP-08 · Cuentas, personalización y alertas
<details>
<summary><b>Ver las historias de usuario de EP-08</b></summary>

#### US-013 — Crear una cuenta e iniciar sesión · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-013.1 | `POST /api/auth/registro` con nombre, email no repetido y contraseña de 8 caracteres o más | 1 | ✅ | `AuthController`, `ServicioUsuarios` |
| T-013.2 | Guardar la contraseña cifrada con BCrypt | 2 | ✅ | |
| T-013.3 | Mismo error si falla el email o la contraseña | 3 | ✅ | |
| T-013.4 | `POST /api/auth/logout` que anula la sesión; sesiones que caducan en 8 h | 4 | ✅ | `sesion.duracion-horas=8` |
| T-013.5 | Tipos de cuenta viajero, gestor y analista; 401 y 403 en las funciones de analista y gestor | 5 | ✅ | `RolUsuario`, `AnalisisController`, `ServicioIncidencias` |
| T-013.6 | Gestor y analista no se crean desde el registro público | 6 | ✅ | |
| T-013.7 | Aceptar la política de privacidad al registrarse | 7 | ✅ | |
| T-013.8 | `DELETE /api/usuarios/me` borra la cuenta y sus datos | 8 | ✅ | 07/12 (`4c07462`): `EliminarCuentaTest` comprueba que también borra líneas frecuentes, favoritas y título |
| T-013.9 | *Mejora (no cambia el estado):* misma tarea que TT-M.3 | — | `No se hace` | Limitación conocida (ver TT-M.3) |

#### US-014 — Guardar estaciones favoritas · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-014.1 | `POST /api/usuarios/favoritos` y estrella en el detalle, el directorio y el mapa | 1 | ✅ | `PreferenciasController` |
| T-014.2 | `GET /api/usuarios/favoritos` y lista en «Mi cuenta» | 2 | ✅ | |
| T-014.3 | Al pulsar una favorita se abren sus llegadas | 3 | ✅ | |
| T-014.4 | `DELETE /api/usuarios/favoritos/{stopId}` | 4 | ✅ | |
| T-014.5 | Sin sesión, invitar a iniciarla | 5 | ✅ | |
| T-014.6 | Favoritas guardadas en el servidor (se conservan entre sesiones) | 6 | ✅ | |
| T-014.7 | *Mejora (no cambia el estado):* misma tarea que TT-M.7, para recuperar sus pruebas | — | ✅ | `PreferenciasControllerUnitTest` |

#### US-015 — Guardar rutas habituales · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-015.1 | `POST /api/usuarios/rutas` con nombre de 1 a 100 caracteres | 1 | ✅ | `PreferenciasController` |
| T-015.2 | Guardar origen, destino y criterio, no el resultado | 2 | ✅ | `RutaGuardada` |
| T-015.3 | Al elegir una ruta guardada se vuelve a calcular | 3 | ✅ | |
| T-015.4 | `PUT` para renombrar y `DELETE` para borrar | 4 | ✅ | |
| T-015.5 | Sin sesión, invitar a iniciarla | 5 | ✅ | |
| T-015.6 | *Mejora (no cambia el estado):* misma tarea que TT-M.7 | — | ✅ | `PreferenciasControllerUnitTest` |

#### US-027 — Indicar mi tarjeta y mi título de transporte · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-027.1 | Campos del título en el usuario: tarjeta, tipo de título, zona, trayecto, caducidad y avisos | 1, 3 | ✅ | `Usuario` (03/12) |
| T-027.2 | `GET`, `PUT` y `DELETE /api/usuarios/titulo` con validación (tipo, tarjeta, zona y fecha) | 1, 7 | ✅ | `PreferenciasController` |
| T-027.3 | Tarjeta elegida de una lista cerrada | 2 | ✅ | En «Mi cuenta» la tarjeta se elige de una lista (`tituloTarjetaSoporte`) |
| T-027.4 | Comparar las zonas o el trayecto de la ruta con los del título | 4 | ✅ | `coronaAbonoRequerida` en `TarifasCercanias` y `evaluarCoberturaTituloUsuario` en la web |
| T-027.5 | Aviso rojo con el tramo no cubierto | 5 | ✅ | `aba945a`: señala el primer tramo que sale de la zona (`ComprobadorTituloTransporte`) |
| T-027.6 | Precio con el título (0 € con abono, precio por viaje del Bonotren) | 6 | ✅ | `TarifasCercanias.calcular(…, titulo)` |
| T-027.7 | Ver el título en «Mi cuenta» e interruptor para desactivar los avisos | 7 | ✅ | `tituloAvisosActivos` |
| T-027.8 | Avisos «Título caducado», «Zona no configurada» y «Cobertura no verificable» | 8 | ✅ | |
| T-027.9 | Aviso «No se puede comprobar tu título» con Bonotren o ida y vuelta sin trayecto guardado | 8 | ✅ | `aba945a`: «No se puede comprobar tu título: guarda en «Mi cuenta» su estación de origen y de destino» |
| T-027.10 | Pruebas del título: guardar, datos erróneos (400), borrar, precio con abono y Bonotren, y ruta fuera de zona | 1–8 | ✅ | 18 pruebas añadidas el 06/12 (`aba945a`) en `PreferenciasControllerTest` y `ComprobadorTituloTransporteTest` |
| T-027.11 | *Mejora:* mover la comprobación de cobertura al servidor para poder probarla | 4, 5, 8 | ✅ | `aba945a`: `ComprobadorTituloTransporte` en el servidor, con `ComprobadorTituloTransporteTest`; la web solo lo dibuja |

#### US-016 — Elegir mis líneas frecuentes · Kanban: Completada

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| T-016.1 | Tabla `LineaFrecuente` unida al usuario | 1 | ✅ | `LineaFrecuente`, `LineaFrecuenteRepository` |
| T-016.2 | `GET` y `PUT /api/usuarios/lineas` | 1, 3 | ✅ | `LineasFrecuentesController` |
| T-016.3 | `PUT /api/usuarios/avisos` que exige consentimiento (error 400 sin él) | 2, 3 | ✅ | |
| T-016.4 | «Mi cuenta» con las líneas y si los avisos están activados | 4 | ✅ | Panel de `index.html` |
| T-016.5 | Pruebas | — | ✅ | `LineasFrecuentesControllerTest`, `LineaFrecuenteRepositoryTest` |

#### US-018 — Recibir un email cuando hay una incidencia en mis líneas · Kanban: Pendiente

| ID | Tarea técnica | Criterio | Estado |
|---|---|---|---|
| T-018.1 | Añadir la librería de correo de Spring y configurar el servidor de correo con variables de entorno (nunca en el repositorio) | 1 | ⬜ |
| T-018.2 | Cuando `ServicioIncidencias` crea una incidencia nueva, lanzar un evento | 1 | ⬜ |
| T-018.3 | Buscar los usuarios con esa línea y avisos activos y mandar el email en menos de 10 min | 1 | ⬜ |
| T-018.4 | Tabla de avisos enviados (usuario + incidencia, sin repetir) | 3 | ⬜ |
| T-018.5 | Plantilla con asunto, línea, origen, descripción y hora de inicio | 2 | ⬜ |
| T-018.6 | Enlace de baja con un código único y `GET /api/avisos/baja?token=` sin sesión | 4 | ⬜ |
| T-018.7 | Reintentar 3 veces y apuntar los fallos con su hora | 5 | ⬜ |
| T-018.8 | Pruebas con un servidor de correo falso (GreenMail) y reloj simulado, sin Internet | 1–5 | ⬜ |

---

## Tareas de mantenimiento

**Origen:** revisión del código del 04/12/2026. No cambian el estado de ninguna historia. Cada una lleva menos de 1 hora.

| ID | Tarea técnica | Por qué | Estado |
|---|---|---|---|
| TT-M.1 | Cambiar `server.error.include-message=always` por `spring.web.error.include-message=always` | En Spring Boot 4 la propiedad cambió de nombre y los mensajes de error del servidor no llegan a la web (la web enseña uno genérico) | ✅ 07/12 (`3713661`) |
| TT-M.2 | Hacer que `BackendApiApplicationTests` y `PreferenciasControllerTest` usen la base de datos en memoria | Escribían en la base de datos real `data/usuarios_db` | ✅ 07/12 (`629a596`) |
| TT-M.3 | Sacar las contraseñas iniciales de gestor y analista del código a variables de entorno | Están escritas en `ServicioUsuarios.java` y el repositorio es público | `No se hace` (decisión del 07/12/2026): la app no se va a publicar, así que se deja como limitación conocida. Antes de ponerla en uso real habría que sacarlas del código |
| TT-M.4 | Borrar las clases sin uso `GtfsRtFeed` y `DatosTiempoRealDto` | Nadie las usaba | ✅ 07/12 (`eea03dc`) |
| TT-M.5 | Quitar el texto `mostrarIncidenciasEnRutas(rutas)` pegado a una línea de estilos de `index.html` | Lo dejó el commit `0ac014e`; el navegador lo ignora, pero es basura | ✅ Ya lo había quitado el commit `1fb7102` (03/12) |
| TT-M.6 | Recuperar los comentarios borrados en `RutasController`, `ServicioBuscadorRutas` y `ActualizadorTiempoReal` | Los borraron los commits `1fb7102` y `0ac014e`; la Definición de Hecho pide el código comentado | ✅ 07/12 (`2a493b8`): solo los que siguen describiendo el código actual |
| TT-M.7 | Recuperar o sustituir el archivo de pruebas borrado `referenciasControllerUnitTest.java` (y corregir el nombre, al que le falta la «P») | Lo borró el commit `1fb7102`; tenía las pruebas de favoritas y rutas guardadas | ✅ 06/12 (`c1456a7`): recuperado como `PreferenciasControllerUnitTest.java` (5 pruebas); se había borrado porque dejó de compilar al añadir `UsuarioRepository` al constructor |
| TT-M.8 | Actualizar `ServicioRutasDePrueba` en `RutasControllerIntegrationTest` para que reescriba los métodos nuevos con título de transporte | Fallaban 2 pruebas; arreglado el 06/12 (`aba945a`) y la suite pasa entera | ✅ |
</details>

---

## Recuento de tareas

Actualizado el 07/12/2026. «Fuera de alcance» son las tareas en `Won't`, las retiradas con su criterio y las que se decidió no hacer.

| Grupo | Tareas | ✅ Hechas | 🔍 Comprobar | ⬜ Faltan | Fuera de alcance |
|---|---:|---:|---:|---:|---:|
| 🔗 y ⚙️ Elementos técnicos (US-003, US-010, US-017, US-033) | 26 | 25 | 0 | 0 | 1 |
| ⚙️ Mantenimiento (TT-M.1 a TT-M.8) | 8 | 7 | 0 | 0 | 1 |
| 👤 Tareas de historias de usuario (31 historias) | 224 | 174 | 1 | 39 | 10 |
| **Total** | **258** | **206** | **1** | **39** | **12** |

De las 39 tareas que faltan en historias, 38 son de las 6 historias que no se han empezado (US-005, US-006, US-007, US-009, US-018 y US-028). La otra es la mejora opcional T-002.10. El 06/12/2026 el equipo decidió que las que no se han empezado se quedan en el Backlog como no completadas por falta de tiempo, no como `Won't` (ver [Mejoras y decisiones pendientes](mejoras_y_decisiones), D-02 a D-04).

La tarea 🔍 se comprueba abriendo la app: la forma común de distinguir «sin resultados» de «fallo» en todas las pestañas (T-032.3).

---

## Fallos que se arreglaron primero

Se detectaron al revisar el código el 04/12/2026. Van antes que cualquier tarea nueva porque rompen criterios de historias que el Kanban da por terminadas o en revisión.

| Orden | Tarea | Qué pasa | Historia afectada |
|---|---|---|---|
| 1 | **T-034.7** | Desde el commit de US-027 (`1fb7102`, 03/12), si una estación del viaje no tiene zona, el cálculo se la salta y da un precio con las demás. Incumple el criterio 5 de US-034. Falla la prueba `TarifasCercaniasTest.estacionSinZona_sinPrecio`. **Resuelta el 06/12/2026** (`aba945a`). | US-034 |
| 2 | **TT-M.8** | El mismo commit cambió el controlador de rutas y dos pruebas de `RutasControllerIntegrationTest` fallan porque su buscador falso solo reescribe los métodos antiguos. La app funciona; hay que corregir la prueba. **Resuelta el 06/12/2026** (`aba945a`). | Ninguna (pruebas) |
| 3 | **T-011.6** | El servidor vuelve a ordenar las rutas por duración después de buscarlas. En «salir a partir de» no salen por hora de llegada y en «llegar antes de» no salen de la salida más tardía a la más temprana. Incumple los criterios 3 y 4 de US-011. **Resuelta el 07/12/2026** (`58d0a55`). | US-011 |
| 4 | **T-027.10** y **TT-M.7** | US-027 no tiene ninguna prueba automática y el mismo commit borró el archivo de pruebas de favoritas y rutas guardadas (`referenciasControllerUnitTest.java`). La Definición de Hecho exige pruebas. **T-027.10 resuelta el 06/12/2026** (`aba945a`, 18 pruebas). **TT-M.7 resuelta el 06/12/2026** (`c1456a7`): pruebas recuperadas en `PreferenciasControllerUnitTest.java`. | US-027, US-014, US-015 |
| 5 | **TT-M.6** | Los commits `1fb7102` y `0ac014e` borraron comentarios en `RutasController`, `ServicioBuscadorRutas` y `ActualizadorTiempoReal`. La Definición de Hecho pide el código comentado. **Resuelta el 07/12/2026** (`2a493b8`). | Ninguna (calidad) |

**A 07/12/2026 ya estaban todos corregidos.**

---

## Glosario de términos técnicos

Palabras que salen en las tareas técnicas, explicadas en lenguaje sencillo. En las historias de usuario no se usan.

| Término | Qué significa |
|---|---|
| **API** | Forma en que un programa pide datos a otro. La app pide datos a Renfe y la web pide datos al servidor de la app. |
| **API REST** | Tipo de API que funciona con direcciones web; cada dirección devuelve unos datos (por ejemplo, `/api/rutas`). |
| **Endpoint** | Cada una de esas direcciones de la API. |
| **Spring Boot** | Herramienta de Java con la que está hecho el servidor de la app. |
| **Maven** | Programa que descarga las librerías del proyecto, lo compila y pasa las pruebas. |
| **JDK** | El conjunto de herramientas de Java necesario para compilar y ejecutar el servidor. |
| **JUnit** | Herramienta para escribir y pasar pruebas automáticas en Java. |
| **Fixtures** | Datos de ejemplo preparados para las pruebas (por ejemplo, unos horarios inventados). |
| **Horarios GTFS** | El formato estándar del archivo de horarios que publica Renfe (estaciones, líneas, viajes y calendario). |
| **GTFS-Realtime** | El formato de los datos en tiempo real de Renfe (posiciones, retrasos y avisos). |
| **Feed** | Archivo o dirección de la que se descargan datos que se actualizan a menudo. |
| **Servicios CIVIS** | Trenes de Cercanías que no paran en todas las estaciones de su recorrido. |
| **Timestamp** | Fecha y hora guardadas junto a un dato para saber cuándo se generó. |
| **Fallback** | Plan B: si una fuente falla, seguir con los datos guardados. |
| **Spike** | Tarea corta de investigación (por ejemplo, 2 horas) para responder una pregunta antes de estimar una historia. |
| **Hash / BCrypt** | Forma de guardar una contraseña cifrada para que no se pueda volver a leer. BCrypt es el método que usa la app. |
| **Rol** | Tipo de cuenta: viajero, gestor o analista. |
| **401 / 403** | Respuestas del servidor: 401 si no hay sesión iniciada; 403 si la cuenta no tiene permiso. |
| **ARIA** | Atributos de la web que ayudan a los lectores de pantalla a leer botones y mensajes. |
| **WCAG** | Norma internacional de accesibilidad web. El nivel AA es el que se exige habitualmente. |
| **Lighthouse / axe** | Herramientas del navegador que revisan la accesibilidad de una página y dan una puntuación. |
| **GreenMail** | Servidor de correo falso para probar el envío de emails sin enviarlos de verdad. |

---

## Resumen

El backlog cambió tanto como nuestra forma de entender el proyecto. Empezó con las 18 historias originales y fue creciendo con lo que pedía cada etapa: la web en el Sprint 3, la tarjeta de transporte por la recomendación del profesor y el análisis como apuesta diferencial en el Sprint 4, y la gestión del riesgo de los horarios y el precio en el Sprint 6. Al entender mejor qué es una historia de usuario, las técnicas salieron de la lista y pasaron a ser elementos del backlog, y tras las revisiones de otros grupos se implementó y mejoró la especificación técnica: cada historia está dividida en tareas ligadas a sus criterios y al código. La parte que peor llevamos fue mantener el backlog y el Kanban al día, lo que hizo que hasta el Sprint 6 no viéramos cuántas historias estaban a medias. Al cierre, 28 historias y elementos técnicos están completados, una se fusionó, seis se quedan en el backlog para un trabajo futuro, y el backlog refleja el estado real del producto.
