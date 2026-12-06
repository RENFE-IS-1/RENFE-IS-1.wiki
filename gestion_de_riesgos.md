# Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)

**Proyecto:** RENFE-IS-1, plataforma de movilidad de Cercanías Madrid
**Autor:** Íñigo Cueto Hernández
**Actualización 1.2:** Pedro
**Versión:** 1.2 (30/11/2026, final del sprint 5)

**Cambios respecto a la 1.1:** R01 baja de IN a M porque la app ya descarga y valida los horarios sola (US-033); R09 se cierra al dejar de usar Git LFS; R10 sube de M a H por los problemas de entorno del 30/11 (horarios borrados al hacer `pull`, copias antiguas del proyecto y una propiedad de Spring Boot 4 que ya no funciona), y se le añade plan propio (apartado 3.9).

**Cambios respecto a la 1.0:** R06 baja de H a M tras añadirse pruebas JUnit (31/10–01/11), y la planificación temporal pasa al sprint 4 porque el sprint 3 termina el 03/11.

---

## 1. Introducción

Este documento recoge la gestión de riesgos del proyecto siguiendo la **estrategia proactiva** y el proceso de **Boehm** visto en clase:

- **Valoración del riesgo:** identificación, análisis y priorización (apartado 2).
- **Control del riesgo:** planificación, resolución y monitorización (apartados 3 y 4).

### 1.1 Identificación

Los riesgos se han identificado con dos técnicas:

1. **Lista de comprobación:** el *Top 10* de Boehm y los tipos de riesgo del tema (proyecto, técnicos y de negocio).
2. **Análisis de lo ocurrido** en los sprints 1 y 2 y en lo que va del 3: historial de commits, retrospectivas y wiki. Varios riesgos de este plan ya se han hecho reales al menos una vez; se indica en la columna *Evidencia*.

### 1.2 Escalas utilizadas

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

## 2. Priorización de riesgos del proyecto

### 2.1 Riesgos identificados y analizados

Ordenados por nivel de riesgo y, a igualdad, por exposición.

