# Equipo y funcionamiento Scrum

**Autor:** Rodrigo Antequera Díaz
**Fecha:** 11/12/2026

## Índice

- [1. Equipo y roles](#1-equipo-y-roles)
- [2. Cómo hemos aplicado Scrum](#2-cómo-hemos-aplicado-scrum)
- [3. Los sprints](#3-los-sprints)
- [4. Cómo fuimos incorporando prácticas](#4-cómo-fuimos-incorporando-prácticas)
- [5. Lo que teníamos que mejorar y cuánto hemos mejorado](#5-lo-que-teníamos-que-mejorar-y-cuánto-hemos-mejorado)
- [6. Qué aprendimos](#6-qué-aprendimos)

---

## 1. Equipo y roles

| Integrante | Rol Scrum | GitHub |
|---|---|---|
| Sergio Vázquez Fernández | Product Owner y Developer | [@SergioVzFz](https://github.com/SergioVzFz) |
| Rodrigo Antequera Díaz | Scrum Master y Developer | [@rodanteq](https://github.com/rodanteq) |
| Pedro Vicente Polo (en Git aparece como «Pit») | Developer | [@pedrovipo2007-design](https://github.com/pedrovipo2007-design) |
| Íñigo Cueto Hernández | Developer | [@icuetoh](https://github.com/icuetoh) |
| Diego Bañares Díez | Developer | [@Guito-b](https://github.com/Guito-b) |

> **Nota:** «Pit» es Pedro Vicente Polo. Es el nombre con el que aparece en los commits de Git (`Pit` y `Pit-patatas`); en la wiki y en esta memoria lo llamamos Pedro.

**Qué hace cada rol en nuestro equipo:**

- **Product Owner:** decide qué se hace primero. Mantiene el [Product Backlog](product_backlog) ordenado, las [Historias de usuario](historiasdeusuario) y su prioridad.
- **Scrum Master:** cuida que se siga el proceso: que haya planning, review y retrospectiva, que la wiki y el Kanban estén al día y que se quiten los bloqueos.
- **Developers:** todos programamos. Cada uno elige tareas del sprint, las prueba y las documenta.

Como somos cinco y todos programamos, los roles de Product Owner y Scrum Master no son a tiempo completo: se suman al trabajo de desarrollo.

El profesor no forma parte del equipo Scrum: hace de cliente. Revisa el producto en cada review, y sus recomendaciones las recoge el Product Owner en el backlog (por ejemplo, US-027 entró por su recomendación en la review del Sprint 3).

El reparto concreto cambió en cada sprint. Por ejemplo, en el [Sprint 5](sprint_5_planning) Sergio llevó Kanban, documentación y riesgos; Diego e Íñigo, desarrollo con pruebas y la revisión a otro grupo; Pedro y Rodrigo, el alcance en el Kanban y la otra revisión cruzada.

---

## 2. Cómo hemos aplicado Scrum

| Elemento de Scrum | Cómo lo hacemos |
|---|---|
| **Sprint** | 6 sprints de unas dos semanas, del 17/09/2026 al 15/12/2026. |
| **Sprint Planning** | Al empezar cada sprint se elige el objetivo y las historias. Queda en `sprint_N_planning.md`. |
| **Sprint Backlog** | Las tareas concretas del sprint, en `sprint_N_backlog.md` y en el Kanban. |
| **Daily Scrum** | Reuniones cortas desde el Sprint 4 (la primera registrada, el 04/11) y comunicación diaria por Discord. |
| **Sprint Review** | Al final de cada sprint se enseña lo hecho. Queda en `sprint_N_review.md`; las presentaciones están en [Archivo](archivo). |
| **Retrospectiva** | Qué fue bien, qué no y qué cambiar. Queda en `sprint_N_retrospective.md`. |
| **Product Backlog** | Lista ordenada por prioridad MoSCoW, dividida en tareas técnicas. |
| **Definition of Done** | La [Checklist de finalización](checklist_dod). |
| **Estimación** | Tallas de camiseta (S, M, L, XL). En los Sprints 3 y 4 se usaron puntos Fibonacci, que se conservan como historia. |

---

## 3. Los sprints

| Sprint | Fechas | Objetivo | Resultado |
|---|---|---|---|
| [1](sprint_1_planning) | 17/09 – 02/10 | Elegir el proyecto, primer backlog y repositorio | Propuesta y primeras historias. Sin funciones todavía. |
| [2](sprint_2_planning) | 02/10 – 16/10 | Leer los datos de Cercanías y mostrarlos por terminal | Superado: rutas y llegadas con trenes reales en terminal. |
| [3](sprint_3_planning) | 20/10 – 03/11 | Pasar de la terminal a una web | Cumplido: API REST con Spring Boot y primera web. |
| [4](sprint_4_planning) | 03/11 – 17/11 | Mapa, datos oficiales de Renfe y cuentas de viajero | Parcial: se retiró US-024 por ser demasiado grande. |
| [5](sprint_5_planning) | 17/11 – 01/12 | Cuentas, incidencias y análisis | Parcial: incidencias de punta a punta y horarios automáticos. |
| [6](sprint_6_planning) | 01/12 – 15/12 | Cerrar el proyecto con el estado real verificado | Ver la [Sprint 6 Review](sprint_6_review). |

---

## 4. Cómo fuimos incorporando prácticas

No empezamos sabiendo Scrum: fuimos añadiendo prácticas cuando una retrospectiva mostraba un problema.

| Sprint | Problema detectado | Práctica que incorporamos |
|---|---|---|
| **1** | Plan sin responsables ni forma de comprobar el resultado. | Primer Product Backlog e historias de usuario (v0.2). |
| **2** | Se trabajó fuera del sprint, en pocos días y con trabajo duplicado. Sin pruebas por problemas con Eclipse. | README con instalación. Se compara el resultado con los datos reales de Renfe. |
| **3** | Commits sin explicar, conflictos al trabajar todos en `main`, datos sensibles subidos. | Documentación a la **wiki** con **[diario](diario_de_trabajo)** de trabajo. **Pruebas JUnit** (41). Prioridad y talla de todas las historias. **Plan de riesgos** (RSGR). Git LFS para los horarios y `.gitignore` revisado. |
| **4** | Sprint con demasiado trabajo y dependencias mal vistas. | **Kanban** en GitHub Projects. **Daily Scrum**. **Definition of Done** ampliada. Pruebas sin Internet (respuestas simuladas). Revisar el código hecho con IA. |
| **5** | Alcance del sprint sin registrar y riesgos poco revisados. | [Checklist de finalización](checklist_dod) como página propia. **Revisiones cruzadas** con otros grupos ([actas](Acta_RTF_Grupo_Apuestas)). Riesgos revisados en las reuniones (v1.2). Horarios descargados de forma automática (adiós a Git LFS). |
| **6** | Criterios ambiguos y Kanban distinto del código. | Historias v1.4 con **criterios comprobables**. Product Backlog dividido en **tareas técnicas** (T-, TT-). Página de [Mejoras y decisiones](mejoras_y_decisiones). Comparación **estimado frente a real**. [Guía de la wiki](guia_de_la_wiki). |

Además, el equipo se coordina en un **servidor de Discord** con un canal para cada evento de Scrum (`#sprint-planning`, `#daily-scrum`, `#review`), otros para el backlog, las historias y los errores, y un bot que avisa de cada commit e issue. Los canales están explicados en la [Guía de la wiki](guia_de_la_wiki#6-servidor-de-discord). El grupo Apuestas destacó en su acta nuestra buena comunicación por Discord.

---

## 5. Lo que teníamos que mejorar y cuánto hemos mejorado

Tres cosas nos costaron al principio: **la comunicación**, **dejar las cosas para el último momento** y **cómo nos repartíamos el trabajo**. Las tres han mejorado mucho a lo largo del proyecto, y se nota en el historial de Git y en las retrospectivas.

| Qué | Al principio | Ahora |
|---|---|---|
| **Comunicación** | En los Sprints 2 y 3 dos personas reescribieron a la vez el buscador de rutas, varios tocaban los mismos archivos sin avisar y un `pull` desde una copia antigua rompió la web. | Desde el Sprint 4 hay Daily Scrum y un canal de Discord para cada cosa, con un bot que avisa de cada commit. La [retrospectiva del Sprint 4](sprint_4_retrospective) ya dice que la comunicación «mejoró considerablemente», y el grupo Apuestas lo destacó en su acta. Desde entonces los choques han sido puntuales y se han resuelto rápido. |
| **Dejar las cosas para el final** | En el Sprint 2 todos los commits son de solo **3 días** (6, 7 y 9 de octubre) y del 10 al 17 no hubo ninguno. En el Sprint 3, casi todo se hizo en dos tandas. | Los Sprints 3, 4 y 5 tienen commits en **8 o 9 días** distintos cada uno. En el Sprint 6 hubo trabajo en **6 de los primeros 8 días**, repartido en commits pequeños. |
| **Reparto del trabajo** | Scrum dice que el equipo se organiza solo, pero al principio no había reparto (Sprints 1 y 2: nadie sabía quién hacía qué) y en el Sprint 2 eso provocó trabajo duplicado. Por eso, en los Sprints 3 a 5 asignamos tareas por persona o por área desde el planning. No fue un fallo al aplicar Scrum, sino una **medida temporal de gestión del riesgo** [R03](gestion_de_riesgos#33-r03--reparto-desigual-y-dependencia-de-personas-clave-h) (reparto desigual del trabajo), pensada para quitarse cuando el equipo supiera coordinarse. | Se quitó como estaba previsto: en el [Sprint 6](sprint_6_planning) ya no se asignan tareas en el planning; el equipo **se autoorganiza** y cada uno coge tareas del Kanban según avanza el sprint. |

Todavía hay margen: el trabajo sigue sin estar repartido por igual (riesgo R03) y hay semanas con menos actividad por las entregas de otras asignaturas (riesgo R08). Pero la diferencia entre el Sprint 2 y el Sprint 6 es muy grande.

---

## 6. Qué aprendimos

- **Planificar menos y terminar más.** Una historia con muchas dependencias hay que dividirla antes de empezar.
- **El Kanban tiene que reflejar la realidad.** Si no se actualiza al terminar cada tarea, deja de servir.
- **Las pruebas van con el código, no después.**
- **La IA ayuda, pero hay que entender y revisar lo que genera.**
- **Trabajar todos sobre `main` sin coordinarse da problemas.** Ver [Uso de GitHub](uso_de_github).
- **Apuntar las horas.** Sin ellas no se pueden comparar las estimaciones con lo real.

Más detalle en las retrospectivas de cada sprint y en la [Memoria](memoria).
