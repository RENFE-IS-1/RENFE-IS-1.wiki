# Sprint Review — Sprint 5

**Período planificado:** 17/11/2026–01/12/2026  
**Fecha de esta revisión:** 30/11/2026  
**Corte de evidencias:** commits visibles del repositorio de código y de la wiki fechados hasta el 30/11/2026, incluidos los cambios de detección de incidencias, actualización de GTFS y panel de incidencias.

## Objetivo del sprint

Ampliar la plataforma en gestión y personalización de cuentas (EP-08), incidencias y análisis de movilidad (EP-05), acompañando el desarrollo con pruebas, revisión del código, seguimiento del trabajo y coordinación.

## Resultado

**Objetivo parcialmente alcanzado, con una entrega funcional destacada en incidencias y mejoras relevantes de calidad y disponibilidad de datos.** Se dispone de detección de incidencias restringida al núcleo de Madrid, avisos oficiales, consulta desde la interfaz y declaraciones de viajeros. También se implementaron dos servicios de análisis para analistas y se automatizó la actualización y validación de horarios GTFS.

La cobertura no equivale a completar todas las capacidades propuestas: la suscripción personalizada a líneas (US-016) no está implementada; US-031 no aplica todavía esas suscripciones ni ofrece el flujo completo de detalle y vuelta a rutas; US-008 y US-030 están entregadas como API, sin una interfaz de análisis acreditada en los artefactos revisados. El planning describe un corte recomendado, pero no registra una selección definitiva de historias. Por ello, esta valoración mide los resultados observables frente al objetivo del sprint y no atribuye como compromiso cerrado un conjunto de historias que no está documentado como tal.

## Historias y resultados observables

| Historia / trabajo | Resultado al corte | Valoración |
|---|---|---|
| **US-017 — Detectar incidencias** | Detección por retrasos cuando se alcanza el umbral de trenes y retraso; registro de avisos oficiales; deduplicación y cierre de incidencias. El 30/11 se unificó la regla de identificación de líneas de Madrid entre detección y análisis, evitando contar trenes de otros núcleos con nombres de línea repetidos. Se añadió una prueba para trenes de otros núcleos. | **Completada en el backend según los criterios registrados.** La corrección de alcance geográfico elimina una fuente conocida de falsos positivos. |
| **US-031 — Consultar avisos dentro de la aplicación** | El backend ofrece incidencias activas y finalizadas recientes con filtro por línea. Se incorporó una pestaña de incidencias que identifica origen y estado, muestra descripción y horas, comunica listas vacías y errores, permite declarar incidencias como viajero y cerrar declaraciones como gestor. | **Parcial.** La consulta ya llega a la interfaz, pero no se personaliza según líneas suscritas porque US-016 no está implementada y no está construido el flujo de abrir una incidencia y volver a resultados de ruta. |
| **US-008 — Analizar zonas mal comunicadas** | `POST /api/analisis/accesibilidad` calcula indicadores por zonas y franjas, explica motivos y supuestos y aplica controles de rol. El commit incorpora pruebas con H2 y comunica 214/214 pruebas OK. | **Implementada en backend; entrega parcial de extremo a extremo.** No hay interfaz de análisis acreditada en los cambios revisados. |
| **US-030 — Evaluar impacto de incidencias** | `GET /api/analisis/incidencias` permite filtrar periodo, línea e incidencias; calcula impacto evitando solapes y distingue datos observados y estimados. Compara con una franja anterior cuando hay histórico. El commit incorpora pruebas con H2 y comunica 193/193 pruebas OK. | **Implementada en backend; entrega parcial de extremo a extremo.** No hay interfaz de análisis acreditada en los cambios revisados. Además, su incorporación amplía el corte recomendado originalmente. |
| **US-016 — Suscribirse a líneas frecuentes** | No se encontró modelo, endpoint ni interfaz para gestionar suscripciones. | **No implementada.** Esto limita la personalización prevista para US-031. |
| **US-014 y US-015 — Favoritos y rutas guardadas** | La aplicación ya contiene estas capacidades en el código antes del inicio planificado del sprint. | **Disponibles en el producto, pero no se contabilizan como nuevo trabajo de Sprint 5.** |
| **US-033 — Vigencia y carga de horarios** | Se automatizó la descarga, validación y sustitución del GTFS, con conservación de la copia válida si falla la fuente, endpoint de estado y avisos. El frontend ahora vuelve a consultar cada 10 segundos mientras faltan datos y se recarga al estar disponibles. | **Mejora técnica implementada**, con pruebas declaradas en el commit de integración. |

