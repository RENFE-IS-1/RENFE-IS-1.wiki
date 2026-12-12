# Código y pruebas

> **Nota:** las capturas y fotos se irán añadiendo más adelante.

**Autor:** Pit
**Fecha:** 12/12/2026

## Índice

- [1. Herramientas y tecnologías](#1-herramientas-y-tecnologías)
- [2. Cómo está organizado el código](#2-cómo-está-organizado-el-código)
- [3. Estrategia de pruebas](#3-estrategia-de-pruebas)
- [4. Cobertura con JaCoCo](#4-cobertura-con-jacoco)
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
| **JaCoCo** | Medir la cobertura de las pruebas (ver [apartado 4](#4-cobertura-con-jacoco)). |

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

*Pendiente: paquetes del backend, enlace al [diagrama de clases](https://raw.githubusercontent.com/wiki/RENFE-IS-1/RENFE-IS-1/diagrama-uml.pdf) y paso de la terminal a la web.*

## 3. Estrategia de pruebas

*Pendiente: tipos de prueba con ejemplos, reglas que seguimos y cómo se ejecutan.*

## 4. Cobertura con JaCoCo

*Pendiente: cómo se mide, resultados por paquete, captura del informe e interpretación.*

## 5. Evolución de las pruebas sprint a sprint

*Pendiente: tabla con el número de pruebas en cada sprint y qué pasó.*

## 6. Problemas y qué aprendimos

*Pendiente: problemas con las pruebas y lecciones. Ver también [Uso de GitHub](uso_de_github).*