| ID | Riesgo | Tipo | Evidencia | Probabilidad | Severidad | Nivel | Exp. |
|---|---|---|---|---|---|:-:|:-:|
| R02 | **Fuente en tiempo real no disponible o inestable.** La fuente de Renfe no responde, cambia de formato o no da posiciones o retrasos para todas las líneas (US-003, US-024) | Técnico (componente externo, tecnología desconocida) | Al final del sprint 3 todavía no hay ninguna fuente en tiempo real conectada, y forma parte del objetivo del proyecto | Probable | Crítica | **IN** | 16 |
| R03 | **Reparto desigual del trabajo y dependencia de personas clave.** Si una persona concentra una parte, nadie más sabe continuarla | Proyecto (personal) | En el sprint 2 la carga de trabajo se repartió de forma desigual (señalado en la retrospectiva) | Frecuente | Seria | **H** | 15 |
| R04 | **Integración conflictiva.** Trabajo duplicado, cambios simultáneos sobre el mismo código y reescritura del historial | Proyecto (planificación, participantes) | 07/10: dos versiones del buscador de rutas a la vez. 25/10: US-023 empezada por quien no la tenía asignada. 25/10: historial de `main` reescrito | Frecuente | Seria | **H** | 15 |
| R05 | **Divergencia del código duplicado.** Las clases están copiadas en `files/Java` y en `files/backendAPI`, y los cambios se hacen solo en una de las dos | Técnico (diseño, mantenimiento) | Entre el 22 y el 25/10, tres cambios se hicieron solo en `files/backendAPI` | Frecuente | Seria | **H** | 15 |
| R10 | **Problemas del entorno y de versiones.** Eclipse, Maven, dependencias incompatibles, copias locales desactualizadas y cambios de configuración que afectan a todos | Técnico (tecnologías desconocidas) | Errores de `.classpath` en el sprint 1; springdoc 2.x incompatible con Spring Boot 4. **30/11:** tras el `pull` de US-033 se borraron los horarios locales y la app arrancaba sin datos, y la web no se actualizaba al terminar la descarga (hasta media hora sin mostrar nada); en Eclipse se estaba ejecutando una copia antigua descargada como ZIP de GitHub (con punteros de Git LFS en vez de los horarios), y se vio que `server.error.include-message` ya no funciona en Spring Boot 4 (ahora es `spring.web.error.include-message`), por lo que la API no devuelve los mensajes de error | Frecuente | Seria | **H** | 15 |
| R07 | **Alcance infraestimado.** El sprint compromete más de lo que se puede terminar | Proyecto y producto (planificación) | Sprint 2: se trabajó en historias fuera del backlog y US-003 quedó al 50 %. Sprint 3: 65 puntos, con US-010 de 13 | Probable | Seria | **H** | 12 |
| R08 | **Menos disponibilidad de todo el equipo a la vez.** Todos cursamos el mismo grado, así que las entregas y exámenes de las demás asignaturas nos coinciden; a eso se suman ausencias puntuales (enfermedad) | Proyecto (personal) | Las semanas con más carga son las mismas para los cinco | Probable | Seria | **H** | 12 |
| R06 | **Regresiones por pruebas automáticas insuficientes.** Un cambio rompe algo que funcionaba y no se detecta hasta la review | Técnico (verificación) | Las pruebas JUnit se quitaron en el sprint 1. Desde el 31/10 hay pruebas del cargador, las consultas, el buscador de rutas y la API, pero aún faltan pruebas de extremo a extremo y los trayectos comprobados con horarios oficiales | Ocasional | Seria | M | 9 |
| R11 | **Código que el equipo no entiende.** Generado con IA o escrito por otra persona sin explicarlo | Técnico (mantenimiento) | Señalado en la retrospectiva del sprint 2 | Ocasional | Seria | M | 9 |
| R12 | **Exposición de información sensible en el repositorio público.** Contraseñas, cookies, claves | Proyecto / técnico | 23/10: se subió `.metadata` de Eclipse con datos del navegador interno (ya eliminado del historial) | Ocasional | Seria | M | 9 |
| R13 | **Interfaz que no se ajusta al usuario.** Difícil de usar, no responsive o no accesible (Boehm: desarrollo erróneo del interfaz de usuario) | Técnico (interfaz) | Primer prototipo de web del 22-25/10, sin revisar con usuarios | Ocasional | Seria | M | 9 |
| R14 | **Rendimiento insuficiente al desplegar.** El backend carga unos 270 MB de horarios en memoria; un servidor gratuito puede no tener RAM suficiente | Técnico (rendimiento) | En local arranca en unos 5 s; no se ha probado en ningún servidor | Ocasional | Seria | M | 9 |
| R01 | **Caducidad de los horarios GTFS.** Los datos de Renfe solo cubren un mes; si caducan, la aplicación no muestra trenes | Técnico (recursos de datos) | Los primeros datos caducaban el 04/11 y los siguientes el 21/11; se actualizaban a mano. **30/11, mitigado con US-033:** la app descarga, valida y cambia el GTFS sola al arrancar y cada día a las 04:00, con 7 días de margen, y avisa en la web y en `/api/estado-datos`. Los horarios actuales valen hasta el 29/12 | Remota | Crítica | M | 8 |
| R15 | **Producto sin valor diferencial** frente a las apps existentes (Renfe Cercanías, Google Maps, Moovit) | Negocio (mercado) | Ya existen | Frecuente | Despreciable (proyecto académico) | M | 5 |
| R16 | **Cambios de requisitos o de alcance.** Nuevas épicas o indicaciones del profesor | Proyecto y producto | 24/10: se añadió la EP-10 (frontend) | Ocasional | Menor | L | 6 |
| R17 | **Uso de material de terceros sin licencia o sin citar** | Negocio (legal) | El mapa SVG del frontend no indica su fuente | Ocasional | Menor | L | 6 |
| R09 | **Agotar la cuota de Git LFS.** Nadie puede clonar ni hacer `pull` de los horarios | Proyecto (recursos) | Límite de descarga mensual indicado en el README. El 25/10 se subió un `stop_times.txt` nuevo de 273 MB que descarga cada miembro. **30/11, cerrado:** US-033 deja de versionar los horarios y quita Git LFS; se descargan de Renfe (riesgo transferido) | Improbable | Seria | T | 3 |

