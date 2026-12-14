# Sprint Retrospectives

**Autor:** Íñigo Cueto Hernández
**Fecha:** 12/12/2026

## Índice

- [1. Sprint 1](#1-sprint-1)
- [2. Sprint 2](#2-sprint-2)
- [3. Sprint 3](#3-sprint-3)
- [4. Sprint 4](#4-sprint-4)
- [5. Sprint 5](#5-sprint-5)
- [6. Sprint 6](#6-sprint-6)
- [7. Seguimiento de las acciones de mejora](#7-seguimiento-de-las-acciones-de-mejora)
- [8. Problemas recurrentes y evolución de la productividad](#8-problemas-recurrentes-y-evolución-de-la-productividad)
- [9. Qué aprendimos](#9-qué-aprendimos)

---

## 1. Sprint 1

Documento original: [Sprint 1 Retrospective](sprint_1_retrospective)

<details>
<summary><b>Ver la retrospectiva completa del Sprint 1</b></summary>

### Sprint Retrospective - Sprint 1

*Fechas del sprint:* 17/09/2026 – 02/10/2026

#### Qué ha funcionado bien

- El equipo terminó con una primera propuesta concreta: una plataforma de movilidad para Madrid, descrita en la presentación v0.2.
- Se inició el Product Backlog y se redactó una primera versión de las historias de usuario, que después se revisó y amplió.
- Hubo aportaciones de varias personas a la documentación, al repositorio y a la exploración inicial de los datos, según las entradas del diario del 29/09 al 02/10.
- Se mantuvo el alcance de este primer sprint en la preparación del proyecto, sin presentar como terminada una funcionalidad que todavía no estaba seleccionada para implementación.

#### Qué ha fallado o quedó poco definido

- La planificación enumeraba tareas, pero no especificaba responsables, criterios de cierre ni una forma de comprobar al final si cada resultado estaba conseguido.
- No se dejó constancia suficiente de cómo se eligieron el proyecto definitivo y los grupos de trabajo.
- La presentación seguía siendo un borrador: la viabilidad de las fuentes de datos y la prioridad de las historias quedaban para una fase posterior.
- De la actividad del 29/09 al 02/10 solo queda el diario del proyecto anterior, porque el historial del repositorio actual empieza el 06/10.
- No se registró feedback concreto en la review.

#### Actualización de riesgos

Al cierre no consta un registro formal de riesgos. El planning y la review dejan dos cuestiones abiertas para la siguiente iteración: validar la viabilidad de las fuentes de datos y priorizar el backlog. El RSGR formal disponible está fechado el 02/11/2026, después de este sprint, así que no se asignan retrospectivamente niveles ni responsables.

#### Aprendizajes

1. Un sprint de puesta en marcha también necesita resultados verificables, aunque no cierre historias funcionales.
2. Las tareas de creación del backlog deben terminar en historias suficientemente claras para poder priorizarlas y seleccionarlas en el siguiente sprint.
3. La exploración de datos debe servir para identificar qué fuentes existen y qué queda por validar, sin confundir un prototipo con una funcionalidad integrada.
4. El diario, los commits y las actas de review deben permitir reconstruir quién hizo qué y qué decisiones siguen pendientes.

#### Acciones para el siguiente sprint

- Convertir el borrador del backlog en un conjunto priorizado de historias con criterios de aceptación comprobables.
- Elegir un alcance de sprint concreto y asignar responsables a las tareas.
- Acordar cómo se comprobará que cada tarea o historia está terminada.
- Validar las fuentes de datos antes de basar en ellas funcionalidades comprometidas.
- Registrar las decisiones, impedimentos y comentarios recibidos durante el sprint, junto con sus fechas y evidencias.

</details>

**Comentario.** Señala que fue un sprint sin responsables ni forma de medir el resultado, algo comprensible al ser el primero. Propone cinco acciones concretas, pero solo una se aplicó en el Sprint 2 (trabajar con los datos reales). Los responsables, el criterio de terminado y las prioridades no llegaron hasta el Sprint 3. No actualiza riesgos porque aún no existía el plan (no habíamos visto la gestión de riesgos en clase hasta entonces).

---

## 2. Sprint 2

Documento original: [Sprint 2 Retrospective](sprint_2_retrospective)

<details>
<summary><b>Ver la retrospectiva completa del Sprint 2</b></summary>

### Sprint Retrospective - Sprint 2

*Fechas del sprint:* 02/10/2026 – 16/10/2026

#### Qué ha funcionado bien

- *Se superó el objetivo del sprint.* Se pedía leer los datos de estaciones y mostrarlos por terminal. Al final del sprint hay consultas de llegadas y un buscador de rutas con trenes reales.
- *Los errores se detectaron y corrigieron rápido.* El primer buscador no encontraba rutas con dos o más transbordos (por ejemplo, Puerto de Navacerrada → Humanes). Se detectó y se corrigió el mismo día (07/10).
- *Se comprobaron los resultados con los datos reales.* Las llegadas y las rutas se contrastaron con cálculos independientes sobre los archivos GTFS, no solo a ojo.
- *Se documentó lo hecho.* README con los pasos de instalación y, desde el 18/10, la wiki y los datos en el repositorio con Git LFS.

#### Qué ha fallado

- *No se planteo bien la división de trabajo.*
- *No se respetó el sprint backlog.* El sprint comprometía US-001 (fase inicial) y US-003. Se trabajó además en US-002, US-004, US-010 y US-011, mientras US-003 quedó a medias. El ritmo de avance no es sostenible: a dos meses del final, buena parte de las historias ya está empezada.
- *La planificación no asignaba responsables.* La página de planificación lista tareas genéricas (estructura de carpetas, README, lectura del archivo) sin decir quién hace qué ni a qué historia pertenecen.
- *El trabajo se concentró en tres días.* Todos los commits del sprint son del 6, 7 y 9 de octubre. Del 10 al 17 no hubo ninguno.
- *Hubo trabajo duplicado.* El 07/10, dos personas reescribieron a la vez el buscador de rutas (ServicioBuscadorRutas) con soluciones distintas, y una de las dos se descartó.
- *Mucho código en poco tiempo, en parte generado con IA.* Se avanzó deprisa, pero eso dificulta que todo el equipo entienda el código y que el trabajo se pueda repartir.
- *El entorno dio problemas.* Hubo errores de Eclipse con el .classpath y la carpeta data/, había que hacer Refresh tras cada pull y al principio los datos no estaban en el repositorio. Las pruebas JUnit se quitaron por estos problemas.
- *La documentación de los sprints está desordenada.* La página sprint_1_planning tiene las fechas de este sprint (el 2) y la página del sprint 2 solo contiene un aviso.

#### Actualización de riesgos

El RSGR formal disponible, versión 1.1, está fechado el 02/11/2026, después de este sprint. Su análisis posterior relaciona evidencias de Sprint 2 con riesgos de reparto desigual (R03), integración y trabajo duplicado (R04), pruebas insuficientes (R06), alcance excesivo (R07), cuota de Git LFS (R09), problemas del entorno (R10) y comprensión del código (R11). No consta una reevaluación formal de esos riesgos durante el sprint.

</details>

**Comentario.** Retrospectiva muy autocrítica: reconoce trabajo fuera del sprint, todo concentrado en tres días, trabajo duplicado y código de IA que no todos entienden. No tiene sección explícita de acciones, pero las que se deducen de «Qué ha fallado» se aplicaron casi todas en el planning 3 (responsables, alcance acotado, pruebas, wiki). Las excepciones son repartir el trabajo en el tiempo y coordinarse en `main`, que se repiten en el Sprint 3.

---

## 3. Sprint 3

Documento original: [Sprint 3 Retrospective](sprint_3_retrospective)

<details>
<summary><b>Ver la retrospectiva completa del Sprint 3</b></summary>

### Sprint Retrospective - Sprint 3

*Fechas del sprint:* 20/10/2026 – 03/11/2026

#### Qué ha funcionado bien

- *Se dio el salto a la web.* En dos semanas la aplicación pasó de la terminal a una web con API REST, búsqueda de rutas, llegadas, directorio de estaciones y mapa de líneas.
- *Se recuperaron las pruebas automáticas.* En el sprint 2 se quitaron por problemas con Eclipse. Ahora hay 41 pruebas JUnit en el backend y está documentado cómo ejecutarlas.
- *Los horarios se actualizaron antes de caducar.* Los datos del sprint 2 terminaban el 04/11. Se sustituyeron a tiempo por unos que llegan al 21/11.
- *Todo el equipo aportó.* Hubo trabajo de todos los miembros en código, pruebas, repositorio y documentación.
- *La documentación está más ordenada.* La wiki tiene páginas para cada sprint, diario de trabajo, prioridad y tamaño de las historias, plan de gestión de riesgos y página de pruebas.
- *Los problemas graves se resolvieron rápido.* La carpeta de configuración subida por error se eliminó del historial y se añadió al `.gitignore`. La web rota por el merge del 02/11 se restauró el mismo día.

#### Qué ha fallado

- *Faltó coordinación al trabajar todos sobre `main`.*
  - Se reescribió el historial sin que todos actualizaran su copia.
  - Un `pull` desde una copia antigua acabó en un merge con conflictos sin resolver que rompió la web.
  - Varias personas cambiaron los mismos archivos (la API e `index.html`) en pocos días, sin un reparto claro de quién tocaba qué.
- *Se subió información sensible a un repositorio público.* La carpeta `.metadata` de Eclipse incluía datos del navegador interno.
- *El trabajo volvió a concentrarse en pocos días.* La mayoría de los commits son del 22 al 25/10 y del 31/10 al 01/11, y del 26 al 30/10 no hubo ninguno.
- *El código sigue duplicado.* Las clases están en `files/Java` y en `files/backendAPI`, y ya no coinciden.
- *Los mensajes de commit no explican los cambios.* Mensajes como «Cambios», «mas tests» o «c» no dicen qué se ha hecho ni a qué historia pertenece.
- *La web muestra información incorrecta.* El panel de llegadas se presenta «en tiempo real», pero son horarios planificados. Nadie lo revisó antes de subirlo.

#### Actualización de riesgos

El RSGR disponible al cierre del sprint es la versión 1.1, fechada el 02/11/2026. En ella se documenta que las pruebas JUnit incorporadas entre el 31/10 y el 01/11 permitieron bajar R06 de alto a medio, y que la planificación temporal se trasladó al Sprint 4. El mismo registro recoge problemas ya observados de integración y código duplicado, además de los riesgos de caducidad de horarios y disponibilidad de datos en tiempo real. Esta sección refleja el registro fechado, sin asignar valoraciones retrospectivas nuevas.

</details>

**Comentario.** Se repiten dos problemas del Sprint 2, el trabajo concentrado en pocos días y la falta de coordinación en `main`, que esta vez acaba en un merge que rompe la web. Añade problemas nuevos de calidad: commits sin explicar, código duplicado y la web que presenta los horarios planificados como tiempo real. Tampoco tiene sección de acciones, pero el planning 4 responde a casi todos esos problemas.

---

## 4. Sprint 4

Documento original: [Sprint 4 Retrospective](sprint_4_retrospective)

<details>
<summary><b>Ver la retrospectiva completa del Sprint 4</b></summary>

### Sprint Retrospective - Sprint 4

*Fechas del sprint:* 03/11/2026 – 17/11/2026

#### Resumen

El sprint ha supuesto un avance importante en el mapa, la integración inicial de datos oficiales y la gestión de usuarios. También ha servido para detectar que el alcance planificado era demasiado amplio: la integración completa de posiciones en tiempo real se retiró de US-024 para no presentar como terminada una funcionalidad incompleta.

La comunicación mejoró mucho respecto a sprints anteriores, aunque todavía hay margen para coordinar mejor las dependencias, revisar el código y distribuir el trabajo desde el inicio.

#### Qué ha funcionado bien

- La comunicación dentro del equipo mejoró considerablemente una vez detectados los problemas iniciales.
- El equipo consiguió avanzar en paralelo en frontend, backend, datos externos, autenticación y pruebas.
- Se incorporaron pruebas con respuestas simuladas para no depender siempre de la conexión con Renfe.
- Se mejoró la accesibilidad y la interacción del mapa.
- Se tomó una decisión realista al retirar US-024 del alcance cuando se comprobó que requería demasiado trabajo para un único sprint.
- El equipo identificó mejor las dependencias entre la fuente externa, el backend y el mapa.

#### Qué no ha funcionado bien

##### Planificación y estimación

- El sprint acumulaba demasiado trabajo para dos semanas.
- US-024 dependía de varias piezas todavía inestables y debería haberse dividido en tareas más pequeñas.
- Las dependencias entre T-API, US-023 y US-024 no se reflejaron suficientemente en la planificación inicial.
- La gestión del trabajo y el seguimiento del estado de las tareas podrían haber sido más constantes.
- La documentación debe ser útil y suficiente, pero hay que evitar convertirla en un trabajo infinito que reste tiempo al desarrollo y a la validación del producto.

##### Comunicación y coordinación

- Al inicio del sprint faltó comunicación entre las personas que trabajaban en partes relacionadas.
- Algunos cambios se integraron tarde, lo que provocó conflictos y trabajo duplicado.
- Habría sido conveniente acordar antes los contratos de los DTOs y de los endpoints compartidos.

##### Calidad y pruebas

- La gestión de riesgos prevista no se llevó a cabo con la regularidad necesaria.
- Parte del código necesitaba una revisión conjunta para comprobar que estaba entendido y correctamente documentado.
- Las pruebas se incorporaron después de desarrollar algunas funcionalidades, en vez de acompañar a cada entrega.
- La autenticación requiere una revisión específica de seguridad antes de considerarse lista para producción.

##### Uso de herramientas de IA

- Se utilizó IA de forma útil para explorar soluciones y acelerar tareas, pero en algunos casos de manera excesiva.
- Todo código generado con IA debe ser revisado, explicado por el equipo y cubierto por pruebas antes de integrarse.
- Las decisiones de diseño y los criterios de aceptación no deben delegarse en la herramienta.

#### Aprendizajes

1. Una historia con varias dependencias externas debe dividirse en entregables verticales y verificables.
2. Antes de implementar una integración, hay que acordar el formato de datos, los errores posibles y la estrategia de fallback.
3. El estado de una historia debe representar una funcionalidad integrada, no solo una parte visual o una clase aislada.
4. La revisión de riesgos debe hacerse durante todo el sprint, no únicamente al planificarlo.
5. El equipo debe reservar tiempo para integrar y probar antes de cerrar el sprint.
6. Para ser fieles a los métodos ágiles, la documentación debe mantenerse actualizada y aportar valor, sin buscar una documentación infinita o más detallada de lo necesario.

#### Compromiso del equipo

Para el siguiente sprint, el equipo se compromete a mantener el Kanban actualizado, revisar las historias antes de comenzar el desarrollo, dividir las funcionalidades grandes y validar las dependencias y los riesgos durante el sprint. También se revisará conjuntamente el código que afecte a varias partes del sistema antes de integrarlo en la rama principal.

#### Actualización de riesgos

El RSGR disponible está en su versión 1.1, fechada el 02/11/2026, antes del inicio de este sprint. No se encontró una actualización formal posterior, así que no se asignan retrospectivamente nuevos niveles de probabilidad o impacto. Durante Sprint 4 sí quedaron documentados el exceso de alcance, la retirada de US-024 por sus dependencias y la necesidad de revisar con más regularidad los riesgos, la integración y las pruebas. Estos puntos se dejan como asuntos a revisar en la planificación siguiente.

#### Notas para el siguiente sprint

- Mantener actualizado el tablero Kanban y revisar el README, el vocabulario y las historias de usuario.
- Revisar los riesgos en cada reunión de seguimiento y acordar los contratos necesarios antes de programar.
- Escribir pruebas junto con cada funcionalidad.
- Revisar y comentar el código generado o asistido por IA antes de integrarlo.

</details>

**Comentario.** Primera retrospectiva organizada por áreas (planificación, coordinación, calidad e IA) y con un compromiso explícito del equipo. Reconoce que la comunicación mejoró y explica el exceso de compromiso por las dependencias entre historias, no solo por su tamaño. Sus cuatro notas pasan casi literalmente a los acuerdos del planning 5: es el ejemplo más claro del proyecto de una retrospectiva que se traduce en cambios en el planning siguiente, que es justo lo que pretende Scrum.

---

## 5. Sprint 5

Documento original: [Sprint 5 Retrospective](sprint_5_retrospective)

<details>
<summary><b>Ver la retrospectiva completa del Sprint 5</b></summary>

### Sprint Retrospective — Sprint 5

**Período planificado:** 17/11/2026–01/12/2026
**Fecha de esta retrospectiva:** 30/11/2026

#### Resumen

El sprint consiguió avances concretos en incidencias: el backend las detecta y registra, la aplicación las presenta y permite declaraciones de viajeros. También se implementaron dos análisis para el rol ANALISTA y se automatizó la actualización de horarios. La revisión de los últimos cambios encontró y corrigió problemas reales de integración: el feed nacional mezclaba trenes de otros núcleos con Madrid, la interfaz podía quedarse esperando datos hasta media hora y un selector ofrecía una línea que no existía en el GTFS.

El resultado global es **parcialmente satisfactorio**. Hay mejoras útiles y varias respaldadas por pruebas, pero siguen fuera de la entrega la suscripción personalizada a líneas y el flujo completo de consulta de US-031; los análisis nuevos se ofrecen como API, sin interfaz acreditada. El planning conserva un corte recomendado, no una selección final de historias. La retrospectiva evalúa por ello el producto y el proceso observables, sin presentar ese corte recomendado como compromiso acordado.

#### Qué ha funcionado bien

- La detección de incidencias pasó de retrasos a incluir avisos oficiales, deduplicación y cierre de incidencias que dejan de estar activas.
- Se incorporó una pantalla de incidencias conectada a la API. Informa de origen, línea, estado y marcas de tiempo; muestra estados vacíos y errores; permite declaraciones con sesión de viajero y cierre de declaraciones por gestor.
- Se añadieron los servicios de accesibilidad por zona y de impacto de incidencias, con control de acceso y pruebas con H2. Los mensajes de los commits informan 214/214 y 193/193 pruebas, respectivamente.
- La ejecución de `mvnw.cmd test -q` en un worktree limpio del último `origin/main` (commit 7fec70a, 30/11) terminó con 260 pruebas, 0 fallos, 0 errores y 0 omitidas. El commit de US-033 informaba 258 pruebas al integrarse; el recuento 260 corresponde a la suite completa en el estado posterior.
- La revisión de los datos nacionales de Renfe corrigió la asignación de incidencias y trenes de mapa a Madrid; se compartió la regla de filtrado y se añadieron pruebas que evitan mezclar líneas homónimas de otros núcleos.
- La interfaz ahora se recupera sin intervención manual cuando arranca sin horarios. También se corrigió el selector C8 para impedir una consulta inválida.
- Se realizaron dos revisiones cruzadas con otros equipos y se publicaron sus actas: Planificador de Estudios (Íñigo y Diego, 31 observaciones y pruebas del sistema revisado) y SombrApp (Pedro y Rodrigo, aplicación probada y suite backend 45/45 según el informe). Quedaron recomendaciones concretas de documentación, planificación y calidad para ambos proyectos.
- El registro de riesgos sí tuvo una actualización formal: versión 1.2 del 30/11, que rebaja R01, cierra R09 y eleva R10 a alto con evidencia y plan de respuesta.

#### Qué conviene mejorar

- **Definir y registrar el alcance:** el planning propone historias, pero no conserva el corte final del Kanban. Esto impide comparar con precisión lo comprometido y lo terminado, aunque no impide evaluar los cambios que sí están en Git.
- **Cerrar historias de extremo a extremo:** US-031 ya tiene backend y panel, pero la selección de líneas del usuario depende de US-016, que no está implementada; tampoco aparece la navegación desde un aviso hasta una alternativa de ruta. Los análisis US-008 y US-030 tienen API y pruebas, pero no una interfaz de analista demostrada.
- **Usar una fuente única para el dominio de líneas:** las líneas homónimas de distintas regiones y la opción C8 mostraron el riesgo de mantener identificadores de red en listas o servicios separados. El código ya corrige estos casos; el aprendizaje es derivar y validar las opciones desde los datos vigentes.
- **Probar el arranque en frío y los datos ausentes:** el intervalo de 30 minutos dejó la interfaz aparentemente vacía y generó respuestas 404 antes de que terminara la carga. El refresco de 10 segundos y la recarga automática resuelven ese caso en el código integrado; debe permanecer como caso de regresión.
- **Aislar dependencias de entorno y datos:** el R10 actualizado recoge problemas reproducibles de copias locales antiguas, horarios eliminados al sincronizar y configuración de errores incompatible con Spring Boot 4. La automatización de GTFS mitiga parte del riesgo de datos, no los problemas de configuración de cada entorno.

#### Calidad, revisión y retrabajo observados

Hubo retrabajo correctivo acotado y respaldado por commits, no evidencia de que se reescribiera una funcionalidad completa por otra persona. Íñigo corrigió la clasificación geográfica de incidencias y trenes, con pruebas de regresión; Pedro resolvió el arranque sin datos y la frecuencia de refresco; después Íñigo retiró la opción C8 inválida del panel. Son defectos reales encontrados durante la integración, corregidos antes de cerrar esta documentación. La revisión de Íñigo a US-017 también añadió casos límite.

Los commits de las nuevas historias incluyen pruebas, y los cambios de GTFS y análisis informan resultados de suite. La existencia de pruebas no sustituye a verificar la experiencia completa: en particular, no hay evidencia registrada de una prueba de aceptación manual de US-031 ni de una interfaz para los informes de US-008/US-030. No se convierte esa ausencia de evidencia en una afirmación de que la aplicación haya fallado.

#### Revisión de acuerdos y prácticas

- **Pruebas junto a las funcionalidades:** hay pruebas de servicios, controladores e integración para incidencias, filtros geográficos, análisis y carga de datos; esto mejora la trazabilidad frente a cambios sin pruebas.
- **Revisión humana y casos límite:** la corrección del feed nacional y la revisión de US-017 muestran valor en revisar supuestos sobre origen, región y formato de datos, no solo el camino normal.
- **Seguimiento de riesgos:** el RSGR se actualizó a versión 1.2 con decisiones concretas y planes asociados. La evidencia más importante es que se cerró el riesgo operativo de Git LFS, se redujo el de caducidad automática y se elevó el riesgo de entorno al aparecer fallos reales.
- **Documentación y estado:** se publicaron checklist, evidencias de pruebas, estado de historias y enlaces de navegación. La evaluación de Sprint 5 distingue los endpoints realmente incorporados de las historias todavía parciales.
- **Coordinación entre grupos:** hay dos revisiones cruzadas fechadas el 30/11. Íñigo y Diego revisaron el Planificador de Estudios; su acta contrasta navegador y backend y registra 31 observaciones y 203 pruebas reportadas como correctas. Pedro y Rodrigo revisaron SombrApp y documentaron 45/45 pruebas, fortalezas y recomendaciones. La primera acta conserva el estado de borrador y no se presenta como decisión final de aceptación; ambas son trabajo de revisión realizado por nuestro equipo, no feedback externo recibido sobre RENFE.

#### Aprendizajes aplicables al siguiente ciclo

1. Registrar el corte y los cambios de alcance en el tablero en el momento en que se acuerdan, para que la review mida compromisos reales además de producto entregado.
2. Considerar terminada una historia de interfaz solo cuando estén conectados API, estados de carga/vacío/error y criterios de aceptación; para capacidades de backend, documentar explícitamente que la entrega es de API.
3. Mantener pruebas con datos de varios núcleos, fechas caducadas, primera carga sin datos y opciones que no existan en GTFS.
4. Tratar la suscripción a líneas como dependencia explícita de la notificación personalizada, en vez de presentar el filtro manual como sustituto.
5. Mantener RSGR y estado de historias sincronizados con los cambios integrados, registrando las mitigaciones y los riesgos que siguen activos.

#### Conclusión

La mejora principal del sprint fue llevar las incidencias desde la detección hasta una primera experiencia visible para el usuario, acompañada por correcciones de integración que reducen falsos positivos y errores de uso. La automatización de GTFS y los servicios analíticos elevan la base técnica y tienen pruebas registradas. El resultado queda evaluado como **parcialmente satisfactorio**, con limitaciones identificadas y explicadas: personalización todavía no implementada, análisis sin interfaz acreditada y seguimiento del alcance insuficientemente registrado en el tablero.

</details>

**Comentario.** Es la primera retro que revisa uno por uno los acuerdos de la anterior («Revisión de acuerdos y prácticas»): pruebas y riesgos se cumplieron, y el Kanban no, porque no se registró qué historias entraban en el sprint. Sus aprendizajes 1, 2 y 4 aparecen en el planning 6.

---

## 6. Sprint 6

Documento original: [Sprint 6 Retrospective](sprint_6_retrospective)

<details>
<summary><b>Ver la retrospectiva completa del Sprint 6</b></summary>

### Sprint Retrospective — Sprint 6

**Período:** 01/12/2026–15/12/2026
**Fecha de esta retrospectiva:** 08/12/2026

#### Qué ha funcionado bien

- La revisión de historias (v1.4) cambió criterios ambiguos por criterios comprobables.
- El Product Backlog dividido en tareas permitió ver qué faltaba en cada historia.
- Las decisiones de alcance quedaron escritas en [Mejoras y decisiones](mejoras_y_decisiones).
- La suite llegó a 404 pruebas sin servicios externos.

#### Qué no ha funcionado bien

- El commit `1fb7102` borró pruebas y comentarios y rompió un criterio de US-034; hubo que recuperarlos.
- El Kanban y el código no coincidían a 04/12. Se corrigió antes del cierre: al terminar el sprint, el Kanban coincide con el código.
- Siguen sin registrarse las horas.
- Seis historias no se han empezado.

#### Acciones para un próximo proyecto

1. Ejecutar las pruebas antes de cada `push`.
2. Actualizar el Kanban al terminar cada tarea y nombrarla en el commit.
3. Apuntar las horas de cada historia.
4. Usar la calibración de tallas de [Historias de usuario](historiasdeusuario) al estimar.

#### Actualización de riesgos

Según [Gestión de riesgos 1.3](gestion_de_riesgos) (08/12/2026):

| Riesgo | Cambio |
|---|---|
| R01 Caducidad de horarios | De M a L: descarga automática y horarios válidos hasta el 28/12. |
| R02 Tiempo real | De IN a M: fuente conectada y aviso de datos antiguos. |
| R05 Código duplicado | Cerrado: solo queda `files/backendAPI`. |
| R06 Pruebas insuficientes | De M a L: 404 pruebas. |

Siguen altos R03, R04, R07, R08 y R10.

</details>

**Comentario.** Es la última retrospectiva, así que muestra qué problema siguió abierto hasta el final del proyecto: no se registraron horas. También recoge dos problemas de este sprint que sí se corrigieron: el Kanban no coincidía con el código el 04/12 y se puso al día antes del cierre, y el commit `1fb7102` borró pruebas y hubo que recuperarlas. Sus acciones están pensadas para continuar el proyecto en la asignatura de Ingeniería del Software II.

---

## 7. Seguimiento de las acciones de mejora

Las retrospectivas 2 y 3 no tienen sección de acciones. Sus acciones (marcadas con \*) se deducen de «Qué ha fallado».

| Retro | Acción propuesta | ¿Se aplicó en el sprint siguiente? | Efecto |
|:-:|---|---|---|
| [1](sprint_1_retrospective) | Priorizar el backlog con criterios comprobables | No en el S2 (sin prioridad ni criterios); sí en el S3 | Un sprint de retraso |
| 1 | Asignar responsables | No en el S2; sí en el S3 | Trabajo duplicado en el S2 (buscador de rutas, 07/10) |
| 1 | Acordar cómo se comprueba que algo está terminado | No en el S2; DoD en el S3 | — |
| 1 | Validar las fuentes de datos | Sí: GTFS de Renfe cargado y contrastado | Objetivo del S2 superado |
| 1 | Registrar decisiones y feedback | No: el feedback de la review 2 está sin rellenar | Diario y wiki desde el S3 |
| [2](sprint_2_retrospective) | Asignar responsables por tarea e historia\* | Sí (planning 3) | Reparto completo en cuatro áreas |
| 2 | Respetar el sprint backlog\* | Parcial: continuaciones limitadas a un criterio | Aun así, 2 de 8 historias terminadas |
| 2 | Recuperar las pruebas automáticas\* | Sí: 41 pruebas JUnit | R06 baja de alto a medio |
| 2 | Repartir el trabajo en el tiempo\* | No: commits del 22 al 25/10 y del 31/10 al 01/11 | Se corrige desde el S4 |
| 2 | Coordinarse en `main` y evitar trabajo duplicado\* | No: merge roto el 02/11 | Daily y Kanban en el S4 |
| [3](sprint_3_retrospective) | Coordinar el trabajo en `main`\* | Sí: Daily (desde el 04/11) y Kanban | La comunicación «mejoró considerablemente» (retro 4) |
| 3 | Quitar el código duplicado\* | Sí, el 09/11 | R05 cerrado en riesgos 1.3 |
| 3 | Distinguir horarios planificados de tiempo real\* | Sí: en la DoD del planning 4 | Requisito que se mantiene hasta US-032 |
| 3 | Commits que expliquen el cambio y la historia\* | Tarde: la regla se escribe en la [Guía de la wiki](guia_de_la_wiki) (11/12) | — |
| 3 | No subir datos sensibles\* | Sí, ya en el propio S3 (`.gitignore`) | No vuelve a aparecer |
| [4](sprint_4_retrospective) | Mantener el Kanban al día | Parcial: no se registró qué historias entraban en el S5 | No se puede comparar lo comprometido con lo terminado en el S5 |
| 4 | Revisar riesgos en cada reunión y acordar los contratos de datos | Sí para los riesgos (v1.2); parcial para los contratos | Errores con la línea C8 y con líneas homónimas de otros núcleos |
| 4 | Escribir las pruebas junto con cada funcionalidad | Sí | 260 pruebas |
| 4 | Revisar el código asistido por IA | Sí, como acuerdo del planning 5 | La revisión de US-017 añadió casos límite |
| [5](sprint_5_retrospective) | Registrar el corte del sprint en el tablero | Sí: el Kanban recoge las tareas; el 04/12 no coincidía con el código y se puso al día antes del cierre | Al cierre, el Kanban coincide con el código |
| 5 | Cerrar las historias de extremo a extremo | Sí: se comprueba cada historia contra sus criterios | 6 HU a Done |
| 5 | Pruebas con datos de varios núcleos, horarios caducados y arranque sin datos | Sí | 404 pruebas |
| 5 | Tratar US-016 como dependencia de US-031 | Sí | US-016 en Done |
| 5 | Mantener sincronizado el plan de riesgos | Sí: v1.3 (08/12) | R01, R02 y R06 bajan; R05 se cierra |

**Cuántas acciones se aplicaron en el sprint siguiente:** 1 de 5 (S1→S2), 2 de 5 y 1 parcial (S2→S3), 4 de 5 (S3→S4), 3 de 4 y 1 parcial (S4→S5) y 5 de 5 (S5→S6). El cambio coincide con dos prácticas: desde la retro 4 las acciones se escriben de forma explícita, y desde la retro 5 se revisan las de la retro anterior. Las acciones de la retro 6 son para continuar el proyecto el siguiente cuatrimestre, así que todavía no se puede medir si se aplican.

---

## 8. Problemas recurrentes y evolución de la productividad

| Problema | Aparece en las retros | Cómo terminó |
|---|:-:|---|
| Comprometer más de lo que se podía hacer | 2, 4, 5 | Mejor controlado (retirada de US-024, continuaciones limitadas a un criterio) |
| Falta de coordinación al trabajar en `main` | 2, 3, 4 | Resuelto en lo esencial desde el S4 ([detalle](equipo_y_scrum#5-lo-que-teníamos-que-mejorar-y-cuánto-hemos-mejorado)) |
| Trabajo concentrado en pocos días | 2, 3 | Resuelto: de 3 días con commits en el S2 a 8 o 9 por sprint desde el S3, aunque en el S3 aún se concentraban en dos tandas ([detalle](equipo_y_scrum#5-lo-que-teníamos-que-mejorar-y-cuánto-hemos-mejorado)) |
| Pruebas ausentes o hechas después | 2, 4, 6 | Mejorado: 0 → 41 → 48 → 260 → 404, con una regresión (`1fb7102`) |
| Kanban desfasado y alcance sin registrar | 4, 5, 6 | Resuelto en el Sprint 6: al cierre, el Kanban coincide con el código |
| Código de IA sin revisar | 2, 4 | Mejorado con el acuerdo de revisión del Sprint 5 |
| Horas sin registrar | 6 | No resuelto: impide medir la velocidad |

Los problemas de **comunicación y coordinación** se resolvieron porque se cambió la forma de trabajar (Daily, Kanban, Discord). De los de **medición**, el Kanban se puso al día en el Sprint 6, cuando una persona se encargó de mantenerlo; las horas siguen sin registrarse.

**Productividad.** No se registraron horas, así que solo se puede aproximar con el repositorio: historias y pruebas por sprint ([Sprint Reviews](sprint_reviews#7-evolución-del-resultado-de-los-sprints)) y regularidad de los commits ([Equipo y funcionamiento Scrum](equipo_y_scrum#5-lo-que-teníamos-que-mejorar-y-cuánto-hemos-mejorado)). Mejoró sobre todo porque se desperdició menos trabajo, no porque se trabajara más: en el Sprint 2 hubo trabajo fuera del sprint, una solución descartada por duplicada y pruebas que se quitaron; en los Sprints 5 y 6 el retrabajo fue limitado y se corrigió con pruebas. Aun así, de las historias comparadas el 08/12, 7 de 9 necesitaron correcciones después de darse por hechas, y en el conjunto de las 28 historias completadas el esfuerzo real superó en un 15 % al estimado ([calibración](historiasdeusuario#calibración-de-las-tallas)).

---

## 9. Qué aprendimos

- Si una retrospectiva no escribe acciones (las 2 y 3), depende de que el siguiente planning las deduzca, y algunas se pierden.
- Lo que más aumentó el cumplimiento de las acciones fue revisar en cada retro las de la anterior, cosa que hicimos desde la 5.
- Los problemas de coordinación se arreglaron cambiando la forma de trabajar. Los de medición, como las horas o el Kanban, necesitan además alguien que se encargue.
