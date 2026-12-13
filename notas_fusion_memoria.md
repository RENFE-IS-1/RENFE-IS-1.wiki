# Notas para fusionar la memoria

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

La memoria final está repartida en las páginas del desplegable «Memoria» del menú lateral. Antes de la entrega del 18/12 se juntan en un solo documento, en la página [Memoria](memoria). Esta página recoge lo que hay que tener en cuenta al hacerlo. Cuando la fusión esté hecha, se quita del menú lateral y pasa a [Archivo](archivo) como historial.

## Índice

- [1. Orden y estructura](#1-orden-y-estructura)
- [2. Enlaces](#2-enlaces)
- [3. Formato](#3-formato)
- [4. Páginas que son copia de otras](#4-páginas-que-son-copia-de-otras)
  - [4.1 Comprobar que coinciden](#41-comprobar-que-coinciden)
  - [4.2 Si cambia algo antes de la entrega](#42-si-cambia-algo-antes-de-la-entrega)
- [5. Antes de la release](#5-antes-de-la-release)
  - [5.1 Cómo crear la release](#51-cómo-crear-la-release)
  - [5.2 Qué cambiar si se publica fuera de la asignatura](#52-qué-cambiar-si-se-publica-fuera-de-la-asignatura)
- [6. Después de fusionar](#6-después-de-fusionar)

## 1. Orden y estructura

- **Orden de los apartados:** se añaden en el orden del desplegable «Memoria» del menú lateral, que sigue el PDF de instrucciones de la entrega final:

  | PDF | Páginas |
  |---|---|
  | 1 | Introducción |
  | 2.1 | Equipo y funcionamiento Scrum |
  | 2.2 | Historias de usuario |
  | 2.3 | Sprint Reviews |
  | 2.4 | Sprint Retrospectives |
  | 2.5 | Sprint Plannings |
  | 2.6 | Product Backlog |
  | 2.7 | Sprint Backlogs |
  | 2.8 | Kanban y Uso de GitHub |
  | 3.1 | Gestión de riesgos |
  | 3.2 | Revisiones técnicas formales |
  | 4 | Código y pruebas |
  | 5 | Uso de IA |
  | 6 | Trabajo de cada miembro |
  | — | Limitaciones y trabajo futuro, como cierre |
- **Niveles de encabezado:** cada página empieza con su título en `#`. En el documento fusionado solo hay un título, así que todos los encabezados de cada página bajan un nivel (`#` pasa a `##`, `##` a `###`, y así).
- **Índice general:** al principio, con los apartados y sus secciones principales. Es lo más importante para moverse por el documento, así que se titula «Índice general» para no confundirlo con los demás.
- **Índices de cada apartado:** los apartados largos (Historias de usuario, Product Backlog, Sprint Backlogs, Plannings, Reviews y Retrospectives) conservan su propio índice justo debajo de su título, con todas sus secciones. Se renombran, por ejemplo «Índice de Historias de usuario», para que sus anclas no se repitan.
- **Volver al índice:** al final de cada apartado, un enlace `[↑ Volver al índice general](#índice-general)`.
- **Autor y fecha:** el autor de cada apartado se conserva, porque sirve para el apartado 6 (trabajo de cada miembro). La fecha se pone una vez, al principio.

## 2. Enlaces

- **Enlaces entre páginas de la memoria** (por ejemplo, `historias_de_usuario`, `backlog_del_producto#registro-de-cambios-de-las-historias`): pasan a ser anclas dentro del mismo documento (`#registro-de-cambios-de-las-historias`).
- **Anclas repetidas:** varias páginas tienen encabezados con el mismo nombre («Índice», «Resumen», «Relación con el planning», «Épicas»…). En un solo documento, GitHub les añade `-1`, `-2`, etc., así que los enlaces que apunten a ellos se tienen que revisar uno por uno.
- **Enlaces a páginas que no entran en la memoria** (diario de trabajo, estado de las historias, mejoras y decisiones, actas…): se dejan como están, porque la memoria se queda en la wiki.
- **US-033 y el riesgo R01:** en Product Backlog, el enlace a R01 apunta a la página de [Gestión de riesgos](gestion_de_riesgos). Al fusionar, tiene que apuntar al apartado de riesgos de la memoria.

## 3. Formato

- **Estado de las historias sin porcentajes:** una historia está completada, en curso, sin empezar, fusionada o propuesta. No se pone «al 50 %» ni nada parecido.
- **Sin notas sobre cómo se redactó la memoria:** nada de «a posteriori», «reconstruido», «no sé dónde buscarlo» o similares. La memoria cuenta el proyecto, no cómo se escribió.
- **Saltos de línea:** las páginas de la wiki usan CRLF. Mantenerlo en el documento fusionado para que los diffs no cambien todas las líneas.
- **Tachado:** los criterios y tareas descartados (`Won't`) van tachados con `~~…~~`. Comprobar que se siguen viendo tachados en el formato final.
- **Emojis:** las marcas de tipo (👤 historia, 🔗 elemento técnico vinculado, ⚙️ elemento técnico del backlog) y las de estado (✅, ◐, ❌, ⬜) se usan en títulos y tablas. Si el documento final es un PDF, comprobar que se ven; si no, cambiarlos por texto.

## 4. Páginas que son copia de otras

Algunas páginas de la memoria copian páginas que siguen existiendo en la wiki. Si se cambia algo en una, hay que cambiarlo también en la otra. Las copias se hicieron con scripts que ya no existen, así que cualquier cambio se hace a mano en las dos.

### 4.1 Comprobar que coinciden

Antes de fusionar, comprobar que cada copia coincide 1:1 con su original. A 12/12/2026 coinciden todas. Al comparar, **no son diferencias** (y no hay que «corregirlas»):

- el nivel de los encabezados (en las copias bajan uno o dos niveles);
- las líneas `---`;
- en las copias de Sergio, los enlaces `historiasdeusuario` → `historias_de_usuario` y `product_backlog` → `backlog_del_producto`, que llevan a las páginas de la memoria.

| Página de la memoria (autor) | Original | Qué es copia | Qué es texto propio de la memoria |
|---|---|---|---|
| [Sprint Plannings](sprint_plannings) (Íñigo) | `sprint_1_planning` a `sprint_6_planning` | El contenido de cada desplegable «Ver el planning completo del Sprint N» | «Comentario.» de cada sprint y secciones 7 y 8 |
| [Sprint Reviews](sprint_reviews) (Íñigo) | `sprint_1_review` a `sprint_6_review` | El contenido de cada desplegable | «Comentario.» de cada sprint y secciones 7 y 8 |
| [Sprint Retrospectives](sprint_retrospectives) (Íñigo) | `sprint_1_retrospective` a `sprint_6_retrospective` | El contenido de cada desplegable | «Comentario.» de cada sprint y secciones 7 a 9 |
| [Sprint Backlogs](backlogs_de_los_sprints) (Sergio) | `sprint_1_backlog` a `sprint_6_backlog` | Cada original sin su título: la línea de fechas y la cita, a la vista, y el resto dentro del desplegable «Ver el Sprint Backlog completo del Sprint N» | Introducción, «Primeras veces», «Documento original», «Relación con el planning» de cada sprint y «Resumen» |
| [Historias de usuario](historias_de_usuario) (Sergio) | [historiasdeusuario](historiasdeusuario) y secciones 4 y 5 de [product_backlog](product_backlog) | Actores y forma de las historias («Organización de las historias», sin numerar), épicas con sus historias, tallas, calibración y los elementos técnicos US-003, US-010, US-017 y US-033 («Historias solo en el Product Backlog», sin emojis en los títulos) | «Cómo han ido cambiando las historias», «Historias propuestas que no entraron» y «Lo que nos dijeron las revisiones». Las 6 historias sin empezar están agrupadas por épica en su propia sección, no dentro de cada épica |
| [Product Backlog](backlog_del_producto) (Sergio) | [product_backlog](product_backlog) y el registro de cambios de [historiasdeusuario](historiasdeusuario) | Tipos de elemento, backlog ordenado, tareas de cada historia (sin emojis en los títulos y con `EP-xx · ` en vez de `EP-xx — `), mantenimiento, recuento, fallos, glosario y registro de cambios | «Evolución del backlog» (incluida «Cuándo se hizo cada historia») y «Resumen». En el backlog ordenado, los IDs de los elementos técnicos enlazan a su sección de Historias de usuario |
| [Gestión de riesgos](riesgos_del_proyecto) (Diego) | [gestion_de_riesgos](gestion_de_riesgos) | El plan completo, versión 1.3, dentro del desplegable «Ver el plan de riesgos completo», con los encabezados dos niveles más abajo | Secciones 1 a 6 |
| [Revisiones técnicas formales](revisiones_tecnicas_formales) (Diego) | [Acta_RTF_Grupo_Apuestas](Acta_RTF_Grupo_Apuestas) y [Acta_RTF_Grupo_Taller](Acta_RTF_Grupo_Taller) | Las dos actas, dentro de sus desplegables del apartado 5, con los encabezados dos niveles más abajo | Secciones 1 a 4 |

**Los estados** de Historias de usuario y Product Backlog (y de sus originales) son los del **Kanban a 12/12/2026**, que es la fuente oficial. [Estado de las historias](estado_historias) es la auditoría del 04/12 y conserva los estados de ese día: no se toca.

### 4.2 Si cambia algo antes de la entrega

| Si cambia… | Hay que cambiarlo también en |
|---|---|
| Un Sprint Planning, Review, Retrospective o Backlog original (por ejemplo, la review y la retrospectiva del Sprint 6 al cerrar el sprint) | Su copia en el desplegable de la página de la memoria. Si cambia lo que se comprometió o lo que se hizo, revisar también el «Comentario.» (Íñigo) o la «Relación con el planning» y el «Resumen» (Sergio) |
| El estado de una tarjeta del Kanban | «Estado en el Kanban» de la historia en Historias de usuario y en `historiasdeusuario`; su estado en el backlog ordenado y en el título de sus tareas en Product Backlog y en `product_backlog`; la tabla «Estado al cierre» de [Kanban](kanban) (tarjetas y puntos de cada columna). `estado_historias` no se toca |
| Una historia, criterio o talla en `historiasdeusuario` | Historias de usuario; si cambia la talla, también la calibración y la suma de puntos de [Kanban](kanban) |
| Una tarea o elemento técnico en `product_backlog` | Product Backlog y, si es US-003, US-010, US-017 o US-033, Historias de usuario |
| El número de pruebas (hoy 404; el código está cerrado, así que no debería cambiar) | Todas las páginas que lo citan: buscar «404» en la wiki |
| El plan de riesgos (`gestion_de_riesgos`) | Su copia en el desplegable de [Gestión de riesgos](riesgos_del_proyecto) y, si cambia el nivel de un riesgo, las tablas de las secciones 2 y 4 de esa página (Diego) |

## 5. Antes de la release

La entrega final es una release de GitHub el 18/12. Antes de hacerla:

- **Diario de trabajo:** añadir los días que falten y **sustituir** el recuento de commits y líneas del final por uno nuevo. Solo hay un recuento, el del final; no se añade otro. Lo único que cambia de la cabecera es la línea «*Actualizado el …*» que hay debajo del título del recuento.
- **Trabajo de cada miembro:** cada persona añade su reflexión al final de su sección. A 13/12 ya están las de Sergio, Pit y Diego; **faltan las de Rodrigo e Íñigo**. En la sección de Diego el título «**Reflexión**» sale dos veces: hay que dejar uno.
- **Uso de IA (apartado 5):** Ya está redactada. Solo quedan las frases de **Rodrigo e Íñigo** en «Cada miembro» del apartado 6 (marcadas con «[COMPLETAR]»). Además, las instrucciones de la entrega piden expresamente **partes del código generado, cómo se diseñaron y refinaron los prompts y diálogos con la IA**: conviene añadir algún ejemplo real de cada cosa.
- **Commits de código por sprint:** Uso de IA y [Uso de GitHub](uso_de_github) dan cifras distintas para los Sprints 3, 4 y 5 (36/31/31 frente a 37/30/33). Hay que contarlos igual en las dos páginas (mismas fechas de corte).
- **Revisar con sus autores (opcional):** cosas que no cuadran del todo en páginas de otros y que no se han tocado:
  - **R07** en [Gestión de riesgos](gestion_de_riesgos) y en [la página de la memoria](riesgos_del_proyecto): dice «US-003 quedó al 50 %» (porcentaje) y «Sprint 3: 65 puntos, con US-010 de 13», pero el [planning 3](sprint_3_planning) suma 44 puntos y US-010 no estaba.
  - **R03** en Gestión de riesgos: «Cada historia tiene un responsable desde la planificación» no dice que el reparto se quitó en el Sprint 6.
  - **Limitaciones y trabajo futuro:** remite a [Estado de las historias](estado_historias) para el estado de cada historia; esa página es la auditoría del 04/12. Mejor [Historias de usuario](historias_de_usuario).
  - **Uso de GitHub:** dice que «algunas tareas» se crean como issues, pero todas las tarjetas del Kanban son issues.
- **Sprint 6 Backlog:** pasar la fila «Memoria final» de «En curso» a ✅ y quitar «(en curso)» de las fechas del sprint, en la página original y en Sprint Backlogs.

### 5.1 Cómo crear la release

Las instrucciones piden una release en el repositorio de código ([RENFE-IS-1](https://github.com/RENFE-IS-1/RENFE-IS-1)) **como muy tarde el viernes 18/12**, y que la entrega sea **limpia**: nada que no sea relevante. El repositorio ya lo está (solo tiene el código, el `README.md`, la licencia y la configuración de Git). Se hace **después** de fusionar la memoria, porque la release enlaza a ella.

1. Comprobar que todo está subido a `main` y que las pruebas pasan (`mvnw.cmd test` en `files/backendAPI`). Si cambia el número de pruebas, actualizarlo en el texto de abajo.
2. En GitHub: **Releases → Draft a new release**.
3. **Tag:** `v1.0`, creado sobre `main` («Create new tag on publish»).
4. **Título:** `v1.0 · Entrega final de IS1`
5. **Descripción:** copiar el texto de abajo.
6. Dejar marcado **Set as the latest release** y pulsar **Publish release**. GitHub añade solo el código fuente en `.zip` y `.tar.gz`; no hace falta subir nada más.

**Texto de la release:**

```markdown
Entrega final del proyecto de Ingeniería del Software I (curso 2026-2027): aplicación web de Cercanías Madrid hecha con Spring Boot.

## Qué hace la aplicación
- Buscar la mejor ruta entre dos estaciones, con transbordos y precio del billete.
- Próximas llegadas a cada estación, con retrasos en tiempo real.
- Mapa con los trenes en circulación e incidencias de cada línea.
- Cuentas de usuario con estaciones favoritas y rutas guardadas.
- Horarios GTFS que se descargan y se actualizan solos.

## Documentación
- **Memoria del proyecto:** https://github.com/RENFE-IS-1/RENFE-IS-1/wiki/memoria
- **Wiki completa:** https://github.com/RENFE-IS-1/RENFE-IS-1/wiki
- **Kanban:** https://github.com/orgs/RENFE-IS-1/projects/1
- **Cómo instalar, ejecutar y probar:** ver el `README.md`.

## Datos técnicos
- Java 17 y Spring Boot 4.1.1.
- 404 pruebas automáticas (JUnit), todas pasan.
- 6 sprints, del 17/09 al 15/12/2026.

## Equipo
- Sergio Vázquez Fernández (Product Owner)
- Rodrigo Antequera Díaz (Scrum Master)
- Pedro Vicente Polo
- Íñigo Cueto Hernández
- Diego Bañares Díez

Licencia Apache 2.0.

---

<sub>Nota: es una entrega académica y no está preparada para distribuirse fuera de la asignatura; por ejemplo, la documentación incluye imágenes con derechos de terceros.</sub>
```

Antes de publicar, abrir los tres enlaces del texto para comprobar que funcionan.

### 5.2 Qué cambiar si se publica fuera de la asignatura

No hace falta para la entrega. Es lo que habría que cambiar si algún día la wiki o la app se publican fuera de IS1 (a esto se refiere la nota del final de la release):

- **Fotos de la portada** ([Home](Home)): son de Cadena SER y del Museo del Ferrocarril de Madrid y tienen sus propios derechos. Hay que cambiarlas por fotos propias o con licencia libre. Lo dice también la nota del final de Home y [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro).
- **Nota para la evaluación de IS1:** la nota de Product Backlog (en «Cuándo se hizo cada historia») es una reflexión académica. Se quita.
- **El nombre «Renfe»:** el proyecto y la app usan el nombre de Renfe, que es una marca suya, y la app no es oficial. Habría que cambiar el nombre o dejar claro que no tiene relación con Renfe.

Lo demás ya se puede distribuir: los datos son de Renfe Data con licencia CC BY 4.0 y se cita la fuente en el `README.md`; el plano de la red lo genera el propio proyecto a partir de esos datos, y las fuentes Fira Sans tienen licencia libre (OFL, incluida junto a ellas).

## 6. Después de fusionar

- **Dos formas de leer la memoria:** entera, en el documento fusionado, o por partes, en las páginas sueltas. Las páginas sueltas se quedan en el menú lateral, porque desde ahí es más fácil ir a una parte concreta.
- **Dónde va:** el documento fusionado sustituye el contenido de la página [Memoria](memoria), que ahora tiene la memoria antigua de los Sprints 1 a 5. En el menú lateral, el título del desplegable «Memoria» ya enlaza a esa página: al pulsar el título se abre la memoria entera y al pulsar la flecha se despliegan las partes.
- **Kanban:** la tarjeta «Redactar la memoria final» ([issue #43](https://github.com/RENFE-IS-1/RENFE-IS-1/issues/43)) pasa de In progress a Done y se coloca en la segunda posición de la columna Done, justo debajo de «Hacer front-end» y encima de las tarjetas del acta del grupo Taller. En la página [Kanban](kanban), en «Estado al cierre», Done pasa de 35 a 36 tarjetas (los puntos no cambian, porque la tarjeta no tiene estimación) y el texto de debajo añade la tarjeta de la memoria.
- **Esta página:** se quita del menú lateral (está justo debajo del desplegable «Memoria») y se añade a [Archivo](archivo), en «Estado y notas».