### 2.2 Línea de corte

Según SQAS-SEI, los riesgos **IN** deben gestionarse obligatoriamente. Los **H** deberían controlarse, supervisarse y tener plan de contingencia. Por eso la línea de corte se sitúa **debajo de los riesgos H**: los riesgos IN y H tienen plan detallado en el apartado 3.

Siguiendo el principio de Pareto, la mayor parte del riesgo real se concentra en los cinco primeros (R02, R03, R04, R05 y R10). Son los que se repasan en **todas** las reuniones.

R01 y R09 conservan su apartado (3.1 y 3.8) aunque ya están por debajo de la línea de corte: R01 porque de él depende la demo de cada review, y R09 para dejar constancia de cómo se cerró. Los demás riesgos M, L y T tienen una estrategia breve en el apartado 3.10.

---

## 3. Reducción, supervisión y gestión del riesgo

Para cada riesgo se indica:

- la **estrategia** (evitar, controlar, asumir o transferir);
- la **reducción** (pasos para que no ocurra);
- la **supervisión** (cómo sabremos si se está haciendo real);
- la **gestión** (plan de contingencia si ocurre).

### 3.1 R01 — Caducidad de los horarios GTFS (M; era IN hasta el 30/11)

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

### 3.2 R02 — Fuente en tiempo real no disponible o inestable (IN)

**Estrategia:** controlar, con alternativa preparada.

**3.2.1 Reducción**
- **Prototipo rápido** (*spike*) en los primeros días del sprint 4. Debe confirmar qué fuentes en tiempo real publica Renfe para Cercanías Madrid, si se pueden usar, su formato, cada cuánto se actualizan y qué líneas cubren. Es la técnica de Boehm para componentes externos: prototipado y comprobación antes de depender de ellos.
- Aislar la fuente detrás de la interfaz `FuenteDatosExterna`. Si cambia, solo cambia esa clase.
- Acordar el **contrato JSON** de los endpoints con quien desarrolle el mapa en tiempo real (US-024) antes de conectarlo, con ejemplos de respuesta.

**3.2.2 Supervisión**
- Resultado del prototipo a mitad del sprint 4: funciona, funciona parcialmente o no está disponible.
- Durante el uso: porcentaje de peticiones fallidas y antigüedad del último dato recibido.

**3.2.3 Gestión**
- Si la fuente falla, la aplicación sigue funcionando con los **horarios planificados**, marcados como «planificado», y muestra la antigüedad del último dato real. El objetivo del sprint ya dice «cuando la fuente lo permita».
- Si no hay ninguna fuente utilizable, US-024 se replantea o pasa al sprint siguiente. Se decide en la reunión de mitad de sprint, no el día de la review.

### 3.3 R03 — Reparto desigual y dependencia de personas clave (H)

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

### 3.4 R04 — Integración conflictiva (H)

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

### 3.5 R05 — Divergencia del código duplicado (H)

**Estrategia:** evitar.

**3.5.1 Reducción**
- Dejar **una única copia** del código. Puede ser todo en `files/backendAPI`, moviendo allí la terminal (`Main`) y eliminando `files/Java/src`, o un módulo Maven compartido por los dos proyectos.

**3.5.2 Supervisión**
- Mientras exista la copia, comparar las dos carpetas en cada review y comprobar que coinciden.

**3.5.3 Gestión**
- Si divergen, se unifican tomando la versión de `files/backendAPI` como referencia y revisando las diferencias una a una.

### 3.6 R07 — Alcance infraestimado (H)

**Estrategia:** controlar.