## Mejoras de integración y calidad incorporadas

- El feed de Renfe contiene trenes de varios núcleos. Se corrigió la detección para que retrasos de líneas homónimas de Sevilla o Valencia no generen incidencias de Cercanías Madrid; el mapa también descarta trenes ajenos al núcleo de Madrid. La regla se comparte y cuenta con pruebas de regresión.
- Se resolvió el arranque de la interfaz sin horarios: antes podía quedar sin datos hasta la siguiente actualización, fijada a media hora; ahora pregunta cada 10 segundos y recarga cuando los horarios ya están cargados.
- Se quitó **C8** de los selectores de incidencias porque no existe como línea independiente en los horarios disponibles; sí existen C8a y C8b. La selección anterior podía causar respuestas 400.
- Se actualizó el registro de riesgos a la versión 1.2: R01 se reduce por la actualización automática de GTFS, R09 se cierra al retirar Git LFS y R10 sube a nivel alto por los problemas reales de entorno y versiones detectados el 30/11.
- Los commits de US-008 y US-030 registran respectivamente 214/214 y 193/193 pruebas. La ejecución de `mvnw.cmd test -q` sobre un worktree limpio de `origin/main` en su último commit del 30/11 terminó con 260 pruebas, 0 fallos, 0 errores y 0 omitidas. Los cambios de filtrado por núcleo incluyen pruebas de regresión; el panel se valida aquí como cambio de interfaz visible en código, sin afirmar una prueba manual de aceptación que no esté registrada.

## Coordinación con otros grupos y alcance del feedback

El objetivo de coordinación cuenta con evidencia concreta en dos revisiones entre grupos realizadas el 30/11:

- **Planificador de Estudios:** Íñigo Cueto Hernández y Diego Bañares Díez revisaron la versión del commit `1654226` y la wiki; el acta documenta 31 observaciones y comprobaciones en navegador y backend, con 203 pruebas reportadas como correctas. El propio PDF identifica las posturas como propuestas y se titula borrador, por lo que se registra la actividad y sus hallazgos, no una decisión final de aceptación del producto revisado.
- **SombrApp:** Pedro y Rodrigo probaron la versión web, ejecutaron la suite del backend (45/45 según el acta) y revisaron código, README, wiki y tablero. El informe destaca el backlog, la interfaz 2D, la arquitectura aislada del módulo nativo y las pruebas; también entrega sugerencias concretas para documentación, estimaciones del backlog, métricas/DoD y seguimiento de retrospectivas y riesgos.

Estas actas documentan revisiones hechas por integrantes de RENFE-IS-1 a otros equipos. No se encontró feedback externo equivalente sobre el producto RENFE, por lo que no se atribuyen comentarios de terceros a esta review.

La selección definitiva del sprint tampoco figura en la wiki; por eso se separan el alcance recomendado y los entregables observables.

## Conclusión

Sprint 5 deja una mejora sustancial y visible en el ciclo de incidencias, desde su detección hasta su consulta y declaración en la interfaz, y corrige problemas importantes de contaminación entre núcleos, arranque sin datos y líneas inválidas. Los análisis de accesibilidad e impacto y la actualización automática de horarios amplían el valor técnico del producto y están respaldados por pruebas en los commits. El objetivo se considera **parcialmente alcanzado** porque siguen sin estar disponibles la suscripción personal a líneas y el recorrido completo de US-031, mientras que los análisis se entregan como servicios backend y no como experiencia integrada para analistas.
