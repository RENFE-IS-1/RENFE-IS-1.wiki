# Sprint Planning - Sprint 5

**Inicio del sprint:** 17 de noviembre de 2026 (planificación consolidada el 20 de noviembre de 2026) --> **Final del sprint:** 1 de diciembre de 2026  

**Documentos relacionados:** `historiasdeusuario.md`, `product_backlog.md`, `sprint_3_planning.md`, `sprint_4_planning.md`

---

## 1. Objetivo del sprint

### Sprint Goal

> Ampliar las capacidades funcionales de la plataforma en tres frentes —**gestión y personalización de cuentas de usuario (EP-08)**, **detección y notificación de incidencias** y **análisis de movilidad (EP-05)**— garantizando que cada nueva funcionalidad incorpore pruebas automáticas desde su desarrollo, que todo código asistido por IA sea revisado y comentado por el equipo, y que la documentación, el tablero Kanban, el control de riesgos y las revisiones cruzadas con los grupos externos se mantengan actualizados.

El sprint se articula en torno a cuatro ejes de trabajo:

1. **Bloque de Usuarios (EP-08 — Cuentas, personalización y alertas):** consolidar el sistema de cuentas iniciado en el Sprint 4 (US-013) y habilitar funcionalidades de personalización para el viajero, como estaciones favoritas, rutas guardadas, suscripción a líneas o validación de títulos de transporte.
2. **Bloque de Incidencias:** implementar la detección técnica de incidencias en las líneas (US-017) y su visualización o aviso dentro de la aplicación (US-031).
3. **Bloque de Análisis de Movilidad (EP-05):** sentar las bases del análisis de desplazamientos entre zonas (US-007) y la identificación de zonas con mala comunicación (US-008) para el actor *Analista de movilidad*.
4. **Calidad, gobernanza y revisiones cruzadas:** acompañar cada desarrollo con pruebas automáticas, auditar y comentar todo código generado o asistido por IA, mantener el Kanban y el glosario de conceptos al día, revisar riesgos en cada reunión de seguimiento y ejecutar las revisiones con el grupo de estudio, el grupo de sombras y los otros dos grupos.

---

## 2. Selección de Historias de Usuario (Usuarios, Incidencias y Análisis)

Según la equivalencia definida en `historiasdeusuario.md`, las tallas corresponden a **S = 3**, **M = 5**, **L = 8** y **XL = 13** puntos Fibonacci. Dado que **Pedro y Rodrigo** tienen asignada la selección definitiva de las Historias de Usuario dentro de los bloques de **Usuarios (EP-08)**, **Incidencias** y **Análisis (EP-05)**, se detalla primero el catálogo disponible con sus dependencias y, a continuación, el corte recomendado para mantener una carga realista (similar a los 44 puntos del Sprint 3 y los 42 puntos del Sprint 4).

### 2.1. Catálogo de historias candidatas por bloque

#### Bloque A — Usuarios: Épica EP-08 (*Cuentas, personalización y alertas*)
* **US-013 — Registrarse e iniciar sesión** (`Should`, **XL / 13 pts**): completar criterios pendientes del corte mínimo del Sprint 4 (como eliminación de cuenta o ajustes de privacidad/roles) para dejar la historia totalmente cerrada.
* **US-014 — Guardar estaciones favoritas** (`Could`, **S / 3 pts**): depende de US-004 y US-013.
* **US-015 — Guardar rutas** (`Could`, **S / 3 pts**): depende de US-001 y US-013.
* **US-027 — Indicar la tarjeta y el ámbito de validez del título** (`Should`, **L / 8 pts**): depende de US-001, US-011, US-013 y US-022.
* **US-016 — Suscribirse a avisos de líneas frecuentes** (`Could`, **M / 5 pts**): depende de US-013.
* **US-018 — Recibir un email cuando una línea frecuente tiene una incidencia** (`Could`, **M / 5 pts**): depende de US-016 y US-017.

#### Bloque B — Incidencias (*Product Backlog técnico + EP-08*)
* **US-017 — Detectar incidencias en las líneas** *(historia técnica en `product_backlog.md`)* (`P1`, **8 pts**): registro de avisos oficiales y detección automática por acumulación de retrasos (al menos 3 trenes con 10 minutos o más); depende de US-003.
* **US-031 — Recibir avisos de incidencias dentro de la aplicación** *(en EP-08)* (`Should`, **L / 8 pts**): mostrar incidencias activas y finalizadas relevantes dentro de la interfaz; depende de US-016, US-017 y US-019.

