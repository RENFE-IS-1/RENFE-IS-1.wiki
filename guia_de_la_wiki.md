# Guía de la wiki: cómo funciona y qué hay que actualizar

**Autor:** Rodrigo Antequera Díaz
**Fecha:** 11/12/2026

Esta página explica cómo está organizada la wiki, qué hay que tocar cada vez que se cambia el código y qué hay que dejar al día al final de cada sprint. Al final hay buenas prácticas y consejos. Si entras nuevo al proyecto, empieza por aquí.

## Índice

- [1. Dónde está cada cosa](#1-dónde-está-cada-cosa)
- [2. Jerarquía de la wiki](#2-jerarquía-de-la-wiki)
- [3. Cómo funciona la wiki](#3-cómo-funciona-la-wiki)
- [4. Qué actualizar al cambiar el código](#4-qué-actualizar-al-cambiar-el-código)
- [5. Qué actualizar al final de cada sprint](#5-qué-actualizar-al-final-de-cada-sprint)
- [6. Servidor de Discord](#6-servidor-de-discord)
- [7. Buenas prácticas](#7-buenas-prácticas)
- [8. Consejos](#8-consejos)

---

## 1. Dónde está cada cosa

El proyecto vive en cuatro sitios. Cada uno tiene su función y no se deben mezclar.

| Sitio | Qué guarda | Enlace |
|---|---|---|
| **Repositorio de código** | El código de la app (`files/backendAPI`), las pruebas y el `README.md` | [RENFE-IS-1](https://github.com/RENFE-IS-1/RENFE-IS-1) |
| **Wiki** | Toda la documentación: historias, backlog, sprints, riesgos, diario y memoria | Esta wiki |
| **Kanban** | El estado de cada historia y tarea (Backlog, In progress, In review, Done). Es la **fuente oficial del estado** | [Kanban del proyecto](https://github.com/orgs/RENFE-IS-1/projects/1) |
| **Discord** | La comunicación del equipo y los avisos automáticos de commits | Ver [apartado 6](#6-servidor-de-discord) |

La wiki es un repositorio de Git aparte (`RENFE-IS-1.wiki`). Se puede editar desde la web de GitHub o clonarla, cambiar los `.md` en local y hacer `commit` y `push` como con el código.

---

## 2. Jerarquía de la wiki

Así está ordenada la barra lateral, de lo más general a lo más concreto:

```
Guía de la wiki  ← esta página
Home  (portada, índice y equipo)
│
├── Visión del producto
│   ├── Recursos             (resúmenes y guías de la asignatura)
│   ├── Fuentes de datos     (datos de Renfe y su licencia)
│   └── Product Goal         (objetivo del producto)
│
├── Requisitos
│   ├── Product Backlog      (lista ordenada de todo lo pendiente y sus tareas técnicas)
│   ├── Historias de usuario (épicas, historias y criterios de aceptación)
│   └── Mejoras y decisiones (propuestas aún sin decidir; se enlaza desde el backlog)
│
├── Diseño y seguimiento
│   ├── Diagrama de clases   (PDF)
│   ├── Memoria              (resumen de todo el proyecto por sprint)
│   ├── Diario               (cambios sacados de los commits)
│   ├── Gestión de riesgos   (plan RSGR y su versión)
│   └── Checklist de finalización (Definition of Done)
│
├── Pruebas del producto
│   ├── Sprint 4 - Tests
│   └── Revisión de accesibilidad
│
├── Sprints (una página de cada tipo por sprint)
│   ├── Sprint N Planning       (qué se va a hacer)
│   ├── Sprint N Backlog        (tareas concretas del sprint)
│   ├── Sprint N Review         (qué se entregó)
│   └── Sprint N Retrospective  (qué mejorar como equipo)
│
├── Actas de revisión internas y externas
│
└── Archivo  (páginas antiguas que se guardan como historial)
```

**Cómo se relacionan las páginas de requisitos:**

1. El **Product Goal** dice a dónde vamos.
2. Las **Historias de usuario** dicen qué quiere el usuario y cómo se comprueba (criterios de aceptación).
3. El **Product Backlog** las ordena por prioridad y las divide en tareas técnicas.
4. Cada **Sprint Backlog** coge una parte del Product Backlog para ese sprint.
5. El **Kanban** dice en qué estado está cada cosa. Si el Kanban y la wiki no coinciden, manda el Kanban y hay que corregir la wiki.

---

## 3. Cómo funciona la wiki

- **Cada página es un archivo `.md`.** El nombre del archivo es el enlace: `sprint_6_review.md` se enlaza como `[Sprint 6 Review](sprint_6_review)`, sin la extensión.
- **La barra lateral es `_Sidebar.md`.** Si creas una página nueva y no la añades aquí (y en el índice de `Home.md`), nadie la va a encontrar.
- **Los PDF y las imágenes** se suben a la wiki y se enlazan con `https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/<archivo>`.
- **Las páginas que ya no se usan no se borran**: se quitan del índice y se enlazan desde [Archivo](archivo).
- **Cada página importante lleva fecha** arriba y, si cambia de contenido, una versión o un registro de cambios (por ejemplo, [Gestión de riesgos](gestion_de_riesgos) o [Historias de usuario](historiasdeusuario)).
- **El diario solo se escribe a partir de commits.** No se apuntan reuniones ni acuerdos que no estén en el historial de Git.

---

## 4. Qué actualizar al cambiar el código

Cada vez que se sube un cambio al código, repasa esta lista. Lo marcado con ⭐ es obligatorio siempre; el resto, solo si el cambio le afecta.

| | Qué | Cuándo | Cómo |
|:-:|---|---|---|
| ⭐ | **Pruebas** | Siempre | Ejecuta `mvnw test` en `files/backendAPI` antes del `push`. Si añades una función, añade su prueba. |
| ⭐ | **Mensaje del commit** | Siempre | Empieza por la historia o tarea: `US-027 Indicar el título de transporte` o `T-011.2 ...`. Así el diario y el Kanban se pueden cruzar. |
| ⭐ | **Kanban** | Siempre | Mueve la tarjeta de la historia o tarea (In progress → In review → Done) en cuanto termines. |
| ⭐ | **Avisar por el grupo** | Siempre | El bot de Discord avisa del commit, pero cuenta tú en el canal qué has hecho, qué falta y si has roto o cambiado algo que afecte a otros. |
| | **README.md** | Si cambia cómo se instala, se arranca o se prueba la app, o hay una función nueva visible | Actualiza la sección que toque del `README.md` del repositorio de código. |
| | **Product Backlog** | Si terminas o creas una tarea técnica | Marca la tarea con ✅ o añade la nueva en [Product Backlog](product_backlog), en la historia que corresponda. |
| | **Historias de usuario** | Si cambia lo que hace una historia o sus criterios | Cambia el criterio en [Historias de usuario](historiasdeusuario) y apúntalo en su registro de cambios. No cambies criterios solo para que «pase» el código. |
| | **Sprint Backlog** | Si la tarea es del sprint actual | Actualiza su estado en el Sprint Backlog del sprint en curso. |
| | **Estado de las historias** | Si una historia cambia de columna en el Kanban | Ajusta su fila en [Estado de las historias](estado_historias). |
| | **Diagrama de clases** | Si creas, borras o cambias clases importantes | Regenera el diagrama y sube el PDF nuevo. |
| | **Riesgos** | Si el cambio reduce o crea un riesgo (datos, pruebas, seguridad...) | Anótalo en [Gestión de riesgos](gestion_de_riesgos). |
| | **Fuentes de datos** | Si cambias de dónde se sacan los datos de Renfe | Actualiza [Fuentes de datos](fuentes_de_datos). |

Antes de dar una historia por terminada, comprueba la [Checklist de finalización](checklist_dod).

---

## 5. Qué actualizar al final de cada sprint

Al cerrar un sprint hay que dejar la wiki y el Kanban coherentes entre sí. Orden recomendado:

1. **Kanban**: revisa que cada tarjeta esté en la columna real. Lo que no se acabó vuelve a Backlog o pasa al siguiente sprint.
2. **Estado de las historias**: actualiza el recuento (completadas, en curso, pendientes) a partir del Kanban.
3. **Sprint Backlog** del sprint: marca qué tareas se hicieron y cuáles no.
4. **Sprint Review** (`sprint_N_review.md`): qué se entregó, evidencias (pruebas, capturas, commits) y qué queda pendiente.
5. **Sprint Retrospective** (`sprint_N_retrospective.md`): qué ha ido bien, qué no y acciones concretas para el siguiente sprint. No debe ser una copia del planning.
6. **Product Backlog**: reordena por prioridad, quita lo terminado y añade lo nuevo.
7. **Historias de usuario**: aplica los cambios de criterios o historias nuevas que se hayan decidido (y márcalos como «Decidido» en [Mejoras y decisiones](mejoras_y_decisiones)).
8. **Gestión de riesgos**: revisa cada riesgo, cambia su nivel si hace falta y sube la versión.
9. **Diario**: añade las entradas del sprint a partir de `git log` del código y de la wiki.
10. **Memoria**: añade el bloque del sprint.
11. **README.md**: comprueba que sigue siendo verdad (instalación, arranque, funciones).
12. **Siguiente sprint**: crea `sprint_N+1_planning.md` y `sprint_N+1_backlog.md` y añádelos a `_Sidebar.md` y a `Home.md`.
13. **Avisar por el grupo** de que el cierre está hecho, con los enlaces a la review y la retrospectiva.

---

## 6. Servidor de Discord

El equipo se comunica en un **servidor de Discord** con un canal para cada tema. Usa el canal que toque, así luego es fácil encontrar las conversaciones.

<img src="./capturas/discord_canales.png" alt="Canales del servidor de Discord" width="240" align="right">

| Canal | Para qué se usa |
|---|---|
| `#general` | Conversación general del equipo. |
| `#bienvenida-y-normas` | Normas del servidor. |
| `#anuncios` | Avisos importantes: entregas, reuniones, cambios de plan. |
| `#consejos-top` | Consejos y trucos útiles para el proyecto. |
| `#historias-de-usuario` | Dudas y cambios sobre las historias de usuario. |
| `#backlog` | Prioridades y orden del Product Backlog. |
| `#recursos` | Enlaces, apuntes y documentación. |
| `#github-newsletter` | Avisos automáticos del bot de GitHub. Solo lectura. |
| `#ideas` | Propuestas de mejoras o funciones nuevas. |
| `#sprint-planning` | Preparar el planning de cada sprint. |
| `#daily-scrum` | Lo que hizo cada uno, lo que va a hacer y qué le bloquea. |
| `#review` | Preparar la Sprint Review y recoger lo que se enseña. |
| `#errores-y-correcciones` | Fallos encontrados en la app y cómo se arreglan. |

<br clear="right">

### El bot de GitHub

En `#github-newsletter` hay un **bot de GitHub que avisa automáticamente** de cada commit que se sube al repositorio y de las issues que se abren o cierran. Así todos sabemos qué ha cambiado sin tener que entrar en GitHub. En ese canal no se escribe: solo está el bot.

![Avisos del bot de GitHub en Discord](./capturas/discord_bot_github.png)

Cómo aprovecharlo:

- El aviso del bot **no sustituye** a avisar tú: si el cambio afecta a otros (cambia una clase que usan, rompe algo, cambia datos), escríbelo en el canal que toque.
- El bot enseña el principio del mensaje del commit. Si no se entiende, el commit está mal explicado: por eso el mensaje debe empezar por la historia o la tarea.
- Si el bot avisa de un commit que no sabes qué hace, pregunta en ese momento; luego cuesta más saberlo.
- Las decisiones que se tomen en Discord **hay que pasarlas a la wiki** (historias, decisiones, riesgos...). Lo que solo está en Discord no cuenta como documentación del proyecto.

---

## 7. Buenas prácticas

- **Haz `pull` antes de empezar** a trabajar, tanto en el código como en la wiki, para no pisar el trabajo de otros.
- **Commits pequeños y con nombre**: un commit por cambio lógico, con la historia o tarea en el mensaje.
- **No subas nada que no compile** ni con pruebas en rojo. Ejecuta las pruebas antes de cada `push`.
- **Las pruebas no deben depender de internet** ni de servicios de Renfe; usa datos de prueba.
- **Revisa el código generado con IA** antes de subirlo y coméntalo explicando qué hace (lo pide la [Checklist de finalización](checklist_dod)).
- **No subas contraseñas ni claves** al repositorio.
- **Una sola fuente para cada dato**: el estado está en el Kanban, los requisitos en Historias de usuario, el orden en el Product Backlog. Las demás páginas enlazan, no copian.
- **Pon fecha** a cada página que actualices y anota el cambio en su registro si lo tiene.
- **Enlaza siempre** las páginas nuevas desde `_Sidebar.md` y `Home.md`.
- **No borres páginas**: muévelas a [Archivo](archivo).
- **Apunta las horas** que dedicas a cada historia; sin horas no se pueden comparar las estimaciones.

---

## 8. Consejos

- Si no sabes qué página tocar, busca la historia (por ejemplo `US-011`) con el buscador de la wiki: verás todas las páginas que la nombran.
- Para editar varias páginas a la vez es más cómodo clonar la wiki (`git clone https://github.com/RENFE-IS-1/RENFE-IS-1.wiki.git`) y editar en local con vista previa de Markdown.
- Antes de hacer `push` en la wiki, revisa la vista previa: las tablas y los enlaces rotos se ven enseguida.
- Si una historia es demasiado grande para un sprint, divídela antes de empezar en vez de dejarla a medias.
- Cuando no estés seguro de si algo está terminado, déjalo en «In review» y pide a otro miembro que lo revise.
- Al final del sprint, reparte el cierre (review, retrospectiva, diario, riesgos) entre varias personas: entre todos se hace en poco tiempo.
