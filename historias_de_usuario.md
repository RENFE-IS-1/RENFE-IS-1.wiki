# Historias de usuario

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

Todas las historias de usuario que ha tenido el proyecto, ordenadas por épica: las que forman parte del producto final, y la que se fusionó con otras (US-012). Después van las seis que se quedaron en el Backlog sin empezar, agrupadas por épica, y al final las que solo existen en el Product Backlog porque son elementos técnicos. Termina con la calibración de las tallas y con lo que nos dijeron las revisiones de otros grupos. El contenido está copiado de [Historias de usuario](historiasdeusuario) (versión 1.10) y de las secciones 4 y 5 del [Product Backlog](product_backlog); los cambios de cada versión están en el registro de cambios de esas páginas.

Las prioridades se expresan con **MoSCoW**: `Must`, `Should`, `Could` y `Won't` (fuera del alcance actual). No se usan `P0`, `P1` o `P2` para priorizar historias vigentes.

El tamaño se estima con tallas de camiseta: **S, M, L y XL**. La equivalencia orientativa es S = 3, M = 5, L = 8 y XL = 13 puntos. Las horas son una referencia aproximada: S, menos de 2; M, de 2 a menos de 5; L, de 5 a 7; XL, más de 7 y hasta 14. Si una historia supera 14 horas o 13 puntos, se divide.

Aunque la notación cambió a mitad de proyecto (en los Sprints 3 y 4 la talla se escribía en puntos Fibonacci y después se pasó a tallas de camiseta, como pidió el acta del grupo Taller), cada talla sigue valiendo un número de la serie: S = 3, M = 5, L = 8 y XL = 13, y esos valores se siguieron usando para repartir el trabajo. El motivo original de elegir Fibonacci es que los puntos son aditivos: al planificar un sprint se pueden combinar historias de forma que el total se reparta a partes iguales entre los cinco miembros del equipo, y el hueco que quede se asigna a responsabilidades que no son historias de usuario, como la wiki o la documentación de los sprints.

## Índice