#### Bloque C — Análisis: Épica EP-05 (*Análisis y mejora de la movilidad*)
* **US-007 — Analizar los desplazamientos entre ubicaciones** (`Could`, **XL / 13 pts**): estadísticas de origen-destino, duración por zonas/periodos y distinción entre datos observados y estimados.
* **US-008 — Identificar zonas con mala comunicación** (`Could`, **L / 8 pts**): indicadores y umbrales explícitos de accesibilidad para detectar zonas con pocas opciones o tiempos elevados.
* **US-029 — Comparar indicadores de movilidad entre periodos** (`Should`, **L / 8 pts**): depende de US-007 y US-008.
* **US-030 — Evaluar el impacto de una incidencia en la accesibilidad** (`Should`, **M / 5 pts**): depende de US-007, US-008, US-017 y US-029.
* **US-009 — Proponer nuevas paradas o líneas** (`Could`, **XL / 13 pts**): simulación de escenarios hipotéticos sobre la red de referencia.

### 2.2. Corte recomendado para el Sprint 5

Para respetar las dependencias técnicas sin sobrepasar la capacidad del equipo en dos semanas, el alcance recomendado prioriza historias pequeñas y medianas desbloqueadas en Usuarios, la base técnica de Incidencias y la primera historia fundacional de Análisis:

| Historia | Bloque / Épica | Prioridad | Talla | Fibonacci | Dependencias clave | Alcance objetivo en el Sprint 5 |
|---|---|---:|---:|---:|---|---|
| **US-014** Guardar estaciones favoritas | Usuarios (EP-08) | Could | S | 3 | US-004, US-013 | Marcar/desmarcar estaciones favoritas desde ficha o mapa y listarlas en el panel del viajero autenticado. |
| **US-015** Guardar rutas | Usuarios (EP-08) | Could | S | 3 | US-001, US-013 | Guardar parámetros de rutas habituales con nombre personalizado, recalcularlas al abrirlas y permitir renombrar/eliminar. |
| **US-016** Suscribirse a avisos de líneas frecuentes | Usuarios (EP-08) | Could | M | 5 | US-013 | Permitir al usuario autenticado gestionar sus líneas frecuentes y consentimiento de avisos desde su panel. |
| **US-017** Detectar incidencias en las líneas *(técnica)* | Incidencias (Backlog) | P1 | L | 8 | US-003 | Registrar avisos oficiales y detectar incidencias por retrasos acumulados ($\ge 3$ trenes con $\ge 10$ min), evitando duplicados y marcando hora de fin. |
| **US-031** Recibir avisos de incidencias dentro de la aplicación | Incidencias / Usuarios (EP-08) | Should | L | 8 | US-016, US-017, US-019 | Visualizar dentro de la app las incidencias activas y finalizadas de las líneas seleccionadas con descripción y última actualización. |
| **US-008** Identificar zonas con mala comunicación *(o corte inicial de **US-007**)* | Análisis (EP-05) | Could | L *(o XL)* | 8 *(o 13)* | Red disponible | Calcular indicadores explícitos de acceso y tiempos de desplazamiento por zona/ubicación documentando umbrales y supuestos. |

**Total estimado del corte recomendado:** **35 puntos Fibonacci** (o **40 puntos** si se opta por **US-007** en lugar de **US-008**).  

*Nota de alcance:* Si Pedro y Rodrigo priorizan **US-027** (*Indicar la tarjeta y el ámbito de validez del título*, Should, 8 pts) dentro del bloque de Usuarios, puede sustituir a **US-016 + US-031** o incorporarse ajustando el alcance de Análisis para no superar los 40–42 puntos habituales del equipo.

---

## 3. Reparto de tareas y responsabilidades

