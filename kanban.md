# Kanban

**Autor:** Sergio Vázquez Fernández
**Fecha:** 12/12/2026

El [Kanban del proyecto](https://github.com/orgs/RENFE-IS-1/projects/1) es un tablero de GitHub Projects con una tarjeta por cada historia de usuario y por cada acción pendiente de las actas. Es la fuente oficial del estado de las historias: si el Kanban y la wiki no coinciden, manda el Kanban y se corrige la wiki ([Guía de la wiki](guia_de_la_wiki)).

## Índice

- [1. Cómo está organizado](#1-cómo-está-organizado)
- [2. Los puntos Fibonacci y el peso de cada columna](#2-los-puntos-fibonacci-y-el-peso-de-cada-columna)
- [3. Cómo ha cambiado su uso](#3-cómo-ha-cambiado-su-uso)
- [4. Estado al cierre](#4-estado-al-cierre)
- [5. Lo que mejoraríamos](#5-lo-que-mejoraríamos)

## 1. Cómo está organizado

**Columnas.** Cada tarjeta avanza por cinco columnas. En la wiki se usan los nombres en español ([Estado de las historias](estado_historias)):

| Columna | Estado en la wiki | Qué quiere decir |
|---|---|---|
| Backlog | Pendiente | Todavía no se ha empezado. |
| Ready | Planificada | Planificada para el sprint, todavía sin empezar. Al cierre está vacía porque no queda ningún sprint por planificar. |
| In progress | En curso | Alguien está trabajando en ella. |
| In review | En revisión | Hecha; falta que otro miembro la revise con sus criterios. |
| Done | Completada | Cumple sus criterios y la [Checklist de finalización](checklist_dod). |

**Tarjetas.** Cada tarjeta es una issue del repositorio con el identificador delante del título, por ejemplo `[US-034] Consultar el precio de un billete`. Así se cruza con los commits, que también empiezan por la historia. Las acciones del acta del grupo Taller tienen sus propias tarjetas, con `[ACTA TALLER]` delante.

**Campos de cada tarjeta.**

| Campo | Qué guarda | Ejemplo |
|---|---|---|
| Status | La columna | Done |
| Size | La talla de camiseta de la historia | S |
| Estimate | Los puntos Fibonacci de esa talla | 3 |
| Prioridad backlog | La prioridad MoSCoW | Should |
| Sprint / origen | El sprint en que se empezó a trabajar en la historia, o «Product Backlog (sin empezar)» | Sprint 6 |

**Límites de trabajo en curso.** Como pide Kanban, las columnas de trabajo abierto tienen un máximo de tarjetas a la vez: 3 en In progress y 5 en In review. La cabecera lo enseña como «0 / 3» y «0 / 5».

**Lo que no hemos usado.** GitHub Projects tiene más funciones que no hemos usado: asignar cada tarjeta a una persona (Assignees), los hitos (Milestones), las iteraciones con fechas, las etiquetas y la vista de calendario (Roadmap). Quién cogía cada tarjeta no se marcaba en el tablero: en los Sprints 3 a 5 lo fijaba el planning, como medida temporal contra el riesgo R03 ([Equipo y funcionamiento Scrum](equipo_y_scrum)), y en el Sprint 6 cada uno se asignaba lo pendiente, como pide Scrum, y lo decía en las reuniones.

![Tablero Kanban con las columnas y la suma de puntos de cada una](./capturas/kanban_tablero.png)

![Tarjeta de US-033 abierta, con su columna, talla, puntos, sprint y prioridad](./capturas/kanban_tarjeta.png)

## 2. Los puntos Fibonacci y el peso de cada columna

Desde el Sprint 5 las historias se estiman con tallas de camiseta (S, M, L y XL), como pidió el acta del grupo Taller. Aun así, cada tarjeta guarda en el campo Estimate los puntos Fibonacci de su talla: S = 3, M = 5, L = 8 y XL = 13 ([Historias de usuario](historias_de_usuario)).

Como los puntos se pueden sumar, GitHub enseña en la cabecera de cada columna cuánto pesan las historias que hay en ella. Así se ve de un vistazo el trabajo que queda y el terminado, no solo cuántas tarjetas hay, y se puede comparar con lo que el equipo es capaz de hacer en un sprint. Es lo mismo que se usó para repartir el trabajo a partes iguales entre los cinco: las historias se combinan hasta sumar el mismo número de puntos.

## 3. Cómo ha cambiado su uso

**Creación (Sprint 3).** El tablero se creó el 24/10 con la plantilla de planificación de equipos de GitHub. Su primera tarjeta fue la issue «Hacer front-end», abierta el 18/10.

**Primer uso (Sprint 4).** El Kanban se empezó a usar en el Sprint 4, junto con las reuniones diarias, como respuesta a la [retrospectiva 3](sprint_3_retrospective): faltaba coordinación al trabajar todos sobre `main`. La coordinación mejoró, y la retrospectiva 4 acordó mantener el tablero al día.

**Sprint 5.** El planning proponía un corte de historias y encargaba confirmarlo en el Kanban. El tablero recogía las tareas, pero no qué historias entraban en el sprint, así que la [retrospectiva 5](sprint_5_retrospective) no pudo comparar lo comprometido con lo terminado.

**Tras las actas (Sprint 6).** Las revisiones de los otros grupos pidieron completar y actualizar el Kanban (grupo Apuestas) y enlazarlo de forma visible desde la wiki (grupo Taller). A partir de ahí se usó como pedían:

- Cada historia pasó a ser una issue del repositorio (del 02/12 al 08/12), con su talla, sus puntos, su prioridad y su origen.
- Las acciones del acta del grupo Taller tienen su tarjeta y se cerraron una a una.
- El 04/12 se comparó cada tarjeta con el código ([Estado de las historias](estado_historias)). Las diferencias se decidieron en el equipo ([Mejoras y decisiones](mejoras_y_decisiones), D-11 y D-13): tallas iguales que en la wiki, historias movidas a la columna real, la tarjeta repetida de US-030 quitada y US-012 retirada al fusionarse con US-023 y US-024.
- El enlace al Kanban está en la portada de la wiki.

## 4. Estado al cierre

| Columna | Tarjetas | Puntos |
|---|:-:|:-:|
| Backlog | 6 | 52 |
| Done | 36 | 192 |

Las 6 tarjetas de Backlog son las historias sin empezar: US-005, US-006, US-007, US-009, US-018 y US-028 ([Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro)). En Done están el resto de historias, las acciones del acta del grupo Taller, la tarjeta «Hacer front-end» y la tarjeta «Redactar la memoria final».

## 5. Lo que mejoraríamos

- **Usarlo desde el primer sprint** y registrar en él el corte de cada sprint, para poder comparar lo comprometido con lo terminado.
- **Mover la tarjeta al terminar cada tarea**, no al revisar el estado al final del sprint ([Equipo y funcionamiento Scrum](equipo_y_scrum): «El Kanban tiene que reflejar la realidad»).
- **Cerrar las issues desde el commit** (`Closes #35`), para que el tablero se actualice solo ([Uso de GitHub](uso_de_github)).
- **Etiquetas de tipo** iguales a las marcas de la wiki, para distinguir historias de elementos técnicos.
