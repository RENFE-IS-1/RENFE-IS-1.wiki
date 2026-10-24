# Sprint Planning 3

**Objetivo:** integrar la API con datos reales de transporte y entregar una primera versión del frontend que permita buscar rutas, consultar la red y visualizar el estado del servicio de forma clara y agradable.

**Duración propuesta:** 10 días laborables
**Equipo:** Sergio, Íñigo, Diego, Rodrigo y Pit
**Documento relacionado:** `historiasdeusuario.md`

---

## 1. Objetivo del sprint

### Sprint Goal

> Una persona usuaria debe poder abrir la web, buscar una ruta, consultar sus resultados sobre datos reales y explorar la red con información de llegadas y posiciones en tiempo real cuando la fuente lo permita.

El énfasis será aproximadamente:

- **Frontend:** 39 puntos, el 60 % del tamaño total.
- **Backend e integración de datos:** 26 puntos, el 40 % del tamaño total.
- **Total comprometido:** 65 puntos.

Las prioridades y tamaños tienen como fuente de verdad `historiasdeusuario.md`. Se repiten aquí únicamente para dejar claro el alcance de este sprint.

---

## 2. Historias seleccionadas

### Frontend: 39 puntos

| Historia | Prioridad | Tamaño | Objetivo dentro del sprint |
|---|---:|---:|---|
| **US-020** Buscar estaciones, paradas y ubicaciones | P0 | 5 | Introducir origen, destino o estación con sugerencias claras. |
| **US-021** Configurar y lanzar una búsqueda de ruta | P0 | 5 | Crear el formulario principal y conectarlo con la API. |
| **US-022** Consultar los resultados de una ruta | P0 | 5 | Mostrar itinerarios, tiempos, transbordos y estados de forma comprensible. |
| **US-023** Explorar la red en un mapa interactivo | P1 | 8 | Mostrar líneas, estaciones, filtros y acceso al detalle. |
| **US-024** Visualizar trenes en tiempo real sobre el mapa | P1 | 8 | Representar posiciones reales, actualización y antigüedad de los datos. |
| **US-026** Utilizar la interfaz desde distintos dispositivos y con accesibilidad | P0 | 8 | Asegurar una interfaz responsive, usable y accesible. |

La pantalla inicial y la navegación común se tratarán como parte de la implementación de US-020, US-021 y US-022. No se añade US-019 como compromiso independiente para no duplicar capacidad en este sprint.

### Backend e integración de datos: 26 puntos

| Historia | Prioridad | Tamaño | Objetivo dentro del sprint |
|---|---:|---:|---|
| **US-003** Obtener datos de servicios externos de transporte | P0 | 8 | Conectar la aplicación con fuentes reales y normalizar los datos recibidos. |
| **US-004** Consultar las próximas llegadas a una estación | P1 | 5 | Servir llegadas reales, líneas, sentidos y hora de actualización. |
| **US-010** Calcular rutas según los horarios del servicio | P0 | 13 | Hacer que el cálculo use calendarios y horarios reales, respetando transbordos. |

US-010 tiene tamaño 13, por lo que se dividirá internamente en tareas técnicas durante el sprint, sin cambiar el tamaño de la HU:

1. Integrar horarios y calendarios reales.
2. Conectar el cálculo de rutas con esos horarios.
3. Validar transbordos y resultados con trayectos conocidos.

### Funcionalidades fuera del compromiso principal

- **US-013:** registrarse e iniciar sesión.
- **US-014:** guardar estaciones favoritas.
- **US-019:** pantalla principal como historia independiente.
- **US-025:** detalle completo de estación.

No se incluyen cuentas ni favoritos porque, con un reparto exacto de 65 puntos, no queda capacidad segura sin poner en riesgo la integración de la API y el frontend principal. Podrán entrar en el siguiente sprint.

US-001, US-002 y US-011 se consideran dependencias funcionales del flujo. Se validará que la implementación existente responda correctamente a través de la API, pero no se contabilizan como historias nuevas adicionales en este sprint.

---

## 3. Reparto del trabajo

Cada persona tiene una carga de **13 puntos de historias**, para un total equilibrado de 65 puntos.

| Persona | Historias asignadas | Tamaño | Responsabilidad principal |
|---|---|---:|---|
| **Sergio** | US-010 | **13** | Horarios, calendarios, cálculo de rutas con datos reales y validación de transbordos. |
| **Íñigo** | US-003, US-004 | **13** | Fuentes externas, normalización de datos, llegadas reales y contrato de la API. |
| **Diego** | US-023, US-020 | **13** | Mapa interactivo, búsqueda de estaciones y filtros de la red. |
| **Rodrigo** | US-024, US-021 | **13** | Capa de trenes en tiempo real, formulario de ruta e integración de las consultas frontend. |
| **Pit** | US-026, US-022 | **13** | Accesibilidad, responsive, presentación de resultados y estados visuales. |

### Trabajo compartido

El trabajo compartido no modifica la suma de 13 puntos por persona. Forma parte de la realización de cada historia asignada:

- Revisar el contrato de la API antes de conectar cada pantalla.
- Probar el flujo completo con datos reales.
- Revisar errores, cargas, ausencia de datos y datos desactualizados.
- Hacer revisión cruzada del código de otra persona.
- Actualizar la documentación de la parte realizada.
- Preparar evidencias para la sprint review.

