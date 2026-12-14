# Sprint Planning - Sprint 3

**Fecha de inicio:** 20/10/2026

**Fecha de fin:** 03/11/2026

---

## Objetivo del sprint

Pasar de la aplicación de terminal a una **aplicación web**:

- exponer la lógica que ya existe (rutas, llegadas, estaciones) mediante una **API REST**;
- construir un **primer frontend** que permita buscar rutas, consultar llegadas, buscar estaciones y explorar la red de líneas.

Al mismo tiempo, ordenar el repositorio y la documentación (wiki, Git LFS), mantener los horarios actualizados y empezar las **pruebas automáticas**.

---

## Historias de usuario seleccionadas

Las prioridades `P0`/`P1`/`P2` y los puntos siguientes se conservan como constaban en el planning de este sprint. Son notación histórica: como equivalencia orientativa, P0 = Must, P1 = Should, P2 = Could y 3/5/8/13 puntos = S/M/L/XL. La notación vigente se define en `historiasdeusuario.md` y `product_backlog.md`.

| Historia | Prioridad (original) | Tamaño (puntos originales) | Alcance en este sprint |
|---|:-:|:-:|---|
| **US-019** Acceder a una pantalla principal estructurada | P0 | 3 | Página principal con navegación por pestañas: rutas, llegadas, estaciones y mapa |
| **US-020** Buscar estaciones, paradas y ubicaciones | P0 | 5 | Búsqueda de estaciones por nombre, sin distinguir tildes ni mayúsculas, con tolerancia a erratas y sugerencias cuando el nombre es ambiguo. Solo estaciones de Cercanías |
| **US-021** Configurar y lanzar una búsqueda de ruta | P0 | 5 | Formulario de origen y destino, con intercambio de estaciones y elección del criterio de orden, conectado a la API |
| **US-022** Consultar los resultados de una ruta de forma comprensible | P0 | 5 | Lista de rutas con sus tramos, líneas, horas, duración y transbordos |
| **US-025** Consultar el detalle de una estación y sus próximas llegadas | P1 | 5 | Pestaña de llegadas con filtro por línea y número de trenes |
| **US-023** Explorar la red de transporte en un mapa interactivo | P1 | 8 | Mapa de líneas de Cercanías Madrid y recorrido de cada línea con sus estaciones |
| **US-002** Comparar rutas alternativas *(continuación)* | P1 | 5 | Que el usuario elija el criterio de orden: tiempo, precio o transbordos (criterio 5) |
| **US-003** Obtener datos de servicios externos de transporte *(continuación)* | P0 | 8 | Actualizar los horarios GTFS y hacer que el cargador no falle con datos mal formados (criterio 4) |

**Total comprometido:** 44 puntos.

US-002 y US-003 vienen del sprint 2, donde quedaron a medias. Aquí solo se abordan los criterios indicados.

### Fuera de este sprint

- **US-012 y US-024 (trenes en tiempo real):** dependen de conectar una fuente en tiempo real (US-003), que aún no se ha investigado. Pasan al sprint 4.
- **US-013 y US-014 (cuentas y favoritos):** prioridad P2. No entran mientras el flujo principal de la web no esté terminado.
- **US-026 (responsive y accesibilidad):** se tiene en cuenta al construir la web, pero la revisión completa se deja para cuando el frontend esté estable.

---

## Tareas y asignación

### Backend e integración

- **Íñigo:** proyecto Spring Boot con API REST y Swagger UI (`files/backendAPI`):
  - endpoints de estaciones, próximas llegadas y rutas, que sirven de base a US-020, US-021, US-022 y US-025;
  - carga de la red una sola vez al arrancar.
- **Diego:**
  - búsqueda de estaciones por nombre en la API, con tolerancia a erratas y aviso de ambigüedad (US-020);
  - parámetro de criterio de orden en `/api/rutas` (US-002).
- **Sergio:**
  - endpoint de estaciones por línea (US-023);
  - actualización de los horarios GTFS (US-003).
- **Pedro:** cargador GTFS más robusto (US-003, criterio 4):
  - lectura en UTF-8;
  - campos entre comillas;
  - columnas localizadas por la cabecera.

### Frontend

- **Diego:** primera versión de la web de cara al usuario:
  - pantalla principal y pestañas (US-019);
  - formulario y resultados de rutas (US-021, US-022);
  - llegadas (US-025);
  - directorio de estaciones (US-020).
- **Sergio:** pestaña de mapa de líneas con el recorrido de cada línea (US-023).

### Pruebas

- **Pedro:** primeras pruebas JUnit del backend:
  - cargador GTFS;
  - búsqueda de estaciones y próximas llegadas;
  - buscador de rutas;
  - pruebas de integración de la API.

### Repositorio y documentación

- **Rodrigo:**
  - reorganización del repositorio (`files/Java`, datos separados del código);
  - instrucciones de instalación en el README;
  - organización de la wiki y páginas de los sprints.
- **Pedro:**
  - Git LFS para los horarios;
  - paso de la documentación del repositorio a la wiki;
  - README con los requisitos (JDK 17, Maven).
- **Sergio:**
  - épica de frontend (EP-10, US-019 a US-026);
  - prioridad y tamaño de todas las historias;
  - diario de trabajo.
- **Íñigo:** plan de gestión de riesgos.

---

## Definición de terminado

Una historia se considera terminada cuando:

1. Cumple los criterios de aceptación incluidos en el alcance de este sprint.
2. Funciona en la web conectada a la API, con los horarios reales del GTFS.
3. Está subida a `main` y el proyecto compila y arranca para todo el equipo.
4. Otra persona del equipo la ha probado.

---

## Riesgos principales del sprint

Ver [Gestión de riesgos](gestion_de_riesgos). Los que más afectan a este sprint:

- **Caducidad de los horarios:** los datos de este sprint caducan el 21/11.
- **Integración conflictiva:** todos trabajan sobre `main` a la vez.
- **Código duplicado:** las clases están en `files/Java` y en `files/backendAPI`.