**3.6.1 Reducción**
- Terminar primero las historias P0 y después las P1.
- Dividir las historias grandes en tareas, como US-010 (13 puntos).
- Hacer la integración conjunta a mitad de sprint, como ya prevé la planificación del sprint 3.
- Planificar con lo que realmente se terminó en el sprint anterior (velocidad), no con lo que se querría hacer.

**3.6.2 Supervisión**
- Puntos terminados a mitad de sprint.
- Alarma: menos del 40 % hecho a mitad de sprint.

**3.6.3 Gestión**
- Sacar del sprint las historias P1 menos avanzadas y llevarlas al siguiente, y entregar completas las P0.
- Que quede reflejado en la review como trabajo pendiente.

### 3.7 R08 — Menos disponibilidad de todo el equipo a la vez (H)

**Estrategia:** controlar y asumir lo inevitable.

Al compartir calendario, el riesgo no es que falte una persona, sino que baje la capacidad de todo el equipo en las mismas semanas. La ventaja es que esas semanas se conocen de antemano.

**3.7.1 Reducción**
- Marcar en la planificación las semanas con entregas o exámenes de otras asignaturas, y comprometer menos puntos en los sprints que las incluyan.
- Adelantar el trabajo de esas semanas: terminar las historias P0 antes y dejar para después las tareas que se pueden aplazar (estilos, mejoras).
- Para ausencias individuales (enfermedad), cada historia tiene un **suplente**: la persona que la revisa.

**3.7.2 Supervisión**
- Revisión del calendario de las demás asignaturas al planificar cada sprint.
- Avisos en el grupo si alguien va a faltar.

**3.7.3 Gestión**
- Si la carga de otras asignaturas impide avanzar, se reduce el alcance del sprint (ver 3.6.3) en vez de retrasar las historias P0.
- Si falta una persona, el suplente continúa su historia.

### 3.8 R09 — Agotar la cuota de Git LFS (T; cerrado el 30/11)

**Estrategia:** transferir. **Aplicada el 30/11 con US-033.**

Se ha hecho la medida prevista en la versión 1.1: dejar de versionar los horarios y descargarlos directamente de Renfe. Desde US-033 los `.txt` del GTFS no están en el repositorio y se ha quitado Git LFS (`.gitattributes`, `.gitignore` y README), así que el riesgo ya no depende de la cuota de GitHub.

Queda un efecto secundario que se gestiona en R10: al hacer `git pull` de ese cambio, Git borra los horarios de la copia local de cada miembro, y la primera vez la app tiene que descargarlos (alrededor de un minuto, con Internet).

### 3.9 R10 — Problemas del entorno y de versiones (H; era M hasta el 30/11)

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

### 3.10 Riesgos por debajo de la línea de corte

| ID | Nivel | Estrategia | Medida |
|---|:-:|---|---|
| R06 Pruebas insuficientes | M | Controlar | Ampliar las pruebas existentes con los **5 trayectos comprobados con horarios oficiales** (criterio 5 de US-010, en `Won't` desde el 06/12/2026) y pruebas de extremo a extremo; ejecutarlas antes de cada `git push`; ante una regresión, `git revert` del commit que la causa y una prueba que la reproduzca |
| R11 Código no entendido | M | Controlar | Quien sube código lo explica en el mensaje del commit o en la reunión; la revisión cruzada lo comprueba |
| R12 Información sensible | M | Evitar | `.gitignore` con `.metadata/`, claves y archivos de entorno; revisar `git status` antes de cada commit; si se sube algo, cambiar contraseñas y limpiar el historial |
| R13 Interfaz inadecuada | M | Controlar | Probar la web con compañeros ajenos al proyecto y revisar accesibilidad y móvil (US-026) |
| R14 Rendimiento al desplegar | M | Controlar | Medir la memoria del backend antes de elegir dónde alojarlo; si no cabe, cargar solo lo necesario o elegir otro servidor |
| R15 Sin valor diferencial | M | Asumir | Es un proyecto académico; se destacan las funciones propias (comparar rutas, avisos nocturnos) |
| R16 Cambios de requisitos | L | Asumir | Se incorporan al *product backlog* y se priorizan en la siguiente planificación |
| R17 Material sin licencia | L | Evitar | Citar la fuente y la licencia de cada recurso externo (por ejemplo, el mapa SVG) o sustituirlo por uno propio |

