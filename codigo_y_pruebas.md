# Código y pruebas

**Autor:** Pedro Vicente Polo
**Fecha:** 12/12/2026

## Índice

- [1. Herramientas y tecnologías](#1-herramientas-y-tecnologías)
- [2. Cómo está organizado el código](#2-cómo-está-organizado-el-código)
- [3. Estrategia de pruebas](#3-estrategia-de-pruebas)
- [4. Cobertura de las pruebas](#4-cobertura-de-las-pruebas)
- [5. Evolución de las pruebas sprint a sprint](#5-evolución-de-las-pruebas-sprint-a-sprint)
- [6. Problemas y qué aprendimos](#6-problemas-y-qué-aprendimos)

---

## 1. Herramientas y tecnologías

La app es un **backend en Java con Spring Boot** que ofrece una API REST y una **web de una sola página** que consume esa API. Las versiones están en el [`pom.xml`](https://github.com/RENFE-IS-1/RENFE-IS-1/blob/main/files/backendAPI/pom.xml) y la configuración en `application.properties`.

### Backend

| Herramienta | Para qué la usamos |
|---|---|
| **Java 17** | Lenguaje de todo el backend. |
| **Spring Boot 4.1.1** (Web MVC) | Servidor web y API REST (`/api/rutas`, `/api/llegadas`, `/api/incidencias`…). La red de Cercanías se carga una sola vez al arrancar y las tareas periódicas (tiempo real cada 20 s, horarios cada día a las 04:00) se programan con Spring. |
| **Spring Data JPA + H2** | Guardar usuarios, favoritos, rutas guardadas, líneas frecuentes, títulos de transporte e incidencias. H2 es una base de datos en un archivo (`data/usuarios_db`); no hay que instalar nada. |
| **Spring Security Crypto (BCrypt)** | Cifrar las contraseñas. Nunca se guardan en texto claro. |
| **springdoc-openapi (Swagger UI)** | Documentar y probar los endpoints desde el navegador (`/swagger-ui.html`), sin necesitar la web. |
| **Maven Wrapper** (`mvnw`) | Compilar, arrancar y probar sin instalar Maven: `mvnw.cmd spring-boot:run` y `mvnw.cmd test`. |


<img width="1900" height="873" alt="Swagger UI con los endpoints de la API" src="https://github.com/user-attachments/assets/36c6643d-4173-419d-8ee1-6f0af8ee5d6e" />

### Frontend

| Herramienta | Para qué la usamos |
|---|---|
| **HTML + JavaScript** | Una sola página (`static/index.html`) con pestañas: rutas, llegadas, estaciones, mapa, incidencias, análisis y cuenta. Pide los datos a la API con `fetch`. |
| **Tailwind CSS** y **Font Awesome** (por CDN) | Estilos e iconos sin tener que montar un proyecto de frontend aparte. |
| **SVG** | Plano de Cercanías (`mapas/cercanias-madrid.svg`) con zoom, desplazamiento y trenes en tiempo real encima. |

### Datos

| Fuente | Para qué la usamos |
|---|---|
| **GTFS de Renfe Cercanías** | Horarios planificados: estaciones, líneas, viajes, horas de paso, calendarios y transbordos. Desde US-033 se descarga y se valida sola al arrancar y cada día. |
| **GTFS-RT de Renfe** (JSON) | Tiempo real: posiciones de los trenes, retrasos y avisos oficiales. |

Más detalle en [Fuentes de datos](fuentes_de_datos).

### Pruebas y calidad

| Herramienta | Para qué la usamos |
|---|---|
| **JUnit 5** | Todas las pruebas automáticas. |
| **Mockito** | Simular dependencias (repositorios, otros servicios) en las pruebas unitarias. |
| **MockMvc** | Hacer peticiones HTTP a la API dentro de las pruebas, sin arrancar un servidor real. |
| **MockRestServiceServer** | Simular las respuestas de Renfe para que las pruebas no dependan de Internet. |

### Entorno de trabajo

| Herramienta | Para qué la usamos |
|---|---|
| **Eclipse** | IDE de todo el equipo. Se importa `files/backendAPI` como proyecto Maven y las pruebas se lanzan con *Run As → Maven test*. |
| **Git y GitHub** | Código, wiki y Kanban. Ver [Uso de GitHub](uso_de_github). |
| **Git LFS** (Sprints 3 a 5) | Guardar los horarios GTFS, que ocupan cientos de MB. Se quitó el 30/11, cuando US-033 empezó a descargarlos sola. |
| **Asistentes de IA** | Ver [Uso de IA](uso_de_ia). |

### Por qué estas herramientas

- **Java** porque es el lenguaje que conocía todo el equipo, y la primera versión (de terminal, Sprint 2) ya estaba hecha en Java.
- **Spring Boot** para pasar en el Sprint 3 de la terminal a una web sin reescribir la lógica: las clases que ya calculaban rutas y llegadas se reutilizaron detrás de la API.
- **H2** porque no necesita instalar ni configurar un servidor de base de datos, y en las pruebas se usa en memoria.
- **GTFS** porque es el formato estándar de horarios de transporte y Renfe lo publica gratis con licencia abierta.
- **Una sola página HTML con Tailwind** para no añadir un segundo proyecto (Node, React…) que el equipo tendría que aprender en mitad del curso.

## 2. Cómo está organizado el código

Todo el código está en [`files/backendAPI`](https://github.com/RENFE-IS-1/RENFE-IS-1/tree/main/files/backendAPI). A 08/12/2026 son **70 clases Java** (unas 9.300 líneas) y una web de una sola página (unas 5.150 líneas). El diagrama completo está en el [diagrama de clases](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/diagrama-uml.pdf).

### De la terminal a la web

| Sprint | Versión | Qué cambió |
|---|---|---|
| 2 | **Aplicación de terminal** en Java (`files/Java`) | Carga el GTFS, busca rutas y consulta llegadas desde la consola (`llegadas atocha`). |
| 3 | **Backend Spring Boot + web** (`files/backendAPI`) | La lógica de la terminal se reutiliza detrás de una API REST, y la web la consume. Durante unas semanas convivieron las dos versiones. |
| 4 (09/11) | Solo el backend | Se quita la versión de terminal para no mantener dos copias del código. Se puede recuperar con la etiqueta [`version-terminal`](https://github.com/RENFE-IS-1/RENFE-IS-1/tree/version-terminal). |

Por eso el código tiene **dos grupos de paquetes**: los que vienen de la versión de terminal (Java puro, sin Spring) y los que se añadieron con Spring Boot (`com.backendapi`).


<img width="800" height="605" alt="Paquetes del backend en el Project Explorer de Eclipse" src="https://github.com/user-attachments/assets/643068d4-ad71-4490-b8e6-d959c008a8d6" />

### Paquetes que vienen de la terminal: la red de Cercanías

Calculan todo lo que tiene que ver con horarios y trenes. No guardan nada en base de datos: la red se carga en memoria al arrancar.

| Paquete | Qué hace | Clases principales |
|---|---|---|
| `loader` | Leer y descargar los datos de Renfe | `GTFSLoader` (lee el GTFS), `DescargadorGTFS` y `AlmacenGTFS` (descargan y guardan la copia válida), `ClienteApiRenfe` (tiempo real) |
| `modelo` | La red de transporte | `Estacion`, `Linea`, `Viaje`, `ParadaHorario`, `Transbordo`, `ServicioCalendario`, `Ruta`, `Tramo`, `Llegada` |
| `repositorio` | Guardar la red en memoria | `RedTransporte`: todas las estaciones, líneas y viajes, con un cerrojo para cambiar los horarios sin parar la app |
| `consultas` | Consultas sobre estaciones | `ConsultaLlegadas` (próximos trenes), `BuscadorEstaciones` (por nombre, sin tildes y con erratas) |
| `servicio` | Rutas y precios | `ServicioBuscadorRutas` (rutas con transbordos), `ComparadoresRuta` (ordenar alternativas), `TarifasCercanias` (precio por zonas), `ComprobadorTituloTransporte` |
| `interfaces` | Contrato para fuentes externas | `FuenteDatosExterna`, que implementa `ClienteApiRenfe` |

### Paquetes de Spring Boot: la API, los usuarios y las incidencias

| Paquete | Qué hace | Clases principales |
|---|---|---|
| `com.backendapi` | Arranque, configuración y tareas periódicas | `BackendApiApplication`, `ConfiguracionRed`, `ActualizadorTiempoReal` (cada 20 s), `ActualizadorHorarios` (cada día a las 04:00) |
| `com.backendapi.controlador` | Los endpoints de la API (38 en total) | `RutasController` (`/api`: rutas, estaciones, llegadas, mapa), `AuthController`, `PreferenciasController`, `IncidenciasController`, `AnalisisController`, `EstadoDatosController` |
| `com.backendapi.servicio` | Lógica de usuarios, incidencias y análisis | `ServicioUsuarios`, `ServicioIncidencias`, `ServicioAnalisisIncidencias`, `ServicioAccesibilidadZonas`, `ServicioComparacionPeriodos` |
| `com.backendapi.modelo` | Lo que se guarda en la base de datos (entidades JPA) | `Usuario`, `EstacionFavorita`, `RutaGuardada`, `LineaFrecuente`, `Incidencia`, `DeclaracionIncidencia` |
| `com.backendapi.repositorio` | Acceso a la base de datos H2 | Un repositorio Spring Data por entidad (`UsuarioRepository`, `IncidenciaRepository`…) |

### Diseño orientado a objetos

Intentamos aplicar la **programación orientada a objetos** para que cada uno pudiera trabajar en su parte con los mínimos conflictos al juntar el código. Como todos subíamos a la misma rama (`main`), cuando dos personas tocaban el mismo archivo a la vez aparecían conflictos; repartir la lógica en clases con una sola responsabilidad lo reducía.

- **Una clase para cada responsabilidad.** Cargar los datos (`loader`), representar la red (`modelo`), hacer los cálculos (`servicio`, `consultas`) y atender las peticiones (`controlador`) están separados. Una historia nueva solía añadir sus propias clases sin tocar las de los demás: por ejemplo, US-030 creó `ServicioAnalisisIncidencias` y `AnalisisController`.
- **Encapsulación.** Las clases del modelo (`Estacion`, `Linea`, `Viaje`…) tienen sus atributos privados y se usan a través de sus métodos, así que cambiar cómo guardan los datos por dentro no obliga a cambiar el código que las usa.
- **Interfaces.** `FuenteDatosExterna` define qué debe ofrecer una fuente de datos externa y `ClienteApiRenfe` la implementa; los repositorios de Spring Data también son interfaces. Se puede cambiar la implementación, o simularla en las pruebas, sin tocar las clases que la usan.
- **Polimorfismo.** `ComparadoresRuta` ofrece un `Comparator` para cada criterio de ordenación de rutas (tiempo, precio, transbordos…), y añadir uno nuevo no obliga a modificar los que ya existen.

### Otros archivos

| Ubicación | Qué contiene |
|---|---|
| `src/main/resources/static/index.html` | Toda la web: HTML, estilos y JavaScript. |
| `src/main/resources/static/mapas/` | El plano SVG de Cercanías y sus fuentes tipográficas. |
| `src/main/resources/tarifas/` | Zonas de cada estación y precios del billete (`zonas_cercanias.csv`, `precios_cercanias.csv`). |
| `src/main/resources/application.properties` | Configuración: direcciones de Renfe, intervalos, base de datos y umbrales de incidencias. |
| `src/test/` | Las pruebas (ver [apartado 3](#3-estrategia-de-pruebas)) y un GTFS de prueba pequeño. |

### Cómo viaja una petición

Por ejemplo, cuando un viajero busca una ruta en la web:

1. La web llama a `GET /api/rutas` con el origen, el destino, la hora y el título de transporte del viajero.
2. `RutasController` recibe la petición y encuentra las dos estaciones a partir de lo escrito.
3. `ServicioBuscadorRutas` calcula las rutas sobre la red en memoria (`RedTransporte`), con los retrasos en tiempo real si los hay, y `TarifasCercanias` les pone el precio según las zonas.
4. `ComprobadorTituloTransporte` mira si el título del viajero cubre cada ruta.
5. `ServicioComparadorRutas` las ordena según el criterio elegido (tiempo, precio o transbordos, con `ComparadoresRuta`) y marca las ventajas de cada una.
6. El controlador devuelve las rutas en JSON y la web las muestra. Los avisos de incidencias de cada línea los pide la web aparte, a `/api/incidencias`.

## 3. Estrategia de pruebas

**A 08/12/2026: 404 pruebas automáticas en 35 clases, todas en verde y sin depender de Internet** (ver la [comprobación de cierre](checklist_dod)). Hay casi tantas líneas de pruebas (unas 7.900) como de código (unas 9.300).


<img width="1860" height="850" alt="Las 404 pruebas en verde en la vista JUnit de Eclipse" src="https://github.com/user-attachments/assets/9c3dbe51-cd0a-4dfc-bb98-53bd39e26d3b" />

### Cómo se ejecutan

Desde `files/backendAPI`:

```
mvnw.cmd test        (Windows)
./mvnw test          (Linux o macOS)
```

Desde Eclipse: clic derecho en `src/test/java` → **Run As → Maven test**. Al final aparecen el número de pruebas ejecutadas y los fallos.

### Tipos de prueba

| Tipo | Qué comprueba | Cómo | Ejemplos (nº de pruebas) |
|---|---|---|---|
| **Unitarias de lógica** | Una clase sola, con datos de ejemplo creados en el propio test | JUnit 5 | `ServicioBuscadorRutasTest` (25), `ComprobadorTituloTransporteTest` (14), `ConsultaLlegadasTest` (13), `TarifasCercaniasTest` (12), `BuscadorEstacionesTest` (12) |
| **Unitarias con dobles** | Servicios y controladores con sus dependencias simuladas (repositorios, otros servicios) | Mockito | `ServicioIncidenciasTest` (56), `ServicioAnalisisIncidenciasTest` (25), `ServicioAccesibilidadZonasTest` (18), `ServicioUsuariosTest` (14) |
| **Renfe simulado** | Cómo reacciona la app a lo que devuelve Renfe: datos correctos, vacíos, errores HTTP, JSON roto, coordenadas imposibles | `MockRestServiceServer` | `ActualizadorHorariosTest` (20), `DescargadorGTFSTest` (10), `ClienteApiRenfeTest` (8) |
| **Endpoints** | Peticiones HTTP a la API: respuesta, validaciones y permisos (401 sin sesión, 403 con otro rol) | MockMvc | `RutasControllerIntegrationTest` (28), `IncidenciasControllerTest` (20), `AnalisisControllerTest` (9) |
| **Integración con Spring y la base de datos** | La app arranca y los repositorios guardan y consultan bien | `@SpringBootTest` con H2 en memoria | `IncidenciaRepositoryTest` (20), `LineaFrecuenteRepositoryTest` (5), `EliminarCuentaTest`, `BackendApiApplicationTests` |
| **Concurrencia** | Cambiar los horarios mientras se calculan rutas sin que nada falle | JUnit con varios hilos | `CambioHorariosConcurrenteTest` (2) |

Las clases de prueba siguen la estructura del código (`loader`, `servicio`, `controlador`, `repositorio`…), así que cada clase importante tiene al lado su `...Test`.

### Reglas que seguimos

**1. Ninguna prueba depende de Internet ni de Renfe.**
Se acordó en la [retrospectiva del Sprint 4](sprint_4_retrospective) y está en la [Definition of Done](checklist_dod). Las respuestas de Renfe se simulan, y desde el 30/11 los tests usan un **GTFS inventado** (`src/test/resources/gtfs-pruebas`): tres líneas (C1, C3 y C5) que pasan por Atocha cada 10 minutos, menos de 300 líneas en total, en lugar de los 300 MB de horarios reales. Así las pruebas tardan poco, se pueden pasar sin conexión y siempre dan el mismo resultado.

**2. Probar los casos límite, no solo el camino normal.** Algunos ejemplos reales de nombres de prueba:

| Caso límite | Prueba |
|---|---|
| Trenes que pasan de medianoche (en GTFS, `24:05:00`) | `indicadores_trenesDespuesDeMedianoche` |
| Ramales: C4 incluye C4a y C4b | `ramalConLetra_tripIdConocidoYDesconocido_cuentanEnLaMismaLinea` |
| Buscar estaciones sin tildes y con erratas | `encuentraEstacionSinDistinguirTildes`, `endpointEstacionesDevuelveSugerenciasParcialesYConErratas` |
| Una estación sin zona tarifaria no puede dar un precio más barato | `estacionSinZona_sinPrecio` |
| Renfe devuelve un feed vacío | `feedVacioEsValidoYEliminaLaListaAnterior` |
| Trenes con coordenadas imposibles | `getTrenesMapa_ignoraVehiculosSinCoordenadasOConCoordenadasInvalidas` |
| Un horario descargado casi vacío no sustituye al bueno | `zipCasiVacioSeRechazaPorTenerPocasEstaciones` |
| Registro con datos incorrectos | `registrarViajero_rechazaNombreVacioEmailInvalidoPasswordCortaYPrivacidadNoAceptada` |

**3. Las pruebas van con el código.**
Desde el Sprint 5, cada historia se sube con sus pruebas y el mensaje del commit dice cuántas pasan. Por ejemplo, US-030 añadió 29 pruebas (193/193 OK), US-008 añadió 21 (214/214) y US-033 añadió 44 (258/258).

**4. Nombres que explican qué se prueba.**
El nombre de cada prueba dice la situación y lo que se espera (`eliminarCuenta_borraUsuarioEInvalidaSesion`), así que cuando falla se sabe qué se ha roto sin abrir el código.

### Quién escribía las pruebas

- **Al principio (Sprint 3):** Pedro escribió a mano las primeras pruebas para métodos que ya estaban implementados y no tenían ninguna: el cargador GTFS, el buscador de rutas y funciones básicas.
- **Después:** cada integrante que implementaba un método o una funcionalidad nueva completa incluía sus propias pruebas en el mismo cambio.

**No aplicamos TDD** (escribir primero la prueba y después el código). Las pruebas se escribían después de implementar, a veces bastante después. Ahora nos damos cuenta de que esto pudo causar errores: una prueba escrita sobre código que ya existe tiende a comprobar lo que el código hace, no lo que debería hacer según los criterios de aceptación, y los fallos se detectan más tarde.

### Cómo usábamos las pruebas durante el desarrollo

Las pruebas no se pasaban solo al final: formaban parte del día a día del desarrollo.

| Momento | Qué hacíamos |
|---|---|
| **Mientras programábamos** | Cada uno lanzaba desde Eclipse las pruebas de la clase que estaba tocando (*Run As → JUnit Test*), para ver enseguida si el cambio funcionaba. |
| **Antes de subir un cambio** | Pasábamos todas las pruebas con `mvnw.cmd test`. Desde el 03/12 quedó acordado hacerlo antes de cada `push` (ver [Uso de GitHub](uso_de_github)). |
| **En el mensaje del commit** | Indicábamos cuántas pruebas pasaban, por ejemplo «193/193», «214/214» o «356 pruebas, todas en verde», para que el resto supiera en qué estado quedaba `main`. |
| **Al cerrar una historia** | La [Definition of Done](checklist_dod) exige que sus pruebas automáticas pasen sin depender de servicios externos. |
| **Antes de la Sprint Review** | Se ejecutaban sobre una copia limpia de `main`. En el Sprint 5, por ejemplo, pasaron 260 pruebas sin ningún fallo ([Sprint 5 Review](sprint_5_review)). |
| **Cuando aparecía un fallo** | Se corregía y se añadía una prueba que lo reprodujera, para que no volviera a pasar (prueba de regresión). Por ejemplo, los trenes de otros núcleos o el precio de una estación sin zona. |
| **Al cerrar el proyecto** | La comprobación de cierre registra 404 de 404 pruebas en verde. |

### Comprobaciones con los datos reales

Las pruebas automáticas usan datos inventados, así que además comprobamos a mano con los datos de Renfe:

- **Llegadas (US-004):** las de Atocha se contrastaron con un cálculo hecho directamente sobre los archivos GTFS originales, y se revisaron Sol, Chamartín, Parla (estación terminal) y Villaverde Alto (trenes después de medianoche).
- **Tiempo de cálculo de rutas (US-010):** se midieron 8.930 pares de estaciones, con una media de 0,026 s y un máximo de 0,27 s.

### Pruebas manuales de la web

La web (`index.html`) no tiene pruebas automáticas. Se revisó a mano:

- **[Revisión de accesibilidad](revision_accesibilidad)** (US-026) con la herramienta axe en las seis pestañas, sin fallos al terminar; navegación con teclado y pantalla táctil.
- **Conexión lenta:** búsqueda de rutas con el perfil «3G lenta» de Chrome, entre 2,1 y 4,5 s (el criterio pedía menos de 10 s).

## 4. Cobertura de las pruebas

No usamos ninguna herramienta que mida la cobertura (qué líneas del código ejecutan las pruebas). Para saber qué partes del código tienen pruebas y cuáles no, el 12/12/2026 revisamos las clases de prueba buscando qué clases y qué endpoints del código aparecen en ellas.

### Clases

De las **70 clases** del código, **64 aparecen en al menos una prueba**. Las 6 restantes:

| Clase | Por qué no tiene prueba propia |
|---|---|
| `BackendApiApplication`, `ConfiguracionRed`, `WebConfig` | Arranque y configuración de Spring. No se prueban por separado, pero se ejecutan cada vez que una prueba con `@SpringBootTest` arranca la aplicación. |
| `FuenteDatosExterna` | Es una interfaz, sin código que probar. La implementa `ClienteApiRenfe`, que sí tiene pruebas. |
| `LlegadaDTO`, `MotivoSinLlegadas` | Se prueban de forma indirecta, a través del detalle de una estación (`/api/estaciones/{id}/detalle`). |

Las clases con más lógica son también las que más pruebas tienen:

| Clase | Líneas | Pruebas que la usan |
|---|---:|---|
| `ServicioBuscadorRutas` (rutas) | 1.029 | `ServicioBuscadorRutasTest` (25) y otras 6 clases de prueba |
| `RedTransporte` (la red en memoria) | 745 | Aparece en 17 clases de prueba |
| `ServicioIncidencias` | 568 | `ServicioIncidenciasTest` (56) y `ActualizadorTiempoRealTest`; también, a través de la API, `IncidenciasControllerTest` (20) |
| `ServicioAnalisisIncidencias` | 430 | `ServicioAnalisisIncidenciasTest` (25) |
| `ServicioAccesibilidadZonas` | 429 | `ServicioAccesibilidadZonasTest` (18) |
| `ServicioComparacionPeriodos` | 412 | `ServicioComparacionPeriodosTest` (8) |
| `ClienteApiRenfe` (tiempo real) | 324 | `ClienteApiRenfeTest` (8) y `ActualizadorTiempoRealTest` (9) |

### Endpoints de la API

De los **38 endpoints**, **34 se llaman desde alguna prueba**. Los 4 que no:

| Endpoint | Qué hace | Situación |
|---|---|---|
| `GET /api/analisis/comparacion` | Comparar dos periodos (analistas) | El servicio que hay detrás sí tiene 8 pruebas; falta probar la llamada HTTP y los permisos. |
| `GET /api/estado-tiempo-real` | Estado de la descarga del tiempo real | Sin prueba. |
| `GET /api/trenes/posiciones` | Posiciones de Renfe sin procesar | Sin prueba. La web usa `/api/trenes/mapa`, que sí está probado. |
| `GET /api/lineas/{linea}/ramales` | Ramales de una línea para el mapa | Sin prueba. |

### Lo que no cubren las pruebas automáticas

- **La web** (`index.html`, unas 5.150 líneas de HTML y JavaScript). No tiene ninguna prueba automática; se revisó a mano (ver el [apartado 3](#3-estrategia-de-pruebas)).
- **La conexión real con Renfe.** Las pruebas simulan sus respuestas, así que si Renfe cambia el formato no lo detectarían.
- **Los horarios reales.** Las pruebas usan un GTFS inventado y pequeño; los casos de la red completa se comprobaron a mano.

### Límites de esta revisión

Que una clase aparezca en una prueba no quiere decir que se prueben todos sus métodos ni todos sus `if`. Una herramienta de cobertura como JaCoCo lo mediría línea a línea, y es una de las mejoras que dejamos para el futuro (ver el [apartado 6](#6-problemas-y-qué-aprendimos)).

## 5. Evolución de las pruebas sprint a sprint

<img width="1500" height="720" alt="Evolución del número de pruebas a lo largo del proyecto" src="https://github.com/user-attachments/assets/2531c931-6f3f-4812-913b-470749e20594" />


Los números son las pruebas que había en `main` en cada momento, contadas en el historial de commits. Pueden diferir en una o dos de las que dice algún mensaje de commit, porque esas se ejecutaron antes de juntar los cambios de otros compañeros.

| Sprint | Fechas | Pruebas al final | Qué pasó |
|---|---|---:|---|
| 1 | 17/09 – 02/10 | 0 | Propuesta, requisitos e historias de usuario. Todavía no había código. |
| 2 | 02/10 – 16/10 | 0 | El 06/10 se subieron 18 pruebas JUnit de US-004 y se quitaron ese mismo día: Eclipse daba errores con el `.classpath` y la carpeta `data/`. La [retrospectiva](sprint_2_retrospective) lo recoge como uno de los problemas del sprint. |
| 3 | 20/10 – 03/11 | 41 | Pedro recupera las pruebas automáticas: cargador GTFS, búsqueda de estaciones, próximas llegadas, buscador de rutas y la API. Se documenta cómo ejecutarlas. Llegan a `main` el 04/11. |
| 4 | 03/11 – 17/11 | 48 | Pruebas del cliente de Renfe con respuestas simuladas, sin Internet. El backend llegó a no compilar y hubo que corregirlo junto con las pruebas de integración de llegadas ([evidencias](S4_Tests)). La [retrospectiva](sprint_4_retrospective) fija que ninguna prueba dependa de Internet. |
| 5 | 17/11 – 01/12 | 297 | El gran salto: cada historia nueva llega con sus pruebas. Cuentas y preferencias (Diego, 22/11), incidencias (Pedro, 22–29/11), análisis para analistas (Rodrigo, 29/11) y horarios automáticos con el GTFS de prueba (US-033, 30/11). |
| 6 | 01/12 – 15/12 | 404 | Precio por zonas y título de transporte (Íñigo y Diego), criterios pendientes de las historias revisadas (Pedro). El 03/12 se borraron pruebas de favoritas y rutas guardadas, que se recuperaron el 06/12. |

### Qué se ve en la evolución

- **Sprints 2 a 4: pocas pruebas y tarde.** Las primeras se quitaron en el Sprint 2 por problemas de Eclipse, y hasta el Sprint 4 solo hubo las 41 que escribió Pedro sobre código ya hecho, más unas pocas del cliente de Renfe.
- **Sprint 5: de 48 a 297.** El cambio coincide con la regla de que cada integrante incluye las pruebas de lo que implementa, y con el uso de H2 en memoria, que hizo fácil probar las cuentas y las incidencias sin una base de datos real.
- **Sprint 6: de 297 a 404.** Sobre todo pruebas de las historias nuevas del sprint y de los criterios de aceptación que quedaban pendientes en historias anteriores.
- **El número nunca bajó entre un sprint y el siguiente**, pero sí hubo un borrado puntual (03/12) que rompió un criterio de US-034 y obligó a recuperar las pruebas. Lo contamos en el [apartado 6](#6-problemas-y-qué-aprendimos).

## 6. Problemas y qué aprendimos

### Problemas que tuvimos

| Cuándo | Problema | Qué hicimos |
|---|---|---|
| Sprint 2 (06/10) | Las primeras 18 pruebas de US-004 daban errores en Eclipse (`.classpath`, carpeta `data/`) y **se quitaron el mismo día**. El proyecto estuvo casi un mes sin pruebas automáticas. | En el Sprint 3 se pasó a un proyecto Maven con el wrapper (`mvnw`), se explicó en el README cómo ejecutar las pruebas y Pedro escribió las 41 primeras. |
| Sprints 2 a 4 | **Las pruebas se escribían después del código** (sin TDD), y las primeras se hicieron sobre métodos que ya llevaban semanas implementados. | Desde el Sprint 5 cada integrante sube sus pruebas junto con lo que implementa. Aun así, se seguían escribiendo después del código. |
| Sprint 4 | **El backend de `main` llegó a no compilar**, y las pruebas de integración de llegadas estaban desactualizadas. | Se corrigió antes de la review, junto con las pruebas ([evidencias](S4_Tests)). |
| Sprint 4 | Las pruebas **dependían de Internet y de los datos reales de Renfe**: si Renfe no respondía o cambiaba los horarios, fallaban sin que el código estuviera mal. | Respuestas de Renfe simuladas desde el Sprint 4 y, desde el 30/11, un GTFS inventado para las pruebas. Quedó en la Definition of Done. |
| Sprint 5 | El feed de Renfe trae trenes de toda España. **Líneas con el mismo nombre en Sevilla o Valencia** (C1, C3…) creaban incidencias falsas en Madrid y aparecían en el mapa. Ninguna prueba lo detectó porque los datos de prueba solo tenían trenes de Madrid. | Se corrigió el filtro y se añadieron pruebas con trenes de otros núcleos (`trenesDeOtrosNucleos_noCuentanComoDeMadrid`, `endpointTrenesMapaIgnoraTrenesDeOtrosNucleos`…). |
| Sprint 6 (03/12) | **Se borraron pruebas** de favoritas y rutas guardadas que habían dejado de compilar, junto con comentarios del código. Una historia (US-034) dejó de cumplir un criterio. | Se recuperaron el 06/12 y se acordó pasar las pruebas antes de cada `push` (ver [Uso de GitHub](uso_de_github)). |

### Qué aprendimos

1. **Una prueba que falla no se borra: se arregla o se arregla el código.** Lo hicimos dos veces (06/10 y 03/12), y las dos veces perdimos trabajo y tuvimos que recuperarlo.
2. **Las pruebas no pueden depender de cosas que no controlamos.** Desde que Renfe se simula y usamos un GTFS inventado, las pruebas tardan poco, funcionan sin conexión y siempre dan el mismo resultado.
3. **Los datos de prueba tienen que parecerse a los reales.** El error de los trenes de Sevilla y Valencia solo apareció con los datos de Renfe, porque nuestros datos de prueba eran demasiado «limpios».
4. **Escribir la prueba antes que el código (TDD) nos habría ahorrado errores.** Al escribirlas después, las pruebas comprobaban lo que el código ya hacía, no lo que pedían los criterios de aceptación.
5. **Las pruebas solo sirven si se ejecutan.** Sin nada que las lance automáticamente, dependíamos de acordarnos de pasarlas antes de subir, y no siempre lo hicimos.
6. **Cuando cada uno prueba lo suyo, el número de pruebas crece rápido** (de 48 a 297 en el Sprint 5), pero hace falta que otro revise que las pruebas comprueban lo que deben.

### Qué haríamos distinto

- **TDD desde el principio**, al menos para la lógica de rutas, llegadas y tarifas, partiendo de los criterios de aceptación de cada historia.
- **Pruebas desde el Sprint 2**, arreglando la configuración de Eclipse en lugar de quitarlas.
- **Ejecutar las pruebas automáticamente en cada `push`** con GitHub Actions (ver [Uso de GitHub](uso_de_github)).
- **Medir la cobertura con JaCoCo** desde el Sprint 3, para ver a tiempo qué partes no tenían pruebas.
- **Pruebas automáticas de la web**, por ejemplo con Selenium o Playwright, para los recorridos principales: buscar una ruta, consultar llegadas e iniciar sesión.
- **Datos de prueba con casos reales difíciles**: trenes de otros núcleos, retrasos grandes y horarios de días festivos.