### Sergio — Gobernanza del proyecto, documentación, riesgos y coordinación externa
* **Tablero Kanban y métricas:** crear y mantener actualizada la tabla Kanban con todas las Historias de Usuario en GitHub Projects, incorporando estadísticas de avance de las HU (*Stats de las HU*, pendiente del backlog).
* **README del proyecto:** revisar y actualizar el `README.md` para que refleje la arquitectura actual (backend API, frontend web, requisitos de entorno como JDK 17 y Maven, y estado real de fuentes de datos).
* **Conceptos y vocabulario del proyecto:** completar y estructurar el glosario técnico y de dominio iniciado en `product_backlog.md` (*Spike, API REST, Spring Boot, Fallback, Horarios GTFS, Servicios CIVIS, Feed, Fixtures, Timestamps, Endpoint, Maven, JDK, JUnit*, etc.).
* **Revisión de Historias de Usuario:** auditar `historiasdeusuario.md` y `product_backlog.md` para asegurar coherencia entre épicas, prioridades MoSCoW, tallas, dependencias y criterios de aceptación (corrigiendo también erratas de formato como el encabezado de registro de cambios).
* **Seguimiento continuo de riesgos:** revisar el estado de los riesgos del proyecto en **cada reunión de seguimiento**, actualizando probabilidades, impactos y medidas activas.
* **Revisión con los otros dos grupos:** gestionar y obtener la revisión externa de los otros dos grupos sobre el proyecto, documentando sus observaciones para incorporarlas al backlog.
* **Preparar la posible venta a RENFE:** adaptar la licencia entre otras cosas.

### Diego — Desarrollo con pruebas integradas, auditoría de código IA y revisión al grupo de estudio
* **Desarrollo acompañado de pruebas (Test-Alongside):** implementar las funcionalidades asignadas del sprint escribiendo las pruebas unitarias y de integración (JUnit / pruebas de API con *fixtures*) junto con cada funcionalidad, sin dejar el testing para el final del sprint.
* **Revisión y comentado de código asistido por IA:** auditar todo fragmento de código generado o asistido por herramientas de IA antes de integrarlo en `main`, verificando su corrección, eliminando código innecesario y añadiendo comentarios claros que expliquen su lógica y decisiones de diseño.
* **Revisión al grupo de estudio:** realizar la revisión cruzada del trabajo del **grupo de estudio**, comprobando criterios de aceptación, calidad del código y funcionamiento, y dejando constancia de las incidencias o mejoras detectadas.

### Íñigo — Desarrollo con pruebas integradas, auditoría de código IA y revisión al grupo de estudio
* **Desarrollo acompañado de pruebas (Test-Alongside):** desarrollar las funcionalidades asignadas escribiendo sus correspondientes pruebas automáticas de forma simultánea a cada historia o componente implementado.
* **Revisión y comentado de código asistido por IA:** revisar exhaustivamente el código generado o asistido por IA, validando casos límite, coherencia con el resto del repositorio y añadiendo comentarios explicativos en el código.
* **Revisión al grupo de estudio:** ejecutar junto con Diego la revisión cruzada del **grupo de estudio**, evaluando su progreso y entregables.

### Pedro y Rodrigo — Selección y desarrollo de HU (Usuarios, Incidencias y Análisis) y revisión al grupo de sombras
* **Selección final de Historias de Usuario:** acotar y confirmar en el tablero Kanban las HU concretas a abordar dentro de los tres bloques asignados:
  1. **Usuarios (EP-08):** gestión y personalización de cuentas (US-014, US-015, US-016 y/o US-027).
  2. **Incidencias:** detección técnica (US-017) y avisos en la interfaz (US-031).
  3. **Análisis (EP-05):** análisis de movilidad y zonas mal comunicadas (US-007 / US-008).
* **Implementación funcional (coordinada con Diego e Íñigo):** diseñar e implementar los modelos, endpoints y vistas correspondientes a las HU elegidas de Usuarios, Incidencias y Análisis, asegurando que cada funcionalidad se entregue con sus pruebas automáticas y con el código asistido por IA revisado y comentado.
* **Revisión al grupo de sombras:** llevar a cabo la revisión cruzada del **grupo de sombras**, verificando sus historias de usuario, código y pruebas, y documentando el feedback resultante.

### General - Memoria del proyecto para justificar las decisiones/adaptaciones y las posibles mejores
* Ver la evolución del proyecto y tener muy en cuenta como habría sido lo óptimo según la teoría scrum para. A quien se le ocurra cualquier cosa que lo apunte, aunque sea en sucio, en la memoria. (Tener en cuenta que para el examen hay que saber que habría que haber hecho, no solo lo que hemos hecho).

---

## 4. Protocolo de calidad y revisiones cruzadas

Para evitar deuda técnica y asegurar la trazabilidad entre los distintos grupos de trabajo, se establecen tres reglas operativas obligatorias durante el Sprint 5:

