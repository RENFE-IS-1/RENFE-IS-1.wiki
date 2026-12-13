<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Gestión de riesgos</h1>
<p><strong>Autor:</strong> Diego Bañares Díez<br>
<strong>Fecha:</strong> 13/12/2026</p>
<p>Este apartado recoge cómo hemos gestionado los riesgos del proyecto, una de las tareas de gestión que no forman parte de Scrum (apartado 3 de las instrucciones de la entrega, junto con las <a href="https://claude.ai/chat/revisiones_tecnicas_formales">Revisiones técnicas formales</a>). Parte del <a href="https://claude.ai/chat/gestion_de_riesgos">Plan de Reducción, Supervisión y Gestión del Riesgo</a> (RSGR), cuya versión final (1.3) se incluye completa al final, y de su historial de versiones en la wiki.</p>
<h2>Índice</h2>
<ul>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#1-c%C3%B3mo-se-identificaron-y-valoraron">1. Cómo se identificaron y valoraron</a></li>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#2-gravedad-e-impacto-de-los-riesgos-principales">2. Gravedad e impacto de los riesgos principales</a></li>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#3-planes-de-acci%C3%B3n">3. Planes de acción</a></li>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#4-seguimiento-de-los-riesgos">4. Seguimiento de los riesgos</a></li>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#5-riesgos-que-se-hicieron-reales">5. Riesgos que se hicieron reales</a></li>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#6-qu%C3%A9-funcion%C3%B3-y-qu%C3%A9-no">6. Qué funcionó y qué no</a></li>
<li><a href="https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#7-plan-de-riesgos-completo">7. Plan de riesgos completo</a></li>
</ul>
<hr>
<h2>1. Cómo se identificaron y valoraron</h2>
<p>Seguimos la <strong>estrategia proactiva</strong> y el proceso de <strong>Boehm</strong> visto en clase: primero la valoración del riesgo (identificación, análisis y priorización) y después su control (planificación, resolución y monitorización).</p>
<ul>
<li><strong>Identificación.</strong> Con dos técnicas: una lista de comprobación (el <em>Top 10</em> de Boehm y los tipos de riesgo del tema: de proyecto, técnicos y de negocio) y el análisis de lo que ya había pasado en los Sprints 1 a 3 (commits, retrospectivas y wiki). Así salieron <strong>17 riesgos</strong>, de R01 a R17, y para cada uno se anotó la <em>evidencia</em>: cuándo se había visto o por qué se esperaba.</li>
<li><strong>Análisis.</strong> Con la tabla <strong>SQAS-SEI</strong>. Sus escalas están pensadas para proyectos de años, así que las adaptamos a un proyecto de unos cuatro meses en sprints de dos semanas. Por ejemplo, una severidad <strong>Crítica</strong> es «una sprint review sin producto demostrable o un sprint entero de retraso», y una <strong>Seria</strong>, «varios días de retraso o una historia comprometida a medias».</li>
<li><strong>Priorización.</strong> Primero por nivel (IN, H, M, L, T) y, a igualdad, por <strong>exposición</strong> (probabilidad × severidad, de 1 a 25).</li>
<li><strong>Línea de corte</strong> debajo de los riesgos <strong>H</strong>: los IN y H tienen un plan detallado de reducción, supervisión y gestión, y los demás, una estrategia breve.</li>
</ul>
<h2>2. Gravedad e impacto de los riesgos principales</h2>
<p>Justificación de la probabilidad y la severidad de los riesgos que han estado por encima de la línea de corte en algún momento. Se indica el valor de la versión 1.1 (02/11, el primer plan completo) y, si cambió, el de la versión final 1.3 (08/12). La <a href="https://claude.ai/chat/gestion_de_riesgos">tabla completa de los 17 riesgos</a> está en el plan.</p>

Riesgo | Probabilidad: por qué | Severidad (impacto si ocurre): por qué | Nivel y exposición
-- | -- | -- | --
R01 Caducidad de los horarios GTFS | Frecuente al principio: los datos de Renfe solo cubren un mes y se actualizaban a mano, así que caducaban casi cada sprint (04/11, 21/11). Improbable desde US-033 (30/11): la app los descarga y valida sola, y los actuales valen hasta el 28/12, después del final del proyecto. | Crítica: sin horarios la aplicación no muestra ningún tren, así que una review se quedaría sin producto que enseñar. | IN (20) → L (4)
R02 Fuente en tiempo real no disponible | Probable al final del Sprint 3, porque todavía no había ninguna fuente conectada. Ocasional desde el 10/11, con el GTFS-RT de Renfe funcionando, aunque es un servicio externo que puede caerse o cambiar. | Era Crítica porque US-003 y US-024 dependían de ella. Bajó a Seria porque, si la fuente falla, la app sigue con los horarios planificados y avisa de que los datos son antiguos: solo queda a medias la parte de tiempo real. | IN (16) → M (9)
R03 Reparto desigual y dependencia de personas clave | Frecuente: la retrospectiva del Sprint 2 ya señaló una carga muy desigual. | Seria: si una persona concentra una parte y no puede seguir, nadie más sabe continuarla y la historia se queda a medias varios días. | H (15)
R04 Integración conflictiva | Frecuente: dos versiones del buscador de rutas a la vez (07/10), historial de main reescrito (25/10) y un merge roto (02/11). Todos trabajábamos sobre main. | Seria: el trabajo duplicado y los conflictos cuestan días, aunque el merge roto se arregló el mismo día. | H (15)
R05 Divergencia del código duplicado | Era Frecuente: entre el 22 y el 25/10, tres cambios se hicieron solo en files/backendAPI y no en files/Java. | Seria: dos versiones del mismo código que dan resultados distintos y hay que reconciliar. | H (15) → T (3), cerrado
R07 Alcance infraestimado | Probable: en el Sprint 2, US-003 se quedó a la mitad, y en el Sprint 4 hubo que retirar US-024. | Seria: es justo la definición de esa severidad, una historia comprometida que se queda a medias. | H (12)
R08 Menos disponibilidad de todo el equipo a la vez | Probable: los cinco cursamos el mismo grado, así que las entregas y los exámenes nos coinciden. | Seria: no falta una persona, baja la capacidad de todo el equipo en las mismas semanas, y eso son varios días de retraso. | H (12)
R09 Agotar la cuota de Git LFS | Era Probable: el límite de descarga daba para unas dos descargas completas de los horarios al mes, y cada stop_times.txt nuevo (273 MB) lo descargaban los cinco. | Seria: nadie podría clonar ni hacer pull de los horarios. | H (12) → T (3), cerrado
R10 Problemas del entorno y de versiones | Frecuente: errores del .classpath en el Sprint 1, springdoc incompatible con Spring Boot 4 y los problemas del 30/11. | Al principio era Menor (horas perdidas configurando Eclipse). Subió a Seria en la versión 1.2: el 30/11 varios miembros se quedaron sin horarios al hacer pull, la web estuvo hasta media hora sin mostrar nada y alguno ejecutaba una copia antigua del proyecto. | M (10) → H (15)


