# Revisiones técnicas formales

**Autor:** Diego Bañares Díez
**Fecha:** 13/12/2026

Este apartado recoge las revisiones técnicas formales (RTF) del proyecto, una de las tareas de gestión que no forman parte de Scrum (apartado 3 de las instrucciones de la entrega, junto con la [Gestión de riesgos](riesgos_del_proyecto)). Describe cómo preparamos las dos revisiones que hicimos a otros grupos y qué corregimos a raíz de las dos que recibimos. Al final están las cuatro actas.

## Índice

- [1. Resumen](#1-resumen)
- [2. Revisiones que hicimos a otros grupos](#2-revisiones-que-hicimos-a-otros-grupos)
  - [2.1 Cómo las preparamos](#21-cómo-las-preparamos)
  - [2.2 Planificador de Estudios (Íñigo y Diego)](#22-planificador-de-estudios-íñigo-y-diego)
  - [2.3 SombrApp (Pedro y Rodrigo)](#23-sombrapp-pedro-y-rodrigo)
  - [2.4 Dos formas de hacer una revisión](#24-dos-formas-de-hacer-una-revisión)
- [3. Revisiones que recibimos](#3-revisiones-que-recibimos)
  - [3.1 Qué revisaron y qué nos dijeron](#31-qué-revisaron-y-qué-nos-dijeron)
  - [3.2 Cómo organizamos las correcciones](#32-cómo-organizamos-las-correcciones)
  - [3.3 Acciones correctivas: acta del grupo Apuestas](#33-acciones-correctivas-acta-del-grupo-apuestas)
  - [3.4 Acciones correctivas: acta del grupo Taller](#34-acciones-correctivas-acta-del-grupo-taller)
  - [3.5 Lo que no se aplicó](#35-lo-que-no-se-aplicó)
- [4. Qué aprendimos](#4-qué-aprendimos)
- [5. Actas completas](#5-actas-completas)

---

## 1. Resumen

Las cuatro revisiones se hicieron al final del Sprint 5. En el [Sprint 5 Planning](sprint_5_planning) se repartieron las dos que teníamos que hacer: Diego e Íñigo, al grupo del Planificador de Estudios, y Pedro y Rodrigo, al grupo de SombrApp.

| Fecha | Quién revisa | Qué se revisa | Resultado | Acta |
|---|---|---|---|---|
| 26/11/2026 | Grupo Apuestas | Nuestro proyecto: historias, backlog, diario, riesgos, pruebas, equipo y documentos de los Sprints 1 a 5 | Objetivos cubiertos, con historias y backlog por revisar | [Acta del grupo Apuestas](Acta_RTF_Grupo_Apuestas) |
| 27/11/2026 | Grupo Taller | Nuestro proyecto: wiki, riesgos, checklist y documentos de los Sprints 1 a 5 | Correcto con observaciones | [Acta del grupo Taller](Acta_RTF_Grupo_Taller) |
| 22 y 30/11/2026 | Íñigo y Diego | Planificador de Estudios (Flask y SQLite) | 31 observaciones; se acepta con cambios y verificación posterior | [Acta (PDF)](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/Acta_RTF_Grupo_Estudios.pdf) |
| 30/11/2026 | Pedro y Rodrigo | SombrApp (Expo, React Native y Node.js) | 8 propuestas priorizadas; el equipo respondió el 01/12 | [Revisión (PDF)](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/Acta_RTF_Grupo_Sombras.pdf) y [respuesta (PDF)](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/Acta_RTF_Grupo_sombras2.pdf) |

---

## 2. Revisiones que hicimos a otros grupos

### 2.1 Cómo las preparamos

Las dos parejas trabajaron por separado, pero siguieron los mismos pasos:

1. **Probar el producto de verdad.** Clonar el repositorio, arrancar la aplicación y usarla como lo haría un usuario. No revisar solo la documentación.
2. **Ejecutar sus pruebas automáticas**, para saber si el código funciona y no fiarse solo de lo que dice el README.
3. **Revisar el proceso, no solo el código:** historias de usuario, backlog, sprints, tablero de GitHub Projects, riesgos y reparto de commits. Es lo mismo que la asignatura evalúa de nosotros.
4. **Apoyar cada observación en una prueba:** un commit concreto, una captura, el resultado de una prueba o la página de la wiki donde se ve.
5. **Comentar las observaciones con el grupo revisado**, para que pudieran aclarar lo que hubiéramos entendido mal.

Las revisiones que nosotros habíamos recibido unos días antes (26 y 27/11) nos sirvieron de guía. Varias de las cosas que nos señalaron (backlog sin tareas técnicas, seguimiento de los riesgos, definición de terminado) fueron justo las que miramos en los otros proyectos.

### 2.2 Planificador de Estudios (Íñigo y Diego)

El Planificador de Estudios es una aplicación web con Flask y SQLite que organiza asignaturas, actividades y horarios, genera un plan semanal y muestra recordatorios. La revisión tuvo dos fases.

**Primera fase: informe inicial (22/11).** Revisamos el commit `4e14f3a` y la wiki del 17/11:
- Probamos la API y comprobamos que cada cuenta solo ve sus propios datos.
- Encontramos un error de JavaScript que bloqueaba la sección de actividades en el navegador.
- Ejecutamos sus pruebas: había seis fallos y un error.
- Revisamos historias, README, manual de la API, base de datos, sprints, definición de terminado, reparto de commits y riesgos.

Salieron **31 observaciones**, clasificadas por gravedad: **1 crítica** (la sección de actividades no funcionaba), **14 importantes** (por ejemplo, una clave de sesión fija en el código, la depuración activada al arrancar, referencias huérfanas al borrar asignaturas o una cuenta con el 88 % de los commits) y **16 leves**. Con un error crítico, el informe proponía no aceptar esa versión.

**Segunda fase: contraste y reunión (30/11).** Antes de la reunión, el grupo ya había corregido parte de lo señalado, así que comparamos cada observación con la versión nueva (commit `1654226` y wiki del 30/11):
- Repetimos las pruebas en las dos versiones: ahora pasaban las **203**.
- Volvimos a probar la interfaz en Chromium: altas, ediciones y bajas de actividades ya funcionaban.
- Contrastamos de nuevo las historias y la wiki.

La reunión, con dos representantes del grupo revisado, siguió una agenda de cuatro puntos: presentar el producto y las versiones, repasar las 31 observaciones, confirmar las correcciones y decidir sobre la aceptación. El acta recoge:

- **La postura sobre cada observación**, con su número y gravedad originales:
  - 16 **aceptadas**;
  - 13 **aceptadas con matiz**, cuando la observación era cierta pero su alcance era menor;
  - 2 **justificadas**, cuando el requisito vigente explicaba la solución. Por ejemplo, la historia HU03 se había integrado en HU04.
- **Acciones de seguimiento**, cada una con la **prueba que demostraría que está cerrada**. Por ejemplo, para el objetivo semanal de 95 minutos: «Prueba de 95 min con resultado acordado».
- **Decisión final: se acepta con cambios y verificación posterior.** Quedaban pendientes el borrado de asignaturas, la configuración de sesiones y depuración, y el criterio del plan semanal.

Los responsables y las fechas de esas acciones quedaron en el acta como «pendientes de acuerdo».

### 2.3 SombrApp (Pedro y Rodrigo)

SombrApp es una aplicación móvil (Expo y React Native, con versión web) que calcula rutas para peatones y ciclistas con el menor tiempo posible al sol, y busca aparcamiento con sombra cerca de las facultades de la UCM. Tiene un backend en Node.js y un módulo nativo que calcula las sombras.

**Cómo la revisaron (30/11):**
- Clonaron el repositorio, arrancaron la app con `npx expo start` y la probaron en la versión web.
- Ejecutaron las pruebas del backend: **45 de 45** correctas.
- Revisaron el código (sobre todo el servidor, las rutas y la app móvil), el README, la documentación del repositorio, la wiki (backlog, sprints, roles y reflexión), el tablero de GitHub Projects y el reparto de commits.
- Se centraron en lo que afecta a que la app funcione y se pueda mantener, sin entrar en casos extremos.

**Cómo la plantearon.** Con un tono distinto al de la otra revisión: casi todas las observaciones son **preguntas y sugerencias** («¿Podemos…?», «¿Y si…?») para comentarlas juntos, y el informe empieza por lo que estaba bien:
- **Lo que estaba bien:** backlog con 19 historias en 6 épicas, Kanban con límites WIP, cinco sprints documentados, roles claros, commits muy repartidos, 45 pruebas en verde y el módulo nativo aislado para que su fallo no tire el servidor.
- **Lo que se podía mejorar:**
  - el README y la guía de arranque;
  - el backlog sin estimar y sin elementos técnicos;
  - las retrospectivas, los riesgos y la definición de terminado;
  - los restos de la plantilla de Expo;
  - un repositorio muy pesado;
  - seguridad básica: CORS abierto, sin autenticación y el puerto fijo en el código.
- **Lo que querían comentar en la reunión:**
  - enlaces del backlog que llevaban a otro repositorio;
  - un módulo de sombras que solo funcionaba en un entorno concreto;
  - más del 90 % de los tramos sin datos de sombra;
  - una probabilidad de aparcamiento que acababa siempre en 0;
  - los fallos de red al probar la app.
- **Ocho propuestas ordenadas por prioridad** (cuatro altas, tres medias y una baja), cada una con su motivo, que se hicieron llegar al grupo.

**Respuesta del grupo (01/12).** SombrApp respondió a las ocho propuestas en un documento propio, con el estado de cada una y cómo comprobarla:
- dos realizadas, según el equipo: enlaces del backlog y documentación de la wiki;
- tres implementadas en parte: guía de arranque, aparcamientos y restos de la plantilla;
- dos con trabajo pendiente: la portabilidad del módulo de sombras y la cobertura de datos;
- la de estimar las historias y renombrar los issues, en la que todavía no se veían todos los cambios.

Los cambios técnicos los publicaron en el commit `0ac4d3d`, y según sus comprobaciones pasaban 52 pruebas del backend y 58 de la app.

### 2.4 Dos formas de hacer una revisión

Las dos parejas llegaron a resultados útiles por caminos distintos:

| | Planificador de Estudios | SombrApp |
|---|---|---|
| Formato | Acta formal: agenda, observaciones numeradas por gravedad, postura del grupo revisado, acciones con evidencia de cierre y decisión de aceptación | Informe de revisión: resumen («Bien», «A mejorar», «Para comentar juntos»), puntos fuertes, sugerencias y propuestas priorizadas |
| Tono | Neutro, de inspección | Cercano, con preguntas |
| Versiones | Dos (22/11 y 30/11), para comprobar qué se había corregido | Una (30/11), y la respuesta del grupo después |
| Lo mejor | Cada observación es trazable y se sabe cómo cerrarla | Fácil de leer para el otro grupo, que respondió punto por punto al día siguiente |

---

## 3. Revisiones que recibimos

### 3.1 Qué revisaron y qué nos dijeron

| | Grupo Apuestas (26/11) | Grupo Taller (27/11) |
|---|---|---|
| Revisaron | Historias, backlog y diario, riesgos, pruebas, equipo y documentos de los Sprints 1 a 5 | Wiki, riesgos, checklist y documentos de los Sprints 1 a 5 |
| Lo que más destacaron | Historias bien redactadas y con muchos criterios, riesgos principales bien identificados, buena documentación de las pruebas, diario y diagrama de clases, programa que funciona | Plan de riesgos basado en casos reales, retrospectivas honestas, evolución a lo largo de los sprints, buen índice de la wiki y buen control de versiones de las historias |
| Lo que más criticaron | Historias demasiado grandes, ambiguas, técnicas y con dependencias entre ellas; backlog sin tareas técnicas; Kanban sin actualizar; reparto de trabajo desigual | Riesgos sin actualizar; falta de justificación de la talla, la prioridad e INVEST; notación de tallas mezclada; wiki con archivos vacíos y enlaces muertos |
| Dictamen | Hay aspectos que revisar, pero los objetivos del proyecto están cubiertos | Correcto con observaciones |
| Plazo de corrección | 01/12/2026 | 01/12/2026 |

### 3.2 Cómo organizamos las correcciones

- **Sergio**, como Product Owner, pasó las dos actas a la wiki (26 y 27/11), empezó las correcciones de los documentos de los sprints ese mismo día y repartió el resto.
- **Las acciones del acta del grupo Taller pasaron al [Kanban](kanban)**, cada una con su tarjeta, y se fueron cerrando una a una.
- **El [Sprint 6 Planning](sprint_6_planning)** incluyó «Correcciones de actas» como objetivo del sprint: resolver todas las observaciones pendientes y dejar registrada la resolución de cada punto.
- **Las decisiones que cambiaban historias** (fusionar, quitar criterios, cambiar tallas) se tomaron en equipo y se registraron como decisiones D-01 a D-14 en [Mejoras y decisiones](mejoras_y_decisiones). El apartado 6 de esa página dice dónde se cumple cada punto de las actas.

El plazo de las dos actas era el 01/12. Las correcciones de documentos se hicieron dentro de ese plazo (26 y 27/11), pero las de las historias y los riesgos necesitaron más tiempo y se cerraron en el Sprint 6: la versión 1.4 de las historias es del 04/12 y la versión 1.3 de los riesgos, del 08/12.

### 3.3 Acciones correctivas: acta del grupo Apuestas

✅ Hecho · ◐ En parte

| Observación | Acción correctiva | Estado |
|---|---|:-:|
| Las épicas deben tener una definición formal | Cada épica tiene objetivo, actor principal, qué incluye y qué no, y cuándo se da por terminada ([Historias de usuario](historias_de_usuario), v1.4, 04/12). | ✅ |
| Las historias no pueden depender de otras historias | El campo «Dependencias» se sustituyó por **Épica** y **Se apoya en (backlog técnico)**: lo que una historia necesita de verdad está en los elementos técnicos US-003, US-010 y US-017. | ✅ |
| Historias más pequeñas | Desde el 29/11, una historia de más de 13 puntos o 14 horas se divide. Las grandes que ya estaban empezadas no se dividieron (ver 3.5). | ◐ |
| Criterios ambiguos («los pasos principales») | En la v1.4 cada criterio se responde con sí o no: listas cerradas, números o el texto exacto que debe aparecer. Cada historia tiene un apartado «Revisión del 04/12/2026». | ✅ |
| Sin palabras técnicas en la historia ni en la descripción | Historias reescritas desde el punto de vista del usuario en la v1.4; los términos técnicos pasaron al glosario del [Product Backlog](backlog_del_producto). | ✅ |
| Trabajo mal distribuido | Es el riesgo R03 de la [gestión de riesgos](riesgos_del_proyecto). En los Sprints 3 a 5 el planning asignaba tareas a cada persona, y en el Sprint 6 el equipo se autoorganizó desde el Kanban. | ✅ |
| Commits menos generales, uno por historia | Las tarjetas del Kanban llevan delante el identificador de la historia (por ejemplo, `[US-034]`), igual que los mensajes de los commits, para poder cruzarlos. | ✅ |
| Completar y actualizar el Kanban | Del 02 al 08/12 cada historia pasó a ser una issue con su talla, puntos, prioridad y origen, y el 04/12 se comparó cada tarjeta con el código ([Kanban](kanban)). | ✅ |
| Transformar cada historia en tareas técnicas | Cada historia se dividió en tareas técnicas numeradas en el [Product Backlog](backlog_del_producto) (04/12). | ✅ |
| Riesgos pendientes, sobre todo el reparto de trabajo | R03 se mantiene en H con sus medidas; el plan se actualizó a las versiones 1.2 (30/11) y 1.3 (08/12). | ✅ |
| Una sección de actualización de riesgos en cada retrospectiva | Las retrospectivas tienen un apartado con los cambios en los riesgos del sprint. | ✅ |
| Proporción de riesgos descompensada (Pareto) | Se recalculó en la versión 1.3 del plan (apartado 2.2). | ✅ |
| Falta el reparto de roles | La portada y [Equipo y funcionamiento Scrum](equipo_y_scrum) indican el rol de cada miembro (Sergio, Product Owner; Rodrigo, Scrum Master; los cinco, developers). | ✅ |
| Documentos de los sprints: plannings 1 y 2 cortos, reviews demasiado técnicas, retrospectiva 1 escasa, plannings 4 y 5 demasiado extensos | Sergio reescribió los documentos de los Sprints 1, 2 y 4, retocó la review y la retrospectiva del Sprint 3 y resumió el planning del Sprint 5 (26 y 27/11). | ✅ |

### 3.4 Acciones correctivas: acta del grupo Taller

| Observación | Acción correctiva | Estado |
|---|---|:-:|
| Cerrar R05, recalibrar R02 y R06 y anotar las novedades de R01 | [Gestión de riesgos](gestion_de_riesgos) versión 1.3 (08/12): R05 cerrado, R02 baja de IN a M, R06 baja a L y R01 baja a L. | ✅ |
| La tabla de riesgos del Sprint 5 Planning no corresponde con el plan | Cada riesgo del [Sprint 5 Planning](sprint_5_planning) nombra su riesgo del plan (R07, R11…) (08/12). | ✅ |
| Corregir la proporción de Pareto | Recalculada en la versión 1.3. | ✅ |
| Razón de la talla y de la prioridad, y justificación INVEST | Cada historia tiene ahora las tres ([Historias de usuario](historias_de_usuario)). | ✅ |
| Límite para la talla XL | Una historia de más de 13 puntos o 14 horas se divide (29/11). | ✅ |
| Solapamiento entre US-012 y US-024 | US-012 se fusionó en US-023 y US-024 (decisión D-01, 06/12). | ✅ |
| Notación de tallas mezclada en US-002, US-019 y US-020 | Se dejaron solo tallas de camiseta (S, M, L y XL); los puntos de los Sprints 3 y 4 se conservan como historial (D-11). | ✅ |
| Quitar Metro y EMT | Se quitaron las preguntas sobre otros transportes y el criterio 4 de US-010 (D-05, 06/12). | ✅ |
| Añadir un índice | Las páginas de historias, backlog y memoria tienen índice, y el de historias enlaza cada historia. | ✅ |
| README presentable y sin comentarios | Rodrigo reescribió el README del repositorio (requisitos, comandos, pruebas, licencia y origen de los datos) en el Sprint 6. | ✅ |
| Quitar archivos vacíos y enlaces muertos | Los documentos antiguos salieron del índice a la página [Archivo](archivo) (08/12). | ✅ |
| Enlace visible a la wiki y al Kanban | El README enlaza la wiki y el Kanban, y la portada de la wiki enlaza el Kanban. | ✅ |
| La checklist en una página propia | [Checklist de finalización](checklist_dod), con su historial y la comprobación al cierre. | ✅ |
| Actualizar el diario y la memoria | El [diario](diario_de_trabajo) recoge los commits hasta el 08/12/2026 y la memoria se rehízo por apartados para la entrega final. | ✅ |
| Imagen rota y tabla del equipo | Las imágenes de la portada se guardaron en la propia wiki (07/12), y la portada tiene la tabla del equipo con el rol y el usuario de GitHub de cada uno. | ✅ |
| Evitar la división del trabajo en Scrum, teniendo en cuenta que respondía a R03 | En el Sprint 6 ya no se repartieron tareas en el planning: cada uno cogía lo pendiente del Kanban. | ✅ |

### 3.5 Lo que no se aplicó

Se aplicó casi todo en poco más de una semana. Lo que no, se dejó a propósito, porque cambiaba la estructura del proyecto a pocas semanas del final:

- **Dividir las historias grandes ya empezadas** (US-001, US-013, US-027). Habría cambiado su número, sus tarjetas del Kanban, los commits que las citan y los sprint backlogs ya cerrados. Las divisiones propuestas para las historias sin empezar (US-005, US-006, US-007 y US-009) no se aplicaron porque esas historias se quedaron sin hacer.
- **Apuntar las horas de cada historia**, que habría convertido la calibración de las tallas en una medida.

Las dos cosas están en [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro).

---

## 4. Qué aprendimos

- **Una revisión de fuera ve lo que el equipo ya no ve.** Lo que más nos señalaron (historias con palabras técnicas, criterios ambiguos, dependencias entre historias) venía del Sprint 1 y lo habíamos normalizado.
- **Recibir revisiones nos enseñó a hacerlas.** Las recomendaciones que dimos a SombrApp (estimar todas las historias y añadir elementos técnicos al backlog) son las que nos habían hecho a nosotros pocos días antes.
- **Probar el producto es imprescindible.** El error crítico del Planificador de Estudios solo se veía al usar la aplicación en el navegador, no leyendo el código ni la wiki.
- **Cada observación tiene que poder cerrarse.** En el acta del Planificador de Estudios, cada acción lleva la prueba que demuestra que está corregida, y en nuestras correcciones el apartado 6 de [Mejoras y decisiones](mejoras_y_decisiones) dice dónde se cumple cada punto. Sin eso, una observación se queda en una opinión.
- **Hacen falta responsables y fechas realistas.** En nuestra acta al Planificador de Estudios quedaron «pendientes de acuerdo». En las nuestras había plazo (01/12), pero era corto para las correcciones más grandes (historias y riesgos), que se cerraron en el Sprint 6.
- **Llegaron tarde.** Las cuatro revisiones fueron al final del Sprint 5. Con una revisión hacia el Sprint 3, habríamos corregido las historias antes de construir sobre ellas.

---

## 5. Actas completas

Las actas que recibimos están en la wiki como páginas y se reproducen aquí. Las que hicimos son PDF y se enlazan.

**Actas que hicimos a otros grupos (PDF):**
- [Planificador de Estudios](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/Acta_RTF_Grupo_Estudios.pdf), de Íñigo y Diego (30/11/2026).
- [SombrApp](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/Acta_RTF_Grupo_Sombras.pdf), de Pedro y Rodrigo (30/11/2026).
- [Respuesta de SombrApp a la revisión](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/Acta_RTF_Grupo_sombras2.pdf) (01/12/2026).

**Actas que recibimos:**

<details>
<summary><b>Ver el acta del grupo Apuestas (26/11/2026)</b></summary>

### Acta de Revisión

#### 1. Datos de la revisión
* **Proyecto:** Renfe.
* **Fecha:** 26/11/2026.
* **Equipo revisado:** Sergio Vázquez Fernández y Rodrigo Antequera Díaz.
* **Equipo revisor:** Carlos Jurado Holgado y Carlos Martín-Salas García.
* **Rama:** Main.

#### 2. Artefactos revisados
* Historias de usuario
* Backlog y diario
* Gestión de riesgos
* Pruebas
* Equipo
* Documentación de los Sprints (1-5)

#### 3. Lista de problemas detectados

##### 3.1 Historias de usuario
* Las épicas deben tener definición formal, no simplemente ser un encabezado que agrupe varias historias de usuario. Esto permite a las historias de usuario hijas tener dependencias con la épica.
* Las historias de usuario no pueden tener dependencias entre otras historias de usuario.
* Las historias de usuario tienen que ser más pequeñas, por ejemplo dividiendo los criterios como historias de usuario independientes.
* Evitar palabras o expresiones generales como (pasos principales) y definir lo que representan. Especialmente en los criterios de aceptación para que se puedan considerar hechos o no y no sean ambiguos (que no esté "parcialmente" hecho).
* No usar palabras técnicas, como base de datos, ni en la historia de usuario ni en la descripción. Sí se pueden añadir en los criterios de aceptación.

##### 3.2 Control de versiones
* El trabajo no está bien distribuido.
* Los commits deben ser menos generales. Cada commit debe ser una historia de usuario. Por lo general, nuestros commits son de una historia de usuario, el problema viene de los errores en 3.1, que causan un tamaño excesivo en cada historia.

##### 3.3 Backlog
* Hay que completar y actualizar la tabla de Kanban o similar.
* El product backlog esta incompleto, hay que transformar cada historia de usuario en funcionalidades técnicas para guiar el desarrollo del software.

##### 3.4 Gestión de riesgos
* Riesgos pendientes de corregir. Especialmente, la repartición de trabajo.
* En los Sprint retrospective debe haber una sección dedicada a la actualización de los riesgos.
* Hay una proporción entre riesgos altos y bajos algo descompensada. Debería haber más riesgos menores para asemejarse a la regla de Pareto.

##### 3.5 Equipo
* Falta la repartición de roles.

##### 3.6 Documentación de Sprints
###### 3.6.1 Primer Sprint
* Planning: poca extensión y contenido. Revisar si está todo lo planeado.
* Review: demasiado lenguaje técnico. Este fallo está generalizado en todos los sprints.
* Retrospective: muy escasa.
###### 3.6.2 Segundo Sprint
* Planning: poca extensión. Desarrollar los contenidos.
* Review: todo correcto.
* Retrospective: todo correcto.
###### 3.6.3 Tercer Sprint
* Planning: todo correcto.
* Review: todo correcto.
* Retrospective: todo correcto.
###### 3.6.4 Cuarto Sprint
* Planning: demasiado extenso. Esquematizarlo y quitar la parte técnica.
* Review: todo correcto. Quizás un poco extenso.
* Retrospective: todo correcto. Quizás un poco extenso.
###### 3.6.5 Quinto Sprint
* Planning: muy extenso. Evitar detalles y esquematizarlo.

#### 4. Aspectos positivos
* Estructura de paquetes coherente con el diseño planteado.
* Sprint 2 y 3 bien gestionados.
* Documentación de los tests bien estructurada y clara.
* Buena comunicación con el servidor de Discord.
* Gran número de criterios de aceptación.
* Historias de usuario bien redactadas.
* Buen alcance del proyecto derivado de las historias de usuario.
* Buen manejo del diario para un futuro informe y tener un análisis de la repartición de trabajo teniendo en cuenta la cronología.
* Los riesgos más relevantes están bien identificados y hay buenos planes de mitigación.
* Buena funcionalidad del programa.
* Buen diagrama de clases, que ayuda con la legibilidad del código.

#### 5. Dictamen y compromisos
* **Dictamen:** Hay ciertos aspectos, como las historias de usuario o el backlog, a revisar, pero los objetivos de proyecto han sido satisfactoriamente cubiertos.
* **Plazo de resolución:** 1/12/2026.
* **Conformidad:** Validado por equipo revisado y equipo revisor.

</details>

<details>
<summary><b>Ver el acta del grupo Taller (27/11/2026)</b></summary>

### Acta de Revisión

#### 1. Datos de la revisión
* **Proyecto:** Renfe.
* **Fecha:** 27/11/2026.
* **Equipo revisado:** Sergio Vázquez Fernández.
* **Equipo revisor:** Marta Barbero Fuentes, Marcos Arévalo Garrido y Nicolás Rodríguez Torrevejano.
* **Rama:** Main.

#### 2. Artefactos revisados
* Wiki
* Gestión de riesgos
* Checklist
* Documentación de los Sprints (1-5)

#### 3. Lista de problemas detectados

##### 3.1 Gestión de riesgos
* Actualizar los riesgos cerrando riesgos ya resueltos (como el R05), recalibrar los avanzados (R02 y R06) y dejar constancia de las novedades (R01).
* En el Sprint planning 5, hay una nueva tabla de cinco riesgos no relacionadas con la lista. Si hay nuevos hay que añadirlos y si ya estaban hay que nombrar el riesgo específico.
* Corregir la regla de Pareto debido a una mala proporción de riesgos.

##### 3.2 Historias de usuario
* Mencionar explícitamente la razón del tamaño y la prioridad, y justificar el criterio INVEST.
* Poner un límite al tamaño XL, ya que al ser cualquier historia de usuario mayor a 7 horas, esta puede abarcar una cantidad indefinida de tiempo.
* Resolver solapamientos entre la historia 12 y 24.
* Unificar notación de tallas, debido a un cambio de notación a mitad de proyecto. Se da en las historias 19, 20 y 2.
* Omitir menciones a metro y MT, debido a ser un proyecto centrado en cercanías. Esto se debe a una intención inicial de abarcar más transportes.
* Añadir un índice.

##### 3.3 Wiki y checklist
* Actualizar el read me para ser presentable. Evitar comentarios.
* Eliminar archivos vacíos y enlaces muertos.
* Añadir un enlace visible en el read me de la wiki y la tabla Kanban.
* Centrar la checklist en una página propia de la wiki.
* Actualizar el diario y la memoria.
* Reparar la imagen rota y la tabla de equipo.
* La división del trabajo se debe evitar en scrum. Se debe tener en cuenta que esto fue una gestión del riesgo de la mala distribución de trabajo.

#### 4. Aspectos positivos
* Trabajo documental bien encaminado.
* Plan de riesgos bien planteado.
* Los riesgos están basados y documentados en casos reales.
* Historias de usuario con buenos criterios de aceptación.
* Retrospectivas honestas.
* Hay una evolución a lo largo de los sprints.
* Buena organización e índice de la wiki.
* Rigor y honestidad en el product goal.
* Buen control de versiones de las historias de usuario.

#### 5. Dictamen y compromisos
* **Dictamen:** Correcto con observaciones.
* **Plazo de resolución:** 1/12/2026.
* **Conformidad:** Validado por equipo revisado y equipo revisor.

</details>
