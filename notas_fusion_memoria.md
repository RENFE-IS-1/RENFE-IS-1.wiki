# Notas para fusionar la memoria

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

La memoria final está repartida en las páginas del desplegable «Memoria» del menú lateral. Antes de la entrega del 18/12 se juntan en un solo documento, en la página [Memoria](memoria). Esta página recoge lo que hay que tener en cuenta al hacerlo. Cuando la fusión esté hecha, se quita del menú lateral y pasa a [Archivo](archivo) como historial.

## Índice

- [1. Orden y estructura](#1-orden-y-estructura)
- [2. Enlaces](#2-enlaces)
- [3. Formato](#3-formato)
- [4. Páginas que son copia de otras](#4-páginas-que-son-copia-de-otras)
- [5. Antes de la release](#5-antes-de-la-release)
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
  | 3 | Gestión de riesgos y revisiones técnicas formales (todavía sin página en el desplegable; va entre Uso de GitHub y Código y pruebas) |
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

- **Saltos de línea:** las páginas de la wiki usan CRLF. Mantenerlo en el documento fusionado para que los diffs no cambien todas las líneas.
- **Tachado:** los criterios y tareas descartados (`Won't`) van tachados con `~~…~~`. Comprobar que se siguen viendo tachados en el formato final.
- **Emojis:** las marcas de tipo (👤 historia, 🔗 elemento técnico vinculado, ⚙️ elemento técnico del backlog) y las de estado (✅, ◐, ❌, ⬜) se usan en títulos y tablas. Si el documento final es un PDF, comprobar que se ven; si no, cambiarlos por texto.

## 4. Páginas que son copia de otras

Algunas páginas de la memoria son copia de páginas que siguen existiendo en la wiki. Si se cambia algo en una, hay que cambiarlo también en la otra:

| Página de la memoria | Copia de |
|---|---|
| [Historias de usuario](historias_de_usuario) | [historiasdeusuario](historiasdeusuario) |
| [Product Backlog](backlog_del_producto) | [product_backlog](product_backlog) |
| [Sprint Backlogs](backlogs_de_los_sprints) | `sprint_1_backlog` a `sprint_6_backlog` |
| [Sprint Plannings](sprint_plannings) | `sprint_1_planning` a `sprint_6_planning` |
| [Sprint Reviews](sprint_reviews) | `sprint_1_review` a `sprint_6_review` |
| [Sprint Retrospectives](sprint_retrospectives) | `sprint_1_retrospective` a `sprint_6_retrospective` |

## 5. Antes de la release

La entrega final es una release de GitHub el 18/12. Antes de hacerla:

- **Diario de trabajo:** añadir los días que falten y **sustituir** el recuento de commits y líneas del final por uno nuevo. Solo hay un recuento, el del final; no se añade otro. Lo único que cambia de la cabecera es la línea «*Actualizado el …*» que hay debajo del título del recuento.
- **Trabajo de cada miembro:** cada persona añade su reflexión al final de su sección (Rodrigo, Pit, Íñigo y Diego; la de Sergio ya está).
- **Gestión de riesgos y revisiones técnicas formales (apartado 3):** crear su página y añadirla al desplegable «Memoria», entre Uso de GitHub y Código y pruebas.
- **Sprint 6 Backlog:** pasar la fila «Memoria final» de «En curso» a ✅ y quitar «(en curso)» de las fechas del sprint, en la página original y en Sprint Backlogs.
- **Nota para la evaluación de IS1:** la nota de Product Backlog (en «Cuándo se hizo cada historia») es una reflexión académica. Si el repositorio se publica fuera de la asignatura, se quita.

## 6. Después de fusionar

- **Dos formas de leer la memoria:** entera, en el documento fusionado, o por partes, en las páginas sueltas. Las páginas sueltas se quedan en el menú lateral, porque desde ahí es más fácil ir a una parte concreta.
- **Dónde va:** el documento fusionado sustituye el contenido de la página [Memoria](memoria), que ahora tiene la memoria antigua de los Sprints 1 a 5. En el menú lateral, el título del desplegable «Memoria» ya enlaza a esa página: al pulsar el título se abre la memoria entera y al pulsar la flecha se despliegan las partes.
- **Kanban:** la tarjeta «Redactar la memoria final» ([issue #43](https://github.com/RENFE-IS-1/RENFE-IS-1/issues/43)) pasa de In progress a Done y se coloca en la segunda posición de la columna Done, justo debajo de «Hacer front-end» y encima de las tarjetas del acta del grupo Taller.
- **Esta página:** se quita del menú lateral (está justo debajo del desplegable «Memoria») y se añade a [Archivo](archivo), en «Estado y notas».