---

## 4. Tareas obligatorias del sprint

### Integración de datos reales y API

- [ ] Identificar y configurar las fuentes reales disponibles para horarios, llegadas y posiciones.
- [ ] Evitar que el flujo principal del frontend dependa de datos ideales o introducidos manualmente.
- [ ] Normalizar las respuestas externas al modelo interno de la aplicación.
- [ ] Mantener visible la hora de actualización y distinguir datos reales, planificados y estimados.
- [ ] Gestionar errores de conexión, respuestas vacías, datos inválidos y fuentes no disponibles.
- [ ] Acordar y documentar el contrato de los endpoints antes de conectar todas las pantallas.
- [ ] Probar la API con datos reales y con respuestas de error controladas.

### Frontend

- [ ] Crear una navegación y una estructura visual coherentes.
- [ ] Conectar el formulario de US-021 con la API de rutas.
- [ ] Mostrar resultados de ruta sin datos simulados en el flujo principal.
- [ ] Añadir estados de carga, error, ausencia de resultados y datos desactualizados.
- [ ] Implementar búsqueda de estaciones y ubicaciones con sugerencias.
- [ ] Mostrar el mapa con líneas, estaciones, filtros y leyenda.
- [ ] Representar los trenes en tiempo real cuando la fuente proporcione posiciones.
- [ ] Hacer que la web sea usable en móvil, tableta y ordenador.
- [ ] Revisar accesibilidad de teclado, foco, contraste, textos y alternativas al mapa.

### Pruebas

- [ ] Probar el flujo completo origen-destino desde el frontend hasta la API.
- [ ] Validar rutas conocidas con horarios reales.
- [ ] Probar llegadas, líneas, sentidos y ausencia de datos.
- [ ] Probar datos desactualizados y caída de una fuente externa.
- [ ] Comprobar que el mapa no muestra posiciones como actuales cuando están obsoletas.
- [ ] Realizar pruebas unitarias de las partes nuevas o modificadas.
- [ ] Realizar pruebas de caja negra de los endpoints principales.
- [ ] Realizar una revisión visual y responsive en varias resoluciones.

### Documentación y seguimiento

- [ ] Mantener actualizado el sprint backlog.
- [ ] Registrar bloqueos y decisiones técnicas durante el sprint.
- [ ] Documentar las fuentes reales utilizadas y sus limitaciones.
- [ ] Preparar la sprint review con historias terminadas, parcialmente terminadas y pendientes.
- [ ] Registrar las pruebas realizadas y sus resultados.
- [ ] Preparar la retrospective con hechos concretos del sprint.

---

## 5. Criterios de terminado

Una historia solo se considera terminada cuando:

1. Se cumplen sus criterios de aceptación.
2. Está conectada al flujo real correspondiente, sin depender de datos simulados en la funcionalidad principal.
3. Se han probado los casos normales y los errores relevantes.
4. La interfaz informa correctamente de la antigüedad y el origen de los datos.
5. El código ha sido revisado por otra persona del equipo.
6. La documentación y las evidencias de la sprint review están actualizadas.

El sprint no se considerará terminado si solo existe código sin integración, pruebas o evidencia de funcionamiento.

---

## 6. Riesgos y medidas

| Riesgo | Medida |
|---|---|
| La fuente real no ofrece posiciones o llegadas para todos los servicios | Mostrar claramente qué datos están disponibles y cuáles son planificados o no disponibles. |
| La API y el frontend usan formatos distintos | Acordar ejemplos de respuestas antes de integrar y mantener un contrato documentado. |
| US-010 resulta demasiado grande | Dividirlo en tareas técnicas y priorizar primero horarios, calendarios y transbordos esenciales. |
| El mapa consume demasiados recursos | Limitar capas visibles, actualizar con una frecuencia controlada y probar en móvil. |
| Se dedica demasiado tiempo a la apariencia | Priorizar primero los flujos de búsqueda y resultados, y después pulir estilos sin romper la funcionalidad. |
| Una persona queda bloqueada por otra parte | Hacer una integración conjunta a mitad del sprint y utilizar respuestas de prueba solo para desbloquear desarrollo local, no como resultado final. |
| No queda tiempo para cuentas o favoritos | Mantener US-013 y US-014 fuera del compromiso y llevarlas al siguiente sprint. |

---

## 7. Entregables del sprint

1. API integrada con las fuentes reales disponibles.
2. Flujo frontend de búsqueda de ruta conectado a la API.
3. Resultados de ruta claros y utilizables.
4. Mapa interactivo con líneas, estaciones y filtros.
5. Visualización de trenes en tiempo real cuando exista el dato.
6. Interfaz responsive y con las comprobaciones básicas de accesibilidad.
7. Pruebas de API, rutas, llegadas, errores y estados de actualización.
8. Sprint review redactada con evidencias.
9. Lista de trabajo pendiente, incluyendo cuentas y estaciones favoritas.

**Criterio principal:** el resultado del sprint debe poder demostrarse ejecutando la web y realizando consultas con datos reales, no solo mostrando código o pantallas aisladas.