<hr>
<h4>5. Resumen</h4>
<ul>
<li>Se han identificado <strong>17 riesgos</strong>: ninguno intolerable, 5 altos, 6 medios, 4 bajos y 2 tolerables (R05 y R09, cerrados).</li>
<li>Los más graves ya no son técnicos: son de <strong>organización del equipo</strong>, reparto desigual (R03), integración conflictiva (R04), alcance (R07) y disponibilidad (R08), y los <strong>problemas de entorno</strong> (R10). Los cinco H reúnen casi la mitad de la exposición (apartado 2.2).</li>
<li>Las medidas con más efecto y menos coste son:
<ul>
<li>hacer <code>pull</code> antes de cada <code>push</code>, con commits pequeños y revisados por otra persona;</li>
<li>avisar al grupo de los cambios que afectan al arranque o a la configuración, y trabajar siempre sobre el clon;</li>
<li>ejecutar las pruebas antes de cada <code>push</code>;</li>
<li>consultar <code>/api/estado-datos</code> y el indicador «En vivo».</li>
</ul></li>
<li>La monitorización ya ha tenido efecto:
<ul>
<li>con las pruebas JUnit añadidas el 31/10, R06 bajó de H a M, y con 404 pruebas (08/12), a L;</li>
<li>al quitar <code>files/Java</code> (09/11), R05 se cierra;</li>
<li>con el GTFS-RT conectado (10/11) y el aviso de datos antiguos, R02 deja de ser intolerable (de IN a M);</li>
<li>con US-033 (30/11), R01 deja de ser intolerable (de IN a M, y a L el 08/12) y R09 se cierra al transferir el riesgo a Renfe.</li>
</ul></li>
<li>El plan es un documento vivo: se revisa en cada reunión semanal y se actualiza en cada review y retrospectiva.</li>
</ul>
<p>&lt;/details&gt;</p></body></html><!--EndFragment-->
</body>
</html># Gestión de riesgos

**Autor:** Diego Bañares Díez
**Fecha:** 13/12/2026

