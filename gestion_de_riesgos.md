# Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)

**Proyecto:** RENFE-IS-1, plataforma de movilidad de Cercanías Madrid
**Autor:** Íñigo Cueto Hernández
**Versión:** 1.1 (02/11/2026, final del sprint 3)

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
| R01 | **Caducidad de los horarios GTFS.** Los datos de Renfe solo cubren un mes; si caducan, la aplicación no muestra trenes | Técnico (recursos de datos) | Los primeros datos caducaban el 04/11; los actuales, el 21/11 | Frecuente | Crítica | **IN** | 20 |
| R02 | **Fuente en tiempo real no disponible o inestable.** La fuente de Renfe no responde, cambia de formato o no da posiciones o retrasos para todas las líneas (US-003, US-024) | Técnico (componente externo, tecnología desconocida) | Al final del sprint 3 todavía no hay ninguna fuente en tiempo real conectada, y forma parte del objetivo del proyecto | Probable | Crítica | **IN** | 16 |
| R03 | **Reparto desigual del trabajo y dependencia de personas clave.** Si una persona concentra una parte, nadie más sabe continuarla | Proyecto (personal) | En el sprint 2 la carga de trabajo se repartió de forma desigual (señalado en la retrospectiva) | Frecuente | Seria | **H** | 15 |
| R04 | **Integración conflictiva.** Trabajo duplicado, cambios simultáneos sobre el mismo código y reescritura del historial | Proyecto (planificación, participantes) | 07/10: dos versiones del buscador de rutas a la vez. 25/10: US-023 empezada por quien no la tenía asignada. 25/10: historial de `main` reescrito | Frecuente | Seria | **H** | 15 |
| R05 | **Divergencia del código duplicado.** Las clases están copiadas en `files/Java` y en `files/backendAPI`, y los cambios se hacen solo en una de las dos | Técnico (diseño, mantenimiento) | Entre el 22 y el 25/10, tres cambios se hicieron solo en `files/backendAPI` | Frecuente | Seria | **H** | 15 |
| R07 | **Alcance infraestimado.** El sprint compromete más de lo que se puede terminar | Proyecto y producto (planificación) | Sprint 2: se trabajó en historias fuera del backlog y US-003 quedó al 50 %. Sprint 3: 65 puntos, con US-010 de 13 | Probable | Seria | **H** | 12 |
| R08 | **Menos disponibilidad de todo el equipo a la vez.** Todos cursamos el mismo grado, así que las entregas y exámenes de las demás asignaturas nos coinciden; a eso se suman ausencias puntuales (enfermedad) | Proyecto (personal) | Las semanas con más carga son las mismas para los cinco | Probable | Seria | **H** | 12 |
| R09 | **Agotar la cuota de Git LFS.** Nadie puede clonar ni hacer `pull` de los horarios | Proyecto (recursos) | Límite de descarga mensual indicado en el README. El 25/10 se subió un `stop_times.txt` nuevo de 273 MB que descarga cada miembro | Probable | Seria | **H** | 12 |
| R10 | **Problemas del entorno y de versiones.** Eclipse, Maven, dependencias incompatibles | Técnico (tecnologías desconocidas) | Errores de `.classpath` en el sprint 1; springdoc 2.x incompatible con Spring Boot 4 | Frecuente | Menor | M | 10 |
| R06 | **Regresiones por pruebas automáticas insuficientes.** Un cambio rompe algo que funcionaba y no se detecta hasta la review | Técnico (verificación) | Las pruebas JUnit se quitaron en el sprint 1. Desde el 31/10 hay pruebas del cargador, las consultas, el buscador de rutas y la API, pero aún faltan pruebas de extremo a extremo y los trayectos comprobados con horarios oficiales | Ocasional | Seria | M | 9 |
| R11 | **Código que el equipo no entiende.** Generado con IA o escrito por otra persona sin explicarlo | Técnico (mantenimiento) | Señalado en la retrospectiva del sprint 2 | Ocasional | Seria | M | 9 |
| R12 | **Exposición de información sensible en el repositorio público.** Contraseñas, cookies, claves | Proyecto / técnico | 23/10: se subió `.metadata` de Eclipse con datos del navegador interno (ya eliminado del historial) | Ocasional | Seria | M | 9 |
| R13 | **Interfaz que no se ajusta al usuario.** Difícil de usar, no responsive o no accesible (Boehm: desarrollo erróneo del interfaz de usuario) | Técnico (interfaz) | Primer prototipo de web del 22-25/10, sin revisar con usuarios | Ocasional | Seria | M | 9 |
| R14 | **Rendimiento insuficiente al desplegar.** El backend carga unos 270 MB de horarios en memoria; un servidor gratuito puede no tener RAM suficiente | Técnico (rendimiento) | En local arranca en unos 5 s; no se ha probado en ningún servidor | Ocasional | Seria | M | 9 |
| R15 | **Producto sin valor diferencial** frente a las apps existentes (Renfe Cercanías, Google Maps, Moovit) | Negocio (mercado) | Ya existen | Frecuente | Despreciable (proyecto académico) | M | 5 |
| R16 | **Cambios de requisitos o de alcance.** Nuevas épicas o indicaciones del profesor | Proyecto y producto | 24/10: se añadió la EP-10 (frontend) | Ocasional | Menor | L | 6 |
| R17 | **Uso de material de terceros sin licencia o sin citar** | Negocio (legal) | El mapa SVG del frontend no indica su fuente | Ocasional | Menor | L | 6 |

