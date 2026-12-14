# Uso de GitHub

**Autor:** Rodrigo Antequera Díaz
**Fecha:** 11/12/2026

## Índice

- [1. Qué usamos de GitHub](#1-qué-usamos-de-github)
- [2. Cómo trabajamos con Git](#2-cómo-trabajamos-con-git)
- [3. El proyecto en números](#3-el-proyecto-en-números)
- [4. Problemas que tuvimos y cómo los resolvimos](#4-problemas-que-tuvimos-y-cómo-los-resolvimos)
- [5. Qué haríamos distinto](#5-qué-haríamos-distinto)

---

## 1. Qué usamos de GitHub

Todo está en la organización **[RENFE-IS-1](https://github.com/RENFE-IS-1)**:

| Herramienta | Para qué la usamos |
|---|---|
| **Repositorio de código** ([RENFE-IS-1](https://github.com/RENFE-IS-1/RENFE-IS-1)) | El código de la app, las pruebas, el `README.md`, la licencia (Apache 2.0) y el `.gitignore`. |
| **Wiki** | Toda la documentación. Es un repositorio Git aparte (`RENFE-IS-1.wiki.git`), así que también tiene historial y commits. |
| **GitHub Projects** ([Kanban](https://github.com/orgs/RENFE-IS-1/projects/1)) | El estado de cada historia y tarea: Backlog, In progress, In review y Done. Lo usamos desde el Sprint 4. |
| **Etiquetas (tags)** | `version-terminal` guarda la versión antigua de terminal antes de quitarla del repositorio. |
| **Git LFS** | Del 18/10 al 30/11, para guardar los horarios (`stop_times.txt` ocupa unos 270 MB). Se quitó cuando la app empezó a descargar los horarios sola (US-033). |
| **Issues** | Algunas tareas se crean como issues (por ejemplo, las correcciones pedidas en las actas, como «#35 [ACTA TALLER] Revisar riesgos») y se cierran al terminarlas. |
| **Discord + bot** | Fuera de GitHub, pero conectado a él: el bot de GitHub publica en el canal `#github-newsletter` cada commit y cada issue que se abre o se cierra. |

---

## 2. Cómo trabajamos con Git

- **Una sola rama, `main`.** Todos subimos directamente a `main`. No hemos usado ramas por funcionalidad ni pull requests: la revisión de otro miembro se hace hablando o en la reunión.
- **Antes de empezar, `pull`.** Para trabajar sobre la última versión y evitar conflictos.
- **Antes de subir, pruebas.** `mvnw.cmd test` en `files/backendAPI`. Así lo pide el plan de [Gestión de riesgos](gestion_de_riesgos) (R06).
- **Mensajes de commit con la historia.** Por ejemplo `US-033: horarios GTFS siempre actualizados...`. Así el [diario](diario_de_trabajo) y el Kanban se pueden cruzar con los commits.
- **Wiki en local.** Para cambios grandes clonamos la wiki, editamos los `.md` y hacemos `push`; para cambios pequeños editamos desde la web.
- **Nada sensible en el repositorio.** Carpetas de Eclipse (`.metadata`), bases de datos locales y horarios descargados están en `.gitignore`.

Así se ven los avisos del bot en Discord:

![Avisos del bot de GitHub en Discord](./capturas/discord_bot_github.png)

Qué hay que actualizar después de cada cambio: ver la [Guía de la wiki](guia_de_la_wiki).

---

## 3. El proyecto en números

Datos sacados del historial de Git hasta el 14/12/2026 (último commit del código, `9f36c1e`, del 08/12, fin del desarrollo; de la wiki, `012bc5f`), contando también los commits de fusión (*merge*). Es el mismo criterio que el [recuento por persona del diario](diario_de_trabajo#recuento-de-commits-y-líneas) y que [Uso de IA](uso_de_ia).

| | Repositorio de código | Wiki |
|---|---:|---:|
| Commits | 181 | 447 |
| Primer commit | 06/10/2026 | 06/10/2026 |
| Commits con la historia en el mensaje (`US-`, `T-`, `TT-`) | 29 | — |

**Commits de código por sprint:**

| Sprint | Commits |
|---|---:|
| 2 (desde el 06/10) | 23 |
| 3 (con los del 18/10, entre los Sprints 2 y 3) | 36 |
| 4 | 31 |
| 5 | 31 |
| 6 | 60 |

Cada commit cuenta en el sprint que estaba en marcha ese día; el día de la review, en el sprint que empieza. El código no cambia desde el 08/12, así que estas cifras ya son las finales.

El número de commits **no mide cuánto ha trabajado cada uno**: un commit puede ser una línea o una funcionalidad entera. Sirve para ver cuándo se trabajó y cómo mejoró la forma de trabajar (por ejemplo, el Sprint 6 tiene más commits porque son más pequeños y cada uno nombra su tarea).

---

## 4. Problemas que tuvimos y cómo los resolvimos

| Fecha | Problema | Solución |
|---|---|---|
| 07/10 | Dos personas reescribieron a la vez el buscador de rutas. | Se descartó una versión. Desde entonces se reparte quién toca qué. |
| 23/10 | Se subió la carpeta `.metadata` de Eclipse con datos del navegador interno. | Se borró del historial y se añadió al `.gitignore`. |
| 02/11 | Un `pull` desde una copia antigua dejó `index.html` con un conflicto sin resolver y rompió la web. | Se restauró `main` el mismo día. |
| Oct–Nov | Código copiado en `files/Java` y `files/backendAPI`, cada vez más distinto. | El 09/11 se quitó la versión de terminal (guardada en el tag `version-terminal`). |
| Oct–Nov | Cuota de descarga de Git LFS (1 GB al mes) y horarios que caducaban. | Desde el 30/11 la app descarga los horarios sola y se quitó Git LFS. |
| 03/12 | Un commit borró pruebas y comentarios y rompió un criterio de US-034. | Se recuperaron (`c1456a7`) y se acordó pasar las pruebas antes de cada `push`. |
| Todo el proyecto | Mensajes como «Cambios» o «c» que no dicen nada. | Empezar el mensaje por la historia o la tarea. |

---

## 5. Qué haríamos distinto

- **Una rama por historia y pull requests** para que otro miembro revise antes de juntar con `main`. Así la revisión queda escrita.
- **GitHub Actions** para pasar las pruebas automáticamente en cada `push` y no depender de acordarse.
- **Usar issues para todas las tareas** y cerrarlas desde el commit (`Closes #35`), para que el Kanban se actualice solo.
- **Proteger `main`** para que no se pueda reescribir su historial.