---

## 4. Planificación temporal

| Cuándo | Acción | Riesgo |
|---|---|---|
| Hecho (25/10) | Eliminada la carpeta `.metadata` del historial del repositorio | R12 |
| Hecho (31/10–01/11) | Primeras pruebas JUnit del backend | R06 |
| Review y retrospectiva del sprint 3 (03/11) | Presentar el plan y acordar en el grupo las medidas que afectan a todos: `pull` antes de cada `push`, revisión cruzada de commits, bloquear el *force push* y código único | R04, R05 |
| Planificación del sprint 4 | Marcar las semanas con entregas y exámenes de otras asignaturas y planificar con lo que realmente se terminó en el sprint 3 | R07, R08 |
| Planificación del sprint 4 | Decidir cómo eliminar el código duplicado | R05 |
| Sprint 4, primeros días | Prototipo de la fuente en tiempo real y contrato JSON acordado con el frontend | R02 |
| Sprint 4, primeros días | Bloquear el *force push* en `main` y empezar la revisión cruzada de commits | R04 |
| ~~Antes del 14/11/2026~~ | ~~Descargar y subir el GTFS nuevo (el actual caduca el 21/11)~~. Sustituido por la descarga automática de US-033 | R01, R09 |
| Sprint 4, mitad | Integración conjunta; revisión de puntos terminados y del resultado del prototipo | R02, R03, R07 |
| Sprint 4, final | Pruebas con los 5 trayectos de US-010 comprobados con horarios oficiales | R06 |
| Hecho (30/11) | US-033: descarga y validación automáticas del GTFS; los horarios dejan de versionarse y se quita Git LFS | R01, R09 |
| Hecho (30/11) | La web se recarga sola cuando terminan de descargarse los horarios | R01, R10 |
| Review y retrospectiva del sprint 5 (01/12) | Acordar avisar al grupo de los cambios que afectan al arranque o a la configuración, y añadir "arranca desde un clon limpio" a la definición de terminado | R10 |
| Sprint 6, primeros días | Cambiar `server.error.include-message` por `spring.web.error.include-message` y comprobar que la web muestra los mensajes del servidor; revisar si hay más propiedades obsoletas de Spring Boot 4 | R10 |
| Cada reunión semanal | Repasar R02 a R05 y R10 (unos 5 minutos), consultar `/api/estado-datos` (R01) y comprobar las alarmas de los demás | Todos |
| Cada review y retrospectiva | Reevaluar probabilidad y severidad, añadir riesgos nuevos y actualizar este documento | Todos |

---

## 5. Resumen

- Se han identificado **17 riesgos**: 1 intolerable, 6 altos, 7 medios, 2 bajos y 1 tolerable.
- El más grave es la **dependencia de una fuente en tiempo real** (R02), de la que depende la parte de tiempo real del proyecto.
- Les siguen tres riesgos de **organización del equipo**, que ya se han hecho reales: reparto desigual (R03), integración conflictiva (R04) y código duplicado (R05), y los **problemas de entorno** (R10), que subieron a H el 30/11 al quedarse la app sin horarios tras el `pull` de US-033 y al ejecutarse una copia antigua del proyecto.
- Las medidas con más efecto y menos coste son:
  - consultar `/api/estado-datos` cada semana;
  - hacer `pull` antes de cada `push`, con commits pequeños y revisados por otra persona;
  - avisar al grupo de los cambios que afectan al arranque o a la configuración, y trabajar siempre sobre el clon;
  - dejar una sola copia del código.
- La monitorización ya ha tenido efecto:
  - con las pruebas JUnit añadidas el 31/10, R06 bajó de H a M;
  - con US-033 (30/11), R01 deja de ser intolerable (de IN a M) y R09 se cierra al transferir el riesgo a Renfe.
- El plan es un documento vivo: se revisa en cada reunión semanal y se actualiza en cada review y retrospectiva.