### 2.2 Línea de corte

Según SQAS-SEI, los riesgos **IN** deben gestionarse obligatoriamente. Los **H** deberían controlarse, supervisarse y tener plan de contingencia. Por eso la línea de corte se sitúa **debajo de los riesgos H**: los riesgos IN y H tienen plan detallado en el apartado 3.

Siguiendo el principio de Pareto, la mayor parte del riesgo real se concentra en los cuatro primeros (R01 a R04). Son los que se repasan en **todas** las reuniones.

Los riesgos M, L y T tienen una estrategia breve en el apartado 3.9.

---

## 3. Reducción, supervisión y gestión del riesgo

Para cada riesgo se indica:

- la **estrategia** (evitar, controlar, asumir o transferir);
- la **reducción** (pasos para que no ocurra);
- la **supervisión** (cómo sabremos si se está haciendo real);
- la **gestión** (plan de contingencia si ocurre).

### 3.1 R01 — Caducidad de los horarios GTFS (IN)

**Estrategia:** controlar.

**3.1.1 Reducción**
- Descargar el GTFS nuevo de data.renfe.com **una semana antes** de que caduque el actual. Ahora mismo, antes del 14/11/2026, porque el actual vale hasta el 21/11.
- Mostrar en la API y en la web el periodo de validez de los datos. Es además un criterio de US-004.
- Que el backend avise al arrancar si quedan menos de 7 días de validez.
- Subir cada actualización de datos en un **commit propio**, con un mensaje que diga el periodo que cubre.

**3.1.2 Supervisión**
- Indicador: días que faltan para el final de validez. Se revisa en cada reunión semanal.
- Alarma: menos de 7 días, o una review prevista fuera del periodo de validez.

**3.1.3 Gestión**
- Descargar los datos nuevos, comprobar que el cargador los lee (rutas y llegadas de prueba) y subirlos.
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

### 3.8 R09 — Agotar la cuota de Git LFS (H)

**Estrategia:** controlar, con la posibilidad de transferirlo.

**3.8.1 Reducción**
- Actualizar `stop_times.txt` solo cuando los datos vayan a caducar y lo haga una sola persona.
- Avisar al grupo antes de cada actualización.
- No volver a clonar el repositorio si ya se tiene: basta con `git pull`.
- **Transferir el riesgo** a Renfe: dejar de versionar los horarios y descargarlos con un script desde data.renfe.com. Así no dependemos de la cuota de GitHub.

**3.8.2 Supervisión**
- Consumo de LFS en la configuración de la organización en GitHub (*Billing*), revisado tras cada actualización de datos.
- Alarma: 70 % de la cuota.

**3.8.3 Gestión**
- Si se agota, descargar los datos directamente de Renfe, o compartir el zip por otro medio, hasta que se reinicie la cuota.

### 3.9 Riesgos por debajo de la línea de corte

| ID | Nivel | Estrategia | Medida |
|---|:-:|---|---|
| R10 Entorno y versiones | M | Controlar | Documentar en el README las versiones (JDK, Spring Boot, springdoc) y los pasos de importación; ante un error nuevo, apuntar la solución en la wiki |
| R06 Pruebas insuficientes | M | Controlar | Ampliar las pruebas existentes con los **5 trayectos comprobados con horarios oficiales** (criterio 6 de US-010) y pruebas de extremo a extremo; ejecutarlas antes de cada `git push`; ante una regresión, `git revert` del commit que la causa y una prueba que la reproduzca |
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
| Antes del 14/11/2026 | Descargar y subir el GTFS nuevo (el actual caduca el 21/11) | R01, R09 |
| Sprint 4, mitad | Integración conjunta; revisión de puntos terminados y del resultado del prototipo | R02, R03, R07 |
| Sprint 4, final | Pruebas con los 5 trayectos de US-010 comprobados con horarios oficiales | R06 |
| Cada reunión semanal | Repasar R01 a R04 (unos 5 minutos) y comprobar las alarmas de los demás | Todos |
| Cada review y retrospectiva | Reevaluar probabilidad y severidad, añadir riesgos nuevos y actualizar este documento | Todos |

---

## 5. Resumen

- Se han identificado **17 riesgos**: 2 intolerables, 6 altos, 7 medios y 2 bajos.
- Los más graves son la **caducidad de los horarios** (R01) y la **dependencia de una fuente en tiempo real** que todavía no se ha probado (R02). De ellas dependen la demo de cada review y la parte de tiempo real del proyecto.
- Les siguen tres riesgos de **organización del equipo**, que ya se han hecho reales: reparto desigual (R03), integración conflictiva (R04) y código duplicado (R05).
- Las medidas con más efecto y menos coste son:
  - revisar la validez de los datos cada semana;
  - hacer pronto el prototipo de tiempo real;
  - hacer `pull` antes de cada `push`, con commits pequeños y revisados por otra persona;
  - dejar una sola copia del código.
- La monitorización ya ha tenido efecto: con las pruebas JUnit añadidas el 31/10, R06 ha bajado de H a M.
- El plan es un documento vivo: se revisa en cada reunión semanal y se actualiza en cada review y retrospectiva.