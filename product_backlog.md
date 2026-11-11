Poco a poco iremos completando el product_backlog (ver guia en recursos)


### US-010 — Calcular rutas según los horarios del servicio *(técnica)*

**Historia de usuario**

Elemento técnico del Product Backlog: implementar un algoritmo de cálculo de rutas que tenga en cuenta los horarios planificados de cada servicio para obtener viajes realizables a una hora concreta, y no solo tiempos medios.

**Prioridad:** P0

**Tamaño:** 13 puntos

**Criterios de aceptación iniciales**

1. Dados un origen, un destino y una hora de salida, el sistema devuelve el itinerario con la llegada más temprana utilizando los horarios planificados almacenados.
2. Solo se consideran los servicios que circulan el día de la consulta, respetando los calendarios de laborables, fines de semana y festivos.
3. Los transbordos respetan un tiempo mínimo configurable entre la llegada de un servicio y la salida del siguiente.
4. El algoritmo puede trabajar con horarios de varias fuentes (Cercanías, Metro, EMT) cuando estén integrados en el modelo interno.
5. El cálculo responde en menos de 2 segundos para cualquier par de estaciones de la red.
6. Existen pruebas automáticas con al menos 5 trayectos conocidos cuyo resultado se ha verificado manualmente con los horarios oficiales.

**Cuestiones pendientes**

- ¿Qué algoritmo se utilizará: Connection Scan Algorithm, RAPTOR, Dijkstra dependiente del tiempo u otro?
- ¿Cómo se integran los tramos a pie de US-001 (acceso a la primera parada y salida desde la última)?
- ¿Qué tiempo mínimo de transbordo se usará por defecto? ¿Dependerá de la estación?
- Metro y parte de la EMT funcionan por frecuencias más que por horarios exactos: ¿cómo se modelarán?

**Dependencias:** US-003.

## EP-02 — Integración con fuentes externas

### US-003 — Obtener datos de servicios externos de transporte

**Historia de usuario**

Como responsable del desarrollo, quiero obtener información de las API y otras fuentes de datos de transporte para utilizarla en la planificación de rutas y en las consultas de servicio.

**Prioridad:** P0

**Tamaño:** 8 puntos

**Criterios de aceptación iniciales**

1. La aplicación puede consultar las fuentes externas que se hayan identificado y cuya utilización esté permitida.
2. Se identifica qué información proporciona cada fuente.
3. Los datos recibidos se transforman a un formato compatible con el modelo interno de la aplicación cuando sea necesario.
4. Se gestionan los errores de conexión, las respuestas inválidas y la ausencia de datos.
5. Se registra la fecha de actualización de los datos relevantes.
6. Se distingue entre información estática, horarios planificados e información en tiempo real.
7. La aplicación puede seguir utilizando los datos locales disponibles cuando una fuente externa no responda, indicando las limitaciones correspondientes.

**Cuestiones pendientes**

- ¿Qué API oficiales están disponibles para Metro de Madrid y Cercanías?
- ¿La información incluye recorridos, horarios, llegadas en tiempo real, incidencias u ocupación?
- ¿Qué condiciones de acceso, límites de uso y licencias tiene cada fuente?
- ¿Qué información conviene almacenar localmente y cuál consultar bajo demanda?
- ¿Qué pasa si la API falla?


**Inicio de sesión encriptado**
**Tests y gestión de riesgos (añadir)**

### US-017 — Detectar incidencias en las líneas *(técnica)*

**Historia de usuario**

Elemento técnico del Product Backlog: detectar automáticamente las incidencias de cada línea para poder notificarlas a los viajeros afectados.

**Prioridad:** P1

**Tamaño:** 8 puntos

**Criterios de aceptación iniciales**

1. Los avisos oficiales de incidencias publicados por las fuentes externas se registran como incidencias de las líneas afectadas.
2. Cuando al menos 3 trenes de una misma línea acumulan un retraso de 10 minutos o más, se registra una incidencia por retraso.
3. Una incidencia ya registrada que se sigue detectando no genera un registro nuevo.
4. Cuando una incidencia deja de detectarse, se marca como finalizada con su hora de fin.
5. Cada incidencia guarda la línea, el tipo, la descripción, el origen (aviso oficial o detección propia) y las horas de inicio y fin.

**Cuestiones pendientes**

- ¿Qué umbrales definitivos se usarán para considerar que hay una incidencia por retraso?
- ¿Qué fuentes publican avisos de incidencias (Renfe, Metro, EMT) y en qué formato?
- ¿Se aprovechará el histórico de incidencias en los análisis de EP-05?

**Dependencias:** US-003.

**CONCEPTOS - Spikes** (hacer)

- Spike: historia de usuario orientada a la investigación, prueba de concepto o exploración técnica o funcional.
- API (REST)
- Spring Boot
- Fallback
- Horarios GTFS
- Servicios CIVIS
- Feed
- Fixtures
- Timestamps
- Endpoint
- API
- Maven
- JDK
- JUnit

### US-003 / T-API — Obtener datos de servicios externos de transporte

**Historia de usuario**

Como responsable del desarrollo, quiero obtener información de las API y otras fuentes de datos de transporte para utilizarla en la planificación de rutas y en las consultas de servicio.

**Criterios de aceptación iniciales**

1. La aplicación puede consultar las fuentes externas que se hayan identificado y cuya utilización esté permitida.
2. Se identifica qué información proporciona cada fuente.
3. Los datos recibidos se transforman a un formato compatible con el modelo interno de la aplicación cuando sea necesario.
4. Se gestionan los errores de conexión, las respuestas inválidas y la ausencia de datos.
5. Se registra la fecha de actualización de los datos relevantes.
6. Se distingue entre información estática, horarios planificados e información en tiempo real.
7. La aplicación puede seguir utilizando los datos locales disponibles cuando una fuente externa no responda, indicando las limitaciones correspondientes.

**Cuestiones pendientes**

- ¿Qué API oficiales están disponibles para Metro de Madrid y Cercanías?
- ¿La información incluye recorridos, horarios, llegadas en tiempo real, incidencias u ocupación?
- ¿Qué condiciones de acceso, límites de uso y licencias tiene cada fuente?
- ¿Qué información conviene almacenar localmente y cuál consultar bajo demanda?