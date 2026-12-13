# Uso de IA

**Autor:** Pit
**Fecha:** 12/12/2026

## Índice

- [1. Qué herramientas usamos y para qué](#1-qué-herramientas-usamos-y-para-qué)
- [2. El uso en números](#2-el-uso-en-números)
- [3. Cómo cambió el uso sprint a sprint](#3-cómo-cambió-el-uso-sprint-a-sprint)
- [4. Cómo controlamos lo que generaba la IA](#4-cómo-controlamos-lo-que-generaba-la-ia)
- [5. Qué nos aportó y qué problemas dio](#5-qué-nos-aportó-y-qué-problemas-dio)
- [6. Qué aprendimos](#6-qué-aprendimos)

---

## 1. Qué herramientas usamos y para qué

Usamos asistentes de IA durante todo el proyecto, tanto para el código como para la documentación. El equipo acordó que se podían usar, y en la memoria del Sprint 2 ya consta que US-004 se desarrolló con ayuda de un asistente (Claude).

| Herramienta | Quién la usó | Para qué |
|---|---|---|
| **Claude** (Anthropic), sobre todo el modelo Claude Opus 5.5 | Todo el equipo | Generar código a partir de los criterios de aceptación, escribir pruebas y redactar y ordenar páginas de la wiki. |
| **Gemini** (Google) y después **Jcode** | Sergio | Gemini era la que tenía al principio. Más adelante pasó a Jcode, que le ofrecía muchos más tokens para programar directamente sobre el repositorio. |

**Para qué la usamos:**

- **Programar:** implementar historias a partir de sus criterios de aceptación (por ejemplo, US-004 en el Sprint 2).
- **Pruebas:** escribir pruebas, sobre todo los casos límite.
- **Documentación:** redactar y ordenar páginas de la wiki, el diario y las actas.
- **Buscador avanzado:** entender errores de Eclipse o de Spring y resolver dudas sobre el formato GTFS.

Usamos la IA como herramienta de trabajo, no para que pensara por nosotros. Decidíamos qué queríamos, lo hablábamos con ella, le pedíamos que lo implementara y después probábamos la web o leíamos la wiki para corregir lo que no se ajustaba a nuestras expectativas.

## 2. El uso en números

Cuando la IA hace ella misma el commit, deja una firma en el mensaje (`Co-Authored-By: Claude`). Contando esas firmas en el historial (a 12/12/2026):

<img width="1489" height="240" alt="Commit con la firma Co-Authored-By de Claude" src="https://github.com/user-attachments/assets/6b0db310-f52b-44fc-bde0-2cecb6052cd1" />


*Ejemplo: el commit [`4c07462`](https://github.com/RENFE-IS-1/RENFE-IS-1/commit/4c07462) de US-013 lleva la firma de Claude en la última línea.*

| Repositorio | Commits | Con firma de IA |
|---|---:|---:|
| Código | 181 | **44** (24 %) |
| Wiki | 392 | **117** (30 %) |

**Por persona:**

| Miembro | Código (con firma / total) | Wiki (con firma / total) |
|---|---:|---:|
| Íñigo | 26 / 28 | 16 / 34 |
| Sergio | 17 / 56 | 99 / 218 |
| Rodrigo | 1 / 30 | 2 / 90 |
| Pit | 0 / 41 | 0 / 38 |
| Diego | 0 / 26 | 0 / 12 |

**Por sprint (solo código):**

| Sprint | Commits | Con firma de IA |
|---|---:|---:|
| 2 | 23 | 7 |
| 3 | 36 | 1 |
| 4 | 31 | 9 |
| 5 | 31 | 5 |
| 6 | 60 | 22 |

**Estas cifras son un mínimo.** La firma solo aparece cuando la herramienta hace el commit. Si alguien copiaba código de un chat y lo subía él mismo, no queda rastro. Un 0 en la tabla no quiere decir que esa persona no usara IA: **todos la usamos en mayor o menor medida**, aunque algunos lo hacían desde el chat, copiando y pegando el código a mano.

## 3. Cómo cambió el uso sprint a sprint

| Sprint | Qué pasó | Qué decidimos |
|---|---|---|
| 2 | Mucho código en muy pocos días, en parte generado con IA. Avanzamos rápido, pero no todo el equipo entendía el código y era difícil repartir el trabajo. | La [retrospectiva](sprint_2_retrospective) lo señala como problema, sin acción concreta todavía. |
| 3 | El problema pasa a la [gestión de riesgos](gestion_de_riesgos) como **R11 «Código que el equipo no entiende»** (generado con IA o escrito por otro sin explicarlo). | Quien sube código lo explica en el mensaje del commit o en la reunión, y la revisión cruzada lo comprueba. |
| 4 | La [retrospectiva](sprint_4_retrospective) dedica un apartado a la IA: fue útil para explorar soluciones y acelerar tareas, pero en algunos casos se usó de forma excesiva. | Todo código generado con IA debe ser **revisado, explicado por el equipo y cubierto por pruebas** antes de integrarse. |
| 5 | El acuerdo entra en el [planning](sprint_5_planning) y en la [Definition of Done](checklist_dod). Diego e Íñigo se encargan de revisar y documentar el código asistido por IA. | Nuevo punto de la DoD: «el código asistido por IA se ha revisado manualmente y está comentado para explicar su propósito, supuestos y casos límite». |
| 6 | El 03/12 se perdieron comentarios del código junto con unas pruebas. | Se recuperaron (TT-M.6) y la comprobación de cierre marca el punto como cumplido. |

Según el [resumen de retrospectivas](sprint_retrospectives), el problema «código de IA sin revisar» apareció en los Sprints 2 y 4 y mejoró con el acuerdo de revisión del Sprint 5. Por ejemplo, la revisión de US-017 añadió casos límite.

## 4. Cómo controlamos lo que generaba la IA

| Control | Desde | Cómo |
|---|---|---|
| **Revisión manual** | Sprint 5 | Otro miembro revisa el código antes de darlo por terminado (revisión cruzada), comprobando su propósito, supuestos y casos límite. |
| **Pruebas obligatorias** | Sprint 5 | Ningún código, generado o no, se da por terminado sin sus pruebas (ver [Código y pruebas](codigo_y_pruebas)). |
| **Comentarios en el código** | Sprint 5 | El código asistido por IA se comenta explicando qué hace y por qué, para que cualquiera del equipo lo entienda. |
| **Explicarlo al equipo** | Sprint 3 | Quien sube código lo explica en el commit o en la reunión (respuesta al riesgo R11). |
| **Comprobar con los datos reales** | Sprint 2 | Los resultados se contrastan con los horarios de Renfe y probando la web, no solo con lo que dice la herramienta. |
| **Decidir nosotros** | Todo el proyecto | Las decisiones (qué se hace, cómo debe funcionar, criterios de aceptación) las toma el equipo; la IA implementa lo que se le pide. |

No hubo ninguna norma explícita sobre qué información se podía compartir con la herramienta (contraseñas, datos personales…). Habría sido conveniente acordarla desde el principio.

## 5. Qué nos aportó y qué problemas dio

**Lo que nos aportó:**

- **Velocidad.** En seis sprints pasamos de una aplicación de terminal a una web con rutas, llegadas, mapa, tiempo real, cuentas, incidencias, análisis y precios.
- **Aprender tecnologías nuevas** para el equipo, como Spring Boot, JPA o el formato GTFS-RT.
- **Pruebas y casos límite.** Pensar y escribir casos límite cuesta menos con ayuda.
- **Documentación.** Una parte importante de la wiki se redactó y se ordenó con ayuda de IA.

**Los problemas que dio:**

- **Código que no todos entendían** (riesgo R11). Si una persona generaba mucho código de golpe, el resto no lo conocía y era difícil repartir el trabajo o corregirlo.
- **Uso desigual.** Todos la usamos, pero casi todos los commits con firma de IA son de dos personas (tabla del apartado 2).
- **Exceso en algunos momentos.** La retrospectiva del Sprint 4 reconoce que en algunos casos se usó de forma excesiva.
- **No sirve para todo.** Por ejemplo, no fue capaz de generar el plano SVG de Cercanías, así que tuvimos que hacerlo a mano.

## 6. Qué aprendimos

- **La IA ayuda, pero hay que entender y revisar lo que genera.** Es una de las lecciones que recoge [Equipo y funcionamiento Scrum](equipo_y_scrum).
- **Lo que funcionó fue la combinación**: IA para implementar, pruebas para comprobar, revisión de otro miembro y comparación con los datos reales.
- **Las normas tienen que llegar antes.** El problema se vio en el Sprint 2, pero las reglas de revisión no entraron en la DoD hasta el Sprint 5.
- **La IA no sustituye a decidir.** Funciona mejor cuando el equipo tiene claro qué quiere (criterios de aceptación bien escritos) y la usa para hacerlo, no para decidirlo.

**Reflexiones de los miembros:**

- **Sergio:** «He usado la IA como herramienta de trabajo, no para que pensara por mí» ([trabajo de cada miembro](trabajo_de_cada_miembro)).
- **Rodrigo:** Lo primero que he pensado al hacer la reflexión sobre la IA ha sido usar Claude. Al principio traté de hacer las cosas a mano, luego delegué en Claude las tareas más pesadas. El peligro es que la IA puede conllevar una pérdida de criterio propio, creatividad y que perdamos capacidad de pensar por nuestra cuenta. Nuestro resultado ha sido un trabajo (en mi opinión, bastante bueno) que habríamos sido totalmente incapaces de realizar en un cuatrimestre sin ayuda de la IA, tanto por falta de tiempo como de conocimientos. Pero el resultado también ha sido una aplicación que no entendemos totalmente y una documentación excesiva (según Scrum) que la mayoría ni siquiera hemos leído totalmente. Creo que la solución es en parte enseñar a usar correctamente la IA, para evitar depender de ella y aprovechar todo el potencial que ofrece. La IA tiene que ser una herramienta que facilite el desarrollo, no que haga todo por nosotros. Una herramienta que nos guíe, no que nos diga qué hacer. 
- **Pit (Pedro):** La IA multiplica la productividad y, a primera vista, eso solo parece una ventaja. Pero ese aumento trae consigo una pérdida de control sobre el proyecto: el código puede avanzar más rápido de lo que cada uno tarda en entender lo que han hecho los demás. Lo que mejor nos funcionó para recuperar ese control fue llevar un diario de trabajo más claro y ordenado y mejorar la comunicación dentro del equipo.
- **Íñigo:** He usado la IA como una gran ayuda: prácticamente no escribí código a mano (26 de mis 28 commits de código llevan su firma). Me sirvió sobre todo para aprender a hacer cosas que nunca había hecho, como montar el backend con Spring Boot y su API REST o conectar la aplicación a la API de tiempo real de Renfe (GTFS-RT). Pero hasta una buena herramienta hay que saber usarla. Es fácil dejarse llevar y acabar trabajando tú para la IA en lugar de ella para ti: implementas cosas que no tenías previstas, te vas por las ramas y pierdes de vista la tarea en la que estabas.
- **Diego:** He usado la IA para programar la práctica totalidad de mi código y de mis pruebas. No obstante, para mí ha sido una herramienta y no un sustituto: cada vez que creaba algo, lo revisaba a mano y lo probaba, pensando en posibles conflictos con partes anteriores del proyecto. Lo que he aprendido es que la IA te deja avanzar muy rápido, a veces demasiado. Lo único de lo que me arrepiento en parte es haberla usado para generar las pruebas unitarias, ya que te hace dudar sobre si verdaderamente crea un test sólido o uno que sale como correcto siempre. Por este motivo además de comprobar las pruebas, también hacía parte a mano.