Este apartado recoge cómo hemos gestionado los riesgos del proyecto, una de las tareas de gestión que no forman parte de Scrum (apartado 3 de las instrucciones de la entrega, junto con las [[Revisiones técnicas formales](https://claude.ai/chat/revisiones_tecnicas_formales)](revisiones_tecnicas_formales)). Parte del [[Plan de Reducción, Supervisión y Gestión del Riesgo](https://claude.ai/chat/gestion_de_riesgos)](gestion_de_riesgos) (RSGR), cuya versión final (1.3) se incluye completa al final, y de su historial de versiones en la wiki.

## Índice

- [[1. Cómo se identificaron y valoraron](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#1-c%C3%B3mo-se-identificaron-y-valoraron)](#1-cómo-se-identificaron-y-valoraron)
- [[2. Gravedad e impacto de los riesgos principales](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#2-gravedad-e-impacto-de-los-riesgos-principales)](#2-gravedad-e-impacto-de-los-riesgos-principales)
- [[3. Planes de acción](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#3-planes-de-acci%C3%B3n)](#3-planes-de-acción)
- [[4. Seguimiento de los riesgos](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#4-seguimiento-de-los-riesgos)](#4-seguimiento-de-los-riesgos)
- [[5. Riesgos que se hicieron reales](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#5-riesgos-que-se-hicieron-reales)](#5-riesgos-que-se-hicieron-reales)
- [[6. Qué funcionó y qué no](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#6-qu%C3%A9-funcion%C3%B3-y-qu%C3%A9-no)](#6-qué-funcionó-y-qué-no)
- [[7. Plan de riesgos completo](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#7-plan-de-riesgos-completo)](#7-plan-de-riesgos-completo)

---

## 1. Cómo se identificaron y valoraron

Seguimos la **estrategia proactiva** y el proceso de **Boehm** visto en clase: primero la valoración del riesgo (identificación, análisis y priorización) y después su control (planificación, resolución y monitorización).

- **Identificación.** Con dos técnicas: una lista de comprobación (el *Top 10* de Boehm y los tipos de riesgo del tema: de proyecto, técnicos y de negocio) y el análisis de lo que ya había pasado en los Sprints 1 a 3 (commits, retrospectivas y wiki). Así salieron **17 riesgos**, de R01 a R17, y para cada uno se anotó la *evidencia*: cuándo se había visto o por qué se esperaba.
- **Análisis.** Con la tabla **SQAS-SEI**. Sus escalas están pensadas para proyectos de años, así que las adaptamos a un proyecto de unos cuatro meses en sprints de dos semanas. Por ejemplo, una severidad **Crítica** es «una sprint review sin producto demostrable o un sprint entero de retraso», y una **Seria**, «varios días de retraso o una historia comprometida a medias».
- **Priorización.** Primero por nivel (IN, H, M, L, T) y, a igualdad, por **exposición** (probabilidad × severidad, de 1 a 25).
- **Línea de corte** debajo de los riesgos **H**: los IN y H tienen un plan detallado de reducción, supervisión y gestión, y los demás, una estrategia breve.

## 2. Gravedad e impacto de los riesgos principales

Justificación de la probabilidad y la severidad de los riesgos que han estado por encima de la línea de corte en algún momento. Se indica el valor de la versión 1.1 (02/11, el primer plan completo) y, si cambió, el de la versión final 1.3 (08/12). La [[tabla completa de los 17 riesgos](https://claude.ai/chat/gestion_de_riesgos)](gestion_de_riesgos) está en el plan.

| Riesgo | Probabilidad: por qué | Severidad (impacto si ocurre): por qué | Nivel y exposición |
|---|---|---|---|
| **R01** Caducidad de los horarios GTFS | **Frecuente** al principio: los datos de Renfe solo cubren un mes y se actualizaban a mano, así que caducaban casi cada sprint (04/11, 21/11). **Improbable** desde US-033 (30/11): la app los descarga y valida sola, y los actuales valen hasta el 28/12, después del final del proyecto. | **Crítica**: sin horarios la aplicación no muestra ningún tren, así que una review se quedaría sin producto que enseñar. | IN (20) → **L (4)** |
| **R02** Fuente en tiempo real no disponible | **Probable** al final del Sprint 3, porque todavía no había ninguna fuente conectada. **Ocasional** desde el 10/11, con el GTFS-RT de Renfe funcionando, aunque es un servicio externo que puede caerse o cambiar. | Era **Crítica** porque US-003 y US-024 dependían de ella. Bajó a **Seria** porque, si la fuente falla, la app sigue con los horarios planificados y avisa de que los datos son antiguos: solo queda a medias la parte de tiempo real. | IN (16) → **M (9)** |
| **R03** Reparto desigual y dependencia de personas clave | **Frecuente**: la retrospectiva del Sprint 2 ya señaló una carga muy desigual. | **Seria**: si una persona concentra una parte y no puede seguir, nadie más sabe continuarla y la historia se queda a medias varios días. | **H (15)** |
| **R04** Integración conflictiva | **Frecuente**: dos versiones del buscador de rutas a la vez (07/10), historial de `main` reescrito (25/10) y un merge roto (02/11). Todos trabajábamos sobre `main`. | **Seria**: el trabajo duplicado y los conflictos cuestan días, aunque el merge roto se arregló el mismo día. | **H (15)** |
| **R05** Divergencia del código duplicado | Era **Frecuente**: entre el 22 y el 25/10, tres cambios se hicieron solo en `files/backendAPI` y no en `files/Java`. | **Seria**: dos versiones del mismo código que dan resultados distintos y hay que reconciliar. | H (15) → **T (3), cerrado** |
| **R07** Alcance infraestimado | **Probable**: en el Sprint 2, US-003 se quedó a la mitad, y en el Sprint 4 hubo que retirar US-024. | **Seria**: es justo la definición de esa severidad, una historia comprometida que se queda a medias. | **H (12)** |
| **R08** Menos disponibilidad de todo el equipo a la vez | **Probable**: los cinco cursamos el mismo grado, así que las entregas y los exámenes nos coinciden. | **Seria**: no falta una persona, baja la capacidad de todo el equipo en las mismas semanas, y eso son varios días de retraso. | **H (12)** |
| **R09** Agotar la cuota de Git LFS | Era **Probable**: el límite de descarga daba para unas dos descargas completas de los horarios al mes, y cada `stop_times.txt` nuevo (273 MB) lo descargaban los cinco. | **Seria**: nadie podría clonar ni hacer `pull` de los horarios. | H (12) → **T (3), cerrado** |
| **R10** Problemas del entorno y de versiones | **Frecuente**: errores del `.classpath` en el Sprint 1, springdoc incompatible con Spring Boot 4 y los problemas del 30/11. | Al principio era **Menor** (horas perdidas configurando Eclipse). Subió a **Seria** en la versión 1.2: el 30/11 varios miembros se quedaron sin horarios al hacer `pull`, la web estuvo hasta media hora sin mostrar nada y alguno ejecutaba una copia antigua del proyecto. | M (10) → **H (15)** |

## 3. Planes de acción

Cada riesgo por encima de la línea de corte tiene una **estrategia** (evitar, controlar, asumir o transferir) y tres planes: **reducción** (para que no ocurra), **supervisión** (cómo saber si está pasando) y **gestión** (qué hacer si ocurre). Resumen de los principales; el detalle está en el [[plan completo](https://claude.ai/chat/487108b3-3ed5-49cf-81c0-88ba4535b50a#7-plan-de-riesgos-completo)](#7-plan-de-riesgos-completo):

| Riesgo | Estrategia | Reducción | Supervisión (alarma) | Gestión (contingencia) |
|---|---|---|---|---|
| R01 | Controlar | Descarga automática del GTFS al arrancar y cada día a las 04:00, con validación antes de usarlo (US-033) | `GET /api/estado-datos` en cada reunión; alarma si está `POR_CADUCAR`, `CADUCADO` o `SIN_DATOS` | Copiar los `.txt` a mano en `data/` o hacer la demo con una fecha dentro del periodo válido |
| R02 | Controlar, con alternativa | Fuente aislada en `ClienteApiRenfe` detrás de `FuenteDatosExterna`; reintento a los 10 s | Indicador «En vivo» en ámbar si los datos tienen más de 2 minutos (US-032) | Seguir con los horarios planificados y mostrar la antigüedad del último dato |
| R03 | Controlar | Un responsable por historia desde el planning y revisión de cada cambio por otra persona | Avance semanal en el diario; alarma si alguien no avanza a mitad de sprint | Reasignar tareas a mitad de sprint; quien revisaba una parte la continúa |
| R04 | Evitar y controlar | `pull` antes de empezar y antes de cada `push`, commits pequeños, pruebas antes de subir y no hacer *force push* en `main` | Conflictos al hacer `pull`, `main` sin compilar y trabajo duplicado detectado en la reunión | Decidir en la reunión qué versión se queda y documentarlo |
| R07 | Controlar | Primero las historias Must, dividir las grandes y planificar con la velocidad real | Alarma si a mitad de sprint está hecho menos del 40 % | Sacar del sprint las Should menos avanzadas y reflejarlo en la review |
| R08 | Controlar y asumir | Marcar en el planning las semanas de exámenes y comprometer menos puntos en ellas; un suplente por historia | Calendario de las demás asignaturas en cada planning | Reducir el alcance antes que retrasar las Must |
| R10 | Controlar | Avisar al grupo de cambios de arranque o configuración, trabajar siempre sobre el clon y «arranca desde un clon limpio» en la definición de terminado | Arrancar la app tras cada `pull` con cambios de configuración | Comprobar en Eclipse qué proyecto se ejecuta, esperar a la descarga y corregir la configuración |

Los dos riesgos cerrados se resolvieron con su estrategia: **R05** se **evitó** dejando una sola copia del código (09/11), y **R09** se **transfirió** a Renfe al dejar de guardar los horarios en el repositorio y descargarlos de su web (30/11). El resto (de R11 a R17, y R06 desde que bajó) tiene una estrategia breve en el apartado 3.10 del plan.

## 4. Seguimiento de los riesgos

**Versiones del plan.** El plan se ha ido actualizando cuando cambiaba algo en el proyecto, y cada versión dice qué ha cambiado y por qué:

| Versión | Fecha | Quién | Cambios principales |
|---|---|---|---|
| 1.0 | 02/11/2026 (final del Sprint 3) | Íñigo | Primer plan: identificación, escalas SQAS-SEI adaptadas, línea de corte y planes para los riesgos IN y H. |
| 1.1 | 02/11/2026 | Íñigo | R06 baja de H a M con las primeras pruebas JUnit (31/10–01/11); la planificación temporal pasa al Sprint 4. |
| 1.2 | 30/11/2026 (final del Sprint 5) | Pit | R01 baja de IN a M con la descarga automática (US-033); R09 se cierra al quitar Git LFS; R10 sube de M a H por los problemas de entorno del 30/11. |
| 1.3 | 08/12/2026 (Sprint 6) | Rodrigo | R02 baja de IN a M con la fuente en tiempo real conectada; R01 y R06 bajan a L; R05 se cierra; se recalcula la proporción de Pareto y se enlazan al plan los riesgos del Sprint 5 Planning. Recoge lo que pidió el acta del grupo Taller. |
| Ajustes | 06 y 12/12/2026 | Sergio | Criterios de US-010 actualizados y prioridades de las estrategias de R07 y R08 con MoSCoW, como el resto del backlog. |

**Cómo cambió el nivel de cada riesgo** (en negrita, los cambios):

| Riesgo | 1.0 (02/11) | 1.1 (02/11) | 1.2 (30/11) | 1.3 (08/12) |
|---|:-:|:-:|:-:|:-:|
| R01 Caducidad de los horarios | IN | IN | **M** | **L** |
| R02 Tiempo real no disponible | IN | IN | IN | **M** |
| R03 Reparto desigual | H | H | H | H |
| R04 Integración conflictiva | H | H | H | H |
| R05 Código duplicado | H | H | H | **T (cerrado)** |
| R06 Pruebas insuficientes | H | **M** | M | **L** |
| R07 Alcance infraestimado | H | H | H | H |
| R08 Disponibilidad del equipo | H | H | H | H |
| R09 Cuota de Git LFS | H | H | **T (cerrado)** | T (cerrado) |
| R10 Entorno y versiones | M | M | **H** | H |
| R11 a R15 | M | M | M | M |
| R16 y R17 | L | L | L | L |
| **Total** | 2 IN, 7 H | 2 IN, 6 H | 1 IN, 6 H | **0 IN, 5 H** |

**Cómo se hizo el seguimiento en el día a día:**

- **En las reuniones.** El plan prevé repasar en cada reunión semanal los riesgos H (unos 5 minutos) y consultar `/api/estado-datos` para R01. Desde el Sprint 4 hubo reuniones cortas, además de la comunicación diaria por Discord.
- **En cada review y retrospectiva.** Las retrospectivas recogen qué cambió en los riesgos durante el sprint. En la del Sprint 6 (15/12) se hizo la revisión final con la versión 1.3: siguen altos R03, R04, R07, R08 y R10.
- **En cada planning.** Desde el Sprint 3, los plannings tienen un apartado «Riesgos principales» con los que más afectan a ese sprint. Desde el Sprint 5 los nombran con su ID del plan (por ejemplo, R07 y R11).
- **Con indicadores en la propia aplicación.** Dos riesgos se vigilan desde la app: R01 con `/api/estado-datos` y el aviso de horarios a punto de caducar, y R02 con el indicador «En vivo».

## 5. Riesgos que se hicieron reales

Varios riesgos llegaron a ocurrir. Así reaccionamos:

| Riesgo | Qué pasó | Qué hicimos |
|---|---|---|
| R03 | Reparto muy desigual en el Sprint 2. | En los Sprints 3 a 5, el planning asignó tareas a cada persona como medida temporal. En el Sprint 6 el equipo ya se autoorganizó desde el Kanban. |
| R04 | Buscador de rutas reescrito por dos personas a la vez (07/10) y `index.html` con un conflicto sin resolver tras un `pull` desde una copia antigua (02/11). | Se descartó una de las dos versiones y `main` se restauró el mismo día. El plan llevó a la review del Sprint 3 las medidas para todo el equipo: `pull` antes de cada `push`, revisión cruzada de commits y no hacer *force push* en `main`. |
| R12 | Se subió la carpeta `.metadata` de Eclipse con datos del navegador interno (23/10). | Se eliminó del historial (25/10) y se añadió al `.gitignore`. |
| R05 | Cambios hechos solo en una de las dos copias del código (22–25/10). | Se aplicó la estrategia de evitarlo: se quitó la versión de terminal y quedó una única copia (09/11). |
| R01 | Los horarios caducaban cada pocas semanas y, en el Sprint 5, los del repositorio caducaron (21/11). | Primero se cambiaban a mano. Después, US-033 automatizó la descarga (30/11) y el riesgo bajó de IN a L. |
| R07 | El Sprint 4 comprometió 42 puntos, demasiados. | Se aplicó la contingencia del plan: US-024 salió del sprint y se presentó en la review como trabajo pendiente, en vez de enseñarla a medias. |
| R10 | El 30/11, tras el `pull` de US-033, varios miembros se quedaron sin horarios, la web tardaba en mostrar datos y alguno ejecutaba una copia antigua. | Se subió R10 a H, la web pasó a recargarse sola al terminar la descarga, se corrigió la propiedad de Spring Boot 4 y se añadió «arranca desde un clon limpio» a la definición de terminado. |

## 6. Qué funcionó y qué no

**Funcionó:**
- **Los riesgos técnicos más graves bajaron de verdad**, y no solo en el papel: R01, R02, R05, R06 y R09 bajaron porque se hizo algo concreto (US-033, el GTFS-RT, quitar `files/Java` y las 404 pruebas). Al final del proyecto no queda ningún riesgo intolerable.
- **Anotar la evidencia** de cada riesgo obligó a basar la probabilidad en lo que ya había pasado y no en intuiciones.
- **Llevar dos riesgos dentro de la propia app** (R01 y R02) hace que cualquiera los vea sin abrir el plan.

**No funcionó tan bien:**
- **El plan llegó tarde.** En los Sprints 1 y 2 no hubo registro formal de riesgos, y la primera versión es del 02/11, al final del Sprint 3.
- **Al principio no se revisaba con regularidad.** La retrospectiva del Sprint 4 dice que la gestión de riesgos «no se llevó a cabo con la regularidad necesaria» y propone revisarla durante todo el sprint, no solo en el planning.
- **Plannings y plan desconectados.** El Sprint 5 Planning tenía una tabla de riesgos que no correspondía con el plan; lo señaló el acta del grupo Taller y se corrigió en la versión 1.3.
- **Los riesgos de organización no bajaron.** R03, R04, R07 y R08 han sido H todo el proyecto. Las medidas los contuvieron, pero son riesgos propios de un equipo de cinco estudiantes trabajando sobre la misma rama y con el mismo calendario.

## 7. Plan de riesgos completo

Documento original: [[Gestión de riesgos](https://claude.ai/chat/gestion_de_riesgos)](gestion_de_riesgos)

<details>
<summary><b>Ver el plan de riesgos completo (versión 1.3)</b></summary>

### Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)

**Proyecto:** RENFE-IS-1, plataforma de movilidad de Cercanías Madrid
**Autor:** Íñigo Cueto Hernández
**Actualización 1.2:** Pedro
**Actualización 1.3:** Rodrigo
**Versión:** 1.3 (08/12/2026, sprint 6)

**Cambios respecto a la 1.2:** R02 baja de IN a M porque ya hay fuente en tiempo real (GTFS-RT de Renfe, integrada desde el 10/11) con aviso de datos antiguos; R05 se cierra porque `files/Java` se eliminó el 09/11 y solo queda `files/backendAPI`; R01 baja de M a L porque la descarga automática ha funcionado y los horarios actuales valen hasta el 28/12, después del final del proyecto; R06 baja de M a L con 404 pruebas automáticas sin servicios externos; se hace el cambio de propiedad de R10 previsto para el sprint 6, se añade la proporción de Pareto (apartado 2.2) y se marcan como hechas las acciones del sprint 4 ya cumplidas (apartado 4).

**Cambios respecto a la 1.1:** R01 baja de IN a M porque la app ya descarga y valida los horarios sola (US-033); R09 se cierra al dejar de usar Git LFS; R10 sube de M a H por los problemas de entorno del 30/11 (horarios borrados al hacer `pull`, copias antiguas del proyecto y una propiedad de Spring Boot 4 que ya no funciona), y se le añade plan propio (apartado 3.9).

**Cambios respecto a la 1.0:** R06 baja de H a M tras añadirse pruebas JUnit (31/10–01/11), y la planificación temporal pasa al sprint 4 porque el sprint 3 termina el 03/11.

---

#### 1. Introducción

Este documento recoge la gestión de riesgos del proyecto siguiendo la **estrategia proactiva** y el proceso de **Boehm** visto en clase:

- **Valoración del riesgo:** identificación, análisis y priorización (apartado 2).
- **Control del riesgo:** planificación, resolución y monitorización (apartados 3 y 4).

##### 1.1 Identificación

Los riesgos se han identificado con dos técnicas:

1. **Lista de comprobación:** el *Top 10* de Boehm y los tipos de riesgo del tema (proyecto, técnicos y de negocio).
2. **Análisis de lo ocurrido** en los sprints 1 y 2 y en lo que va del 3: historial de commits, retrospectivas y wiki. Varios riesgos de este plan ya se han hecho reales al menos una vez; se indica en la columna *Evidencia*.

##### 1.2 Escalas utilizadas

Se usa la tabla **SQAS-SEI**. Sus escalas originales están pensadas para proyectos de años (frecuencia anual, retrasos de meses), así que se han **adaptado a la duración de este proyecto**, de unos cuatro meses en sprints de dos semanas.

**Probabilidad**

| Nivel | Significado en este proyecto | Valor |
|---|---|:-:|
| Frecuente | Ya ha ocurrido varias veces u ocurrirá en casi todos los sprints | 5 |
| Probable | Se espera que ocurra al menos una vez antes del final | 4 |
| Ocasional | Puede ocurrir alguna vez | 3 |
| Remota | Poco probable, aunque concebible | 2 |
| Improbable | Probabilidad prácticamente nula | 1 |

**Severidad (consecuencias)**

| Nivel | Significado en este proyecto | Valor |
|---|---|:-:|
| Catastrófica | No se puede entregar el proyecto o se pierde de forma definitiva una funcionalidad principal (rutas, llegadas) | 5 |
| Crítica | Una sprint review sin producto demostrable, o retraso de un sprint completo | 4 |
| Seria | Retraso de varios días o una historia comprometida queda a medias | 3 |
| Menor | Retraso de horas o de un día; molestia sin efecto en el sprint | 2 |
| Despreciable | Sin efecto apreciable | 1 |

**Nivel de riesgo (SQAS-SEI)**

| Severidad \ Probabilidad | Frecuente | Probable | Ocasional | Remota | Improbable |
|---|:-:|:-:|:-:|:-:|:-:|
| **Catastrófica** | IN | IN | IN | H | M |
| **Crítica** | IN | IN | H | M | L |
| **Seria** | H | H | M | L | T |
| **Menor** | M | M | L | T | T |
| **Despreciable** | M | L | T | T | T |

T = Tolerable · L = Bajo · M = Medio · H = Alto · IN = Intolerable

Como segundo criterio de orden se usa la **exposición al riesgo**, igual a probabilidad × severidad con los valores de 1 a 5 de las tablas anteriores.

---

#### 2. Priorización de riesgos del proyecto

##### 2.1 Riesgos identificados y analizados

Ordenados por nivel de riesgo y, a igualdad, por exposición.

| ID | Riesgo | Tipo | Evidencia | Probabilidad | Severidad | Nivel | Exp. |
|---|---|---|---|---|---|:-:|:-:|
| R03 | **Reparto desigual del trabajo y dependencia de personas clave.** Si una persona concentra una parte, nadie más sabe continuarla | Proyecto (personal) | En el sprint 2 la carga de trabajo se repartió de forma desigual (señalado en la retrospectiva) | Frecuente | Seria | **H** | 15 |
| R04 | **Integración conflictiva.** Trabajo duplicado, cambios simultáneos sobre el mismo código y reescritura del historial | Proyecto (planificación, participantes) | 07/10: dos versiones del buscador de rutas a la vez. 25/10: US-023 empezada por quien no la tenía asignada. 25/10: historial de `main` reescrito | Frecuente | Seria | **H** | 15 |
| R10 | **Problemas del entorno y de versiones.** Eclipse, Maven, dependencias incompatibles, copias locales desactualizadas y cambios de configuración que afectan a todos | Técnico (tecnologías desconocidas) | Errores de `.classpath` en el sprint 1; springdoc 2.x incompatible con Spring Boot 4. **30/11:** tras el `pull` de US-033 se borraron los horarios locales y la app arrancaba sin datos, y la web no se actualizaba al terminar la descarga (hasta media hora sin mostrar nada); en Eclipse se estaba ejecutando una copia antigua descargada como ZIP de GitHub (con punteros de Git LFS en vez de los horarios), y se vio que `server.error.include-message` ya no funciona en Spring Boot 4 (ahora es `spring.web.error.include-message`), por lo que la API no devuelve los mensajes de error | Frecuente | Seria | **H** | 15 |
| R07 | **Alcance infraestimado.** El sprint compromete más de lo que se puede terminar | Proyecto y producto (planificación) | Sprint 2: se trabajó en historias fuera del backlog y US-003 quedó al 50 %. Sprint 3: 65 puntos, con US-010 de 13 | Probable | Seria | **H** | 12 |
| R08 | **Menos disponibilidad de todo el equipo a la vez.** Todos cursamos el mismo grado, así que las entregas y exámenes de las demás asignaturas nos coinciden; a eso se suman ausencias puntuales (enfermedad) | Proyecto (personal) | Las semanas con más carga son las mismas para los cinco | Probable | Seria | **H** | 12 |
| R02 | **Fuente en tiempo real no disponible o inestable.** La fuente de Renfe no responde, cambia de formato o no da posiciones o retrasos para todas las líneas (US-003, US-024) | Técnico (componente externo, tecnología desconocida) | Al final del sprint 3 no había fuente conectada. **Desde el 10/11** la app lee el GTFS-RT de Renfe (posiciones, retrasos y avisos), lo pide cada 20 s y, si falla, reintenta a los 10 s; la web marca los datos antiguos (indicador «En vivo» en ámbar a partir de 2 minutos, US-032) y sigue mostrando los horarios planificados. Sigue dependiendo de un servicio externo que puede caerse o cambiar de formato | Ocasional | Seria | M | 9 |
| R11 | **Código que el equipo no entiende.** Generado con IA o escrito por otra persona sin explicarlo | Técnico (mantenimiento) | Señalado en la retrospectiva del sprint 2 | Ocasional | Seria | M | 9 |
| R12 | **Exposición de información sensible en el repositorio público.** Contraseñas, cookies, claves | Proyecto / técnico | 23/10: se subió `.metadata` de Eclipse con datos del navegador interno (ya eliminado del historial) | Ocasional | Seria | M | 9 |
| R13 | **Interfaz que no se ajusta al usuario.** Difícil de usar, no responsive o no accesible (Boehm: desarrollo erróneo del interfaz de usuario) | Técnico (interfaz) | Primer prototipo de web del 22-25/10, sin revisar con usuarios | Ocasional | Seria | M | 9 |
| R14 | **Rendimiento insuficiente al desplegar.** El backend carga unos 270 MB de horarios en memoria; un servidor gratuito puede no tener RAM suficiente | Técnico (rendimiento) | En local arranca en unos 5 s; no se ha probado en ningún servidor | Ocasional | Seria | M | 9 |
| R15 | **Producto sin valor diferencial** frente a las apps existentes (Renfe Cercanías, Google Maps, Moovit) | Negocio (mercado) | Ya existen | Frecuente | Despreciable (proyecto académico) | M | 5 |
| R06 | **Regresiones por pruebas automáticas insuficientes.** Un cambio rompe algo que funcionaba y no se detecta hasta la review | Técnico (verificación) | Las pruebas JUnit se quitaron en el sprint 1 y volvieron el 31/10. **08/12:** 404 pruebas de todo el backend (`mvnw.cmd test`), sin acceso a Internet ni a servicios externos. Siguen sin pruebas de extremo a extremo de la web, y los 5 trayectos comprobados con horarios oficiales están en `Won't` | Remota | Seria | L | 6 |
| R16 | **Cambios de requisitos o de alcance.** Nuevas épicas o indicaciones del profesor | Proyecto y producto | 24/10: se añadió la EP-10 (frontend) | Ocasional | Menor | L | 6 |
| R17 | **Uso de material de terceros sin licencia o sin citar** | Negocio (legal) | El mapa SVG del frontend no indica su fuente | Ocasional | Menor | L | 6 |
| R01 | **Caducidad de los horarios GTFS.** Los datos de Renfe solo cubren un mes; si caducan, la aplicación no muestra trenes | Técnico (recursos de datos) | Los primeros datos caducaban el 04/11 y los siguientes el 21/11; se actualizaban a mano. **30/11, mitigado con US-033:** la app descarga, valida y cambia el GTFS sola al arrancar y cada día a las 04:00, con 7 días de margen, y avisa en la web y en `/api/estado-datos`. **08/12:** la descarga automática ha funcionado y los horarios actuales valen hasta el 28/12, después del final del proyecto (15/12) | Improbable | Crítica | L | 4 |
| R05 | **Divergencia del código duplicado.** Las clases estaban copiadas en `files/Java` y en `files/backendAPI`, y los cambios se hacían solo en una de las dos | Técnico (diseño, mantenimiento) | Entre el 22 y el 25/10, tres cambios se hicieron solo en `files/backendAPI`. **09/11, cerrado:** se quitó la versión de terminal (`files/Java`) y solo queda una copia del código, en `files/backendAPI` | Improbable | Seria | T | 3 |
| R09 | **Agotar la cuota de Git LFS.** Nadie puede clonar ni hacer `pull` de los horarios | Proyecto (recursos) | Límite de descarga mensual indicado en el README. El 25/10 se subió un `stop_times.txt` nuevo de 273 MB que descarga cada miembro. **30/11, cerrado:** US-033 deja de versionar los horarios y quita Git LFS; se descargan de Renfe (riesgo transferido) | Improbable | Seria | T | 3 |

##### 2.2 Línea de corte

Según SQAS-SEI, los riesgos **IN** deben gestionarse obligatoriamente. Los **H** deberían controlarse, supervisarse y tener plan de contingencia. Por eso la línea de corte se sitúa **debajo de los riesgos H**: los riesgos IN y H tienen plan detallado en el apartado 3.

**Proporción de Pareto (08/12).** Sin contar los dos riesgos cerrados (R05 y R09), quedan 15 riesgos abiertos con una exposición total de 141:

| Riesgos abiertos | Proporción de riesgos | Exposición | Proporción de la exposición |
|---|:-:|:-:|:-:|
| R03, R04 y R10 (los 3 primeros) | 20 % | 45 | 32 % |
| Los 5 riesgos H (R03, R04, R10, R07 y R08) | 33 % | 69 | 49 % |
| Los 10 primeros (hasta los M de exposición 9) | 67 % | 114 | 81 % |

En la versión 1.2, los cinco primeros (R02, R03, R04, R05 y R10) eran el 31 % de los 16 riesgos abiertos y reunían el 45 % de la exposición (76 de 170). Ahora el riesgo está más repartido que en un 80/20: los riesgos técnicos más graves (R01, R02, R05) se han reducido, y lo que queda arriba son riesgos de organización del equipo y del entorno. Por eso en **todas** las reuniones se repasan los cinco H, que reúnen casi la mitad de la exposición.

R01, R02, R05 y R09 conservan su apartado (3.1, 3.2, 3.5 y 3.8) aunque ya están por debajo de la línea de corte: R01 y R02 porque de ellos depende la demo de cada review, y R05 y R09 para dejar constancia de cómo se cerraron. Los demás riesgos M, L y T tienen una estrategia breve en el apartado 3.10.

---

#### 3. Reducción, supervisión y gestión del riesgo

Para cada riesgo se indica:

- la **estrategia** (evitar, controlar, asumir o transferir);
- la **reducción** (pasos para que no ocurra);
- la **supervisión** (cómo sabremos si se está haciendo real);
- la **gestión** (plan de contingencia si ocurre).

##### 3.1 R01 — Caducidad de los horarios GTFS (L desde el 08/12; IN hasta el 30/11)

**Estrategia:** controlar. Desde US-033 (30/11) la reducción es automática.

**3.1.1 Reducción**
- **Descarga automática** del GTFS de Renfe (`renfe.gtfs.url`) al arrancar y cada día a las 04:00, si quedan menos de 7 días de validez o la copia tiene más de una semana.
- **Validación antes de usarlo:** archivos obligatorios, mínimo de estaciones y viajes, que no esté caducado y que no tenga muchos menos viajes que el actual. Si falla, se siguen usando los horarios anteriores y se reintenta al día siguiente.
- La copia buena se guarda en `files/backendAPI/data/gtfs_descargado/` y se usa al arrancar aunque Renfe no responda.
- La web muestra un aviso si quedan menos de 3 días o los horarios han caducado, y se recarga sola cuando terminan de descargarse.
- Los horarios ya no se suben al repositorio (ver R09).

**3.1.2 Supervisión**
- Indicador: `GET /api/estado-datos` (estado, `validoHasta`, `ultimoError`). Se revisa en cada reunión semanal.
- Alarma: estado `POR_CADUCAR`, `CADUCADO` o `SIN_DATOS`, un `ultimoError` repetido varios días, o una review prevista fuera del periodo de validez.

**3.1.3 Gestión**
- Si Renfe cambia la dirección del archivo, actualizar `renfe.gtfs.url` en `application.properties`.
- Si no se puede descargar, copiar a mano los `.txt` del GTFS en `files/backendAPI/data/`: la app los usa al arrancar si no hay copia descargada.
- Si Renfe no publica datos nuevos a tiempo, hacer la demo con una fecha dentro del periodo válido, con el parámetro `salida` de la API, y avisar en la review de que son horarios de esas fechas.

##### 3.2 R02 — Fuente en tiempo real no disponible o inestable (M desde el 08/12; era IN)

**Estrategia:** controlar, con alternativa preparada. **La fuente está conectada desde el 10/11.**

**3.2.1 Reducción**
- Hecho: se usa el **GTFS-RT de Renfe** en JSON (`renfe.api.url.posiciones`, `.horarios` e `.incidencias` en `application.properties`), con posiciones de los trenes, retrasos por parada y avisos oficiales.
- Hecho: la fuente está aislada en `ClienteApiRenfe`, que implementa la interfaz `FuenteDatosExterna`. Si cambia, solo cambia esa clase.
- Hecho: `ActualizadorTiempoReal` pide los datos cada 20 s, con límite de espera, y si falla reintenta a los 10 s sin parar la app.

**3.2.2 Supervisión**
- Antigüedad del último dato: la web muestra la hora de los datos de Renfe (TT-003.6) y el indicador «En vivo» pasa a ámbar si tienen más de 2 minutos (US-032).
- Alarma: indicador en ámbar durante mucho rato, errores repetidos de descarga en la consola del backend o trenes sin posición en el mapa.

**3.2.3 Gestión**
- Si la fuente falla, la aplicación sigue funcionando con los **horarios planificados** y muestra la antigüedad del último dato real.
- Si Renfe cambia el formato o la dirección, adaptar `GtfsRtJsonDto` y `ClienteApiRenfe`, o las URL de `application.properties`.
- Si Renfe no responde el día de una review, se hace la demo con los horarios planificados y se explica el aviso de datos antiguos.

##### 3.3 R03 — Reparto desigual y dependencia de personas clave (H)

**Estrategia:** controlar.

**3.3.1 Reducción**
- Cada historia tiene un responsable desde la planificación. Ya se hace en el sprint 3, con 13 puntos por persona.
- **Formación cruzada:** cada cambio lo revisa otra persona (punto 5 de la definición de terminado del sprint 3), y quien revisa debe poder explicarlo.
- En la reunión semanal, cada uno explica brevemente lo que ha hecho.

**3.3.2 Supervisión**
- Avance de cada historia cada semana, a partir del diario de trabajo de la wiki.
- Alarma: alguien sin avances a mitad del sprint.

**3.3.3 Gestión**
- Reasignar tareas en la reunión de mitad de sprint.
- Si alguien deja el proyecto, la persona que revisaba su parte la continúa.

##### 3.4 R04 — Integración conflictiva (H)

**Estrategia:** evitar en lo posible y controlar el resto.

**3.4.1 Reducción**
Todo el equipo trabaja directamente en `main` (no se usan ramas), así que la integración depende de cómo se sube cada cambio:
- Hacer `git pull` **antes de empezar** a trabajar y **justo antes de cada** `git push`, y resolver los conflictos en local.
- Commits pequeños y frecuentes, cada uno con un solo cambio y un mensaje que diga qué historia toca. Cuanto más tiempo pasa sin subir, más conflictos.
- Ejecutar las pruebas antes de cada `git push`, para no dejar `main` rota a los demás.
- En GitHub, **bloquear el *force push* en `main`** (*Settings → Branches*). No obliga a usar ramas, pero impide que se reescriba el historial de todos.
- Avisar en el grupo antes de modificar código o historias de otra persona, y tener visible quién trabaja en qué (tablero del sprint o issues).
- Revisión cruzada sin ramas: otra persona revisa los commits de cada historia en GitHub, donde se puede comentar cada commit, o en la reunión semanal.

**3.4.2 Supervisión**
- Número de conflictos al hacer `pull` y de veces que `main` queda sin compilar o con pruebas fallando.
- Commits de cada historia que nadie ha revisado.
- Trabajo duplicado detectado en la reunión semanal.

**3.4.3 Gestión**
- Si dos personas han hecho lo mismo, se decide en la reunión qué versión se queda y se documenta.
- Si hay que reescribir el historial (por ejemplo, para borrar información sensible, R12), un administrador desactiva un momento el bloqueo del *force push* y se avisa a todos con los pasos para recuperar su copia: `git fetch` y `git reset --hard origin/main`, después de guardar sus cambios locales.

##### 3.5 R05 — Divergencia del código duplicado (T; cerrado el 09/11)

**Estrategia:** evitar. **Aplicada el 09/11.**

Se hizo la medida prevista: dejar **una única copia** del código. Se quitó la versión de terminal (`files/Java`) y sus datos pasaron al backend, así que todo el código está en `files/backendAPI` y ya no hay dos carpetas que puedan divergir. El riesgo se mantiene en la tabla solo para dejar constancia.

##### 3.6 R07 — Alcance infraestimado (H)

**Estrategia:** controlar.

**3.6.1 Reducción**
- Terminar primero las historias Must y después las Should.
- Dividir las historias grandes en tareas, como US-010 (13 puntos).
- Hacer la integración conjunta a mitad de sprint, como ya prevé la planificación del sprint 3.
- Planificar con lo que realmente se terminó en el sprint anterior (velocidad), no con lo que se querría hacer.

**3.6.2 Supervisión**
- Puntos terminados a mitad de sprint.
- Alarma: menos del 40 % hecho a mitad de sprint.

**3.6.3 Gestión**
- Sacar del sprint las historias Should menos avanzadas y llevarlas al siguiente, y entregar completas las Must.
- Que quede reflejado en la review como trabajo pendiente.

##### 3.7 R08 — Menos disponibilidad de todo el equipo a la vez (H)

**Estrategia:** controlar y asumir lo inevitable.

Al compartir calendario, el riesgo no es que falte una persona, sino que baje la capacidad de todo el equipo en las mismas semanas. La ventaja es que esas semanas se conocen de antemano.

**3.7.1 Reducción**
- Marcar en la planificación las semanas con entregas o exámenes de otras asignaturas, y comprometer menos puntos en los sprints que las incluyan.
- Adelantar el trabajo de esas semanas: terminar las historias Must antes y dejar para después las tareas que se pueden aplazar (estilos, mejoras).
- Para ausencias individuales (enfermedad), cada historia tiene un **suplente**: la persona que la revisa.

**3.7.2 Supervisión**
- Revisión del calendario de las demás asignaturas al planificar cada sprint.
- Avisos en el grupo si alguien va a faltar.

**3.7.3 Gestión**
- Si la carga de otras asignaturas impide avanzar, se reduce el alcance del sprint (ver 3.6.3) en vez de retrasar las historias Must.
- Si falta una persona, el suplente continúa su historia.

##### 3.8 R09 — Agotar la cuota de Git LFS (T; cerrado el 30/11)

**Estrategia:** transferir. **Aplicada el 30/11 con US-033.**

Se ha hecho la medida prevista en la versión 1.1: dejar de versionar los horarios y descargarlos directamente de Renfe. Desde US-033 los `.txt` del GTFS no están en el repositorio y se ha quitado Git LFS (`.gitattributes`, `.gitignore` y README), así que el riesgo ya no depende de la cuota de GitHub.

Queda un efecto secundario que se gestiona en R10: al hacer `git pull` de ese cambio, Git borra los horarios de la copia local de cada miembro, y la primera vez la app tiene que descargarlos (alrededor de un minuto, con Internet).

##### 3.9 R10 — Problemas del entorno y de versiones (H; era M hasta el 30/11)

**Estrategia:** controlar.

**3.9.1 Reducción**
- **Avisar al grupo** (y en la reunión diaria o semanal) de cualquier commit que cambie cómo se arranca la app, de dónde salen los datos o la configuración, explicando qué tiene que hacer cada uno después del `pull`.
- Trabajar **siempre sobre el clon de Git**: no usar "Download ZIP" de GitHub ni copias antiguas del proyecto.
- Añadir a la definición de terminado: **"la aplicación arranca desde un clon limpio"**.
- Documentar en el README las versiones (JDK, Spring Boot, springdoc), los pasos de importación en Eclipse y qué pasa en el primer arranque (descarga de los horarios).
- Al cambiar de versión de una dependencia, revisar sus notas de migración (por ejemplo, las propiedades que Spring Boot 4 ha renombrado).
- La web se recarga sola cuando terminan de descargarse los horarios (30/11), para no parecer rota durante el primer arranque.

**3.9.2 Supervisión**
- Tras cada `pull` con cambios de configuración o de datos, arrancar la app y abrir la web.
- Alarma: la app arranca con `AVISO: no hay horarios` y la web sigue con "No hay horarios cargados" pasados unos minutos; avisos de propiedades obsoletas al arrancar; o mensajes de error genéricos en la web ("Bad Request", "Conflict") en lugar de los del servidor.

**3.9.3 Gestión**
- Comprobar en Eclipse (*Properties → Resource → Location*) que se ejecuta el proyecto del clon y no una copia antigua; si no, quitarlo del workspace e importar `files/backendAPI` del clon.
- Esperar a la descarga inicial de los horarios (alrededor de un minuto) o consultar `/api/estado-datos`.
- Corregir la configuración afectada (por ejemplo, `server.error.include-message` → `spring.web.error.include-message`) y apuntar la solución en el README o en la wiki.

##### 3.10 Riesgos por debajo de la línea de corte

| ID | Nivel | Estrategia | Medida |
|---|:-:|---|---|
| R06 Pruebas insuficientes | L | Controlar | Ejecutar las 404 pruebas (`mvnw.cmd test`) antes de cada `git push`; ante una regresión, `git revert` del commit que la causa y una prueba que la reproduzca. Quedan fuera las pruebas de extremo a extremo de la web y los 5 trayectos comprobados con horarios oficiales (criterio 5 de US-010, en `Won't` desde el 06/12/2026) |
| R11 Código no entendido | M | Controlar | Quien sube código lo explica en el mensaje del commit o en la reunión; la revisión cruzada lo comprueba |
| R12 Información sensible | M | Evitar | `.gitignore` con `.metadata/`, claves y archivos de entorno; revisar `git status` antes de cada commit; si se sube algo, cambiar contraseñas y limpiar el historial |
| R13 Interfaz inadecuada | M | Controlar | Probar la web con compañeros ajenos al proyecto y revisar accesibilidad y móvil (US-026) |
| R14 Rendimiento al desplegar | M | Controlar | Medir la memoria del backend antes de elegir dónde alojarlo; si no cabe, cargar solo lo necesario o elegir otro servidor |
| R15 Sin valor diferencial | M | Asumir | Es un proyecto académico; se destacan las funciones propias (comparar rutas, avisos nocturnos) |
| R16 Cambios de requisitos | L | Asumir | Se incorporan al *product backlog* y se priorizan en la siguiente planificación |
| R17 Material sin licencia | L | Evitar | Citar la fuente y la licencia de cada recurso externo (por ejemplo, el mapa SVG) o sustituirlo por uno propio |

---

#### 4. Planificación temporal

| Cuándo | Acción | Riesgo |
|---|---|---|
| Hecho (25/10) | Eliminada la carpeta `.metadata` del historial del repositorio | R12 |
| Hecho (31/10–01/11) | Primeras pruebas JUnit del backend | R06 |
| Review y retrospectiva del sprint 3 (03/11) | Presentar el plan y acordar en el grupo las medidas que afectan a todos: `pull` antes de cada `push`, revisión cruzada de commits, bloquear el *force push* y código único | R04, R05 |
| Planificación del sprint 4 | Marcar las semanas con entregas y exámenes de otras asignaturas y planificar con lo que realmente se terminó en el sprint 3 | R07, R08 |
| Hecho (09/11; previsto en la planificación del sprint 4) | Eliminar el código duplicado: se quitó la versión de terminal (`files/Java`) y queda una sola copia del código | R05 |
| Hecho (10/11; previsto para los primeros días del sprint 4) | Prototipo de la fuente en tiempo real: se integró el GTFS-RT de Renfe (posiciones, retrasos y avisos) detrás de `FuenteDatosExterna` | R02 |
| Sprint 4, primeros días | Bloquear el *force push* en `main` y empezar la revisión cruzada de commits | R04 |
| ~~Antes del 14/11/2026~~ | ~~Descargar y subir el GTFS nuevo (el actual caduca el 21/11)~~. Sustituido por la descarga automática de US-033 | R01, R09 |
| Sprint 4, mitad | Integración conjunta; revisión de puntos terminados y del resultado del prototipo | R02, R03, R07 |
| ~~Sprint 4, final~~ | ~~Pruebas con los 5 trayectos de US-010 comprobados con horarios oficiales~~. No se hizo: el criterio 5 de US-010 está en `Won't` desde el 06/12 | R06 |
| Hecho (30/11) | US-033: descarga y validación automáticas del GTFS; los horarios dejan de versionarse y se quita Git LFS | R01, R09 |
| Hecho (30/11) | La web se recarga sola cuando terminan de descargarse los horarios | R01, R10 |
| Review y retrospectiva del sprint 5 (01/12) | Acordar avisar al grupo de los cambios que afectan al arranque o a la configuración, y añadir "arranca desde un clon limpio" a la definición de terminado | R10 |
| Hecho (sprint 6) | Cambiado `server.error.include-message` por `spring.web.error.include-message`: la web muestra los mensajes del servidor | R10 |
| Hecho (08/12) | 404 de 404 pruebas sin servicios externos | R06 |
| Review y retrospectiva del sprint 6 (15/12) | Revisión final de los riesgos con la versión 1.3 | Todos |
| Cada reunión semanal | Repasar los cinco H (R03, R04, R07, R08 y R10; unos 5 minutos), consultar `/api/estado-datos` (R01) y comprobar las alarmas de los demás | Todos |
| Cada review y retrospectiva | Reevaluar probabilidad y severidad, añadir riesgos nuevos y actualizar este documento | Todos |

---

#### 5. Resumen

- Se han identificado **17 riesgos**: ninguno intolerable, 5 altos, 6 medios, 4 bajos y 2 tolerables (R05 y R09, cerrados).
- Los más graves ya no son técnicos: son de **organización del equipo**, reparto desigual (R03), integración conflictiva (R04), alcance (R07) y disponibilidad (R08), y los **problemas de entorno** (R10). Los cinco H reúnen casi la mitad de la exposición (apartado 2.2).
- Las medidas con más efecto y menos coste son:
  - hacer `pull` antes de cada `push`, con commits pequeños y revisados por otra persona;
  - avisar al grupo de los cambios que afectan al arranque o a la configuración, y trabajar siempre sobre el clon;
  - ejecutar las pruebas antes de cada `push`;
  - consultar `/api/estado-datos` y el indicador «En vivo».
- La monitorización ya ha tenido efecto:
  - con las pruebas JUnit añadidas el 31/10, R06 bajó de H a M, y con 404 pruebas (08/12), a L;
  - al quitar `files/Java` (09/11), R05 se cierra;
  - con el GTFS-RT conectado (10/11) y el aviso de datos antiguos, R02 deja de ser intolerable (de IN a M);
  - con US-033 (30/11), R01 deja de ser intolerable (de IN a M, y a L el 08/12) y R09 se cierra al transferir el riesgo a Renfe.
- El plan es un documento vivo: se revisa en cada reunión semanal y se actualiza en cada review y retrospectiva.

</details>