| Ámbito | Responsables | Regla operativa |
|---|---|---|
| **Pruebas junto a cada funcionalidad** | Diego, Íñigo, Pedro, Rodrigo | Ninguna historia pasa a revisión en el Kanban sin sus pruebas automáticas (unitarias e integración con *fixtures* locales) ejecutándose en verde. |
| **Control de código asistido por IA** | Diego, Íñigo (y todo el equipo en sus PRs) | Todo código generado o asistido por IA debe ser revisado línea a línea por un miembro del equipo y contener comentarios explicativos sobre su propósito, supuestos y casos límite. |
| **Revisiones entre grupos** | Sergio / Diego e Íñigo / Pedro y Rodrigo | • **Diego e Íñigo** revisan al **grupo de estudio**.<br>• **Pedro y Rodrigo** revisan al **grupo de sombras**.<br>• **Sergio** coordina y recaba las revisiones de los **otros dos grupos** hacia nuestro proyecto. |

---

## 5. Criterios de terminado (Definition of Done)

Una historia de usuario o tarea técnica se considera terminada cuando:

1. Cumple todos los criterios de aceptación definidos para su alcance en `historiasdeusuario.md` o `product_backlog.md`.
2. Las pruebas automáticas se han escrito junto con la funcionalidad, cubren casos normales y de error, y pasan sin depender de conexión externa.
3. Todo código generado o asistido por IA ha sido revisado manualmente y está debidamente comentado.
4. Está integrada en `main` sin duplicidades rotas entre los módulos del repositorio, y la aplicación compila y arranca correctamente.
5. La tarjeta correspondiente está actualizada en el Kanban de GitHub Projects con sus métricas al día.
6. Cuenta con la revisión de otro miembro del equipo y las evidencias preparadas para la Sprint Review.

---

## 6. Riesgos principales y medidas de mitigación

Sergio revisará esta matriz en **cada reunión de seguimiento** del sprint para actualizar su estado:

| Riesgo | Impacto | Medida de mitigación |
|---|---|---|
| **Dispersión de alcance al abarcar tres bloques (Usuarios, Incidencias y Análisis)** | Alto | Limitar la selección inicial de Pedro y Rodrigo a un corte acotado (35–40 pts) priorizando historias desbloqueadas (US-014, US-015, US-017, US-031, US-008) y dejando las de mayor tamaño (US-009, US-029, US-030) para iteraciones posteriores. |
| **Dependencias no cerradas de US-013 o de datos externos (T-API / GTFS)** | Alto | Verificar al inicio del sprint el estado real de autenticación (US-013) y la vigencia de los datos GTFS (cuya caducidad previa estaba marcada para el 21/11), utilizando datos locales y *fixtures* validados si la fuente externa presenta bloqueos. |
| **Código asistido por IA integrado sin comprensión o con errores sutiles** | Medio | Exigir revisión humana y comentarios explicativos obligatorios (supervisados por Diego e Íñigo) junto con pruebas de casos límite antes de fusionar a `main`. |
| **Retrasos en las revisiones cruzadas entre grupos** | Medio | Fijar una fecha intermedia de intercambio antes del cierre del sprint para que Diego/Íñigo (grupo de estudio), Pedro/Rodrigo (grupo de sombras) y Sergio (otros dos grupos) entreguen y reciban feedback con margen de corrección. |
| **Falta de datos reales de demanda para Análisis de Movilidad (EP-05)** | Medio | Documentar explícitamente en US-007 y US-008 el origen de los datos (red estática, tiempos calculados o registros disponibles), el tamaño de muestra y los supuestos utilizados, sin presentar estimaciones como datos observados. |

---

## 7. Entregables del sprint

1. **Tablero Kanban operativo en GitHub Projects** con las estadísticas de las Historias de Usuario actualizadas.
2. **Documentación consolidada:** `README.md` actualizado, glosario de conceptos y vocabulario completado en el backlog, y `historiasdeusuario.md` revisado.
3. **Funcionalidades implementadas y probadas** de los bloques de **Usuarios (EP-08)**, **Incidencias (US-017 / US-031)** y **Análisis (EP-05)**.
4. **Batería de pruebas automáticas** creada junto a cada funcionalidad y código asistido por IA auditado y comentado.
5. **Actas de revisión de riesgos** de cada reunión de seguimiento y **registro de feedback** de las revisiones cruzadas (grupo de estudio, grupo de sombras y otros dos grupos).