# Código y pruebas

> **Nota:** las capturas y fotos se irán añadiendo más adelante.

**Autor:** Pit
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

*Pendiente: tipos de prueba con ejemplos, reglas que seguimos y cómo se ejecutan.*

## 4. Cobertura de las pruebas

*Pendiente: qué partes del código tienen pruebas y cuáles no, y cómo lo comprobamos sin herramienta de cobertura.*

## 5. Evolución de las pruebas sprint a sprint

*Pendiente: tabla con el número de pruebas en cada sprint y qué pasó.*

## 6. Problemas y qué aprendimos

*Pendiente: problemas con las pruebas y lecciones. Ver también [Uso de GitHub](uso_de_github).*