- [Organización de las historias](#organización-de-las-historias)
  - [Cómo han ido cambiando las historias](#cómo-han-ido-cambiando-las-historias)
- [EP-01 — Planificación de viajes y consulta de horarios](#ep-01--planificación-de-viajes-y-consulta-de-horarios)
  - [US-001 — Encontrar una ruta entre dos lugares](#us-001--encontrar-una-ruta-entre-dos-lugares)
  - [US-002 — Comparar rutas alternativas](#us-002--comparar-rutas-alternativas)
  - [US-011 — Planificar un viaje a una hora concreta](#us-011--planificar-un-viaje-a-una-hora-concreta)
  - [US-004 — Consultar las próximas llegadas a una estación](#us-004--consultar-las-próximas-llegadas-a-una-estación)
  - [US-034 — Ver el precio del billete de una ruta](#us-034--ver-el-precio-del-billete-de-una-ruta)
- [EP-05 — Análisis y mejora de la movilidad](#ep-05--análisis-y-mejora-de-la-movilidad)
  - [US-008 — Identificar zonas mal comunicadas](#us-008--identificar-zonas-mal-comunicadas)
  - [US-029 — Comparar indicadores entre dos periodos](#us-029--comparar-indicadores-entre-dos-periodos)
  - [US-030 — Ver cómo afectan las incidencias al servicio](#us-030--ver-cómo-afectan-las-incidencias-al-servicio)
- [EP-07 — Interfaz de movilidad y seguimiento en tiempo real](#ep-07--interfaz-de-movilidad-y-seguimiento-en-tiempo-real)
  - [US-012 — Ver la red y los trenes en un mapa *(fusionada)*](#us-012--ver-la-red-y-los-trenes-en-un-mapa-fusionada)
  - [US-019 — Pantalla principal organizada](#us-019--pantalla-principal-organizada)
  - [US-020 — Buscar estaciones y direcciones](#us-020--buscar-estaciones-y-direcciones)
  - [US-021 — Formulario de búsqueda de ruta](#us-021--formulario-de-búsqueda-de-ruta)
  - [US-022 — Ver los resultados de una ruta de forma comprensible](#us-022--ver-los-resultados-de-una-ruta-de-forma-comprensible)
  - [US-023 — Explorar la red en un mapa interactivo](#us-023--explorar-la-red-en-un-mapa-interactivo)
  - [US-024 — Ver los trenes en tiempo real en el mapa](#us-024--ver-los-trenes-en-tiempo-real-en-el-mapa)
  - [US-025 — Ver el detalle de una estación](#us-025--ver-el-detalle-de-una-estación)
  - [US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad](#us-026--usar-la-app-en-cualquier-dispositivo-y-con-ayudas-de-accesibilidad)
  - [US-031 — Ver avisos de incidencias dentro de la app](#us-031--ver-avisos-de-incidencias-dentro-de-la-app)
  - [US-032 — Entender los errores, los resultados vacíos y los datos antiguos](#us-032--entender-los-errores-los-resultados-vacíos-y-los-datos-antiguos)
  - [US-038 — Avisar de una incidencia que estoy viendo](#us-038--avisar-de-una-incidencia-que-estoy-viendo)
- [EP-08 — Cuentas, personalización y alertas](#ep-08--cuentas-personalización-y-alertas)
  - [US-013 — Crear una cuenta e iniciar sesión](#us-013--crear-una-cuenta-e-iniciar-sesión)
  - [US-014 — Guardar estaciones favoritas](#us-014--guardar-estaciones-favoritas)
  - [US-015 — Guardar rutas habituales](#us-015--guardar-rutas-habituales)
  - [US-027 — Indicar mi tarjeta y mi título de transporte](#us-027--indicar-mi-tarjeta-y-mi-título-de-transporte)
  - [US-016 — Elegir mis líneas frecuentes](#us-016--elegir-mis-líneas-frecuentes)
- [Historias sin empezar](#historias-sin-empezar)
  - [EP-01 · Planificación de viajes y consulta de horarios](#ep-01--planificación-de-viajes-y-consulta-de-horarios)
    - [US-028 — Buscar rutas que se ajusten a mis necesidades de accesibilidad](#us-028--buscar-rutas-que-se-ajusten-a-mis-necesidades-de-accesibilidad)
  - [EP-04 · Administración de la red de transporte](#ep-04--administración-de-la-red-de-transporte)
    - [US-005 — Añadir líneas y estaciones](#us-005--añadir-líneas-y-estaciones)
    - [US-006 — Modificar y retirar estaciones y conexiones](#us-006--modificar-y-retirar-estaciones-y-conexiones)
  - [EP-05 · Análisis y mejora de la movilidad](#ep-05--análisis-y-mejora-de-la-movilidad)
    - [US-007 — Analizar los viajes más buscados](#us-007--analizar-los-viajes-más-buscados)
    - [US-009 — Estudiar una parada nueva](#us-009--estudiar-una-parada-nueva)
  - [EP-08 · Cuentas, personalización y alertas](#ep-08--cuentas-personalización-y-alertas)
    - [US-018 — Recibir un email cuando hay una incidencia en mis líneas](#us-018--recibir-un-email-cuando-hay-una-incidencia-en-mis-líneas)
- [Historias propuestas que no entraron](#historias-propuestas-que-no-entraron)
- [Historias solo en el Product Backlog](#historias-solo-en-el-product-backlog)
  - [US-003 — Obtener los datos de Renfe *(técnico vinculado)*](#us-003--obtener-los-datos-de-renfe-técnico-vinculado)
  - [US-010 — Calcular rutas con los horarios *(técnico vinculado)*](#us-010--calcular-rutas-con-los-horarios-técnico-vinculado)
  - [US-017 — Detectar incidencias en las líneas *(técnico vinculado)*](#us-017--detectar-incidencias-en-las-líneas-técnico-vinculado)
  - [US-033 — Mantener los horarios siempre al día *(técnico solo de backlog)*](#us-033--mantener-los-horarios-siempre-al-día-técnico-solo-de-backlog)
- [Calibración de las tallas](#calibración-de-las-tallas)
- [Lo que nos dijeron las revisiones](#lo-que-nos-dijeron-las-revisiones)
  - [Sin palabras técnicas](#sin-palabras-técnicas)
  - [Criterios que se cumplen o no se cumplen](#criterios-que-se-cumplen-o-no-se-cumplen)
  - [Historias más pequeñas](#historias-más-pequeñas)
  - [Sin dependencias entre historias](#sin-dependencias-entre-historias)
  - [Épicas con descripción](#épicas-con-descripción)
  - [Lo que pidió el grupo Taller](#lo-que-pidió-el-grupo-taller)
  - [Lo que no se aplicó](#lo-que-no-se-aplicó)

---

## Organización de las historias

### Actores principales

- **Viajero:** persona que consulta rutas y horarios para desplazarse.
- **Analista de movilidad:** persona que estudia los desplazamientos y evalúa posibles mejoras de la red.
- **Gestor de la red:** persona que administra los servicios y que ejecuta cambios en la red o en la aplicación.

### Épicas

Cada historia pertenece a una sola épica. Las historias **no dependen de otras historias**, solo de su épica. Cuando una historia necesita un trabajo técnico previo, se indica en la línea «Se apoya en (backlog técnico)», que apunta a un elemento del [Product Backlog](product_backlog), no a otra historia.

| Épica | Objetivo | Actor principal | Incluye | No incluye | Se da por terminada cuando | Historias |
|---|---|---|---|---|---|---|
| **EP-01** — Planificación de viajes y consulta de horarios | Que el viajero sepa cómo ir de un sitio a otro en Cercanías, cuándo pasa el próximo tren y cuánto cuesta | Viajero | Rutas, alternativas, viajar a una hora, accesibilidad de la ruta, próximas llegadas, precio | El mapa (EP-07) y las cuentas (EP-08) | Todas sus historias `Must` están completadas | US-001, US-002, US-011, US-028, US-004, US-034 |
| **EP-04** — Administración de la red de transporte | Que el gestor sepa cómo cambia la red y que siga siendo coherente | Gestor de la red | Altas, cambios y retiradas de líneas, estaciones y conexiones | La actualización automática de horarios (US-033, backlog técnico) | Todas sus historias `Must` y `Should` están completadas (hoy solo tiene `Could`) | US-005, US-006 |
| **EP-05** — Análisis y mejora de la movilidad | Medir el servicio y encontrar dónde mejorarlo | Analista de movilidad | Zonas mal comunicadas, viajes más buscados, escenarios, comparación de periodos, impacto de incidencias | Decisiones de construcción de líneas | Todas sus historias `Should` están completadas | US-007, US-008, US-009, US-029, US-030 |
| **EP-07** — Interfaz de movilidad y seguimiento en tiempo real | Ver la red y los trenes de forma clara y accesible desde cualquier dispositivo | Viajero | Mapa, trenes en tiempo real, pantalla principal, buscador, formulario y resultados, detalle de estación, accesibilidad, avisos y errores | El cálculo de rutas (EP-01) | Todas sus historias `Must` están completadas | US-019, US-020, US-021, US-022, US-023, US-024, US-025, US-026, US-031, US-032, US-038 (US-012, fusionada) |
| **EP-08** — Cuentas, personalización y alertas | Que el viajero tenga cuenta, guarde lo que usa a menudo y reciba avisos | Viajero (y gestor para los tipos de cuenta) | Registro, favoritas, rutas guardadas, título de transporte, líneas frecuentes, emails de aviso | Avisos dentro de la app (EP-07) | Todas sus historias `Should` están completadas | US-013, US-014, US-015, US-027, US-016, US-018 |

Las antiguas épicas se integraron así: EP-01 reúne las antiguas EP-01 y EP-03; EP-05 reúne las antiguas EP-05 y EP-06; EP-07 reúne las antiguas EP-07 y EP-10; EP-08 reúne las antiguas EP-08 y EP-09. EP-02 (integración con fuentes externas) ya no es una épica de historias: su trabajo está en el backlog técnico (US-003).

### Definiciones comunes

Estas definiciones se usan en los criterios de aceptación para que no se puedan cumplir «a medias».

| Término | Significado |
|---|---|
| **Líneas** | Las de Cercanías Madrid: C1, C2, C3, C3a, C4a, C4b, C5, C7, C8a, C8b, C9 y C10. |
| **Horarios oficiales** | El archivo de horarios que publica Renfe y que la aplicación descarga y actualiza sola (backlog técnico US-033). |
| **Dato en tiempo real** | Información que llega de los datos en tiempo real de Renfe: posición, retraso o cancelación de un tren. |
| **Horario previsto** | Hora sacada de los horarios oficiales, sin retrasos. |
| **Etiqueta de origen del dato** | Texto visible junto a la hora: «Tiempo real» u «Horario previsto». No basta con un color. |
| **Dato antiguo** | Un dato en tiempo real cuya última actualización tiene **más de 2 minutos**. |
| **Horarios caducados** | La fecha consultada cae fuera del periodo de validez de los horarios cargados. |
| **Mensaje visible** | Texto en la misma pantalla, junto al resultado, sin abrir otra ventana, y que el lector de pantalla anuncia. |
| **Anchos de prueba** | Móvil 360 px, tableta 768 px, ordenador 1280 px. |
| **Sesión iniciada** | El usuario ha entrado con su email y contraseña y la sesión no ha caducado (dura 8 horas). |
| **Tipo de cuenta** | Viajero, gestor de la red o analista de movilidad. |
| **Acceso denegado** | Si una cuenta intenta usar una función que no es de su tipo, la app no la ejecuta y responde «No tienes permiso». |
| **Ordenador del laboratorio** | Un ordenador de las aulas de la universidad con el navegador actualizado, usado para medir tiempos. |

### Cómo leer cada historia

Cada historia tiene estos apartados:

- **Tipo:** 👤 historia de usuario. Los elementos técnicos no son historias y están en el [Product Backlog](product_backlog) con dos marcas: 🔗 *técnico vinculado a historias* (US-003, US-010, US-017) y ⚙️ *técnico solo de backlog* (US-033 y mantenimiento).
- **Épica** y **estado en el Kanban** a 12/12/2026 (Pendiente, En curso, En revisión o Completada). El detalle está en [Estado de las historias](estado_historias).
- **Historia de usuario:** quién, qué y para qué, sin palabras técnicas.
- **Prioridad** y **talla**, cada una con su razón.
- **Criterios de aceptación:** cada uno se responde con **sí o no**. Si un criterio tiene dos partes, se cumple solo si se cumplen las dos.
- **Requisitos y definiciones:** números, textos y límites propios de la historia.
- **Cuestiones pendientes:** preguntas abiertas que no impiden estimar.
- **Se apoya en (backlog técnico):** elemento técnico que la hace posible. No es una dependencia entre historias.
- **Tareas técnicas:** identificadores `T-0XX.n` de las tareas que la implementan, en el [Product Backlog](product_backlog).
- **Revisión del 04/12/2026:** qué era ambiguo, demasiado largo o técnico en la versión anterior y qué se ha cambiado.
- **INVEST:** por qué cumple cada letra (Independiente, Negociable, Valiosa, Estimable, Pequeña, Testeable) o qué le falta.
- **Reflexión sobre la estimación:** solo en las historias que ya la tenían.
- **Estimada frente a real (08/12/2026):** en las historias completadas, la talla estimada comparada con el esfuerzo que se ve en Git. El resumen está en [Calibración de las tallas](#calibración-de-las-tallas).

### Cómo han ido cambiando las historias

El primer borrador (29/09/2026) tenía 9 historias y ese mismo día pasó a 18, repartidas en nueve épicas; más tarde llegó a haber diez. Al final el proyecto ha tenido 38 identificadores, de US-001 a US-038, en cinco épicas. Los cambios importantes fueron tres:

- **Menos épicas (versiones 1.2 y 1.3, 05/11/2026).** El equipo se dio cuenta de que muchas épicas tenían una o dos historias. No tenía sentido: una épica es una historia muy grande que hay que dividir, así que una épica con una sola historia no divide nada. Se fusionaron EP-01 con EP-03, EP-05 con EP-06, EP-07 con EP-10 y EP-08 con EP-09, y EP-02 desapareció.
- **Las historias técnicas salen de la lista (versión 1.2).** Historias como obtener los datos de Renfe, calcular rutas con los horarios o detectar incidencias no tenían como objetivo al usuario sino al desarrollador. Al entender mejor qué es una historia de usuario, concluimos que no tenían cabida aquí y pasaron al Product Backlog como elementos técnicos (ver [Historias solo en el Product Backlog](#historias-solo-en-el-product-backlog)).
- **La forma de escribirlas (versión 1.4, 04/12/2026).** Criterios que se cumplen o no, sin palabras técnicas, sin dependencias entre historias y con INVEST justificado. Para no repetirlo, se cuenta al final, en [Lo que nos dijeron las revisiones](#lo-que-nos-dijeron-las-revisiones).

En la última semana se tomaron tres decisiones para cerrar el proyecto en condiciones: US-012 se fusionó en US-023 y US-024 porque repetía sus criterios (D-01), los criterios de direcciones de US-001 y US-020 pasaron a `Won't` porque necesitaban un servicio externo de mapas (D-06), y se añadió US-038, que ya estaba hecha en el código sin ninguna historia que la cubriera. El detalle de cada versión está en el [registro de cambios del Product Backlog](backlog_del_producto#registro-de-cambios-de-las-historias).

---

## EP-01 — Planificación de viajes y consulta de horarios
<details>
<summary><b>Ver las historias de usuario de EP-01</b></summary>

### US-001 — Encontrar una ruta entre dos lugares

**Tipo:** 👤 Historia de usuario · **Épica:** EP-01 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero indicar de dónde salgo y adónde voy para saber qué trenes de Cercanías tengo que coger.

**Prioridad:** Must — sin esta historia no se puede buscar ninguna ruta; es el núcleo del producto.

**Talla:** XL — junta tres trabajos: ruta de estación a estación, origen o destino que no son estación y tramos andando hasta la estación.

**Criterios de aceptación**

1. El usuario puede escribir la estación de origen y la de destino, o elegirlas de una lista cuando lo escrito coincide con varias.
2. ~~El origen y el destino también pueden ser una dirección o un punto marcado en el mapa.~~ **`Won't`** (06/12/2026, D-06).
3. ~~Si el origen o el destino no es una estación, la app propone las estaciones que están a 1 km o menos en línea recta (como máximo 3, de la más cercana a la más lejana).~~ **`Won't`** (06/12/2026, D-06).
4. La ruta se calcula solo con las líneas, estaciones y trenes de Cercanías Madrid que tiene cargados la app.
5. ~~Si el origen o el destino no es una estación, la ruta incluye el tramo andando hasta la primera estación y desde la última, con sus minutos.~~ **`Won't`** (06/12/2026, D-06).
6. Si no hay ninguna ruta, un mensaje visible lo dice y explica el motivo con uno de los textos de US-022, criterio 7.
7. Se muestran **todos** los tramos del viaje en orden. Cada tramo indica: línea, estación de subida, estación de bajada, hora de salida, hora de llegada y duración en minutos.

**Requisitos y definiciones**

- Velocidad andando: 4,5 km/h (la misma que usa el análisis de zonas de US-008).
- Si el origen y el destino son la misma estación, se avisa y no se busca ruta.

**Cuestiones pendientes**

- ~~¿El punto se marcará tocando el mapa, con la ubicación del dispositivo o de las dos formas? (Basta una para cumplir el criterio 2.)~~ Ya no aplica: el criterio 2 pasó a `Won't` (D-06).
- ~~¿Qué servicio gratuito de direcciones se usará y qué límite de consultas tiene?~~ Ya no aplica: las direcciones pasaron a `Won't` (D-06).

**Se apoya en (backlog técnico):** 🔗 US-010 (calcular rutas con los horarios).

**Tareas técnicas:** T-001.1 a T-001.9.

**Revisión del 04/12/2026**

- **Ambigua:** el antiguo criterio 7 («los principales pasos») no decía qué pasos ni qué datos; «ubicaciones arbitrarias» no decía cómo se indican; «próximas» no tenía distancia. Ahora hay lista cerrada de datos, 1 km y 3 estaciones.
- **Demasiado larga:** XL con 7 criterios. No se divide porque ya está empezada; ver la propuesta de división en [Mejoras y decisiones pendientes](mejoras_y_decisiones).
- **Técnica:** se quitó «base de datos». Se quitaron las preguntas sobre otros transportes y sobre el algoritmo (esta última está en US-010).

**Decisión del 06/12/2026**

- **Criterios 2, 3 y 5 en `Won't` (D-06):** buscar desde una dirección o un punto del mapa, proponer estaciones cercanas y añadir tramos andando necesita un servicio externo de direcciones y no entra en el proyecto. Se mantienen tachados para que conste el alcance que se dejó fuera. La historia queda como ruta de estación a estación (criterios 1, 4, 6 y 7). La velocidad andando de «Requisitos y definiciones» solo se usaba en el criterio 5, y las cuestiones pendientes sobre el punto del mapa y el servicio de direcciones dejan de aplicar.

**INVEST**

- **I — Independiente:** sí. No depende de ninguna historia; el cálculo lo da el elemento técnico US-010.
- **N — Negociable:** sí. Dice qué quiere el viajero (ir de A a B) sin fijar cómo se calcula; la forma de marcar el punto queda abierta.
- **V — Valiosa:** sí. Sin ella el viajero no tiene ruta.
- **E — Estimable:** sí, desde esta versión: la distancia máxima (1 km) y la velocidad andando (4,5 km/h) ya están fijadas.
- **S — Pequeña:** no del todo. Es XL (7 a 14 horas), dentro del límite, pero es la primera candidata a dividirse.
- **T — Testeable:** sí. Cada criterio tiene un dato concreto (1 km, 3 estaciones, lista de datos de cada tramo).

**Estimada frente a real (12/12/2026):** XL → L, fue alta. Los criterios 2, 3 y 5 (direcciones, estaciones cercanas y tramos andando) pasaron a `Won't` (D-06) y eran la mitad del trabajo; lo que queda es la ruta de estación a estación, que se apoya en US-010. En Git y en el [diario](diario_de_trabajo): la primera búsqueda el 06/10 y retoques de Diego y Sergio en 4 días, hasta el 06/12.

### US-002 — Comparar rutas alternativas

**Tipo:** 👤 Historia de usuario · **Épica:** EP-01 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero ver varias formas de hacer el mismo viaje para elegir la que más me convenga.

**Prioridad:** Should — el viajero puede viajar con una sola ruta, pero elegir entre varias mejora mucho la utilidad.

**Talla:** M — se apoya en el cálculo de rutas; solo añade varias opciones, sus etiquetas y el orden.

**Criterios de aceptación**

1. Se muestran hasta 5 rutas distintas. Cada ruta lleva una etiqueta por cada ventaja en la que es la mejor de la lista (empates incluidos): «Más rápida», «Más barata», «Menos cambios», «Sin tramos a pie». Una ventaja en la que todas las rutas son iguales no se muestra.
2. Cada ruta muestra su duración total en minutos.
3. Cada ruta muestra su número de cambios de tren y sus tramos andando entre estaciones, con los minutos.
4. Si una línea de la ruta tiene una incidencia activa, la ruta lo indica con la línea y la descripción.
5. El usuario puede ordenar las rutas por tiempo, precio o número de cambios.
6. Cada ruta lleva su etiqueta de origen del dato y, si es «Tiempo real», la hora del último dato.

**Requisitos y definiciones**

- Dos rutas son «distintas» si cambia al menos un tren o una estación de cambio.
- Empate: si dos rutas valen lo mismo en el criterio elegido, va primero la que llega antes.

**Cuestiones pendientes**

- ¿Se añadirá más adelante el orden por minutos andando?

**Se apoya en (backlog técnico):** 🔗 US-010.

**Tareas técnicas:** T-002.1 a T-002.11.

**Revisión del 04/12/2026**

- **Ambigua:** «varias alternativas» sin número, «sus respectivas ventajas» sin decir cómo se ven, y «cuando los datos estén disponibles». Ahora: 5 rutas, 4 etiquetas cerradas y qué se muestra si hay incidencia.
- **Corrección:** el criterio 5 decía ordenar por «distancia a pie», pero lo que se hizo y se aceptó en el Sprint 3 fue ordenar por **precio**. Se corrige el texto; no cambia el estado.
- **Resuelta:** la pregunta de qué pasa si coinciden todos los parámetros se responde con la regla de empate.

**Decisión del 06/12/2026**

- **Criterio 1 reescrito:** pedía que *cada* ruta llevara al menos una etiqueta, pero una ruta peor que otra en tiempo, precio, cambios y tramos a pie no tiene ninguna ventaja que mostrar. Ahora cada ruta lleva las ventajas en las que es la mejor, y una ruta sin ventajas no lleva etiqueta.

**INVEST**

- **I:** sí. Se prueba con un origen y un destino que tengan más de una ruta; no necesita otra historia.
- **N:** sí. No fija cómo se calculan las alternativas ni el diseño de las etiquetas.
- **V:** sí. El viajero elige la más rápida, la más barata o la de menos cambios.
- **E:** sí. Lista cerrada de etiquetas y de criterios de orden.
- **S:** sí. M, 6 criterios.
- **T:** sí. Cada criterio es comprobable con una búsqueda: número de rutas, etiquetas, orden.

**Estimada frente a real (12/12/2026):** M → L, se quedó corta. Los comparadores de ruta tienen 8 commits en 6 días desde el 18/10, y las etiquetas «Más rápida», «Más barata», «Menos cambios» y «Sin tramos a pie» llegaron al final (`e9c101a`, 07/10; `868f38f`, Íñigo, 06/12; `58d0a55` y `3713661`, 07/12: unas 1.050 líneas, 307 de pruebas). El criterio 1 se reescribió el 06/12.

### US-011 — Planificar un viaje a una hora concreta

**Tipo:** 👤 Historia de usuario · **Épica:** EP-01 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero decir a qué hora quiero salir o llegar para saber qué trenes concretos tengo que coger.

**Prioridad:** Should — sin ella la app solo planifica «ahora», que sirve para salir ya pero no para preparar un viaje.

**Talla:** L — dos modos de búsqueda distintos (salir y llegar), fecha y hora, y qué hacer cuando no hay trenes.

**Criterios de aceptación**

1. El usuario elige «Salir a partir de» o «Llegar antes de» e indica fecha y hora. Por defecto aparecen la fecha y la hora actuales.
2. El origen y el destino son estaciones de Cercanías Madrid elegidas en el buscador del formulario de rutas.
3. Con «Salir a partir de» se muestran hasta 5 rutas ordenadas por hora de llegada, de la más temprana a la más tardía.
4. Con «Llegar antes de» se muestran hasta 5 rutas que llegan a esa hora o antes, ordenadas de la que sale más tarde a la que sale más temprano.
5. Cada ruta muestra la hora de salida y de llegada, los trenes, los cambios, los minutos de espera en cada cambio y los tramos andando.
6. Si no hay ningún tren desde la hora pedida, el mensaje lo dice e indica la fecha y la hora del primer tren disponible en los 7 días siguientes, con un botón para buscar desde ese tren y otro para buscar 1 hora más tarde. Si no hay ningún tren en esos 7 días, el mensaje también lo dice.
7. Junto a las horas se indica si son «Horario previsto» (pueden variar por retrasos) o «Tiempo real».

**Requisitos y definiciones**

- Ninguna ruta tiene una espera de más de 120 minutos en un cambio.
- Si la fecha es anterior a hoy, se avisa. Si es posterior al último día de los horarios cargados, el mensaje dice «Los horarios cargados no cubren esa fecha».

**Cuestiones pendientes**

- ~~¿La planificación por hora y la comparación de alternativas (US-002) estarán siempre en la misma pantalla?~~ Resuelta en el código: sí, la fecha, la hora y «salir / llegar» están en el mismo formulario de «Comparar Rutas» que las alternativas (T-011.3).

**Se apoya en (backlog técnico):** 🔗 US-010.

**Tareas técnicas:** T-011.1 a T-011.10.

**Revisión del 04/12/2026**

- **Ambigua:** «franja solicitada», «primer servicio disponible» y «por ejemplo, de madrugada». Ahora: tres botones concretos.
- **Corrección:** los criterios 3 y 4 decían «hasta 3 opciones», pero la app da hasta 5, igual que US-002, y nadie lo ha contado como fallo. Se corrige a 5; no cambia el estado.
- **Resuelta:** la pregunta «¿tengo que dormir en la estación?» se responde con el máximo de 120 minutos de espera.
- **Solapamiento:** el criterio 2 de US-021 también pedía «salir / llegar». Aquí queda la búsqueda; en US-021, solo el campo del formulario.

**Decisión del 06/12/2026**

- **Criterio 6 reescrito (D-08):** en lugar de los botones «desde las 06:00» y «día siguiente», la app busca el primer tren disponible y dice su fecha y hora (commit `e441fea`). Es más útil que los botones fijos porque acierta también cuando no hay servicio hasta varios días después. El criterio se escribe como lo hace la app.

**INVEST**

- **I:** sí. Ya no cita a US-001; se prueba con dos estaciones cualesquiera.
- **N:** sí. Las cifras (5 rutas, 120 minutos de espera) se pueden negociar y no fija cómo se calcula.
- **V:** sí. El viajero sabe qué tren coger para llegar a tiempo.
- **E:** sí. Criterios con números; los dos modos ya existen en la app.
- **S:** sí. L, aunque justa por tener dos modos.
- **T:** sí. Orden, número de rutas y botones son comprobables.

**Estimada frente a real (12/12/2026):** L → L, bien estimada. Empezó el 09/10 y se cerró el 06–07/12 con 3 commits de 2 personas (`e441fea`, `58d0a55` y `3713661`: unas 740 líneas, 259 de pruebas): orden por hora de llegada o de salida y primer tren disponible.

### US-004 — Consultar las próximas llegadas a una estación

**Tipo:** 👤 Historia de usuario · **Épica:** EP-01 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero ver cuándo llegan los próximos trenes a una estación para decidir cuándo ir y qué tren coger.

**Prioridad:** Should — es la consulta más rápida para quien ya sabe qué tren coger.

**Talla:** M — una búsqueda de estación y una lista de trenes con sus etiquetas.

**Criterios de aceptación**

1. El usuario elige una estación escribiendo su nombre.
2. Se muestran los próximos trenes que paran en ella, agrupados por línea: 10 por defecto.
3. Cada tren muestra su hora prevista en formato HH:MM y, si lleva retraso, «+N min».
4. Cada tren muestra su línea y la estación final hacia la que va.
5. Se muestra «Consultado a las HH:MM» y, si hay datos en tiempo real, «actualizado a las HH:MM».
6. Cada tren lleva su etiqueta de origen del dato. Un tren del que solo se tiene el horario previsto nunca aparece como «Tiempo real».
7. Si no hay llegadas, el mensaje dice cuál de estos motivos es: los horarios no cubren hoy, no hay trenes que paren en la estación, la línea elegida no para ahí o no hay más trenes en las próximas horas. Si el servidor falla, sale un mensaje distinto con un botón «Reintentar».

**Cuestiones pendientes**

- ¿Se mostrarán las cancelaciones como un estado propio del tren?

**Se apoya en (backlog técnico):** 🔗 US-003 (obtener los datos de Renfe).

**Tareas técnicas:** T-004.1 a T-004.6.

**Revisión del 04/12/2026**

- **Ambigua:** «los siguientes servicios» sin número, «cuando estos datos estén disponibles» y «se informa al usuario» sin decir qué. Ahora: 10 trenes, formato de hora y cuatro motivos cerrados.
- **Resueltas:** las preguntas de todas las líneas o una (se agrupan por línea y se puede filtrar) y de los retrasos («+N min»).

**INVEST**

- **I:** sí. Con los horarios cargados se puede hacer y enseñar sola.
- **N:** sí. No dice cómo se obtienen los datos ni el diseño de la lista.
- **V:** sí. El viajero decide cuándo salir hacia la estación.
- **E:** sí. Alcance cerrado y conocido.
- **S:** sí. M.
- **T:** sí. Número de trenes, formato de hora, etiquetas y textos de los motivos.

**Estimada frente a real (12/12/2026):** M → L, se quedó corta. Fue la primera historia con código (5 commits de Íñigo el 06/10, entre ellos `09908d2` y `fa4edc6`, unas 800 líneas) y sus clases (`ConsultaLlegadas`, `LlegadaDTO`, `MotivoSinLlegadas`) se tocaron en 11 commits de 4 personas hasta el 03/12, sobre todo para añadir el tiempo real y los motivos de «sin llegadas».

### US-034 — Ver el precio del billete de una ruta

**Tipo:** 👤 Historia de usuario · **Épica:** EP-01 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero ver cuánto cuesta el billete sencillo de cada ruta para saber lo que voy a pagar y elegir la más barata si me interesa.

**Prioridad:** Should — ayuda a elegir ruta, pero se puede viajar sin conocer el precio.

**Talla:** S — una tabla de precios por zonas y un cálculo por ruta.

**Criterios de aceptación**

1. Cada ruta muestra el precio del billete sencillo según el número de zonas: 1–2 zonas 1,70 €, 3 zonas 1,85 €, 4 zonas 2,60 €, 5 zonas 3,40 €, 6 zonas 4,05 €, 7 zonas 5,50 €.
2. El número de zonas va desde la zona más céntrica hasta la más alejada de todas las estaciones por las que pasa el viaje, contando las de en medio, y se muestra junto al precio. Ejemplo: un viaje que pasa por estaciones de zona A, B1 y B2 cuenta 3 zonas.
3. Una ruta con cambios de tren tiene un único precio, no la suma de un billete por tramo.
4. Si el viaje usa la C9, se suma al precio el billete de Zona Verde (8,70 €).
5. Si alguna estación del viaje no tiene zona conocida, se muestra «Precio no disponible» en lugar de un precio y, al ordenar por precio, esa ruta va al final.

**Requisitos y definiciones**

- Los precios son los de la tabla de Renfe consultada el 02/12/2026. Si Renfe la cambia, hay que cambiar este criterio.

**Cuestiones pendientes**

- ¿Se mostrarán también el billete de ida y vuelta y los abonos?
- ¿Cómo se avisará si Renfe cambia la tabla de precios o la zona de alguna estación?

**Se apoya en (backlog técnico):** 🔗 US-010.

**Tareas técnicas:** T-034.1 a T-034.7.

**Revisión del 04/12/2026**

- **Bien escrita:** precios exactos y qué hacer si falta la zona.
- **Ambigua:** el criterio 2 era difícil de entender sin un ejemplo (añadido). El criterio 4 no decía si la Zona Verde se suma al resto; la app la **suma** y así queda escrito.
- **Aviso:** el commit de US-027 del 03/12 hizo que una estación sin zona se salte y se calcule igualmente un precio. Eso incumple el criterio 5 (tarea T-034.7). Ver [Estado de las historias](estado_historias).
- **Relación:** US-027 usa esta tabla para calcular el coste con el título del usuario. Es una relación de contenido, no una dependencia.

**INVEST**

- **I:** sí. Se prueba con cualquier ruta calculada.
- **N:** sí. Deja abiertos la ida y vuelta y los abonos.
- **V:** sí. El viajero sabe lo que va a pagar.
- **E:** sí. La tabla de precios está en la propia historia.
- **S:** sí. S, 5 criterios.
- **T:** sí. Es la historia más testeable: cada criterio tiene cifras exactas. Sirve de modelo para las demás.

**Reflexión sobre la estimación:** S (3 puntos) parece razonable, aunque ajustada, para calcular y mostrar tarifas por zonas y tratar casos especiales como la C9 o estaciones sin zona. `4ad46b8` añade 334 líneas de implementación/pruebas y 101 filas de datos de zonas; ese volumen no equivale directamente a tiempo y no hay horas registradas para confirmar la estimación.


**Estimada frente a real (12/12/2026):** S → M, se quedó corta. 4 commits de 2 personas entre el 02/12 y el 07/12 (`4ad46b8`, `aba945a`, `c906d98` y `7096115`: unas 1.000 líneas, 470 de pruebas). Después de darla por hecha hubo tres arreglos: «Precio no disponible» sin zona (T-034.5), precios en un archivo de configuración (T-034.6, `c906d98`) y la zona de Vallecas con su código nuevo en los horarios de diciembre (`7096115`).
</details>

---

## EP-05 — Análisis y mejora de la movilidad
<details>
<summary><b>Ver las historias de usuario de EP-05</b></summary>

> En esta épica lo que más falla es la **E** de INVEST: varias historias no saben de dónde salen sus datos. Las que siguen pendientes llevan como primera tarea una investigación corta (2 horas como máximo). Hay propuestas para sustituir US-007 por US-037 («Ver la puntualidad de cada línea») y para pasar US-009 a `Won't`, pendientes de decisión en [Mejoras y decisiones pendientes](mejoras_y_decisiones).

### US-008 — Identificar zonas mal comunicadas

**Tipo:** 👤 Historia de usuario · **Épica:** EP-05 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como analista de movilidad, quiero ver qué zonas tienen poco tren o quedan lejos de una estación para estudiar dónde mejorar el servicio.

**Prioridad:** Could — es la base de los análisis, pero no la usa el viajero.

**Talla:** L — cálculo de indicadores por zona y franja, umbrales y pantalla del analista.

**Criterios de aceptación**

1. Solo una cuenta de analista puede usarlo. Indica de 1 a 20 zonas (un punto y un radio de hasta 10 km; 1 km si no lo indica) y, si quiere, un día, unas franjas horarias, una estación de destino y sus propios umbrales.
2. Para cada zona se calculan las estaciones dentro del radio, las líneas que paran en ellas y los minutos andando hasta la más cercana.
3. Para cada franja se calculan los trenes por hora y, si se indicó destino, los minutos hasta él.
4. Una zona sale como mal comunicada si cumple al menos una condición: más de 15 minutos andando a la estación más cercana, menos de 4 trenes por hora, o más de 60 minutos hasta el destino. El resultado dice qué umbral incumple.
5. Se comparan las zonas en las franjas por defecto (7–9, 11–13, 17–19 y 21–23 h) o en las que elija el analista (hasta 6).
6. El informe muestra los umbrales y supuestos usados (velocidad andando 4,5 km/h, horario previsto).
7. El informe dice que el resultado depende de esos umbrales y no es una clasificación oficial.
8. Todo lo anterior se hace desde la pestaña «Análisis» de la app.

**Cuestiones pendientes**

- ¿Se tendrá en cuenta la población de cada zona?
- ¿Se representarán los resultados en el mapa?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-008.1 a T-008.7.

**Revisión del 04/12/2026**

- **Ambigua:** la versión anterior preguntaba «¿qué significa exactamente estar mal comunicada?». La app ya lo responde con umbrales; ahora están en los criterios 4 y 5.
- **Demasiado larga:** 7 criterios, y los dos últimos hablaban de cómo redactar. Ahora son textos concretos del informe.

**INVEST**

- **I:** sí. No depende de otras historias.
- **N:** sí. Los umbrales los puede cambiar el analista.
- **V:** sí. Es la base para proponer mejoras.
- **E:** sí. Indicadores y umbrales definidos.
- **S:** sí. L, ya terminada.
- **T:** sí. Umbrales numéricos (15 min, 4 trenes/h, 60 min).

**Reflexión sobre la estimación:** La talla L (8 puntos) parece ajustada a la baja: `9dba111` añadió 925 líneas de backend y pruebas, incluidas 21 pruebas nuevas, y `819f3f8` incorporó una interfaz compartida con US-030. Las líneas no miden horas y no hay un registro horario suficiente para cuantificar el desvío.

**Estimada frente a real (08/12/2026):** L → L, pero en el límite. Rodrigo hizo el cálculo en un día (`9dba111`, 925 líneas con 21 pruebas) y Pedro hizo la pantalla al día siguiente (`819f3f8`, compartida con US-030). El 07/12 hubo correcciones (`3713661`). Son 3 días con commits y 2 personas, cerca del máximo de una L. La próxima vez conviene separar el cálculo de la pantalla del analista.

### US-029 — Comparar indicadores entre dos periodos

**Tipo:** 👤 Historia de usuario · **Épica:** EP-05 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como analista de movilidad, quiero comparar dos periodos para ver si el servicio ha mejorado o empeorado.

**Prioridad:** Should — permite ver tendencias con datos que la app ya guarda.

**Talla:** L — elegir periodos e indicador, tabla comparativa y avisos de cobertura.

**Criterios de aceptación**

1. El analista elige dos periodos (inicio y fin de cada uno) y uno de estos indicadores: minutos con incidencia por línea o trenes por hora por zona.
2. Se muestra una tabla con el valor de cada periodo y la diferencia, en número y en %.
3. Se muestra cuántos días con datos tiene cada periodo. Si alguno no tiene datos de todo el periodo, se avisa.
4. Si los horarios oficiales cambiaron entre los dos periodos, se avisa: «Los horarios de Renfe cambiaron entre los dos periodos».
5. Junto a la comparación aparece el texto «La diferencia no indica por sí sola la causa».
6. Solo las cuentas de analista pueden usarlo; las demás reciben acceso denegado.

**Cuestiones pendientes**

- ~~¿Qué mínimo de días con datos se exigirá para permitir la comparación?~~ Resuelta en el código: por defecto basta 1 día con datos en cada periodo, y el analista puede pedir más en el formulario («mínimo de días»).
- Limitación conocida del criterio 4: la app solo conoce los horarios que tiene cargados, así que avisa si su inicio de validez o su descarga caen entre los dos periodos; no guarda los horarios anteriores para compararlos.

**Se apoya en (backlog técnico):** 🔗 US-017 (detectar incidencias), que guarda el historial de incidencias.

**Tareas técnicas:** T-029.1 a T-029.5.

**Revisión del 04/12/2026**

- **Ambigua:** «periodos comparables», «los mismos indicadores», «evidencia suficiente». El antiguo criterio 5 («no atribuye causalidad») no lo hace la app sino quien lee; ahora es un texto fijo.
- **Independencia:** dependía de US-007 y US-008, que son `Could`; una `Should` no puede colgar de dos `Could`. Ahora usa indicadores que la app ya calcula.

**INVEST**

- **I:** sí. Usa datos que ya guarda la app.
- **N:** sí. El mínimo de datos queda abierto.
- **V:** sí. Detecta si una línea va a peor.
- **E:** sí. Indicadores cerrados (dos).
- **S:** sí. L; reutilizando los cálculos existentes podría bajar a M.
- **T:** sí. Tabla, porcentaje y textos fijos.

**Estimada frente a real (12/12/2026):** L → L, bien estimada. Se hizo en 2 días (06–07/12) por Diego y Sergio (`f2b3d55`): unas 600 líneas, 185 de pruebas, con el aviso de cambio de horarios corregido al final (T-029.4).

### US-030 — Ver cómo afectan las incidencias al servicio

**Tipo:** 👤 Historia de usuario · **Épica:** EP-05 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como analista de movilidad, quiero ver cuánto tiempo han estado afectadas las líneas por incidencias para saber cuáles salen más perjudicadas.

**Prioridad:** Should — usa el historial de incidencias que ya existe y da un indicador útil.

**Talla:** M — un informe por línea con comparación con el periodo anterior.

**Criterios de aceptación**

1. Solo una cuenta de analista puede usarlo. Elige un periodo (por defecto, los últimos 7 días; como mucho 366) y, si quiere, una línea o unas incidencias de una lista.
2. Para cada línea se muestran el número de incidencias, los minutos con incidencia (sin contar dos veces las que se solapan), el % del periodo afectado y cuántos viajeros declararon incidencias.
3. Cada valor se compara con el periodo justo anterior de la misma duración (una semana antes si dura una semana o menos), solo si hay datos de ese periodo. Si no los hay, se dice.
4. Se listan las líneas y estaciones afectadas y qué parte del periodo tiene datos.
5. Los resultados observados y los estimados van separados y cada uno con su explicación.

**Cuestiones pendientes**

- ~~¿Cuántos meses de historial de incidencias se conservan?~~ Resuelta en el código: no se borra ninguna; se conserva todo el historial desde que la app empezó a recibir datos.

**Se apoya en (backlog técnico):** 🔗 US-017 (detectar incidencias).

**Tareas técnicas:** T-030.1 a T-030.6.

**Revisión del 04/12/2026**

- **Ambigua:** «una referencia temporal adecuada», «cuando los datos lo permiten», «la cobertura de los datos». La app ya lo concreta; ahora está en los criterios.
- **Título:** decía «impacto en la accesibilidad», pero lo que mide es el tiempo con incidencias de cada línea. Se cambia el título.
- **Independencia:** dependía de US-007, US-008, US-017 y US-029, pero se hizo sin US-007 ni US-029. Ahora solo se apoya en US-017.

**INVEST**

- **I:** sí. Solo necesita el historial de incidencias.
- **N:** sí. El periodo por defecto se puede negociar.
- **V:** sí. Saber qué líneas sufren más.
- **E:** sí. Indicadores cerrados.
- **S:** sí. M.
- **T:** sí. Cuatro indicadores y una regla de comparación fija.


**Estimada frente a real (12/12/2026):** M → L, se quedó corta. 6 commits de 3 personas entre el 29/11 y el 07/12 (de `ae4318e` a `3713661`: unas 2.400 líneas, 718 de pruebas) y una pantalla compartida con US-008; la comparación con el periodo anterior llegó al final.
</details>

---

## EP-07 — Interfaz de movilidad y seguimiento en tiempo real
<details>
<summary><b>Ver las historias de usuario de EP-07</b></summary>

### US-012 — Ver la red y los trenes en un mapa *(fusionada)*

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado:** Fusionada el 06/12/2026 en US-023 y US-024

**Decisión del 06/12/2026 (D-01):** el equipo fusiona esta historia porque repetía criterios de otras dos:

| Criterio de US-012 | Dónde queda |
|---|---|
| 1. Líneas con su color oficial y estaciones | US-023, criterio 1 |
| 2. Al pulsar una estación, nombre y líneas | US-023, criterio 3 |
| 3. Cada tren de Madrid sobre su línea | US-024, criterio 1 |
| 4. Posiciones actualizadas cada 30 s como máximo | US-024, criterio 3 |
| 5. Aviso de datos antiguos con la hora | US-024, criterio 4 |
| 6. Leyenda con las líneas sin posiciones | US-024, criterio 7 |
| 7. Usable en menos de 3 s y a 360 px | No se traslada: los tiempos se retiraron también de US-023, y el ancho de 360 px ya lo pide US-026 para toda la web |

Sus 13 puntos no se suman: el trabajo está contado en US-023 y US-024. El número 012 no se reutiliza.

### US-019 — Pantalla principal organizada

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero una pantalla de inicio con las funciones bien separadas para saber dónde buscar una ruta, ver una estación o abrir el mapa.

**Prioridad:** Must — sin ella el usuario no encuentra las demás funciones.

**Talla:** M — una cabecera y una fila de pestañas que se adaptan al ancho.

**Criterios de aceptación**

1. Arriba hay siempre una fila de botones visibles, uno por función: «Comparar Rutas», «Llegadas», «Estaciones», «Mapa de líneas», «Incidencias» y «Análisis».
2. Cada botón tiene icono y texto. Ninguno depende solo del color o solo del icono.
3. El botón «Buscar Rutas» es el único con fondo rojo relleno en el formulario.
4. La pestaña abierta se marca distinta a las demás y el lector de pantalla la anuncia como seleccionada.
5. Si el usuario escribe en un formulario, cambia de pestaña y vuelve, lo escrito sigue ahí.
6. A 360, 768 y 1280 px se ven todos los botones de arriba y el de la cuenta sin desplazarse a los lados.

**Cuestiones pendientes**

- ~~¿La pantalla inicial mostrará también las incidencias activas y las estaciones favoritas?~~ Resuelta en el código: no. La pantalla inicial es «Comparar Rutas»; las incidencias de las líneas del usuario se avisan con un contador en la pestaña «Incidencias» y las favoritas están en «Mi cuenta».

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-019.1 a T-019.6.

**Revisión del 04/12/2026**

- **Ambigua:** «claramente organizadas», «comprensibles», «se distingue visualmente», «sin perder innecesariamente», «se adapta». Ahora: nombres de las pestañas, color concreto y tres anchos de prueba.
- **Resuelta:** la pregunta de barra fija o menú lateral (es una fila de pestañas).

**INVEST**

- **I:** sí. No depende de nada.
- **N:** sí. El diseño concreto queda abierto.
- **V:** sí. El viajero sabe dónde está cada función.
- **E:** sí. Ya terminada.
- **S:** sí. M (se reestimó desde XL).
- **T:** sí. Lista de pestañas, color y anchos. El criterio 6 se comprueba en el navegador a los tres anchos.

**Reflexión sobre la estimación:** El commit `7d9ef4b` añade 521 líneas al `index.html`, M (5 puntos) parece adecuada para la estimación.

**Estimada frente a real (08/12/2026):** M → M, bien estimada. Salió del prototipo de la web del 22 y 23/10 (`03bd379` y `7d9ef4b`) y no hubo que rehacerla. El 07/12 solo se comprobaron los tres anchos (criterio 6).

### US-020 — Buscar estaciones y direcciones

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero buscar una estación o una dirección y que me salgan sugerencias para elegir rápido el sitio que necesito.

**Prioridad:** Must — es la puerta de entrada de rutas, llegadas y mapa.

**Talla:** M — un buscador común con sugerencias; las direcciones necesitan un servicio externo.

**Criterios de aceptación**

1. Se puede buscar escribiendo parte del nombre de una estación, sin importar tildes ni mayúsculas~~, o parte de una dirección~~ (direcciones: **`Won't`**, 06/12/2026, D-06).
2. A partir de 2 letras aparecen como máximo 8 sugerencias mientras se escribe, en el formulario de rutas y en el mapa. ~~Cuando existan direcciones, cada sugerencia dirá si es «Estación» o «Dirección».~~ (**`Won't`**, D-06.)
3. Si hay estaciones con nombres parecidos, cada sugerencia muestra un dato visible que las distingue.
4. La sugerencia se puede elegir con el ratón, tocándola, o con las flechas y Enter.
5. Si no hay resultados, un mensaje visible lo dice y se puede corregir sin salir de la pantalla.
6. Se puede borrar o cambiar lo escrito sin perder el resto del formulario.
7. El mismo tipo de buscador con sugerencias sirve para origen, destino, llegadas y mapa.
8. Un error de una letra (por ejemplo, «Atoca») sigue encontrando la estación.

**Cuestiones pendientes**

- ~~¿Hace falta un botón «✕» para borrar el campo, o basta con poder borrar escribiendo? (Criterio 6.)~~ Resuelta: no se añade el botón; se borra o cambia escribiendo y el resto del formulario se conserva (D-09).
- ~~¿El dato que distingue estaciones parecidas deben ser sus líneas (por ejemplo, «C3, C4a»)? (Criterio 3.)~~ Resuelta: no hace falta, porque no hay dos estaciones con el mismo nombre y cada sugerencia enseña el nombre completo (T-020.6).
- ¿Se ofrecerá la ubicación actual del dispositivo como sugerencia si el usuario da permiso?
- ¿Se guardarán búsquedas recientes? Si es así, ¿en la cuenta o en el navegador?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-020.1 a T-020.10.

**Revisión del 04/12/2026**

- **Ambigua:** «ordenadas por relevancia», «información suficiente para distinguirla», «fácilmente». Ahora: 2 letras, 8 sugerencias y ejemplo de errata. Las dudas sobre el dato que distingue estaciones y el botón «✕» se resolvieron el 07/12 sin hacer más estrictos los criterios 3 y 6 (T-020.6 y D-09).
- **Técnica:** se quitó la pregunta sobre «distintas fuentes oficiales de Cercanías» (solo hay una).
- **Decisión del 06/12/2026 (D-06):** buscar **direcciones** necesitaba un servicio externo de mapas; esa parte de los criterios 1 y 2 pasa a `Won't`. El buscador queda para estaciones.

**INVEST**

- **I:** sí. Funciona con las estaciones ya cargadas.
- **N:** sí. El servicio de direcciones queda abierto.
- **V:** sí. Encontrar rápido el sitio.
- **E:** con dudas en las direcciones (servicio externo sin decidir); el resto, sí.
- **S:** sí. M, aunque con 8 criterios es justa.
- **T:** sí. Números (2 letras, 8 sugerencias) y ejemplo de errata; las dudas de los criterios 3 y 6 se resolvieron el 07/12 (T-020.6 y D-09).

**Estimada frente a real (12/12/2026):** M → M, bien estimada. `BuscadorEstaciones` tiene 11 commits en 6 días desde el 18/10, pero son cambios pequeños (unas 440 líneas); el buscador común con sugerencias se hizo el 06–07/12 (`0532eba` y `73796b7`). La parte de direcciones pasó a `Won't` (D-06), lo que compensó el trabajo de unificar el buscador.

### US-021 — Formulario de búsqueda de ruta

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero un formulario sencillo para indicar origen, destino, hora y preferencias antes de buscar la ruta.

**Prioridad:** Must — es la forma de pedir una ruta.

**Talla:** M — campos, avisos junto a cada campo y bloqueo mientras se calcula.

**Criterios de aceptación**

1. Origen y destino tienen títulos e iconos distintos, y un botón los intercambia con un clic.
2. Hay un selector «Salir a partir de» / «Llegar antes de».
3. Hay campos de fecha y hora, y el criterio de orden (tiempo, precio o cambios) se cambia sin salir de la pestaña.
4. Si falta un campo obligatorio, no se envía la búsqueda y aparece un aviso debajo de ese campo (por ejemplo, «Indica la fecha del viaje»).
5. Mientras se calcula, se muestra que está calculando y los botones «Buscar Rutas» y de criterio quedan desactivados hasta la respuesta.
6. Los resultados salen en la misma pestaña y el formulario conserva lo escrito.
7. Si la búsqueda no da rutas o falla, el formulario conserva lo escrito y se muestra el motivo con un botón para reintentar o cambiar la búsqueda.

**Cuestiones pendientes**

- ~~¿Se permitirá elegir el origen y el destino directamente sobre el mapa? (Ver US-001, criterio 2.)~~ Ya no aplica: elegir un punto en el mapa (criterio 2 de US-001) pasó a `Won't` (D-06).

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-021.1 a T-021.8.

**Revisión del 04/12/2026**

- **Ambigua:** «formulario claro», «diferencia visualmente», «evita enviar accidentalmente», «preferencias disponibles». Ahora: botón de intercambio, tres criterios de orden y botones desactivados.
- **Solapamiento:** con US-011 (hora) y US-032 (errores). Aquí quedan solo los campos y su comportamiento; la búsqueda por hora es de US-011 y los textos de error, de US-032.
- **Resuelta:** la pregunta de qué preferencias mostrar (tiempo, precio o cambios) y si se conservan los criterios (sí, criterio 6).

**INVEST**

- **I:** sí. Se prueba con el formulario solo; ya no cita otras historias.
- **N:** sí. El diseño queda abierto.
- **V:** sí. El viajero pide la ruta en un solo sitio.
- **E:** sí.
- **S:** sí. M.
- **T:** sí. Cada criterio es un comportamiento visible.

**Estimada frente a real (12/12/2026):** M → M, bien estimada. El formulario existía desde el prototipo del Sprint 3; los avisos junto a cada campo y el bloqueo mientras calcula se cerraron el 07/12 (`3713661`, Pedro), en un commit compartido con US-022.

### US-022 — Ver los resultados de una ruta de forma comprensible

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero ver la ruta ordenada y fácil de leer para entender los tramos, las horas y los cambios.

**Prioridad:** Must — sin una lectura clara la ruta no sirve.

**Talla:** M — tarjetas de ruta con tramos, etiquetas y motivo cuando no hay ruta.

**Criterios de aceptación**

1. Arriba se ven el origen, el destino, la hora pedida («Salir desde» o «Llegar antes del») y el número de rutas. Cada ruta muestra hora de salida, hora de llegada y duración en minutos.
2. Cada ruta muestra sus tramos en orden: línea, sentido del tren, estación de subida y de bajada, paradas intermedias y tramos andando. Entre tramos se indica dónde se cambia y cuántos minutos se espera.
3. Cada línea se muestra con su nombre escrito (C3, C4…), no solo con su color, y los tramos andando tienen un icono distinto.
4. Cada ruta muestra duración, precio y número de cambios en el mismo sitio.
5. Cada ruta y cada tramo llevan su etiqueta de origen del dato y, si es «Tiempo real», la hora del último dato.
6. El detalle de cada tramo se abre dentro de la tarjeta de su ruta, sin salir de la lista.
7. Si no hay ruta, el mensaje dice cuál de estos motivos es (misma estación, ninguna combinación de trenes las une, los horarios no cubren esa fecha, las líneas no circulan ese día o no hay trenes a esa hora) y ofrece botones para cambiar hora, fecha o estaciones.

**Cuestiones pendientes**

- ¿Se podrá centrar cada tramo en el mapa desde su detalle?

**Se apoya en (backlog técnico):** 🔗 US-010.

**Tareas técnicas:** T-022.1 a T-022.7.

**Revisión del 04/12/2026**

- **Ambigua:** «fácil de leer», «diferencias principales», «sin perder la visión general», «el motivo conocido». Ahora hay una lista cerrada de datos por tramo y cinco motivos cerrados.
- **Solapamiento:** el antiguo criterio 4 repetía US-002 (diferencias entre alternativas); ahora solo pide que duración, precio y cambios estén juntos.
- **Resuelta:** la pregunta de lista o línea temporal (tarjetas con tramos desplegables).

**INVEST**

- **I:** sí. Se prueba con cualquier búsqueda; ya no cita otras historias.
- **N:** sí. El diseño de la tarjeta queda abierto.
- **V:** sí.
- **E:** sí.
- **S:** sí. M, 7 criterios.
- **T:** sí. Datos de cada tramo y lista cerrada de motivos.

**Estimada frente a real (12/12/2026):** M → M, bien estimada. Las tarjetas de ruta vienen del Sprint 3; el 03/12 se añadieron los motivos de «sin ruta» y el 07/12 el origen y la hora del dato en todos los tramos (`3713661`, compartido con US-021).

### US-023 — Explorar la red en un mapa interactivo

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero moverme por un mapa de la red para encontrar estaciones, líneas y cambios antes de elegir mi ruta.

**Prioridad:** Should — ayuda a orientarse, pero se puede buscar una ruta sin mapa.

**Talla:** L — mapa con leyenda, controles, ficha de estación, buscador, filtros y marcas de incidencias.

**Criterios de aceptación**

1. El mapa muestra todas las líneas y estaciones de Cercanías Madrid y una leyenda con el nombre y el color de cada línea.
2. Hay botones «+», «−» y «ver todo», y se puede acercar con la rueda o con dos dedos y mover arrastrando.
3. Al pulsar una estación se ven su nombre, sus líneas y un botón a sus próximas llegadas.
4. Un buscador en el mapa centra y selecciona la estación elegida.
5. Se puede mostrar u ocultar cada línea por separado.

**Cuestiones pendientes**

- ~~¿Qué líneas estarán visibles por defecto al abrir el mapa?~~ Resuelta en el código: todas; después cada una se puede ocultar con su botón (T-023.5).

**Se apoya en (backlog técnico):** 🔗 US-003.

**Tareas técnicas:** T-023.1 a T-023.8.

**Revisión del 04/12/2026**

- **Ambigua:** «controles visibles y gestos habituales», «de forma comprensible», «rendimiento y legibilidad razonables» (el antiguo criterio 7 era el peor caso de «se puede cumplir a medias»). Ahora: botones concretos, símbolo y texto, y tiempos en segundos.
- **Técnica / otros transportes:** «cada operador o tipo de servicio» pasa a «cada línea», y «capas» pasa a «mostrar u ocultar cada línea».
- **Resueltas:** las preguntas de mapa geográfico o esquema y de qué biblioteca usar (ya decidido en el código).

**Decisión del 06/12/2026**

- **Criterios retirados:** el equipo quita el antiguo criterio 6 (símbolo de aviso en las estaciones de líneas con incidencia y texto «Incidencia» en su ficha) y el antiguo criterio 7 (el mapa aparece en menos de 3 s y responde en menos de 1 s). No se consideran relevantes para el producto: las incidencias ya se ven en el panel de incidencias, en el detalle de cada estación (US-025) y en las rutas (US-031). Con ello deja de apoyarse en US-017.

**INVEST**

- **I:** sí. Se prueba con el mapa solo; ya no cita otras historias.
- **N:** sí. Las líneas visibles por defecto quedan abiertas.
- **V:** sí.
- **E:** sí.
- **S:** sí. L, 5 criterios.
- **T:** sí. Botones y comportamientos concretos.

**Estimada frente a real (12/12/2026):** L → M, fue alta. Los criterios 6 y 7 se retiraron por decisión del equipo; el resto se hizo en un commit grande el 11/11 (`c4d4044`, unas 470 líneas) y retoques de Íñigo y Sergio en 3 días.

### US-024 — Ver los trenes en tiempo real en el mapa

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero ver en el mapa dónde están ahora los trenes para decidir cuándo ir a la estación.

**Prioridad:** Should — útil, pero no imprescindible para planificar.

**Talla:** L — posiciones, refresco, destino del tren, aviso de datos antiguos y leyenda.

**Criterios de aceptación**

1. Solo aparecen trenes de Cercanías Madrid, sobre la línea que recorren y con un símbolo distinto al de las estaciones.
2. Cada tren muestra su línea y su estación de destino.
3. Las posiciones se actualizan solas cada 30 segundos como máximo y se muestra la hora de la última actualización.
4. Si los datos son antiguos, los trenes se ven atenuados y aparece «Datos sin actualizar desde las HH:MM».
5. Al pulsar un tren se ven su línea, su próxima parada y su retraso en minutos.
6. Hay un botón para mostrar u ocultar los trenes.
7. La leyenda indica qué líneas no tienen posiciones en tiempo real.

**Cuestiones pendientes**

- ~~¿Se animará el movimiento de los trenes o se cambiará su posición de golpe?~~ Resuelta en el código: los trenes se desplazan con una transición de algo más de un segundo, y sin animación si el usuario pide reducir el movimiento.
- ~~¿Qué debe ocurrir si se pierde la conexión mientras se mira el mapa? (Hoy cubre el caso el criterio 4.)~~ Resuelta: lo cubre el criterio 4 (los trenes con datos antiguos se atenúan) y el mapa vuelve a pedir las posiciones solo a los pocos segundos.

**Se apoya en (backlog técnico):** 🔗 US-003.

**Tareas técnicas:** T-024.1 a T-024.8.

**Revisión del 04/12/2026**

- **Ambigua:** «cuando esté disponible», «evita presentar la posición como actual», «información disponible». Ahora: qué se ve en cada caso y el texto exacto del aviso.
- **Solapamiento:** resuelto el 06/12/2026: US-012 se fusiona en esta historia y en US-023.
- **Independencia:** dependía de US-017 (incidencias), que no tiene relación con estos criterios. Se quita.

**INVEST**

- **I:** sí. Solo necesita los datos en tiempo real de Renfe (backlog técnico).
- **N:** sí. La animación queda abierta.
- **V:** sí.
- **E:** sí.
- **S:** sí. L con 7 criterios.
- **T:** sí. 30 segundos, 2 minutos y texto fijo.

**Estimada frente a real (12/12/2026):** L → XL, se quedó corta. Se retiró del Sprint 4 y volvió después; absorbió los criterios 3 a 6 de US-012 (D-01) y depende del tiempo real de Renfe. En Git: 4 commits de 2 personas entre el 11/11 y el 07/12 (`c4d4044`, `becc6aa`, `2ebf614` y `3713661`: unas 1.300 líneas, 240 de pruebas) y la hora de los datos de Renfe (TT-003.6) al final. Confirma la regla 2 de la calibración.

### US-025 — Ver el detalle de una estación

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero abrir una estación desde el buscador o el mapa y ver en un solo sitio sus líneas, sus próximos trenes y sus incidencias.

**Prioridad:** Should — reúne en un sitio lo que está repartido en varias pestañas.

**Talla:** M — una vista de detalle que reutiliza las llegadas y las incidencias.

**Criterios de aceptación**

1. El detalle muestra el nombre de la estación, su ubicación y sus líneas.
2. Las próximas llegadas aparecen agrupadas por línea y se pueden filtrar por línea.
3. Cada llegada lleva su etiqueta de origen del dato.
4. Se muestra «Consultado a las HH:MM» y un botón «Actualizar» que vuelve a pedir las llegadas (se bloquea unos segundos entre pulsaciones).
5. Si hay incidencias activas en sus líneas, salen en un recuadro aparte, separado de las llegadas.
6. Desde el detalle hay botones «Ver en el mapa», «Ruta desde aquí», «Ruta hasta aquí» y «Guardar favorita».
7. Si no hay llegadas, se explica el motivo con los mismos cuatro mensajes de las próximas llegadas (US-004, criterio 7) y se dice si es por falta de servicio o de datos. Un fallo del servidor sale aparte, con «Reintentar».

**Cuestiones pendientes**

- ¿Se mostrará la accesibilidad de la estación (dato de US-028)?

**Se apoya en (backlog técnico):** 🔗 US-003 y 🔗 US-017.

**Tareas técnicas:** T-025.1 a T-025.7.

**Revisión del 04/12/2026**

- **Ambigua:** «cuando la información lo permita», «cuando sea posible», «claramente diferenciadas», «si corresponde». Ahora: recuadro aparte, botón «Actualizar» y cuatro botones con nombre.
- **Resuelta:** la pregunta del límite de la actualización manual (se bloquea unos segundos).

**INVEST**

- **I:** sí. Se prueba con una estación cualquiera; ya no cita otras historias como dependencia.
- **N:** sí.
- **V:** sí. Todo lo de una estación en un sitio.
- **E:** sí.
- **S:** sí. M.
- **T:** sí. Botones y textos concretos.

**Estimada frente a real (12/12/2026):** M → S, fue alta. Reutiliza las llegadas de US-004 y las incidencias de US-017: en Git solo se ve `DetalleEstacion` (`f235af2`, 35 líneas, 03/12) y la vista en la web. Confirma la regla 3 de la calibración.

### US-026 — Usar la app en cualquier dispositivo y con ayudas de accesibilidad

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como usuario, quiero usar las funciones principales desde cualquier dispositivo y con ayudas de accesibilidad para consultar la red sin barreras.

**Prioridad:** Must — la app tiene que poder usarla cualquier persona, también desde el móvil.

**Talla:** L — revisión de todas las pestañas con teclado, lector de pantalla, contraste y conexión lenta.

**Criterios de aceptación**

1. A 360, 768 y 1280 px, ninguna pestaña obliga a desplazarse a los lados.
2. Todo lo que se puede pulsar se usa solo con teclado (Tab, Shift+Tab, Enter, Esc), en el orden de la pantalla.
3. Todos los campos, botones y mensajes tienen un nombre que el lector de pantalla lee.
4. Hay una revisión con la norma de accesibilidad web WCAG 2.1, nivel AA (contraste de texto de al menos 4,5:1 y elemento seleccionado con el teclado siempre visible), publicada en la wiki y sin fallos graves pendientes.
5. Líneas, incidencias, errores y avisos llevan texto además de color.
6. La pestaña «Estaciones» permite consultar como lista lo que muestra el mapa.
7. Con la conexión limitada a «3G lenta» en el navegador, la búsqueda de rutas responde en menos de 10 segundos.

**Cuestiones pendientes**

- ¿Qué navegadores se considerarán compatibles en la primera versión?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-026.1 a T-026.9.

**Revisión del 04/12/2026**

- **Ambigua:** casi todos los criterios («no justificado», «cuando sea aplicable», «permiten distinguir», «conexión lenta»). Ahora: tres anchos, teclas concretas, nivel AA con contraste 4,5:1 y 10 segundos con «3G lenta».
- **Resuelta:** la pregunta del nivel de la norma (nivel AA) y la de la alternativa al mapa (pestaña «Estaciones»).
- **Demasiado amplia:** toca todas las pantallas. Se mantiene como historia y no como parte de la Definición de Hecho, para no cambiar el recuento.

**INVEST**

- **I:** sí. Es una cualidad de toda la web; se prueba sobre las pestañas que existan.
- **N:** sí. La herramienta de revisión queda abierta.
- **V:** sí. Usuarios con discapacidad o desde el móvil.
- **E:** sí, desde que se fija el nivel AA.
- **S:** justa. L que recorre todas las pestañas.
- **T:** sí. Anchos, teclas, contraste y segundos.

**Estimada frente a real (08/12/2026):** L → L, bien estimada, aunque casi todo el esfuerzo no está en el código. Solo hay dos commits pequeños (`84b27fb`, 15/11, y `342da87`, 07/12, unas 240 líneas en total). El resto fue revisión: Lighthouse en las seis pestañas, la prueba con «3G lenta» y tres commits en la wiki el 07/12 ([Revisión de accesibilidad](revision_accesibilidad)). En esta historia las líneas no sirven para medir el esfuerzo.

### US-031 — Ver avisos de incidencias dentro de la app

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero ver en la app las incidencias de mis líneas para decidir si busco otra ruta.

**Prioridad:** Should — avisa a tiempo de problemas que cambian la ruta.

**Talla:** L — lista de incidencias filtrada por usuario, detalle, activas y finalizadas.

**Criterios de aceptación**

1. Con la sesión iniciada y alguna línea marcada como frecuente, se muestran las incidencias activas de esas líneas. Sin sesión, las de todas las líneas.
2. Cada aviso muestra la línea, la descripción, la hora de inicio y la de última actualización.
3. Al pulsar un aviso se ve su descripción completa, y un botón «Volver» devuelve a donde estaba el usuario (por ejemplo, los resultados de la ruta).
4. Las incidencias terminadas hace poco aparecen aparte, con el texto «Finalizada».
5. Si no hay incidencias, se dice «No hay incidencias activas». Si no se han podido consultar, se dice «No se pudieron consultar las incidencias».

**Cuestiones pendientes**

- ~~¿Cómo se ordenarán las incidencias que afectan a varias líneas?~~ Resuelta en el código: un aviso que afecta a varias líneas se guarda una vez por línea, así que aparece en cada una; las listas van de la más reciente a la más antigua y, en la ficha de una estación, se juntan en una sola fila con todas sus líneas.

**Se apoya en (backlog técnico):** 🔗 US-017 (detectar incidencias).

**Tareas técnicas:** T-031.1 a T-031.5.

**Revisión del 04/12/2026**

- **Ambigua:** «relevantes», «más detalles», «claramente». Ahora: qué incidencias se ven con y sin sesión, botón «Volver» y textos fijos.
- **Resuelta:** la pregunta de si se muestran avisos a usuarios sin cuenta (sí, de todas las líneas).
- **Independencia:** las líneas frecuentes se escriben como condición inicial («con alguna línea marcada como frecuente»), no como dependencia.

**INVEST**

- **I:** sí. La condición inicial se prepara en la prueba.
- **N:** sí.
- **V:** sí. Decidir si buscar otra ruta.
- **E:** sí.
- **S:** sí. L, 5 criterios.
- **T:** sí. Textos fijos y comportamientos visibles.

**Reflexión sobre la estimación:** L (8 puntos) parece razonable, aunque ajustada, para integrar y presentar incidencias con sus estados. Los commits `ce9ca22`, `48336ac`, `6bdf0e1`, `1cdec49` y `051b479` suman 868 altas y 23 bajas en código, interfaz y pruebas; no hay horas registradas y las LOC no permiten medir por sí solas el esfuerzo.

**Estimada frente a real (08/12/2026):** L → L, bien estimada. Pedro la hizo en tres días (del 29/11 al 01/12), con un commit por criterio (`ce9ca22`, `48336ac`, `6bdf0e1` y `1cdec49`). Son unas 870 líneas, unas 350 de ellas de pruebas, y después solo hubo pequeñas correcciones (`051b479` y `3713661`).

### US-032 — Entender los errores, los resultados vacíos y los datos antiguos

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero entender qué pasa cuando una búsqueda no da resultados, falla o usa datos antiguos para saber qué hacer.

**Prioridad:** Must — sin estos mensajes el usuario no sabe si la app falla o si no hay trenes.

**Talla:** L — mensajes comunes para todas las pestañas y avisos de datos antiguos.

**Criterios de aceptación**

1. Si falla una búsqueda de rutas o de llegadas, un mensaje visible dice qué ha pasado y hay un botón «Reintentar».
2. Tras un error, los campos rellenados conservan su contenido.
3. «No hay resultados» (fondo amarillo) y «fallo del servidor o sin conexión» (fondo rojo, con «Reintentar») son mensajes distintos.
4. Si los horarios están a punto de caducar, sale arriba un aviso amarillo; si han caducado, uno rojo. Los datos en tiempo real muestran la hora de su última actualización.
5. El lector de pantalla anuncia los mensajes y sus botones se usan con teclado.

**Cuestiones pendientes**

- ~~¿Qué errores se podrán reintentar automáticamente, sin pulsar el botón?~~ Resuelta en el código: solo la posición de los trenes del mapa se vuelve a pedir sola; en rutas y llegadas se usa el botón «Reintentar».
- ~~¿Debe el indicador de tiempo real cambiar de color cuando el dato es antiguo (más de 2 minutos)?~~ Resuelta en el código: sí, pasa a ámbar con más de 2 minutos (T-032.5).

**Se apoya en (backlog técnico):** 🔗 US-003.

**Tareas técnicas:** T-032.1 a T-032.7.

**Revisión del 04/12/2026**

- **Ambigua:** «mensaje comprensible», «cuando sea seguro hacerlo», «se evita presentarlos como actuales». Ahora: botón «Reintentar», colores y avisos concretos.
- **Solapamiento:** con los criterios de error de US-004, US-021, US-022 y US-025. Propuesta: esta historia define los mensajes y las demás los usan.
- **Aviso:** el criterio 4 se ha concretado en lo que hace la app (aviso amarillo o rojo e indicador de última actualización), sin exigir que se bloqueen las rutas. Hacerlo más estricto cambiaría su estado.

**INVEST**

- **I:** sí. Se prueba en las pestañas Rutas y Llegadas sin depender de otras historias.
- **N:** sí. El reintento automático queda abierto.
- **V:** sí. El viajero sabe qué hacer cuando algo falla.
- **E:** sí.
- **S:** justa. L que cruza varias pestañas.
- **T:** sí. Botón, colores y textos concretos.

**Estimada frente a real (08/12/2026):** L → M, la estimación fue alta. Reutiliza el aviso de horarios de US-033 (T-032.4) y los mensajes del servidor de TT-M.1 (T-032.7), así que tiene poco código propio (`0ac014e`, +94/−39, y `eac697d`, +10). Se trabajó en tres momentos (el 03/12 y dos veces el 07/12) porque el criterio del dato antiguo se hizo más estricto, no por su tamaño. T-032.3 sigue pendiente de comprobar.

### US-038 — Avisar de una incidencia que estoy viendo

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero avisar de una incidencia que estoy viendo en una línea para que los demás viajeros lo sepan antes de que salga en los avisos oficiales.

**Prioridad:** Could — completa los avisos oficiales, pero la app funciona sin ella.

**Talla:** S — un formulario y la agrupación de avisos iguales; el cierre reutiliza la lista de incidencias.

**Criterios de aceptación**

1. Con la sesión iniciada como viajero, en la pestaña «Incidencias» hay un formulario «Declarar incidencia» con línea, tipo, «¿Qué ocurre?» (hasta 200 caracteres) y un comentario opcional.
2. Sin sesión, en lugar del formulario aparece «Inicia sesión como viajero para declarar una incidencia.». Con una cuenta de gestor o analista no se puede declarar y se explica por qué.
3. Si ya hay una incidencia declarada activa en esa línea y de ese tipo, la declaración se suma a ella y su nivel de confianza sube con cada viajero distinto; si no, se crea una nueva.
4. Las incidencias declaradas aparecen en la lista de incidencias con la etiqueta «Declarada por viajeros».
5. Solo una cuenta de gestor puede cerrar una incidencia declarada; las demás reciben acceso denegado.

**Cuestiones pendientes**

- ~~¿Se cierran solas las declaraciones que nadie confirma en un tiempo?~~ Resuelta en el código: no, solo las cierra un gestor (T-038.4).

**Se apoya en (backlog técnico):** 🔗 US-017.

**Tareas técnicas:** T-038.1 a T-038.4.

**Origen**

- Se añadió el 06/12/2026. La función ya estaba hecha (commits de Pedro del 29 y 30/11: declaraciones con nivel de confianza y panel de incidencias con cierre por gestor), pero no la cubría ninguna historia. Propuesta en [Mejoras y decisiones](mejoras_y_decisiones#3-historias-nuevas-propuestas).

**INVEST**

- **I:** sí. Solo necesita una cuenta de viajero.
- **N:** sí. El cierre automático queda abierto.
- **V:** sí. Los viajeros se avisan entre ellos.
- **E:** sí. Ya está hecha.
- **S:** sí. S, 5 criterios.
- **T:** sí. Textos, límite de caracteres y etiqueta concretos; 25 pruebas automáticas.

**Reflexión sobre la estimación:** se registra como S (3 puntos) por decisión del equipo. La propuesta inicial era M porque incluye la agrupación de declaraciones y el cierre por el gestor; como se estimó después de hacerla, la talla no sirve para medir la desviación.

**Estimada frente a real (08/12/2026):** S → M, se quedó corta. La talla se puso después de hacerla: `394ba72` (24/11) añade 941 líneas, 539 de ellas de pruebas, y el 07/12 hubo correcciones (`3713661`). Por su volumen está entre una M y una L.
</details>

---

## EP-08 — Cuentas, personalización y alertas
<details>
<summary><b>Ver las historias de usuario de EP-08</b></summary>

### US-013 — Crear una cuenta e iniciar sesión

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero crear una cuenta y entrar con ella para conservar mis estaciones favoritas, mis rutas, mis líneas frecuentes y mi título de transporte.

**Prioridad:** Should — la consulta de rutas y llegadas es pública; la cuenta solo hace falta para guardar cosas.

**Talla:** XL — registro, entrada y salida, tipos de cuenta, privacidad y borrado de la cuenta.

**Criterios de aceptación**

1. El usuario se registra con nombre (máximo 100 caracteres), un email válido que no esté ya registrado y una contraseña de 8 caracteres o más.
2. La contraseña se guarda cifrada de forma que no se pueda volver a leer. Nunca se guarda tal cual.
3. Si el email o la contraseña no son correctos, el mensaje es siempre el mismo y no dice cuál falla.
4. Al cerrar la sesión, deja de valer. Además caduca sola a las 8 horas.
5. Cada cuenta es de un tipo (viajero, gestor o analista). Solo las de analista pueden usar la pestaña «Análisis», y solo las de gestor pueden cerrar incidencias declaradas por viajeros. El resto recibe acceso denegado.
6. El registro público solo crea cuentas de viajero.
7. Para registrarse hay que marcar la casilla de la política de privacidad, que dice qué datos se guardan y para qué.
8. El usuario puede borrar su cuenta, y con ella se borran todos sus datos guardados (favoritas, rutas, líneas frecuentes y título).

**Cuestiones pendientes**

- ¿Cómo se darán de alta los gestores y los analistas? (Propuesta US-035 en [Mejoras y decisiones pendientes](mejoras_y_decisiones).)
- ¿Se ofrecerá recuperación de contraseña?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-013.1 a T-013.9.

**Revisión del 04/12/2026**

- **Técnica:** «algoritmo de hash seguro», «sesión invalidada» y «roles» se cambian por palabras normales.
- **Ambigua:** el antiguo criterio 5 hablaba de «funciones de EP-04 y EP-05», que no existían y no se podían probar. Ahora nombra las funciones que existen.
- **Demasiado larga:** XL con 8 criterios. Ya está terminada; no se divide.
- **Resueltas:** qué se puede usar sin cuenta (rutas y llegadas son públicas) y qué pasa con las búsquedas de US-007 (se guardan sin datos del usuario).

**INVEST**

- **I:** sí. No depende de nada.
- **N:** sí. No dice qué método de cifrado usar.
- **V:** sí. Conservar lo guardado entre sesiones.
- **E:** sí. Ya terminada.
- **S:** no del todo. XL dentro del límite; se podría haber dividido en registro, tipos de cuenta y borrado.
- **T:** sí. Cada criterio es un sí o no. Conviene probar que el borrado elimina también las líneas frecuentes y el título, que se añadieron después.

**Reflexión sobre la estimación:** XL (13 puntos) parece defendible por el alcance de registro, autenticación, roles, sesiones y borrado seguro. `c96bad8` (701 altas) y `f986468` (+364/−29) mezclan cambios de US-013 con preferencias de US-014/015, así que las líneas no se pueden atribuir de forma exacta; tampoco hay horas registradas.

**Estimada frente a real (08/12/2026):** XL → XL, bien estimada. Hubo 5 días con commits entre el 13/11 y el 07/12, de tres personas: la entrada y las cuentas (`affed6c` y `c96bad8`, Diego), la revisión y los casos límite (`f986468`, Íñigo), las pruebas del 22/11 y la prueba del borrado de la cuenta (`4c07462`, 07/12). Fue la historia más larga, pero no pasó del límite de una XL.

### US-014 — Guardar estaciones favoritas

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero marcar estaciones como favoritas para ver rápido sus próximos trenes.

**Prioridad:** Could — ahorra tiempo, pero las llegadas se pueden consultar sin favoritas.

**Talla:** S — marcar, listar, abrir y quitar.

**Criterios de aceptación**

1. Con la sesión iniciada, el usuario marca una estación como favorita con la estrella desde el detalle de la estación, el directorio de estaciones o el mapa.
2. Las favoritas aparecen en «Mi cuenta» (botón de usuario arriba a la derecha).
3. Al pulsar una favorita se abre la lista de próximas llegadas de esa estación.
4. El usuario puede quitar una favorita y desaparece de «Mi cuenta».
5. Sin sesión, al pulsar la estrella se abre la ventana de inicio de sesión con un aviso que invita a entrar.
6. Las favoritas se conservan al cerrar la sesión y volver a entrar.

**Cuestiones pendientes**

- ~~¿Habrá un número máximo de favoritas?~~ Resuelta en el código: no hay máximo.
- ¿Se podrá guardar una línea o un sentido concreto dentro de una estación favorita?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-014.1 a T-014.6.

**Revisión del 04/12/2026**

- **Bien escrita.** Solo «panel personal» no decía dónde está (ahora «Mi cuenta») y el criterio 3 citaba otra historia (ahora describe lo que ve el usuario).
- **Nuevo criterio 6:** ya se cumple, porque las favoritas se guardan en el servidor.

**INVEST**

- **I:** sí. «Con la sesión iniciada» es una condición inicial, no una dependencia.
- **N:** sí. El máximo de favoritas queda abierto.
- **V:** sí. Consultar rápido las estaciones de siempre.
- **E:** sí.
- **S:** sí. S.
- **T:** sí. Todos son sí o no. Es el modelo a seguir.

**Reflexión sobre la estimación:** S (3 puntos) parece corta para el recorrido completo de marcar, consultar y quitar favoritas desde la ficha o el mapa: `affed6c` modifica el frontend (+781/−231 líneas) y `c96bad8` concentra 701 altas de backend compartidas con US-013/015. Como esos cambios no se aíslan por HU y no hay horas registradas, S solo parece razonable si se estimó un alcance más limitado.

**Estimada frente a real (08/12/2026):** S → M, se quedó corta. Comparte con US-013 y US-015 los commits de la entrada y las cuentas (`affed6c` y `c96bad8`). Además, sus pruebas se borraron el 03/12 y hubo que recuperarlas el 06/12 (`c1456a7`). Necesita servidor, «Mi cuenta» y la estrella en tres sitios, y eso es una M.

### US-015 — Guardar rutas habituales

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero guardar las rutas que hago a menudo para no escribirlas cada vez.

**Prioridad:** Could — ahorra tiempo, pero no es necesaria para buscar rutas.

**Talla:** S — guardar, listar, volver a buscar, renombrar y borrar.

**Criterios de aceptación**

1. Con la sesión iniciada, el usuario guarda la ruta que acaba de buscar con un nombre de 1 a 100 caracteres (por ejemplo, «Casa - Universidad»).
2. Se guardan origen, destino y criterio de orden (tiempo, precio o cambios), no el resultado.
3. Al pulsar una ruta guardada, se vuelve a buscar con los horarios actuales.
4. Se puede cambiar el nombre y borrarla.
5. Sin sesión, al intentar guardar se invita a entrar.

**Cuestiones pendientes**

- ¿Se podrá asociar una hora habitual de viaje a una ruta guardada?
- ¿Se usarán las rutas guardadas para sugerir líneas frecuentes?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-015.1 a T-015.5.

**Revisión del 04/12/2026**

- **Bien escrita.** Le faltaba decir qué pasa sin sesión (criterio 5) y el límite del nombre (1 a 100 caracteres).

**INVEST**

- **I:** sí. «Con la sesión iniciada» es condición inicial.
- **N:** sí.
- **V:** sí. No escribir la ruta cada vez.
- **E:** sí.
- **S:** sí. S.
- **T:** sí. Todos son sí o no.

**Reflexión sobre la estimación:** S (3 puntos) parece optimista para guardar, seleccionar y recalcular una ruta, además de renombrarla y eliminarla. `affed6c` (+781/−231 líneas de frontend) y `c96bad8` (701 altas de backend) agrupan US-015 con autenticación y favoritos, por lo que las LOC no se aíslan por historia; no hay horas registradas para confirmar el esfuerzo.

**Estimada frente a real (08/12/2026):** S → M, se quedó corta. Usa los mismos commits que US-014 y además permite renombrar, borrar y volver a calcular la ruta. Sus pruebas también se recuperaron el 06/12 (`c1456a7`), y el 07/12 hubo correcciones (`3713661`).

### US-027 — Indicar mi tarjeta y mi título de transporte

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado en el Kanban:** Completada

**Propuesta por:** Gonzalo.

**Historia de usuario**

Como viajero, quiero guardar qué tarjeta y qué título de transporte uso para que la app me avise si una ruta no está cubierta por él.

**Prioridad:** Should — evita viajar fuera de la zona del abono y pagar una multa.

**Talla:** L — guardar el título, comparar cada ruta con él, avisos y precio con el título.

**Criterios de aceptación**

1. Con la sesión iniciada, el usuario guarda, cambia o borra su tarjeta y su título en «Mi cuenta».
2. La tarjeta se elige de una lista («Tarjeta Transporte Público», «+Renfe & Tú personalizada», «+Renfe & Tú no personalizada», «Tarjeta Multi») y el título de otra («Abono Transportes», «Bonotren (10 viajes)», «Billete Ida y Regreso», «Billete Sencillo»).
3. Para el abono se indica la zona máxima que cubre (0, A, B1, B2, B3, C1 o C2). Para el Bonotren y la ida y vuelta, las estaciones de origen y destino. Para cualquiera, la fecha de caducidad (opcional).
4. Al buscar una ruta, la app la compara con el título guardado: con un abono, compara zonas; con Bonotren o ida y vuelta, compara origen y destino.
5. Si la ruta no está cubierta, se muestra un aviso rojo que dice hasta qué zona llega el viaje (o para qué trayecto vale el título) y qué tramo queda fuera.
6. El precio de cada ruta se calcula según el título elegido (por ejemplo, el precio por viaje del Bonotren, o 0 € si el abono lo cubre).
7. El usuario ve en «Mi cuenta» el título guardado y puede desactivar estos avisos.
8. Si el título ha caducado, si el abono no tiene zona o si no hay datos de precio suficientes, la ruta lo dice y nunca aparece como cubierta. Con Bonotren o ida y vuelta sin trayecto guardado, la ruta dice «No se puede comprobar tu título».

**Cuestiones pendientes**

- ¿El aviso se enviará también por email?
- ~~¿Se permitirá guardar varios títulos para elegir uno distinto en cada consulta?~~ Resuelta en el código: no, cada cuenta guarda un solo título.
- ~~Con Bonotren o ida y vuelta, ¿es obligatorio guardar el trayecto? Si el formulario lo exige, la última parte del criterio 8 no hace falta.~~ Resuelta en el código: no es obligatorio; si falta el trayecto, la app avisa «No se puede comprobar tu título» (T-027.9), así que la última parte del criterio 8 sí hace falta.

**Se apoya en (backlog técnico):** 🔗 US-010.

**Tareas técnicas:** T-027.1 a T-027.10.

**Revisión del 04/12/2026**

- **Demasiado larga:** 8 criterios que mezclan guardar el título, comprobar zonas o trayectos, calcular precios y desactivar avisos. Ya está empezada y no se divide.
- **Ambigua:** «cuando corresponda», «cuando sea necesario», «aviso claro», «información tarifaria suficiente». Ahora: listas cerradas de tarjetas, títulos y zonas, aviso rojo y textos.
- **Técnica:** «modalidad de la tarjeta soporte» se cambia por la lista de tarjetas.
- **Solapamiento:** el criterio 6 (precio con el título) se apoya en la misma tabla de precios que US-034.
- **Resueltas:** solo se comprueba Cercanías Madrid; los títulos admitidos son los de la lista del criterio 2.

**INVEST**

- **I:** sí. «Con la sesión iniciada» es condición inicial; ya no cita otras historias.
- **N:** sí. Varios títulos y avisos por email quedan abiertos.
- **V:** sí. Evitar viajar fuera de la zona del abono.
- **E:** sí, desde que se limita a Cercanías Madrid y a la lista de títulos.
- **S:** justa. L con 8 criterios; en la práctica roza XL.
- **T:** sí. Listas cerradas y avisos concretos.

**Estimada frente a real (12/12/2026):** L → XL, se quedó corta. 4 commits de 3 personas entre el 03/12 y el 06/12 (`1fb7102`, `aba945a`, `868f38f` y `c1456a7`: unas 1.500 líneas, 505 de pruebas). El primero (`1fb7102`) borró pruebas y comentarios y rompió un criterio de US-034, y hubo que rehacer las pruebas (T-027.10, 18 pruebas nuevas) y recuperar lo borrado (D-12).

### US-016 — Elegir mis líneas frecuentes

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado en el Kanban:** Completada

**Historia de usuario**

Como viajero, quiero elegir las líneas que uso a menudo para recibir solo los avisos que me afectan.

**Prioridad:** Could — mejora los avisos, pero la app funciona sin ella.

**Talla:** M — guardar líneas, consentimiento y panel en «Mi cuenta».

**Criterios de aceptación**

1. Con la sesión iniciada, el usuario marca en «Mi cuenta» una o varias líneas de Cercanías Madrid como frecuentes.
2. Para activar los avisos por email hay que marcar una casilla de consentimiento (desmarcada al principio) y tener al menos una línea. Sin consentimiento no se envía nunca un email.
3. El usuario puede cambiar sus líneas o desactivar los avisos cuando quiera, y el cambio vale desde ese momento.
4. «Mi cuenta» muestra sus líneas frecuentes y si los avisos están activados o desactivados.

**Cuestiones pendientes**

- ¿Las líneas frecuentes se sugerirán a partir de las rutas guardadas?
- ¿Se podrán limitar los avisos a franjas horarias (por ejemplo, solo días laborables de 7:00 a 9:00)?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-016.1 a T-016.5.

**Revisión del 04/12/2026**

- **Bien acotada.** Solo «en cualquier momento» y «si los avisos están activos» se han concretado (el cambio vale desde ese momento; «activados» o «desactivados»).

**INVEST**

- **I:** sí. «Con la sesión iniciada» es condición inicial.
- **N:** sí. Sugerir líneas queda abierto.
- **V:** sí. Ver solo los avisos que afectan al viajero.
- **E:** sí.
- **S:** sí. M.
- **T:** sí. Todos son sí o no.

**Estimada frente a real (12/12/2026):** M → M, bien estimada. Un commit de Pedro el 30/11 (`427a65b`: unas 530 líneas, 309 de pruebas) con el modelo, el repositorio, el controlador y sus pruebas, sin correcciones posteriores salvo el borrado al eliminar la cuenta (T-013.8).
</details>

---

## Historias sin empezar
<details>
<summary><b>Ver las historias de usuario sin empezar</b></summary>

Seis historias no se llegaron a empezar por falta de tiempo y se quedan en el Backlog (decisiones D-02 a D-04 del 06/12/2026 en [Mejoras y decisiones](mejoras_y_decisiones)). Se agrupan aquí por la épica a la que pertenecen.

*Ver también [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro#1-historias-sin-empezar), donde se explica por qué no se empezaron.*

### EP-01 · Planificación de viajes y consulta de horarios

#### US-028 — Buscar rutas que se ajusten a mis necesidades de accesibilidad

**Tipo:** 👤 Historia de usuario · **Épica:** EP-01 · **Estado en el Kanban:** Pendiente

**Historia de usuario**

Como viajero con movilidad reducida, quiero indicar qué necesito para que solo me salgan rutas que pueda hacer.

**Prioridad:** Should — hoy la app no da ninguna ayuda a personas con movilidad reducida.

**Talla:** M — dos opciones de búsqueda y una etiqueta por estación, con un dato que Renfe ya publica.

**Criterios de aceptación**

1. En la búsqueda hay dos opciones: «Solo estaciones accesibles en silla de ruedas» y «Sin tramos a pie de más de X minutos» (X: 5, 10 o 15).
2. Cada estación de la ruta muestra «Accesible», «No accesible» o «Accesibilidad desconocida».
3. Con la primera opción marcada, no se muestra ninguna ruta con estaciones «No accesible» o «Accesibilidad desconocida».
4. Si ninguna ruta cumple las opciones, el mensaje visible dice «Ninguna ruta cumple tus opciones» y un botón «Quitar opciones» repite la búsqueda sin ellas.

**Requisitos y definiciones**

- La accesibilidad de cada estación se toma del dato que publica Renfe en sus horarios oficiales. Si no lo tiene, es «Accesibilidad desconocida».

**Cuestiones pendientes**

- ¿Se puede saber si una estación tiene escaleras o ascensor? Los horarios de Renfe solo dicen si es accesible en silla de ruedas; «evitar escaleras» queda fuera mientras no haya ese dato.

**Se apoya en (backlog técnico):** 🔗 US-010.

**Tareas técnicas:** T-028.1 a T-028.6.

**Revisión del 04/12/2026**

- **Ambigua:** «necesidades relevantes, como…» era una lista abierta; «limitar los tramos a pie» no tenía límite; «relajar sus preferencias» no decía cómo. Ahora hay dos opciones cerradas, tres valores de X y un botón concreto.

**INVEST**

- **I:** sí. Se prueba sobre el resultado de una búsqueda cualquiera; no depende de otras historias.
- **N:** sí. Dice la necesidad, no la solución; los valores de X se pueden negociar.
- **V:** sí. Da servicio a personas con movilidad reducida.
- **E:** sí. Se sabe de dónde sale el dato (horarios oficiales de Renfe).
- **S:** sí. M, 4 criterios.
- **T:** sí. Cada criterio se comprueba con una búsqueda y una estación conocida.

### EP-04 · Administración de la red de transporte

> Se propuso sustituir US-005 y US-006 por una historia nueva (US-036, «Revisar qué ha cambiado en los horarios nuevos»), porque la red llega entera en los horarios oficiales y la actualización automática (US-033) borraría los cambios hechos a mano. El 06/12/2026 se decidió no sustituirlas: se quedan en el Backlog como no completadas por falta de tiempo (D-02 en [Mejoras y decisiones](mejoras_y_decisiones)). Si se retoman, habrá que resolver ese choque con US-033.

#### US-005 — Añadir líneas y estaciones

**Tipo:** 👤 Historia de usuario · **Épica:** EP-04 · **Estado en el Kanban:** Pendiente

**Historia de usuario**

Como gestor de la red, quiero añadir líneas y estaciones nuevas para que la app refleje los cambios de la red.

**Prioridad:** Could — la red ya llega completa en los horarios oficiales; esto solo cubre cambios que Renfe aún no ha publicado.

**Talla:** L — formulario de alta, comprobaciones y publicación de borradores.

**Criterios de aceptación**

1. Solo una cuenta de gestor puede usar el formulario de alta. Las demás reciben acceso denegado.
2. Una estación nueva necesita nombre, código de 5 cifras, latitud y longitud. Una línea nueva necesita nombre corto (por ejemplo, C11), nombre largo y color.
3. Al crear una línea, el gestor elige sus estaciones en orden de recorrido de entre las que ya existen.
4. No se puede guardar una línea con una estación que no existe.
5. No se puede guardar una estación con un código repetido ni con un campo obligatorio vacío. El mensaje dice qué campo falla.
6. Lo creado queda como «borrador» y no aparece en rutas ni en el mapa hasta que un gestor pulsa «Publicar».
7. Las cuentas de gestor no se pueden crear desde el registro público.

**Cuestiones pendientes**

- ¿Cómo se representarán las líneas con distintos ramales?
- ¿Qué pasa con lo creado a mano cuando llegan horarios nuevos de Renfe?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-005.1 a T-005.7.

**Revisión del 04/12/2026**

- **Ambigua:** «los atributos necesarios», «posibles duplicados», «pueden revisarse» (¿quién?), «verificados» (¿qué es?). Ahora: lista de campos, código de 5 cifras, borrador y botón «Publicar».
- **Demasiado larga:** 7 criterios que mezclan alta, comprobaciones y publicación, y se solapaba con US-006 en el orden de las paradas (ahora el orden está solo aquí).
- **Técnica:** se quitaron «base de datos», «identificador» y «referencias».

**INVEST**

- **I:** sí. Solo necesita cuentas de gestor, que ya existen.
- **N:** sí. Los ramales y la convivencia con los horarios de Renfe quedan abiertos.
- **V:** sí, aunque baja: el gestor refleja una línea o estación antes de que salga en los datos oficiales.
- **E:** sí. Campos y comprobaciones cerrados.
- **S:** no del todo. L con 7 criterios; si se mantiene, conviene dividirla (ver [Mejoras y decisiones pendientes](mejoras_y_decisiones)).
- **T:** sí. Cada criterio es un sí o no (campo vacío, código repetido, borrador no visible).

#### US-006 — Modificar y retirar estaciones y conexiones

**Tipo:** 👤 Historia de usuario · **Épica:** EP-04 · **Estado en el Kanban:** Pendiente

**Historia de usuario**

Como gestor de la red, quiero cambiar o retirar estaciones y conexiones para mantener la red al día.

**Prioridad:** Could — mismo motivo que US-005.

**Talla:** L — cambios, retiradas, aviso de lo afectado e historial.

**Criterios de aceptación**

1. Un gestor puede cambiar el nombre, la ubicación y las líneas de una estación.
2. Un gestor puede indicar entre qué dos estaciones se puede hacer un cambio andando y cuántos minutos se tarda.
3. Un gestor puede retirar una estación o una línea. Lo retirado deja de salir en rutas y en el mapa, pero no se borra.
4. Antes de retirar algo, la app muestra cuántas líneas, conexiones y rutas guardadas lo usan y pide confirmación.
5. Cada cambio guarda quién lo hizo, cuándo y el valor anterior. El gestor ve los últimos 50 cambios.
6. Solo las cuentas de gestor pueden hacer estos cambios; las demás reciben acceso denegado.

**Cuestiones pendientes**

- ¿Se permitirá que un gestor cree una red hipotética además de modificar la existente? (Eso es US-009.)
- ¿Se podrá volver a una versión anterior de la red, o basta con el historial del criterio 5?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-006.1 a T-006.6.

**Revisión del 04/12/2026**

- **Ambigua:** «relacionar paradas», «representar conexiones», «se comprueba si afecta» (¿y si afecta?), «quedan registrados» (¿dónde?). Ahora: minutos de cambio, confirmación con recuento e historial de 50 cambios.
- **Solapamiento:** el orden de las paradas de una línea pasa a US-005.
- **Técnica:** se quitó «base de datos».

**INVEST**

- **I:** sí. Se prueba sobre cualquier estación existente; no necesita que US-005 esté hecha.
- **N:** sí. La vuelta atrás queda abierta.
- **V:** sí. Mantener la red al día.
- **E:** sí, desde que se decide guardar solo un historial y no versiones completas.
- **S:** no del todo. L con 6 criterios; si se mantiene, conviene dividirla.
- **T:** sí. Cada criterio es comprobable con un cambio concreto.

### EP-05 · Análisis y mejora de la movilidad

#### US-007 — Analizar los viajes más buscados

**Tipo:** 👤 Historia de usuario · **Épica:** EP-05 · **Estado en el Kanban:** Pendiente

**Historia de usuario**

Como analista de movilidad, quiero saber entre qué estaciones se buscan más viajes y cuánto duran para entender cómo se mueve la gente.

**Prioridad:** Could — no hay datos reales de viajes; se usan las búsquedas de la propia app.

**Talla:** XL — guardar búsquedas sin datos personales, agruparlas y mostrar duraciones por franja.

**Criterios de aceptación**

1. Cada búsqueda de ruta guarda solo estación de origen, estación de destino, fecha y hora. No se guarda quién la hizo.
2. Solo una cuenta de analista puede ver el análisis; las demás reciben acceso denegado.
3. El analista elige un periodo y ve los 10 pares origen–destino más buscados, con su número de búsquedas.
4. Para cada par se muestra la duración media según el horario previsto, en minutos.
5. Los resultados se pueden ver por franja horaria: 7–9, 11–13, 17–19 y 21–23 h (las mismas que usa US-008).
6. Se muestra el total de búsquedas del periodo. Si son menos de 30, se avisa: «Muestra pequeña: los resultados pueden no ser representativos».
7. El texto aclara que las duraciones son del horario previsto, no tiempos reales.
8. La política de privacidad dice que se guardan búsquedas sin datos personales.

**Cuestiones pendientes**

- ¿Cuánto tiempo se conservan las búsquedas guardadas?

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-007.1 a T-007.7.

**Revisión del 04/12/2026**

- **Ambigua:** «fuentes autorizadas», «zonas agregadas», «otros criterios disponibles», «restricciones de privacidad aplicables». Ningún criterio se podía comprobar. Ahora: qué se guarda, 10 pares, 4 franjas y umbral de 30 búsquedas.
- **Demasiado larga:** XL. Como no está empezada, se propone dividirla en tres (guardar búsquedas; ver los más buscados; duración por franja). Ver [Mejoras y decisiones pendientes](mejoras_y_decisiones).
- **Alcance:** los viajes «puerta a puerta» con datos reales no están al alcance; las búsquedas de la app sí. Era la idea apuntada en las cuestiones de la versión anterior.

**INVEST**

- **I:** sí. No depende de otras historias.
- **N:** sí. Franjas y umbrales se pueden negociar.
- **V:** sí. El analista ve qué trayectos interesan más.
- **E:** sí, desde que se decide usar las búsquedas de la app como fuente.
- **S:** no. XL que mezcla tres trabajos separables.
- **T:** sí. Número de pares, franjas, aviso de muestra pequeña.

#### US-009 — Estudiar una parada nueva

**Tipo:** 👤 Historia de usuario · **Épica:** EP-05 · **Estado en el Kanban:** Pendiente

**Historia de usuario**

Como analista de movilidad, quiero probar qué pasaría si se añade una parada a una línea para ver si mejora la comunicación de una zona.

**Prioridad:** Could — es la más cara del proyecto y la de menos valor para el viajero.

**Talla:** XL — copia de la red, edición del escenario y comparación.

**Criterios de aceptación**

1. El analista crea un «escenario» con nombre: una copia de la red que no cambia lo que ven los viajeros.
2. En el escenario añade una parada entre dos estaciones seguidas de una línea, con nombre, ubicación y minutos desde la anterior.
3. La app repite el análisis de zonas mal comunicadas con la red actual y con el escenario, para las zonas que elija el analista.
4. Se muestra una tabla con cada zona, sus indicadores antes y después, y si deja de estar mal comunicada.
5. La pantalla dice «Resultado aproximado: no tiene en cuenta la demanda, los costes ni las obras».

**Cuestiones pendientes**

- ¿Cómo se estimaría la demanda de una parada que no existe? Mientras no haya respuesta, la historia se limita a indicadores de comunicación.
- ¿Se permitirán también líneas nuevas completas? (Si se añade, la talla supera el límite y hay que dividir.)

**Se apoya en (backlog técnico):** ninguno.

**Tareas técnicas:** T-009.1 a T-009.5.

**Revisión del 04/12/2026**

- **Ambigua:** «cuando el modelo y los datos lo permiten», «se explicitan los supuestos», «zonas que podrían beneficiarse».
- **Demasiado larga:** XL con 7 criterios. Se limita a **una parada nueva en una línea existente** y reutiliza el cálculo de zonas, que ya está hecho. Propuesta de división en dos (crear escenario; comparar) en [Mejoras y decisiones pendientes](mejoras_y_decisiones).

**INVEST**

- **I:** sí. Reutiliza un cálculo que ya existe, sin esperar a ninguna historia pendiente.
- **N:** sí. El alcance (parada o línea) queda abierto.
- **V:** sí, para el analista; baja para el viajero.
- **E:** con dudas. Se puede estimar solo porque se ha limitado a una parada.
- **S:** no. XL.
- **T:** sí. Tabla antes/después y texto fijo.

### EP-08 · Cuentas, personalización y alertas

#### US-018 — Recibir un email cuando hay una incidencia en mis líneas

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado en el Kanban:** Pendiente

**Historia de usuario**

Como viajero, quiero recibir un email cuando una de mis líneas frecuentes tenga una incidencia para buscar otra ruta a tiempo.

**Prioridad:** Could — los avisos ya se ven dentro de la app (US-031); el email es un extra.

**Talla:** M — envío de correo, plantilla, enlace de baja y reintentos.

**Criterios de aceptación**

1. Dado un usuario con una línea frecuente y los avisos activados, cuando empieza una incidencia en esa línea se le envía un email en menos de 10 minutos.
2. El asunto es «Incidencia en la línea X» y el texto incluye el origen («Aviso de Renfe» o «Detectada por la app»), la descripción y la hora de inicio.
3. Cada usuario recibe como mucho un email por incidencia.
4. Cada email tiene un enlace «Dejar de recibir estos avisos» que los desactiva sin iniciar sesión.
5. Si un envío falla, se reintenta hasta 3 veces y cada fallo queda anotado con su hora.

**Requisitos y definiciones**

- Los criterios 1, 3 y 5 se comprueban en pruebas automáticas con un reloj y un servidor de correo simulados, sin enviar emails reales.

**Cuestiones pendientes**

- ¿Qué servicio de envío de emails se usará y qué límite tiene su plan gratuito?
- ¿Se avisará también cuando la incidencia termine?
- ¿Se agruparán en un solo email varias incidencias a la vez?

**Se apoya en (backlog técnico):** 🔗 US-017 (detectar incidencias).

**Tareas técnicas:** T-018.1 a T-018.8.

**Revisión del 04/12/2026**

- **De las mejor escritas** (10 minutos, 3 reintentos). Solo «tipo de incidencia» no decía qué tipos hay; ahora dice el origen con dos textos cerrados.
- **Independencia:** dependía de US-016 y US-017. Ahora la suscripción es una condición inicial («dado un usuario con una línea frecuente…») que se prepara en la prueba, y US-017 es backlog técnico.

**INVEST**

- **I:** sí. La condición inicial se prepara a mano en la prueba.
- **N:** sí. El servicio de correo queda abierto.
- **V:** sí. Buscar alternativa a tiempo.
- **E:** con dudas: falta decidir el servicio de correo.
- **S:** sí. M.
- **T:** sí. 10 minutos, un email por incidencia, 3 reintentos.
</details>

---

## Historias propuestas que no entraron

Al revisar las historias para la versión 1.4 (justificar INVEST, reescribir los criterios, quitar las palabras técnicas y pasar todo al Product Backlog) aprovechamos para plantear algunas nuevas. Están descritas en [Mejoras y decisiones](mejoras_y_decisiones#3-historias-nuevas-propuestas):

| Historia | Qué haría |
|---|---|
| US-035 | Gestionar las cuentas de gestores y analistas. |
| US-036 | Revisar qué ha cambiado en los horarios nuevos (en lugar de US-005 y US-006). |
| US-037 | Ver la puntualidad de cada línea por franja horaria (en lugar de US-007). |
| TEC-001 | Guardar un resumen de los retrasos observados (elemento técnico de US-037). |

No se añadieron al Product Backlog porque en ningún momento hubo intención de hacerlas antes del cierre. Si el proyecto continúa (por ejemplo, en IS2), se sumarán a las seis historias sin empezar.

---

## Historias solo en el Product Backlog
<details>
<summary><b>Ver las historias de usuario del product backlog</b></summary>

Estas cuatro no aparecen en [Historias de usuario](historiasdeusuario), solo en el [Product Backlog](product_backlog), porque son elementos técnicos: no las pide ningún usuario, pero hacen posibles otras historias (🔗 *técnico vinculado*) o evitan un riesgo (⚙️ *técnico solo de backlog*). Tienen la misma estructura que las demás. Las tareas de mantenimiento, que no son historias, están en el Product Backlog.

### US-003 — Obtener los datos de Renfe *(técnico vinculado)*

**Da soporte a:** US-004, US-012, US-023, US-024, US-025, US-032 y al elemento técnico US-017.

**Alias:** T-API.

**Estado en el Kanban:** Completada.

**Descripción**

Elemento técnico del Product Backlog: obtener los horarios oficiales y los datos en tiempo real de Renfe para usarlos en las rutas, las llegadas y el mapa.

**Prioridad:** Must — sin datos no funciona ninguna historia de viaje.

**Talla:** L — dos fuentes de datos, conversión, errores y estado de los datos.

**Criterios de aceptación**

1. La app usa dos fuentes de Renfe: los horarios oficiales (archivo que se descarga) y los datos en tiempo real (posiciones, retrasos y avisos).
2. Hay una página en la wiki que dice, para cada fuente, su dirección, qué datos da, cada cuánto se actualiza y sus condiciones de uso.
3. Los datos de las dos fuentes se convierten a los mismos objetos que usa el resto de la app (estación, línea, tren, llegada).
4. Si Renfe no responde en 20 segundos, da un error o manda datos mal formados, la app no se cae y lo anota.
5. Se guardan la hora de la última actualización correcta de los datos en tiempo real y el periodo de validez de los horarios, y los dos se pueden consultar.
6. Cada dato que llega a la pantalla dice si es «Horario previsto» o «Tiempo real».
7. Si los datos en tiempo real fallan, la app sigue con el horario previsto; si los horarios están caducados, lo avisa.

**Cuestiones pendientes**

- ~~¿Qué información conviene guardar en la app y cuál pedir a Renfe en cada consulta?~~ Resuelta: el tiempo real solo se guarda en memoria hasta la siguiente descarga y en la base de datos solo queda el historial de incidencias (ver [Fuentes de datos](fuentes_de_datos), sección 3).

**Revisión del 04/12/2026**

- **Formato:** estaba escrita como historia («Como responsable del desarrollo, quiero…»), pero no tiene actor real. Ahora es un elemento técnico con su vínculo a las historias. El nombre doble «US-003/ T-API» queda como alias.
- **Ambigua:** «las fuentes que se hayan identificado», «cuando sea necesario», «los datos relevantes», «indicando las limitaciones correspondientes». Ahora: dos fuentes con nombre, 20 segundos y textos de la pantalla.
- **Criterio 2:** «se identifica qué información proporciona cada fuente» no decía dónde. Ahora es una página de la wiki (tarea TT-003.2, que falta).

**INVEST**

- **I:** sí. Es la base; no depende de nada.
- **N:** sí. Qué guardar y qué pedir en cada consulta queda abierto.
- **V:** sí, a través de las historias que soporta.
- **E:** sí. Fuentes conocidas.
- **S:** sí. L.
- **T:** sí. Cada criterio es comprobable.

**Tareas técnicas**

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| TT-003.1 | Cliente para posiciones, retrasos y avisos de Renfe con tiempo máximo de espera de 20 s | 1, 4 | ✅ | `ClienteApiRenfe`, `renfe.api.timeout-ms` |
| TT-003.2 | Página en la wiki con cada fuente: dirección, qué datos da, cada cuánto se actualiza y condiciones de uso | 2 | ✅ | 07/12: [Fuentes de datos](fuentes_de_datos) |
| TT-003.3 | Convertir los datos de Renfe a clases propias (`Llegada`, `RetrasoParada`, `AvisoOficial`) | 3 | ✅ | `GtfsRtJsonDto`, `ClienteApiRenfe` |
| TT-003.4 | Tratar errores de conexión, respuestas no válidas y vacías, con pruebas que no usan Internet | 4 | ✅ | `ClienteApiRenfeTest` |
| TT-003.5 | Guardar y enseñar la hora de la última descarga correcta de horarios y de tiempo real | 5 | ✅ | `GET /api/estado-datos`, `GET /api/estado-tiempo-real` |
| TT-003.6 | Guardar la hora real de las posiciones de los trenes (el mapa pone la hora del servidor, no la del dato) | 5 | ✅ | 07/12 (`4ac1993`): `ClienteApiRenfe.horaDeLosDatos`; el mapa marca los datos como antiguos según esa hora |
| TT-003.7 | Marcar cada dato como horario previsto o tiempo real | 6 | ✅ | `ConsultaLlegadas`; prueba `soloEsTiempoRealElTrenConDatosDeRenfe` |
| TT-003.8 | Si Renfe no responde, seguir con los horarios guardados y avisar | 7 | ✅ | `ActualizadorTiempoReal`, `AlmacenGTFS`, `AvisoHorariosInterceptor` |

**Estimada frente a real (12/12/2026):** L → XL, se quedó corta. Las clases del tiempo real (`ClienteApiRenfe`, `ActualizadorTiempoReal`, `GtfsRtJsonDto`, `RetrasosTiempoReal`) tienen 16 commits en 9 días de 4 personas entre el 10/11 (`d11ac73`) y el 07/12 (unas 1.300 líneas, 513 de pruebas), y la hora de los datos del mapa (TT-003.6, `4ac1993`) se hizo el último día. Confirma la regla 2 de la calibración.

### US-010 — Calcular rutas con los horarios *(técnico vinculado)*

**Da soporte a:** US-001, US-002, US-011, US-022, US-027, US-028 y US-034.

**Estado en el Kanban:** Completada.

**Descripción**

Elemento técnico del Product Backlog: calcular las rutas con los horarios de cada tren para ofrecer viajes que se puedan hacer a una hora concreta, y no solo tiempos medios.

**Prioridad:** Must — sin él no hay rutas con trenes reales.

**Talla:** XL — buscador por horarios, calendario, transbordos, rendimiento y pruebas con trayectos reales.

**Criterios de aceptación**

1. Con un origen, un destino y una hora de salida, la app devuelve la ruta que llega antes según los horarios oficiales.
2. Solo se usan los trenes que circulan ese día según el calendario de los horarios oficiales (laborables, fines de semana y festivos).
3. Para cambiar de tren se usa el tiempo mínimo que indica Renfe para esa estación; si no lo indica, 2 minutos. Ese valor se cambia en la configuración, sin tocar el código.
4. El cálculo tarda menos de 2 segundos para cualquier par de estaciones de Cercanías Madrid, en un ordenador del laboratorio.
5. ~~Hay pruebas automáticas con al menos 5 trayectos reales cuyo resultado se ha comprobado a mano con los horarios de la web de Renfe en una fecha fija.~~ **`Won't`** (06/12/2026).

**Cuestiones pendientes**

- ~~¿Cómo se integrarán los tramos andando de US-001 (hasta la primera estación y desde la última)?~~ Ya no aplica: los tramos andando de US-001 pasaron a `Won't` (D-06).

**Revisión del 04/12/2026**

- **Inútil:** el antiguo criterio 4 («horarios de distintas fuentes oficiales de Cercanías») venía de cuando se pensaba incluir Metro y EMT. No se podía cumplir ni comprobar con una sola fuente.
- **Ambigua:** «cualquier par de estaciones» no decía en qué ordenador. Ahora: ordenador del laboratorio.
- **Técnica:** las preguntas sobre algoritmos (CSA, RAPTOR, Dijkstra) se quitan: ya se decidió en el código. Se quita también la pregunta sobre servicios por frecuencias (venía de Metro y EMT).
- **Criterio 3:** desde el 02/12 usa los tiempos de transbordo de Renfe; se escribe así.

**Decisión del 06/12/2026**

- **Criterio retirado (D-05):** el equipo quita el antiguo criterio 4 (horarios de distintas fuentes oficiales de Cercanías), como pedía el acta del grupo Taller. El proyecto solo usa los horarios de Renfe y no hay otra fuente prevista. Los antiguos criterios 5 y 6 pasan a ser el 4 y el 5. La tarea TT-010.4 se retira.
- **Criterio 5 en `Won't`:** el equipo decide no hacer las pruebas con trayectos reales comprobados a mano en la web de Renfe. La app calcula siempre con los horarios oficiales; las pruebas automáticas usan un horario pequeño inventado (`gtfs-pruebas`) para no depender de la descarga ni de la caducidad.
- **Criterio 4 medido:** con la app arrancada con los horarios oficiales (válidos del 01/12 al 30/12/2026) se pidieron por `/api/rutas` los 8.930 pares posibles de las 95 estaciones, saliendo un miércoles a las 08:00, más 110 búsquedas al azar a las 08:00 y a las 22:30. Todas respondieron con ruta y sin errores. Media de 0,026 s, el 99 % por debajo de 0,09 s y la más lenta tardó 0,27 s (Doce de Octubre → Fuencarral). Medido en un portátil del equipo, no en el laboratorio, pero el margen hasta 2 s es muy grande.

**INVEST**

- **I:** sí. Condición inicial: «con los horarios oficiales cargados».
- **N:** sí. El algoritmo no se fija en los criterios.
- **V:** sí, a través de las historias que soporta: el viajero recibe trenes reales a una hora concreta.
- **E:** sí. Ya está hecho en gran parte.
- **S:** no del todo. XL; las pruebas de rendimiento y de trayectos reales se podrían separar.
- **T:** sí.

**Tareas técnicas**

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| TT-010.1 | Buscador que, dado origen, destino y hora, devuelve el itinerario que llega antes | 1 | ✅ | `ServicioBuscadorRutas.buscarRutas` |
| TT-010.2 | Usar solo trenes que circulan ese día según el calendario de los horarios | 2 | ✅ | Prueba `noOfreceRutaCuandoElServicioNoCirculaEseDia` |
| TT-010.3 | Transbordo mínimo configurable y tiempos de transbordo de Renfe por estación | 3 | ✅ | `rutas.transbordo-minimo-segundos=120`; 6 pruebas de transbordo |
| ~~TT-010.4~~ | ~~Modelo preparado para varias fuentes de Cercanías~~ | — | Retirada | Criterio retirado el 06/12/2026 (D-05) |
| TT-010.5 | Prueba de tiempo: 50 pares de estaciones al azar con los horarios reales, cada uno en menos de 2 s | 4 | ✅ | Medición del 06/12/2026 con los 8.930 pares: máximo 0,27 s (ver «Decisión del 06/12/2026»). No queda como prueba automática porque necesita los horarios reales |
| TT-010.6 | 5 pruebas con trayectos reales (por ejemplo, Fuenlabrada–Aeropuerto T4) comprobados a mano con el horario de Renfe de una fecha fija | 5 | `Won't` | Decisión del 06/12/2026 |

**Estimada frente a real (12/12/2026):** XL → XL, bien estimada, pero en el límite. `ServicioBuscadorRutas` tiene 17 commits en 10 días de las 5 personas, desde la primera versión del 07/10 (`50eef1b`) (unas 2.400 líneas, 564 de pruebas). El criterio 5 (trayectos comprobados a mano) pasó a `Won't` y el tiempo de cálculo se midió el 06/12 (máximo 0,27 s).

### US-017 — Detectar incidencias en las líneas *(técnico vinculado)*

**Da soporte a:** US-018, US-023, US-025, US-029, US-030 y US-031.

**Estado en el Kanban:** Completada.

**Descripción**

Elemento técnico del Product Backlog: detectar solas las incidencias de cada línea para poder avisar a los viajeros afectados y analizarlas después.

**Prioridad:** Should — los avisos son muy útiles, pero la app planifica sin ellos.

**Talla:** L — avisos oficiales, detección de retrasos, sin duplicados, cierre y pruebas.

**Criterios de aceptación**

1. Los avisos oficiales de Renfe se guardan como incidencias de la línea afectada, solo si es de Cercanías Madrid.
2. Si al menos 3 trenes de una línea de Madrid llevan 10 minutos o más de retraso a la vez, se guarda una incidencia por retraso.
3. Si una incidencia ya guardada se sigue detectando, no se guarda otra igual.
4. Si una incidencia deja de detectarse en una comprobación, se marca como terminada con su hora de fin.
5. Cada incidencia guarda línea, tipo, descripción, origen («Aviso de Renfe» o «Detectada por la app») y horas de inicio y fin.

**Cuestiones pendientes**

- ~~¿Se pasarán los umbrales (3 trenes, 10 minutos) a la configuración?~~ Resuelta en el código: sí, están en `application.properties` (`incidencias.min-trenes-retrasados` e `incidencias.min-retraso-segundos`).

**Revisión del 04/12/2026**

- **Ambigua:** el criterio 1 no decía «solo Madrid», y por eso el fallo de registrar incidencias de toda España pasó desapercibido hasta el 30/11. Ahora lo dice.
- **Resueltas:** los umbrales (3 trenes, 10 minutos) y el uso del historial en los análisis (US-029, US-030).

**INVEST**

- **I:** sí. Condición inicial: «con los datos en tiempo real recibidos».
- **N:** sí. Los umbrales se pueden cambiar.
- **V:** sí, a través de las historias que soporta.
- **E:** sí.
- **S:** sí. L.
- **T:** sí. Los 5 criterios son sí o no.

**Tareas técnicas**

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| TT-017.1 | Guardar los avisos oficiales de Renfe como incidencias de cada línea | 1 | ✅ | `ServicioIncidencias` |
| TT-017.2 | Crear incidencia de retraso si 3 trenes de una línea llevan 10 min o más | 2 | ✅ | `ServicioIncidencias` |
| TT-017.3 | No duplicar una incidencia que sigue activa | 3 | ✅ | `ServicioIncidencias`, `IncidenciaRepository` |
| TT-017.4 | Cerrar la incidencia con su hora de fin cuando deja de detectarse | 4 | ✅ | `ServicioIncidencias` |
| TT-017.5 | Guardar línea, tipo, descripción, origen, inicio y fin | 5 | ✅ | `Incidencia`, `OrigenIncidencia` |
| TT-017.6 | Contar solo trenes del núcleo de Madrid (viajes que empiezan por «10») | 1, 2 | ✅ | `PREFIJO_VIAJES_MADRID` |
| TT-017.7 | *Mejora (no cambia el estado):* pasar los umbrales a `application.properties` | — | ✅ | 07/12 (`1182a7d`): `incidencias.min-trenes-retrasados` e `incidencias.min-retraso-segundos` |

**Reflexión sobre la estimación:** L (8 puntos) parece ajustada a la baja para integrar avisos externos, detectar umbrales de retraso, evitar duplicados, cerrar incidencias y probar casos límite. `586a1f2`, `1e04b02` y `e750d57` suman 1.073 altas y 27 bajas en código/pruebas; no hay horas registradas y las LOC no permiten traducir ese volumen directamente a esfuerzo.

**Estimada frente a real (08/12/2026):** L → XL, se quedó corta. Hubo siete commits de tres personas (Pedro, Íñigo y Sergio) entre el 22/11 y el 07/12. A los tres de arriba se suman los dos primeros de incidencias del 22/11 (`3b8138b` y `7f5a4e7`) y dos ajustes: `ba22bbd` (contar solo trenes de Madrid) y `1182a7d` (umbrales en la configuración). La próxima vez conviene dividirla en avisos de Renfe y detección por retraso.

---

### US-033 — Mantener los horarios siempre al día *(técnico solo de backlog)*

**Origen:** riesgo R01 (horarios caducados). El 21/11 los horarios caducaron y la app dejó de dar rutas. Ninguna historia de usuario lo pide.

**Estado en el Kanban:** Completada.

**Descripción**

Elemento técnico del Product Backlog: comprobar, descargar, validar e instalar solos los horarios oficiales de Renfe, para que la app nunca se quede sin horarios válidos y una copia mala no sustituya a una buena.

**Prioridad:** Must — sin horarios vigentes no hay rutas ni llegadas.

**Talla:** L — comprobación diaria, descarga, validaciones, cambio sin parar la app, estado y pruebas.

**Criterios de aceptación**

1. Al arrancar y cada día a las 4:00 (hora de Madrid), la app comprueba si no tiene horarios, si les quedan menos de 7 días de validez o si la copia tiene más de 7 días.
2. Si hay que actualizar, descarga los horarios de Renfe aparte y comprueba que tienen todos los archivos obligatorios, que se pueden leer y que tienen al menos 50 estaciones y 1.000 viajes.
3. La copia nueva solo sustituye a la actual si pasa esas comprobaciones, no es más antigua y tiene al menos la mitad de viajes que la actual.
4. Si algo falla, se siguen usando los horarios anteriores, se anota el error y se vuelve a intentar en la siguiente comprobación.
5. Se pueden consultar el periodo de validez, la última comprobación, la última actualización y los errores recientes. La web muestra un aviso amarillo si quedan pocos días y uno rojo si han caducado.
6. Hay pruebas automáticas de actualización correcta, de no actualizar si siguen vigentes y de conservar la copia buena si la descarga o los datos son malos.

**Cuestiones pendientes**

- ~~¿Qué se hará si Renfe cambia la dirección o el formato del archivo de horarios?~~ Resuelta en el código: la dirección está en `application.properties` (`renfe.gtfs.url`) y se cambia sin tocar el código; si el archivo nuevo no pasa las comprobaciones, se descarta y se siguen usando los horarios anteriores.

**Revisión del 04/12/2026**

- **Técnica:** el texto estaba lleno de palabras técnicas (GTFS, feed, URL, planificación configurable). Se cambian por palabras normales.
- **Ambigua:** «próximos a caducar», «antigüedad máxima configurada», «los mínimos de estaciones y viajes» y «reducción anómala» no tenían número. Ahora tienen los de la configuración actual (7 días, 4:00, 50 estaciones, 1.000 viajes, la mitad de viajes). Si se cambia la configuración, hay que cambiar el criterio.
- **Resueltas:** las preguntas de frecuencia, umbrales y mínimos.

**INVEST**

- **I:** sí. Condición inicial: «con la dirección de descarga de Renfe configurada».
- **N:** sí. Las cifras están en la configuración y se pueden cambiar.
- **V:** sí. Evita que la app se quede sin horarios, como pasó el 21/11.
- **E:** sí. Ya hecha.
- **S:** sí. L.
- **T:** sí. Todas las cifras son comprobables.

**Tareas técnicas**

| ID | Tarea técnica | Criterio | Estado | Dónde |
|---|---|---|---|---|
| TT-033.1 | Comprobar al arrancar y cada día a las 04:00 si faltan horarios, caducan en menos de 7 días o la copia tiene más de 7 días | 1 | ✅ | `ActualizadorHorarios`, `renfe.gtfs.cron` |
| TT-033.2 | Descargar a una carpeta temporal y validar archivos, carga, mínimo de estaciones y viajes y vigencia | 2 | ✅ | `DescargadorGTFS`, `AlmacenGTFS` |
| TT-033.3 | Cambiar los horarios sin parar la app y solo si la copia nueva es válida y no tiene muchos menos viajes | 3 | ✅ | Cerrojo en `RedTransporte`; `CambioHorariosConcurrenteTest` |
| TT-033.4 | Si falla, seguir con los horarios anteriores, apuntar el error y reintentar en la siguiente comprobación | 4 | ✅ | `ActualizadorHorarios` |
| TT-033.5 | `GET /api/estado-datos` con validez, última comprobación, última actualización y errores | 5 | ✅ | `EstadoDatosController`, `EstadoHorarios` |
| TT-033.6 | Pruebas de actualización correcta, sin cambios y copia inválida | 6 | ✅ | `ActualizadorHorariosTest`, `DescargadorGTFSTest`, `AlmacenGTFSTest` |

**Reflexión sobre la estimación:** L (8 puntos) parece baja para automatizar descarga y validación del GTFS, conservar una copia válida ante fallos, exponer su estado y cubrir los casos con pruebas. `a9e139e` incluye 1.826 altas y 42 bajas en código/pruebas, además de cambios en datos GTFS; hubo 44 pruebas nuevas. Las líneas no miden horas y parte del diff corresponde a datos, no a implementación.

**Estimada frente a real (08/12/2026):** L → XL, se quedó corta. Es un solo commit grande (`a9e139e`: 1.842 líneas, 981 de ellas de pruebas), pero obligó a trabajar a otros: Pedro tuvo que arreglar la web, que no se recargaba al terminar la descarga (`35a1ab6`, 30/11, y `9bddd05`, 01/12), y el `pull` dejó a cada miembro sin horarios (riesgo R10). La próxima vez hay que contar también el trabajo que el cambio da a los demás.
</details>

---

## Calibración de las tallas

**Fecha:** 08/12/2026, ampliada el 12/12/2026 con las 17 historias y elementos técnicos que se completaron después. Se compara la talla de cada historia **completada** con el esfuerzo que se ve en Git. La talla original **no se cambia**: la columna «Talla a la vista de lo hecho» es la que pondríamos hoy.

**Cómo se ha medido.** No hay horas registradas, así que el esfuerzo real es una **estimación**, no una medida. Se ha mirado en el repositorio del código y en la wiki: días con commits, personas, tareas, pruebas añadidas y correcciones después de darla por hecha. Las líneas de código solo se usan como apoyo. Los elementos técnicos (🔗 US-003, 🔗 US-010, 🔗 US-017 y ⚙️ US-033) tienen su comparación en el [Product Backlog](product_backlog). Las seis historias sin empezar no se pueden comparar.

| Historia | Talla estimada | Lo que se ve en Git | Talla a la vista de lo hecho | Resultado |
|---|:-:|---|:-:|---|
| US-001 | XL (13) | Primera versión el 06/10; 3 criterios a `Won't` (D-06) | L (8) | Fue alta |
| US-002 | M (5) | Comparadores desde el 18/10 y etiquetas al final, 3 personas | L (8) | Se quedó corta |
| US-004 | M (5) | Primera historia con código; 11 commits de 4 personas hasta el 03/12 | L (8) | Se quedó corta |
| US-008 | L (8) | 3 días con commits, 2 personas, 21 pruebas; correcciones el 07/12 | L (8) | Bien, pero en el límite |
| US-011 | L (8) | Del 09/10 al 07/12; cierre con 259 líneas de pruebas | L (8) | Bien |
| US-013 | XL (13) | 5 días con commits, 3 personas, del 13/11 al 07/12 | XL (13) | Bien |
| US-014 | S (3) | Commits compartidos con US-013 y US-015; pruebas recuperadas el 06/12 | M (5) | Se quedó corta |
| US-015 | S (3) | Igual que US-014, más renombrar y borrar; correcciones el 07/12 | M (5) | Se quedó corta |
| US-016 | M (5) | Un commit con 309 líneas de pruebas, sin retrabajo | M (5) | Bien |
| US-019 | M (5) | Prototipo de la web del 22 y 23/10, sin retrabajo | M (5) | Bien |
| US-020 | M (5) | Cambios pequeños desde el 18/10; direcciones a `Won't` | M (5) | Bien |
| US-021 | M (5) | Prototipo del Sprint 3 y cierre el 07/12 | M (5) | Bien |
| US-022 | M (5) | Prototipo del Sprint 3, motivos el 03/12 y cierre el 07/12 | M (5) | Bien |
| US-023 | L (8) | Un commit grande el 11/11; 2 criterios retirados | M (5) | Fue alta |
| US-024 | L (8) | Del 11/11 al 07/12; absorbió criterios de US-012 | XL (13) | Se quedó corta |
| US-025 | M (5) | Reutiliza llegadas e incidencias; 35 líneas propias | S (3) | Fue alta |
| US-026 | L (8) | Poco código; revisión con Lighthouse, «3G lenta» y página de la wiki | L (8) | Bien |
| US-027 | L (8) | 3 personas, 505 líneas de pruebas; rehacer pruebas y recuperar lo borrado | XL (13) | Se quedó corta |
| US-029 | L (8) | 2 días, 2 personas, 185 líneas de pruebas | L (8) | Bien |
| US-030 | M (5) | 6 commits de 3 personas, 718 líneas de pruebas | L (8) | Se quedó corta |
| US-031 | L (8) | 3 días, un commit por criterio, unas 350 líneas de pruebas | L (8) | Bien |
| US-032 | L (8) | Poco código propio; reutiliza piezas de US-033 y TT-M.1 | M (5) | Fue alta |
| US-034 | S (3) | 470 líneas de pruebas y 3 arreglos después de darla por hecha | M (5) | Se quedó corta |
| US-038 | S (3) | Un commit de 941 líneas (539 de pruebas); talla puesta después de hacerla | M (5) | Se quedó corta |
| 🔗 US-003 | L (8) | 16 commits en 9 días de 4 personas | XL (13) | Se quedó corta |
| 🔗 US-010 | XL (13) | 17 commits en 10 días de las 5 personas | XL (13) | Bien, en el límite |
| 🔗 US-017 | L (8) | 7 commits, 3 personas, del 22/11 al 07/12; dos ajustes después | XL (13) | Se quedó corta |
| ⚙️ US-033 | L (8) | Un commit de 1.842 líneas (44 pruebas) y dos arreglos de otra persona en la web | XL (13) | Se quedó corta |
| **Total** | **192** | | **221** | **29 puntos más (+15 %)** |

**Qué se ve**

- **12 de 28 bien estimadas** (US-008, US-010, US-011, US-013, US-016, US-019, US-020, US-021, US-022, US-026, US-029 y US-031), **12 se quedaron cortas** (US-002, US-003, US-004, US-014, US-015, US-017, US-024, US-027, US-030, US-033, US-034 y US-038) y **4 fueron altas** (US-001, US-023, US-025 y US-032).
- Se quedaron cortas las historias S que necesitan servidor, pantalla y sesión iniciada (de S a M), y todo lo que depende de los datos de Renfe (US-003, US-017, US-024 y US-033, de L a XL).
- Las que fueron altas son las que perdieron criterios (`Won't` o retirados: US-001 y US-023) o reutilizaron piezas hechas (US-025 y US-032).
- Las que tocaron mucha gente o rompieron algo al subirse (US-027, US-030) se quedaron cortas: el retrabajo no estaba en la talla.
- De las 11 comparadas el 08/12, 7 de las 9 historias de usuario tuvieron correcciones después de darse por hechas, el 06/12 (`c1456a7`) y el 07/12 (`3713661`); los dos elementos técnicos también tuvieron ajustes después.
- Ninguna pasó del límite de XL (14 horas), así que no hizo falta dividir ninguna a mitad de camino.

**Calibración para próximos trabajos**

1. Una historia que necesita servidor, pantalla y sesión iniciada es como mínimo **M**. S solo para cambios en una sola parte (solo la pantalla o solo el servidor).
2. Un elemento técnico que depende de los datos de Renfe (descargas, tiempo real, incidencias) empieza en **XL**, o se divide antes de empezar.
3. Si la historia reutiliza piezas ya hechas, se baja una talla (como US-032).
4. En las historias de revisión (accesibilidad, pruebas en varios anchos) se cuentan las pruebas a mano y la documentación, no las líneas de código.
5. Al planificar cada sprint se deja un margen del 15–20 % para correcciones, parecido a los 29 puntos (+15 %) que les faltaron a las historias completadas.
6. Apuntar las horas de cada historia (propuesta 6 de [Mejoras y decisiones](mejoras_y_decisiones)). Sin horas, esta tabla sigue siendo una estimación.

---

## Lo que nos dijeron las revisiones

Dos grupos revisaron nuestras historias el 26 y el 27/11/2026: el grupo Apuestas ([acta](Acta_RTF_Grupo_Apuestas)) y el grupo Taller ([acta](Acta_RTF_Grupo_Taller)). Los dos destacaron que las historias estaban bien redactadas y tenían muchos criterios de aceptación, pero señalaron problemas de forma que arrastrábamos desde el Sprint 1. Casi todo se corrigió en la versión 1.4 de [Historias de usuario](historiasdeusuario) (04/12/2026) y en las decisiones D-01 a D-14 de [Mejoras y decisiones](mejoras_y_decisiones).

### Sin palabras técnicas

Las primeras versiones estaban escritas desde dentro del código: había historias que en realidad eran tareas técnicas y textos con palabras como «base de datos». Hubo que hacerlo en dos pasos. En la versión 1.2 (05/11) las historias técnicas salieron de la lista y pasaron al Product Backlog como elementos técnicos (las cuatro de la sección [Historias solo en el Product Backlog](#historias-solo-en-el-product-backlog)). Después, el grupo Apuestas pidió que no hubiera palabras técnicas ni en la historia ni en su descripción, y solo, si hacía falta, en los criterios. En la versión 1.4 se reescribieron todas desde el punto de vista del usuario y los términos técnicos se llevaron al glosario del [Product Backlog](product_backlog). El mismo comentario lo recibieron las Sprint Reviews, que también eran demasiado técnicas.

### Criterios que se cumplen o no se cumplen

El grupo Apuestas vio criterios ambiguos, que se podían dar por «parcialmente» hechos: expresiones como «los principales pasos», «cuando sea posible», «claramente» o «de forma razonable». Un criterio así no sirve para decidir si una historia está terminada. En la versión 1.4 cada criterio se responde con **sí o no**: se cambiaron las palabras vagas por listas cerradas, números (5 rutas, 2 minutos, 360 px) o el texto exacto que tiene que aparecer, y si un criterio tiene dos partes solo se cumple si se cumplen las dos. Cada historia guarda un apartado «Revisión del 04/12/2026» con lo que era ambiguo y cómo quedó.

### Historias más pequeñas

Las dos actas coincidieron en que las historias eran demasiado grandes. Apuestas propuso dividirlas, por ejemplo convirtiendo criterios en historias independientes, y relacionó con esto que los commits fueran tan grandes. Taller pidió poner un límite a XL, porque sin él una historia podía durar cualquier cosa. Desde el 29/11 una historia de más de 13 puntos o 14 horas se divide, y la calibración de arriba muestra que ninguna completada pasó de ese límite. Pero las grandes ya estaban empezadas o terminadas cuando llegó el comentario (US-001, US-013, US-027), y las divisiones que se propusieron para las que no estaban empezadas (US-005, US-006, US-007 y US-009, en la sección 4 de [Mejoras y decisiones](mejoras_y_decisiones#4-propuestas-de-división)) no se aplicaron porque esas historias se quedaron sin empezar. Es lo que más cambiaríamos: dividir desde el principio habría dado commits más pequeños y estimaciones más fiables.

### Sin dependencias entre historias

Cada historia tenía un campo «Dependencias» que apuntaba a otras historias. El grupo Apuestas explicó que una historia no puede depender de otra historia, solo de su épica. En la versión 1.4 ese campo se sustituyó por dos: **Épica** y **Se apoya en (backlog técnico)**. Lo que una historia necesita de verdad (los datos de Renfe, el cálculo de rutas, la detección de incidencias) está en los elementos técnicos US-003, US-010 y US-017, no en otra historia de usuario.

### Épicas con descripción

Las épicas eran solo encabezados que agrupaban historias. Apuestas pidió que tuvieran una definición formal, que es lo que permite que las historias dependan de ellas. Ahora cada épica tiene su objetivo, su actor principal, qué incluye y qué no, y cuándo se da por terminada (ver [Épicas](#épicas)), y algunas se fusionaron por el camino (versiones 1.2 y 1.3).

### Lo que pidió el grupo Taller

- **Razón de la talla y de la prioridad, y justificación INVEST:** cada historia tiene ahora las tres.
- **Notación de tallas unificada:** US-002, US-019 y US-020 tenían tallas en dos notaciones. Se dejó una sola (tallas de camiseta) y los puntos de los Sprints 3 y 4 se conservan solo como historia; la diferencia entre la wiki y el Kanban en US-002 y US-020 se resolvió en D-11.
- **Solapamiento entre US-012 y US-024:** US-012 se fusionó en US-023 y US-024 (D-01).
- **Metro y EMT:** venían de cuando el proyecto iba a abarcar más transportes. Se quitaron, también el criterio 4 de US-010 (D-05).
- **Índice:** esta página y la de historias lo tienen, con un enlace a cada historia.

### Lo que no se aplicó

Se aplicó casi todo, y en poco más de una semana: las actas son del 26 y el 27/11/2026 y la versión 1.4 se publicó el 04/12. Que estas recomendaciones calaron en el equipo se aprecia también en las revisiones que hicimos nosotros a otros grupos: en la de SombrApp (30/11/2026) les recomendamos estimar todas sus historias e incorporar los elementos técnicos al Product Backlog.

Lo que no se aplicó se dejó porque cambiaba la estructura del proyecto a pocas semanas del final: dividir historias ya empezadas habría cambiado su número, sus tarjetas del Kanban, los commits que las citan y los sprint backlogs ya cerrados; y sustituir las historias del gestor y del analista por otras nuevas (US-035 a US-037, decisiones D-02 a D-04) cambiaba el alcance. También quedó sin hacer apuntar las horas de cada historia, que habría convertido la calibración en una medida. Todo esto se tendrá en cuenta en un trabajo futuro (ver [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro)).
