# Notas para fusionar la memoria

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

La memoria final está repartida en las páginas de «El proyecto» del menú lateral. Antes de la entrega del 18/12 se juntan en un solo documento. Esta página recoge lo que hay que tener en cuenta al hacerlo. Cuando la fusión esté hecha, deja de usarse y se queda en [Archivo](archivo) como historial.

## Índice

- [1. Orden y estructura](#1-orden-y-estructura)
- [2. Enlaces e imágenes](#2-enlaces-e-imágenes)
- [3. Formato](#3-formato)
- [4. Páginas que son copia de otras](#4-páginas-que-son-copia-de-otras)
- [5. Antes de la release](#5-antes-de-la-release)
- [6. Después de fusionar](#6-después-de-fusionar)

## 1. Orden y estructura

- **Orden de los apartados:** el del PDF de instrucciones de la entrega final. Por ejemplo, Historias de usuario va en el 2.2, Product Backlog en el 2.6, Sprint Backlogs en el 2.7, Uso de GitHub y Kanban en el 2.8, Gestión de riesgos y las actas en el 3, Código y pruebas en el 4 y Uso de IA en el 5. El orden del menú lateral no es el del PDF.
- **Niveles de encabezado:** cada página empieza con su título en `#`. En el documento fusionado solo hay un título, así que todos los encabezados de cada página bajan un nivel (`#` pasa a `##`, `##` a `###`, y así).
- **Un solo índice:** se quitan los índices de cada página y se hace uno general.
- **Autor y fecha:** el autor de cada apartado se conserva, porque sirve para el apartado 6 (trabajo de cada miembro). La fecha se pone una vez, al principio.

## 2. Enlaces e imágenes

- **Enlaces entre páginas de la memoria** (por ejemplo, `historias_de_usuario`, `backlog_del_producto#registro-de-cambios-de-las-historias`): pasan a ser anclas dentro del mismo documento (`#registro-de-cambios-de-las-historias`).
- **Anclas repetidas:** varias páginas tienen encabezados con el mismo nombre («Índice», «Resumen», «Relación con el planning», «Épicas»…). En un solo documento, GitHub les añade `-1`, `-2`, etc., así que los enlaces que apunten a ellos se tienen que revisar uno por uno.
- **Enlaces a páginas que no entran en la memoria** (diario de trabajo, estado de las historias, mejoras y decisiones, plannings sueltos, Checklist de finalización, actas…): si el documento final sale de la wiki, hay que cambiarlos por la dirección completa (`https://github.com/RENFE-IS-1/RENFE-IS-1/wiki/<página>`), porque la relativa deja de funcionar.
- **US-033 y el riesgo R01:** en Product Backlog, el enlace a R01 apunta a la página de [Gestión de riesgos](gestion_de_riesgos). Al fusionar, tiene que apuntar al apartado de riesgos de la memoria.
- **Imágenes** (`./capturas/…`): lo mismo que los enlaces. Si el documento sale de la wiki, hay que usar la dirección completa de cada imagen.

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
- **Sprint 6 Backlog:** pasar la fila «Memoria final» de «En curso» a ✅ y quitar «(en curso)» de las fechas del sprint, en la página original y en Sprint Backlogs.
- **Nota para la evaluación de IS1:** la nota de Product Backlog (en «Cuándo se hizo cada historia») es una reflexión académica. Si el repositorio se publica fuera de la asignatura, se quita.

## 6. Después de fusionar

- **Dos formas de leer la memoria:** entera, en el documento fusionado, o por partes, en las páginas sueltas. Las páginas sueltas se quedan en el menú lateral, porque desde ahí es más fácil ir a una parte concreta.
- **Menú lateral:** el desplegable «El proyecto» pasa a llamarse «Memoria» y su título enlaza al documento fusionado. Al pulsar el título se abre la memoria entera; al pulsar la flecha se despliegan las partes. En `_Sidebar.md` solo cambia la línea del título:

  ```html
  <summary><a href="memoria_final"><b>Memoria</b></a></summary>
  ```

- **Nombre del documento:** ya existe una página `memoria` (la memoria antigua de los Sprints 1 a 5, enlazada más abajo en el menú). El documento fusionado necesita otro nombre, por ejemplo `memoria_final`, y la memoria antigua pasa a [Archivo](archivo) para que no haya dos «Memoria» en el menú.
- Esta página se queda en [Archivo](archivo).
