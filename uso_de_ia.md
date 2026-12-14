# Uso de IA

**Autor:** Pedro Vicente Polo
**Fecha:** 13/12/2026

## Índice

- [1. Herramientas utilizadas](#1-herramientas-utilizadas)
- [2. Modo de empleo](#2-modo-de-empleo)
- [3. Partes del código generadas con IA](#3-partes-del-código-generadas-con-ia)
- [4. Diseño y refinamiento de los prompts](#4-diseño-y-refinamiento-de-los-prompts)
- [5. Diálogos con la IA: el plano de Cercanías](#5-diálogos-con-la-ia-el-plano-de-cercanías)
- [6. Cómo cambió el uso sprint a sprint](#6-cómo-cambió-el-uso-sprint-a-sprint)
- [7. Cómo controlamos lo que generaba la IA](#7-cómo-controlamos-lo-que-generaba-la-ia)
- [8. Qué nos aportó y qué problemas dio](#8-qué-nos-aportó-y-qué-problemas-dio)
- [9. Qué aprendimos](#9-qué-aprendimos)

---

## 1. Herramientas utilizadas

Usamos IA generativa durante todo el proyecto, tanto para el código como para la gestión. El equipo acordó que se podía usar, y ya en la memoria del Sprint 2 consta que US-004 se desarrolló con ayuda de Claude.

| Herramienta | Quién la usó | Cómo la usamos |
|---|---|---|
| **Claude** (Anthropic), sobre todo el modelo Claude Opus 5.5 | Todo el equipo | De dos formas: como **chat**, copiando el resultado a mano, y como **agente con acceso al repositorio**, que lee los archivos, ejecuta comandos y pruebas, y deja los cambios listos en un commit (o en un paquete `cambios.bundle` que aplicábamos con `git pull`). |
| **Gemini** (Google) y después **Jcode** | Sergio | Gemini era la que tenía al principio. Más adelante pasó a Jcode, que le ofrecía muchos más tokens para programar directamente sobre el repositorio. |

## 2. Modo de empleo

### 2.1. En el código

Nuestro método para implementar una historia con IA tenía siempre las mismas fases:

1. **Pedir un esqueleto.** Le dábamos la historia con sus criterios de aceptación y le pedíamos primero un esqueleto de cómo iba a abordarla: qué clases, métodos, endpoints y pruebas harían falta, sin escribir todavía el código completo.
2. **Generar por partes.** Con el esqueleto aprobado, le íbamos pidiendo los métodos y clases necesarios, uno a uno o por bloques pequeños.
3. **Comprobar.** Después de cada paso comprobábamos que el resultado era el que queríamos: pasábamos las pruebas, abríamos la web y lo contrastábamos con los datos reales de Renfe.
4. **Pedir cambios.** Si algo no se ajustaba, no lo arreglábamos a mano: le explicábamos qué estaba mal y le pedíamos que lo cambiara, hasta que quedaba como queríamos (ver el [ejemplo del plano](#4-diseño-y-refinamiento-de-los-prompts)).
5. **Revisar e integrar.** Otro integrante del equipo revisaba el código antes de darlo por terminado (ver [cómo lo controlamos](#7-cómo-controlamos-lo-que-generaba-la-ia)).

Además, la usamos como **buscador avanzado**: para entender errores de Eclipse o de Spring, resolver dudas sobre el formato GTFS y, a grandes rasgos, entender cómo funcionaba el código que había escrito otro compañero.

Usamos la IA como herramienta de trabajo, no para que pensara por nosotros. Decidíamos qué queríamos, lo hablábamos con ella, le pedíamos que lo implementara y después probábamos la web o leíamos la wiki para corregir lo que no se ajustaba a nuestras expectativas.

### 2.2. En la gestión del proyecto

En la gestión, la IA nos ayudó sobre todo con tres tipos de tareas:

- **Reescribir las historias de usuario.** Por ejemplo, en la versión 1.4: criterios de aceptación sin ambigüedad, comprobación INVEST y razón de la prioridad y la talla de cada historia.
- **Reorganizar archivos.** Ordenar el repositorio y la wiki: mover documentos del repositorio de código a la wiki, ordenar el `.gitignore`, rehacer la navegación y dividir la memoria en páginas.
- **Tareas «de becario».** Tareas poco complejas pero tediosas y repetitivas: actualizar el [diario](diario_de_trabajo) a partir de los commits, hacer recuentos, revisar enlaces, pasar actas a la wiki o unificar el formato de las páginas.

Las decisiones de gestión (qué historias entraban, sus prioridades, el reparto del trabajo) las tomamos siempre nosotros.

### 2.3. Cuánto se usó

Cuando la IA hace ella misma el commit, deja una firma en el mensaje (`Co-Authored-By: Claude`). Contando esas firmas en el historial hasta el 14/12/2026 (el código no cambia desde el 08/12, fin del desarrollo), con el mismo criterio que [Uso de GitHub](uso_de_github) y el [diario](diario_de_trabajo#recuento-de-commits-y-líneas) (commits de fusión incluidos):

<img width="1489" height="240" alt="Commit con la firma Co-Authored-By de Claude" src="https://github.com/user-attachments/assets/6b0db310-f52b-44fc-bde0-2cecb6052cd1" />


*Ejemplo: el commit [`4c07462`](https://github.com/RENFE-IS-1/RENFE-IS-1/commit/4c07462) de US-013 lleva la firma de Claude en la última línea.*

| Repositorio | Commits | Con firma de IA |
|---|---:|---:|
| Código | 181 | **44** (24 %) |
| Wiki | 447 | **137** (31 %) |

**Por persona:**

| Miembro | Código (con firma / total) | Wiki (con firma / total) |
|---|---:|---:|
| Íñigo | 26 / 28 | 27 / 48 |
| Sergio | 17 / 56 | 108 / 227 |
| Rodrigo | 1 / 30 | 2 / 97 |
| Pedro | 0 / 41 | 0 / 55 |
| Diego | 0 / 26 | 0 / 20 |

**Por sprint (solo código):**

| Sprint | Commits | Con firma de IA |
|---|---:|---:|
| 2 | 23 | 7 |
| 3 | 36 | 1 |
| 4 | 31 | 9 |
| 5 | 31 | 5 |
| 6 | 60 | 22 |

*Cada commit cuenta en el sprint que estaba en marcha ese día; el día de la review, en el sprint que empieza (como en [Uso de GitHub](uso_de_github)).*

**Después del desarrollo**, mientras redactábamos esta memoria, el uso de la IA en la wiki creció mucho: del 09/12 al 14/12 se añadieron 148 commits a la wiki, 91 de ellos con firma de IA (61 %).

**Estas cifras son un mínimo.** La firma solo aparece cuando la herramienta hace el commit. Si alguien copiaba código de un chat y lo subía él mismo, no queda rastro. Un 0 en la tabla no quiere decir que esa persona no usara IA: **todos la usamos en mayor o menor medida**, aunque algunos lo hacían desde el chat, copiando y pegando el código a mano.

## 3. Partes del código generadas con IA

**La IA generó la mayor parte del código del proyecto, siempre con la revisión de otros integrantes del grupo.** Las partes que llevan la firma de Claude en el historial son estas:

| Parte de la aplicación | Historias | Quién la generó con IA | Sprint |
|---|---|---|---|
| Calendario de servicios y próximas llegadas | US-004 | Íñigo | 2 |
| Buscador de rutas con alternativas y trenes reales | US-002, US-011 | Íñigo | 2 |
| Backend Spring Boot con API REST y Swagger UI | — | Íñigo | 3 |
| Plano de Cercanías: SVG, ramales, zonas en anillos, zoom, filtros y trenes en el mapa | US-023, US-024 | Íñigo, con Sergio en el diseño | 4 a 6 |
| Tiempo real: actualización periódica y retraso de cada tren por parada | US-003 | Íñigo | 4 |
| Revisión de las cuentas y de las incidencias, con casos límite | US-013, US-017 | Íñigo | 5 |
| Precio del billete por zonas y cobertura del título de transporte | US-034, US-027 | Íñigo y Sergio | 6 |
| Orden de las rutas, buscador común, aviso de cambio de horarios, indicador «En vivo» y origen de los datos | US-011, US-020, US-029, US-032, US-003 | Sergio | 6 |
| Mantenimiento: pruebas con base de datos en memoria, clases sin uso, comentarios y pruebas recuperados | TT-M, US-013, US-014, US-015 | Sergio | 6 |
| README del repositorio | — | Rodrigo | 6 |

A esto se suma el código generado desde el chat, que no deja firma: **Diego** generó con IA la práctica totalidad de su código y de sus pruebas (cuentas, favoritas, rutas guardadas, título de transporte, comparación de periodos), y **Pedro**, la mayor parte del suyo (incidencias, líneas frecuentes, pantallas del analista, detalle de estaciones y tramos).

**Lo que no dejamos a la IA:**

- **Las decisiones:** qué se hacía, cómo debía funcionar y los criterios de aceptación.
- **Las primeras pruebas:** Pedro escribió a mano las primeras pruebas JUnit que se quedaron en el proyecto, para entender bien cómo funcionaban antes de apoyarse en la herramienta.
- **La revisión:** todo el código generado lo revisaba otro integrante, y la propia revisión encontraba casos límite que la IA no había tenido en cuenta.

## 4. Diseño y refinamiento de los prompts

Los prompts no salían bien a la primera. Con el tiempo aprendimos a escribirlos mejor, siguiendo unas pautas:

| Pauta | Ejemplo real (nuestro prompt) |
|---|---|
| **Dar contexto y limitar el alcance** | «mira en el repositorio el svg […] haz un svg pero del mapa actual […] por ahora solo créalo para que revise si está bien antes de incorporarlo» |
| **Pedir cambios concretos y medibles** | «haz las líneas más gorditas, y un poco más compacto, que se parezca más al original» |
| **Proteger lo que ya funciona** | «implementalo sin cambiar el funcionamiento del mapa de que cuando clicamos en la línea se muestra la línea entera» |
| **Dar una referencia** | Una imagen del plano oficial de Renfe con «puedes hacer el mapa algo más parecido al de renfe real? algo así, con la misma tipología y símbolos» |
| **Corregir con conocimiento del dominio** | «civis no empieza en guadalajara?» y «las zonas tarifarias están mal hechas […] Asegúrate de que las zonas que pones se corresponden con las zonas reales» |

### Un prompt modelo

Este es un prompt real que usamos (Rodrigo, 29/11/2026) para que la IA nos explicara el proyecto completo antes de trabajar sobre él. Sigue la estructura que acabamos usando en casi todos: contexto, tareas divididas y reglas.

```text
Soy estudiante y este es el proyecto de una asignatura de Ingeniería del Software I: un planificador de rutas para Cercanías Madrid hecho con Spring Boot y desarrollado con Scrum. No lo conozco, así que explícamelo como si partiera de cero: lenguaje sencillo, intuitivo y poco técnico, pero sin saltarte detalles importantes. Si usas un término técnico, explícalo con una frase o una analogía.

Dónde está todo:
- Código: C:\Users\radze\Desktop\Workspace\RENFE-IS-1 (backend en files/backendAPI)
- Documentación (wiki): C:\Users\radze\Desktop\Workspace\RENFE-IS-1.wiki (historias de usuario, product backlog, product goal, sprints, riesgos, diario)

Divide el trabajo en estos 6 temas. Trata cada uno en su propio hilo y no mezcles contenido entre ellos:

1. Visión general y división del trabajo: qué hace la app, el product goal y cómo se reparten las historias de usuario por épicas, con su prioridad, tamaño y responsable si consta.
2. Librerías y herramientas: cada librería, framework y herramienta que interviene (build, base de datos, testing, control de versiones, etc.), para qué sirve y dónde se usa.
3. Jerarquía de archivos y clases: estructura de carpetas y un diagrama UML de las clases principales y sus relaciones, con una explicación de cada paquete.
4. Errores y fallos: revisa el código, arranca la app, prueba los endpoints y contrasta lo implementado con los criterios de aceptación de la wiki. Para cada problema indica dónde está, cómo lo has comprobado (leído en el código, ejecutado o deducido de la wiki), su gravedad y una posible solución. No inventes fallos: separa lo confirmado de lo sospechoso.
5. Historias que faltan en la documentación: qué historias de usuario no descritas harían falta para cumplir el product goal, y por qué.
6. Estado de las historias: qué historias están completadas, cuáles parciales y cuáles pendientes, contrastando la wiki con el código real. Preséntalo en una tabla.

Reglas:
- Hazlo de uno en uno, en el orden indicado. Al terminar cada tema, resume en dos líneas lo esencial y espera a que yo diga "siguiente".
- Responde en el chat, con diagramas inline cuando ayuden (el UML en el tema 3, y un esquema de flujo si te sirve en el 1).
- Si algo no está claro en la wiki o en el código, dímelo en lugar de suponerlo.
- No modifiques ningún archivo del proyecto: solo lectura, y solo ejecuta la app para probarla.
```

**Qué tiene este prompt y por qué funciona:**

| Parte | En el prompt | Para qué sirve |
|---|---|---|
| **Contexto** | Quién lo pide, qué es el proyecto y con qué tecnologías está hecho | La IA ajusta la respuesta al proyecto real y no a uno genérico. |
| **Nivel de la respuesta** | «Lenguaje sencillo […] Si usas un término técnico, explícalo» | Las respuestas se entienden sin conocer el código de antemano. |
| **Dónde está todo** | Las carpetas del código y de la wiki | Trabaja sobre los archivos reales en lugar de suponerlos. |
| **Tareas divididas** | 6 temas, cada uno en su hilo | Respuestas más profundas y ordenadas que una sola pregunta enorme. |
| **Criterios de calidad** | «No inventes fallos: separa lo confirmado de lo sospechoso» e indicar cómo se comprobó cada cosa | Evita que la IA rellene huecos con suposiciones. |
| **Control del ritmo** | Resumir en dos líneas y esperar a «siguiente» | Podemos revisar cada parte antes de seguir. |
| **Que pregunte** | «Si algo no está claro […] dímelo en lugar de suponerlo» | Las dudas salen a la luz en lugar de convertirse en errores. |
| **Límites** | «No modifiques ningún archivo del proyecto: solo lectura» | Nada se cambia sin que lo decidamos nosotros. |

### Cómo mejorábamos los prompts

- **Usábamos otros LLM para mejorar nuestros prompts.** Escribíamos una primera versión con lo que queríamos y le pedíamos a otro modelo que la revisara: que la ordenara, que añadiera lo que faltaba y que la hiciera más clara. El prompt resultante, ya estructurado como el del ejemplo, era el que le dábamos a la IA que iba a hacer el trabajo.
- **Pedíamos a la IA que nos hiciera preguntas.** Antes de empezar una tarea, le pedíamos que nos preguntara todo lo que no tuviera claro sobre qué queríamos que hiciese, en lugar de suponerlo. Así detectábamos a tiempo lo que no habíamos explicado bien.
- **Íbamos refinando sobre el resultado**, con las pautas de la tabla anterior, como se ve en el ejemplo del plano.

### El ejemplo del plano de Cercanías

El mejor ejemplo de refinamiento es el **plano SVG de Cercanías** de la web. Lo hicimos con ayuda de Claude, pero no fue inmediato: nos costó **muchas horas de prompts y muchas versiones intermedias**. Cada versión se revisaba, se comparaba con el plano real y se pedía el siguiente cambio:

<img alt="Evolución del plano SVG de Cercanías desde la versión original hasta la definitiva" src="https://github.com/user-attachments/assets/a2b0a23e-3e31-4c47-a04b-84e6cc6e7fb0" />

| Versión | Qué le pedimos | Qué cambió |
|---|---|---|
| **V0** | — | El plano original de la web, desactualizado: faltaban estaciones y líneas nuevas. |
| **V1** | Un SVG nuevo a partir de nuestros horarios GTFS, solo para revisarlo antes de incorporarlo. | Mapa generado desde los datos, con estaciones nuevas, cada línea en un grupo con su código y cada estación con su ID del GTFS. |
| **V2** | Líneas más gruesas y un mapa más compacto, más parecido al original. | Líneas de 4,5 a 7 px, estaciones más juntas y el anillo central como en el plano real. |
| **V3** | Separar la C4a y la C4b, añadir la C8b y el CIVIS y limpiar la leyenda. | Ramales separados con su indicador y el CIVIS como línea propia. |
| **V4** | Unificar la C4 y la C8 en una sola línea con sus dos ramales y corregir el CIVIS, que empieza en Guadalajara. | Líneas con bifurcación y nuevo endpoint `/api/lineas/{linea}/ramales` para abrir el recorrido completo al pulsar una línea, sin cambiar cómo funcionaba el mapa. |
| **V5** | Un estilo parecido al plano oficial de Renfe, con su tipología y sus símbolos. | Distintivos de línea, estaciones con círculo blanco, pictogramas y leyenda, con una fuente libre en lugar de la de Renfe. |
| **V6** | Corregir las zonas tarifarias, que estaban mal (por ejemplo, Aranjuez no aparecía en la zona C1). | Zonas oficiales del Consorcio de Transportes como anillos, comprobadas estación por estación. |

Entre estas versiones hubo muchas más intermedias. Lo mismo pasó con **la web**: empezó como un prototipo sencillo en el Sprint 3 y fue mejorando ronda a ronda, con prompts del tipo «cambia esto», «esto no se ve bien» o «haz que se parezca a…», hasta la versión final.

## 5. Diálogos con la IA: el plano de Cercanías

Estos son fragmentos reales de los diálogos con Claude que llevaron de una versión a otra del plano. En cada uno se ve nuestro prompt (a la derecha) y la respuesta de la IA, que explica qué ha cambiado, cómo lo ha comprobado y qué queda pendiente.

<details>
<summary><b>1. Primer plano generado a partir del GTFS (V1)</b></summary>

Pedimos un plano nuevo solo para revisarlo, sin tocar el repositorio. La IA explica cómo lo ha hecho, qué cambia respecto al antiguo y qué conviene revisar.

<img width="600" alt="Diálogo: primer plano generado a partir del GTFS" src="https://github.com/user-attachments/assets/46e18b6d-0e8a-4447-9192-f8f85d1672ed" />

</details>

<details>
<summary><b>2. Líneas más gruesas y más compacto (V2)</b></summary>

Un ajuste visual concreto. La IA lo traduce a medidas (grosor de las líneas, tamaño del mapa) y recuerda lo que sigue pendiente.

<img width="600" alt="Diálogo: líneas más gruesas y mapa más compacto" src="https://github.com/user-attachments/assets/8ab69110-05ac-4351-a1d7-48d9eb9f38c3" />

</details>

<details>
<summary><b>3. C4a, C4b, C8b y CIVIS (V3)</b></summary>

Varias correcciones en un solo prompt. La IA avisa de lo que habrá que tocar en la web para que funcione.

<img width="600" alt="Diálogo: separar la C4a y la C4b, añadir la C8b y el CIVIS" src="https://github.com/user-attachments/assets/527ce9bd-f6cb-4789-b2c0-2626b669b4e8" />

</details>

<details>
<summary><b>4. Unificar los ramales y corregir el CIVIS (V4)</b></summary>

Cambiamos de idea respecto a la versión anterior y detectamos un error de los datos: el CIVIS empieza en Guadalajara. Se ve el trabajo de la IA paso a paso (comandos, comprobaciones, previsualización).

<img width="600" alt="Diálogo: unificar la C4 y la C8 con sus ramales" src="https://github.com/user-attachments/assets/01071eb5-37c2-4fbb-9c17-42c37cacfe1c" />

</details>

<details>
<summary><b>5. Integrarlo en la web sin romper nada</b></summary>

Pedimos que al pulsar la C4 se vieran sus bifurcaciones sin cambiar el comportamiento del mapa. La IA explica qué ha cambiado, cómo lo ha comprobado y cómo aplicar los cambios.

<img width="600" alt="Diálogo: integrar los ramales en la web" src="https://github.com/user-attachments/assets/f37ac378-6a70-4e10-84ae-77ff9267cb8d" />

</details>

<details>
<summary><b>6. Estilo del plano oficial de Renfe (V5)</b></summary>

Le dimos como referencia una imagen del plano real. La IA adapta el estilo, pero deja fuera los logotipos y la tipografía de Renfe por ser marcas registradas.

<img width="600" alt="Diálogo: estilo parecido al plano oficial de Renfe" src="https://github.com/user-attachments/assets/94d80b9e-27ab-4c9c-94ca-e66f62f7de6e" />

</details>

<details>
<summary><b>7. Corregir las zonas tarifarias (V6)</b></summary>

La IA se había equivocado con las zonas. Al señalarle un caso concreto (Aranjuez), reconoce el error, rehace las zonas con los datos oficiales del Consorcio y las comprueba estación por estación.

<img width="600" alt="Diálogo: corregir las zonas tarifarias" src="https://github.com/user-attachments/assets/1df7b6b4-4050-4b79-97f8-a92c7b6b9f76" />

</details>

**Qué muestran estos diálogos:** la IA hizo el trabajo pesado (leer los datos, dibujar, probar), pero la dirección fue siempre nuestra. Detectamos los errores porque conocíamos la red de Cercanías (el CIVIS, las zonas, los ramales) y fuimos guiándola versión a versión hasta el resultado final.

## 6. Cómo cambió el uso sprint a sprint

| Sprint | Qué pasó | Qué decidimos |
|---|---|---|
| 2 | Mucho código en muy pocos días, en parte generado con IA. Avanzamos rápido, pero no todo el equipo entendía el código y era difícil repartir el trabajo. | La [retrospectiva](sprint_2_retrospective) lo señala como problema, sin acción concreta todavía. |
| 3 | El problema pasa a la [gestión de riesgos](gestion_de_riesgos) como **R11 «Código que el equipo no entiende»** (generado con IA o escrito por otro sin explicarlo). | Quien sube código lo explica en el mensaje del commit o en la reunión, y la revisión cruzada lo comprueba. |
| 4 | La [retrospectiva](sprint_4_retrospective) dedica un apartado a la IA: fue útil para explorar soluciones y acelerar tareas, pero en algunos casos se usó de forma excesiva. | Todo código generado con IA debe ser **revisado, explicado por el equipo y cubierto por pruebas** antes de integrarse. |
| 5 | El acuerdo entra en el [planning](sprint_5_planning) y en la [Definition of Done](checklist_dod). Diego e Íñigo se encargan de revisar y documentar el código asistido por IA. | Nuevo punto de la DoD: «el código asistido por IA se ha revisado manualmente y está comentado para explicar su propósito, supuestos y casos límite». |
| 6 | El 03/12 se perdieron comentarios del código junto con unas pruebas. | Se recuperaron (TT-M.6) y la comprobación de cierre marca el punto como cumplido. |

Según el [resumen de retrospectivas](sprint_retrospectives), el problema «código de IA sin revisar» apareció en los Sprints 2 y 4 y mejoró con el acuerdo de revisión del Sprint 5. Por ejemplo, la revisión de US-017 añadió casos límite.

## 7. Cómo controlamos lo que generaba la IA

| Control | Desde | Cómo |
|---|---|---|
| **Revisión manual** | Sprint 5 | Otro miembro revisa el código antes de darlo por terminado (revisión cruzada), comprobando su propósito, supuestos y casos límite. |
| **Pruebas obligatorias** | Sprint 5 | Ningún código, generado o no, se da por terminado sin sus pruebas (ver [Código y pruebas](codigo_y_pruebas)). |
| **Comentarios en el código** | Sprint 5 | El código asistido por IA se comenta explicando qué hace y por qué, para que cualquiera del equipo lo entienda. |
| **Explicarlo al equipo** | Sprint 3 | Quien sube código lo explica en el commit o en la reunión (respuesta al riesgo R11). |
| **Comprobar con los datos reales** | Sprint 2 | Los resultados se contrastan con los horarios de Renfe y probando la web, no solo con lo que dice la herramienta. |
| **Decidir nosotros** | Todo el proyecto | Las decisiones (qué se hace, cómo debe funcionar, criterios de aceptación) las toma el equipo; la IA implementa lo que se le pide. |

No hubo ninguna norma explícita sobre qué información se podía compartir con la herramienta (contraseñas, datos personales…). Habría sido conveniente acordarla desde el principio.

## 8. Qué nos aportó y qué problemas dio

**Lo que nos aportó:**

- **Velocidad.** En seis sprints pasamos de una aplicación de terminal a una web con rutas, llegadas, mapa, tiempo real, cuentas, incidencias, análisis y precios.
- **Aprender tecnologías nuevas** para el equipo, como Spring Boot, JPA o el formato GTFS-RT.
- **Pruebas y casos límite.** Pensar y escribir casos límite cuesta menos con ayuda.
- **Documentación y tareas repetitivas.** Una parte importante de la wiki se redactó y se ordenó con ayuda de IA, y nos quitó de encima muchas tareas tediosas (ver [en la gestión](#22-en-la-gestión-del-proyecto)).

**Los problemas que dio:**

- **Código que no todos entendían** (riesgo R11). Si una persona generaba mucho código de golpe, el resto no lo conocía y era difícil repartir el trabajo o corregirlo.
- **Uso desigual.** Todos la usamos, pero casi todos los commits con firma de IA son de dos personas (ver [cuánto se usó](#23-cuánto-se-usó)).
- **Exceso en algunos momentos.** La retrospectiva del Sprint 4 reconoce que en algunos casos se usó de forma excesiva.
- **Lo visual exige muchas iteraciones.** El plano SVG de Cercanías salió con ayuda de Claude, pero costó muchas horas de prompts y muchas versiones intermedias hasta que se pareció a lo que queríamos ([apartado 4](#4-diseño-y-refinamiento-de-los-prompts)).

## 9. Qué aprendimos

- **La IA ayuda, pero hay que entender y revisar lo que genera.** Es una de las lecciones que recoge [Equipo y funcionamiento Scrum](equipo_y_scrum).
- **Lo que funcionó fue la combinación**: IA para implementar, pruebas para comprobar, revisión de otro miembro y comparación con los datos reales.
- **Las normas tienen que llegar antes.** El problema se vio en el Sprint 2, pero las reglas de revisión no entraron en la DoD hasta el Sprint 5.
- **La IA no sustituye a decidir.** Funciona mejor cuando el equipo tiene claro qué quiere (criterios de aceptación bien escritos) y la usa para hacerlo, no para decidirlo.

**Reflexiones de los miembros:**

- **Sergio:** «He usado la IA como herramienta de trabajo, no para que pensara por mí» ([trabajo de cada miembro](trabajo_de_cada_miembro)).
- **Rodrigo:** Lo primero que he pensado al hacer la reflexión sobre la IA ha sido usar Claude. Al principio traté de hacer las cosas a mano, luego delegué en Claude las tareas más pesadas. El peligro es que la IA puede conllevar una pérdida de criterio propio, creatividad y que perdamos capacidad de pensar por nuestra cuenta. Nuestro resultado ha sido un trabajo (en mi opinión, bastante bueno) que habríamos sido totalmente incapaces de realizar en un cuatrimestre sin ayuda de la IA, tanto por falta de tiempo como de conocimientos. Pero el resultado también ha sido una aplicación que no entendemos totalmente y una documentación excesiva (según Scrum) que la mayoría ni siquiera hemos leído totalmente. Creo que la solución es en parte enseñar a usar correctamente la IA, para evitar depender de ella y aprovechar todo el potencial que ofrece. La IA tiene que ser una herramienta que facilite el desarrollo, no que haga todo por nosotros. Una herramienta que nos guíe, no que nos diga qué hacer. 
- **Pedro:** La IA multiplica la productividad y, a primera vista, eso solo parece una ventaja. Pero ese aumento trae consigo una pérdida de control sobre el proyecto: el código puede avanzar más rápido de lo que cada uno tarda en entender lo que han hecho los demás. Lo que mejor nos funcionó para recuperar ese control fue llevar un diario de trabajo más claro y ordenado y mejorar la comunicación dentro del equipo.
- **Íñigo:** He usado la IA como una gran ayuda: prácticamente no escribí código a mano (26 de mis 28 commits de código llevan su firma). Me sirvió sobre todo para aprender a hacer cosas que nunca había hecho, como montar el backend con Spring Boot y su API REST o conectar la aplicación a la API de tiempo real de Renfe (GTFS-RT). Pero hasta una buena herramienta hay que saber usarla. Es fácil dejarse llevar y acabar trabajando tú para la IA en lugar de ella para ti: implementas cosas que no tenías previstas, te vas por las ramas y pierdes de vista la tarea en la que estabas.
- **Diego:** He usado la IA para programar la práctica totalidad de mi código y de mis pruebas. No obstante, para mí ha sido una herramienta y no un sustituto: cada vez que creaba algo, lo revisaba a mano y lo probaba, pensando en posibles conflictos con partes anteriores del proyecto. Lo que he aprendido es que la IA te deja avanzar muy rápido, a veces demasiado. Lo único de lo que me arrepiento en parte es haberla usado para generar las pruebas unitarias, ya que te hace dudar sobre si verdaderamente crea un test sólido o uno que sale como correcto siempre. Por este motivo además de comprobar las pruebas, también hacía parte a mano.
