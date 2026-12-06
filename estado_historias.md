# Estado de las historias

**Fecha:** 2026-12-04 (actualizada el 2026-12-06: US-002, US-010, US-011, US-012, US-014, US-015, US-038, US-023, US-024, US-027 y US-034)

**Fuente del estado:** el [Kanban del proyecto](https://github.com/orgs/RENFE-IS-1/projects/1) («Stats de las HU»), consultado el 04/12/2026. Es la fuente oficial del estado.

**Fuente de las notas:** el código de la rama principal a 04/12/2026 (último commit `1fb7102`, «US-027 Indicar tarjeta o ámbito del título de transporte», 03/12). Las notas dicen qué criterios de [Historias de usuario](historiasdeusuario) (v1.4) cumple o no el código. **No cambian el estado:** sirven para revisar el Kanban en la reunión del Sprint 6.

## Índice

- [1. Cómo se lee esta página](#1-cómo-se-lee-esta-página)
- [2. Recuento](#2-recuento)
- [3. Estado por épica](#3-estado-por-épica)
- [4. Elementos técnicos del backlog](#4-elementos-técnicos-del-backlog)
- [5. Diferencias entre el Kanban y el código](#5-diferencias-entre-el-kanban-y-el-código)
- [6. Problemas del Kanban](#6-problemas-del-kanban)
- [7. Comprobaciones que hay que hacer en la app](#7-comprobaciones-que-hay-que-hacer-en-la-app)
- [8. Límites de esta fotografía](#8-límites-de-esta-fotografía)

## 1. Cómo se lee esta página

| Columna del Kanban | Estado en la wiki | Significado |
|---|---|---|
| Backlog | **Pendiente** | No se ha empezado en el Kanban. |
| In progress | **En curso** | Se está desarrollando. |
| In review | **En revisión** | El equipo la considera hecha y falta revisarla. |
| Done | **Completada** | Revisada y cerrada. |

La columna «Lo que falta según el código» compara los criterios de la v1.4 con el código. «Nada» quiere decir que todos los criterios se cumplen leyendo el código; los que solo se pueden confirmar abriendo la app se indican con 🔍.

Marcas de tipo: 👤 historia de usuario · 🔗 elemento técnico vinculado a historias · ⚙️ elemento técnico solo de backlog.

## 2. Recuento

| Estado (Kanban) | Historias de usuario 👤 | Elementos técnicos 🔗 ⚙️ | Total |
|---|---:|---:|---:|
| Completada | 8: US-008, 013, 014, 015, 019, 031, 032, 038 | 2: US-017, US-033 | 10 |
| En revisión | 7: US-020, 021, 022, 025, 027, 030, 034 | 1: US-010 | 8 |
| En curso | 7: US-001, 002, 004, 011, 023, 024, 026 | 1: US-003 | 8 |
| Pendiente | 8: US-005, 006, 007, 009, 016, 018, 028, 029 | 0 | 8 |
| **Total** | **30** | **4** | **34** |

En puntos de referencia (S = 3, M = 5, L = 8, XL = 13, con las tallas de la wiki): completadas 67, en revisión 49, en curso 63 y pendientes 65 (244 en total). US-012 (13 puntos) se fusionó el 06/12 y ya no cuenta. US-038 (3 puntos) se añadió el 06/12 ya hecha.

## 3. Estado por épica

### EP-01 — Planificación de viajes y consulta de horarios

| US | Título | Talla | Estado (Kanban) | Lo que falta según el código | Nota |
|---|---|---|---|---|---|
| US-001 | Encontrar una ruta entre dos lugares | XL | En curso | Criterios 2, 3 y 5: origen o destino que no son estación (dirección o punto del mapa), estaciones cercanas y tramos andando hasta la estación. | Solo funciona de estación a estación. |
| US-002 | Comparar rutas alternativas | M | En curso | Nada (06/12, `868f38f`: etiquetas de ventaja; criterio 1 reescrito). | Se puede pasar a revisión. |
| US-011 | Planificar un viaje a una hora concreta | L | En curso | Criterios 3 y 4: el servidor vuelve a ordenar por duración (tarea T-011.6). 🔍 Criterio 6. | Fecha, hora, «llegar antes de», aviso de fecha pasada y botones cuando no hay trenes ya existen (03/12). |
| US-028 | Buscar rutas que se ajusten a mis necesidades de accesibilidad | M | Pendiente | Todos los criterios. | |
| US-004 | Consultar las próximas llegadas a una estación | M | En curso | Nada. | Desde el 03/12 cumple todos los criterios. Se puede pasar a En revisión. |
| US-034 | Ver el precio del billete de una ruta | S | En revisión | Nada (06/12, `aba945a`: arreglado el criterio 5 y su prueba). | |

### EP-04 — Administración de la red de transporte

| US | Título | Talla | Estado (Kanban) | Lo que falta según el código | Nota |
|---|---|---|---|---|---|
| US-005 | Añadir líneas y estaciones | L | Pendiente | Todos los criterios, salvo el 7 (las cuentas de gestor no se crean desde el registro público). | No completada por falta de tiempo (D-02). |
| US-006 | Modificar y retirar estaciones y conexiones | L | Pendiente | Todos los criterios. | No completada por falta de tiempo (D-02). |

### EP-05 — Análisis y mejora de la movilidad

| US | Título | Talla | Estado (Kanban) | Lo que falta según el código | Nota |
|---|---|---|---|---|---|
| US-007 | Analizar los viajes más buscados | XL | Pendiente | Todos los criterios. La app no guarda las búsquedas. | No completada por falta de tiempo (D-03). |
| US-008 | Identificar zonas mal comunicadas | L | Completada | Nada. 🔍 Criterio 8 (hacer un análisis completo desde la pestaña «Análisis»). | En la wiki es `Could`; está hecha. |
| US-009 | Estudiar una parada nueva | XL | Pendiente | Todos los criterios. | No completada por falta de tiempo (D-04). |
| US-029 | Comparar indicadores entre dos periodos | L | Pendiente | Todos los criterios. | |
| US-030 | Ver cómo afectan las incidencias al servicio | M | En revisión | Nada. | Tiene **dos tarjetas** en el Kanban: una en Backlog y otra en In review (sección 6). |

### EP-07 — Interfaz de movilidad y seguimiento en tiempo real

| US | Título | Talla | Estado (Kanban) | Lo que falta según el código | Nota |
|---|---|---|---|---|---|
| US-012 | Ver la red y los trenes en un mapa | XL | Fusionada | — | Fusionada el 06/12/2026 en US-023 y US-024 (D-01). No cuenta en el recuento. Hay que quitar su tarjeta del Kanban. |
| US-019 | Pantalla principal organizada | M | Completada | Nada. 🔍 Criterio 6 (a 360, 768 y 1280 px con seis pestañas). | |
| US-020 | Buscar estaciones y direcciones | M | En revisión | Criterio 1 (parte de direcciones) y criterio 2 (tipo «Dirección»): no se buscan direcciones. 🔍 Criterios 3, 6 y 7. | Propuesta de pasar las direcciones a `Won't`. |
| US-021 | Formulario de búsqueda de ruta | M | En revisión | Nada. | Mejora: los mensajes de error del servidor no llegan a la web (TT-M.1). |
| US-022 | Ver los resultados de una ruta de forma comprensible | M | En revisión | Nada. | Completada en el código el 03/12. |
| US-023 | Explorar la red en un mapa interactivo | L | En curso | Nada (06/12: el equipo retira los criterios 6 y 7). Matiz del criterio 2: la rueda del ratón solo acerca con Ctrl pulsado. | Se puede pasar a revisión. |
| US-024 | Ver los trenes en tiempo real en el mapa | L | En curso | Nada (06/12, `2ebf614`: destino, próxima parada y retraso de cada tren, aviso de datos antiguos, ficha del tren y leyenda). 🔍 Mirarlo en la app con datos reales. | Absorbe los criterios 3 a 6 de US-012. Se puede pasar a revisión. |
| US-025 | Ver el detalle de una estación | M | En revisión | Nada. | |
| US-026 | Usar la app en cualquier dispositivo y con ayudas de accesibilidad | L | En curso | Criterio 4 (revisión con la norma de accesibilidad) y criterio 7 (prueba con «3G lenta»). 🔍 Criterios 1, 2 y 3. | Nunca se ha hecho una revisión completa. |
| US-031 | Ver avisos de incidencias dentro de la app | L | Completada | Nada. | |
| US-032 | Entender los errores, los resultados vacíos y los datos antiguos | L | Completada | Nada con los criterios de la v1.4. 🔍 Criterio 5. | Mejora: el indicador «En vivo» sigue en verde aunque el dato sea antiguo (T-032.5). |
| US-038 | Avisar de una incidencia que estoy viendo | S | Completada | Nada. | Añadida el 06/12/2026; ya estaba hecha en el código. |

### EP-08 — Cuentas, personalización y alertas

| US | Título | Talla | Estado (Kanban) | Lo que falta según el código | Nota |
|---|---|---|---|---|---|
| US-013 | Crear una cuenta e iniciar sesión | XL | Completada | Nada. 🔍 Criterio 8: comprobar que borrar la cuenta borra también las líneas frecuentes y el título. | Las contraseñas iniciales de gestor y analista están escritas en el código (TT-M.3). |
| US-014 | Guardar estaciones favoritas | S | Completada | Nada. | El commit `1fb7102` borró su archivo de pruebas; recuperado el 06/12 (`c1456a7`, TT-M.7). |
| US-015 | Guardar rutas habituales | S | Completada | Nada. | Mismo archivo de pruebas, recuperado el 06/12 (`c1456a7`, TT-M.7). |
| US-027 | Indicar mi tarjeta y mi título de transporte | L | En revisión | Nada (06/12, `aba945a`: criterios 2, 5, 6 y 8 corregidos y 18 pruebas nuevas). | |
| US-016 | Elegir mis líneas frecuentes | M | Pendiente | Nada. | El código la cumple desde el 30/11 (commit «US 16»), pero el Kanban la tiene en Backlog. |
| US-018 | Recibir un email cuando hay una incidencia en mis líneas | M | Pendiente | Todos los criterios. Ya se guarda el consentimiento (US-016), pero no se envía ningún email. | |

## 4. Elementos técnicos del backlog

| ID | Título | Tipo | Talla | Estado (Kanban) | Lo que falta según el código | Nota |
|---|---|---|---|---|---|---|
| US-003 | Obtener los datos de Renfe | 🔗 Vinculado | L | En curso | Criterio 2: página en la wiki con cada fuente (TT-003.2). El mapa pone la hora del servidor y no la del dato (TT-003.6). | |
| US-010 | Calcular rutas con los horarios | 🔗 Vinculado | XL | En revisión | Criterio 4 (no hay prueba de tiempo) y criterio 5 (las pruebas usan horarios inventados, no 5 trayectos reales comprobados a mano). | El antiguo criterio 4 (varias fuentes) se retiró el 06/12 (D-05). |
| US-017 | Detectar incidencias en las líneas | 🔗 Vinculado | L | Completada | Nada. | Filtrado a Madrid desde el 30/11. |
| US-033 | Mantener los horarios siempre al día | ⚙️ Solo backlog | L | Completada | Nada. | |

## 5. Diferencias entre el Kanban y el código

Para decidir en la reunión del Sprint 6. Ninguna se ha cambiado en el Kanban.

| Historia | Kanban | Código (04/12) | Propuesta |
|---|---|---|---|
| US-004 | En curso | Cumple todos los criterios | Pasar a En revisión. |
| US-016 | Backlog | Cumple todos los criterios desde el 30/11 | Pasar a En revisión. |
| US-034 | En revisión | Arreglada el 06/12 (`aba945a`) | Revisión de otro miembro y pasarla a Done. |
| US-027 | En revisión | Arreglada el 06/12 (`aba945a`) | Revisión de otro miembro y pasarla a Done. |
| US-020 | En revisión | No busca direcciones | Volver a In progress o decidir si las direcciones pasan a `Won't`. |
| US-010 | En revisión | Le faltan las pruebas de los criterios 4 y 5 | Volver a In progress o hacer TT-010.5 y TT-010.6. |
| US-011 | En curso | Solo le falta el orden (T-011.6) | Arreglar T-011.6 y pasar a En revisión. |
| US-003 | En curso | Solo le faltan TT-003.2 y TT-003.6 | Hacerlas y pasar a En revisión. |
| US-032 | Done | Cumple los criterios de la v1.4 | Sin cambio. Si se hace más estricto el aviso de datos antiguos, volvería a In progress. |
| US-023 | En curso | Desde el 06/12 cumple sus criterios (se retiraron el 6 y el 7) | Pasarla a In review. |

**Pruebas automáticas:** el 04/12 hay 3 pruebas que fallan, las tres por el commit `1fb7102` (US-027): una por el fallo real de US-034 (T-034.7) y dos porque la prueba del controlador de rutas no se actualizó (TT-M.8). Ver [Product Backlog, sección 3](product_backlog#3-fallos-que-hay-que-arreglar-primero). **06/12:** con las pruebas de favoritas y rutas recuperadas (`c1456a7`), la suite completa pasa: 375 de 375.

## 6. Problemas del Kanban

1. **US-030 está dos veces:** una tarjeta en Backlog («Evaluar impacto de una incidencia en accesibilidad», M) y otra en In review («Evaluar el impacto de una incidencia en la accesibilidad», M). Hay que borrar la de Backlog. El título de las dos es el antiguo; en la v1.4 es «Ver cómo afectan las incidencias al servicio».
2. ~~**Tallas distintas de la wiki:** US-002 y US-020 eran M en la wiki y L en el Kanban.~~ Resuelto el 06/12/2026 (D-11): el Kanban usa la talla de la wiki, M (5 puntos), en las dos.
3. **Tarjetas que no son historias:** «Hacer front-end» (Done) y las seis tarjetas [ACTA TALLER] de Ready (confirmar el alcance del Sprint 5, aclarar INVEST, prioridad y tamaño, revisar los riesgos R01, R02, R05 y R06, mejorar la wiki, resolver el solapamiento entre US-012 y US-024, actualizar el diario). Conviene marcarlas con una etiqueta «tarea» para que no cuenten como historias.
4. **Sin etiquetas de tipo:** el Kanban no distingue historias de elementos técnicos. Propuesta: etiquetas `historia`, `técnica-vinculada` y `técnica-backlog`, las mismas marcas que la wiki (👤, 🔗, ⚙️).
5. ~~**Sin sitio para `Won't`.**~~ Resuelto el 06/12/2026: las historias que no se han empezado se quedan en Backlog como no completadas por falta de tiempo, no como `Won't`.

## 7. Comprobaciones que hay que hacer en la app

Unos 30 minutos con la app abierta. Confirman los criterios marcados con 🔍.

1. US-019 criterio 6 y US-026 criterio 1: abrir la web a 360, 768 y 1280 px con las seis pestañas.
2. ~~US-012 criterio 7~~: ya no hace falta (US-012 fusionada).
3. US-010 criterio 4: medir una ruta larga (por ejemplo, Guadalajara → El Escorial).
4. US-011 criterio 6: buscar una ruta a las 23:55 y comprobar que indica el primer tren disponible y los botones «Buscar primera salida» y «1 hora más tarde».
5. US-024 criterios 5 y 7 y US-020 criterios 4 y 6: mirarlos en la web.
6. US-026 criterios 2 y 3 y US-032 criterio 5: recorrer las pestañas solo con teclado y con un lector de pantalla.
7. US-027 criterio 5: abono de zona A y viaje a una estación de zona B2 con un cambio de tren por el camino. ¿Señala el tramo correcto?
8. US-013 criterio 8: borrar una cuenta con líneas frecuentes y título guardado y comprobar que desaparecen.
9. US-008 criterio 8: hacer un análisis completo desde la pestaña «Análisis».

## 8. Límites de esta fotografía

- El estado es el del Kanban del 04/12/2026. Si el Kanban cambia, esta página hay que actualizarla.
- Las notas del código salen de leer el código y del resultado de las pruebas automáticas en la revisión del 04/12, **no** de usar la app. Los criterios visuales, de tiempo y de teclado llevan 🔍 hasta que se comprueben.
- Los criterios usados son los de la v1.4 de [Historias de usuario](historiasdeusuario). Con los criterios anteriores, lo que falta a cada historia es lo mismo, salvo en US-011 (el criterio decía 3 opciones y la app da 5) y US-002 (decía ordenar por distancia a pie y se aceptó ordenar por precio).
- Las tareas técnicas de cada historia, con su estado una a una, están en el [Product Backlog](product_backlog).
