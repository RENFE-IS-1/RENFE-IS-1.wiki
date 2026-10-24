# Sprint Planning 4

**Proyecto:** Sistema de planificación de Cercanías Madrid  
**Documento:** propuesta de planificación del siguiente sprint  
**Duración propuesta:** 10 días laborables  
**Equipo:** 5 personas  
**Estado:** propuesta para validar en la reunión de planning  

> Este documento se ha creado en local. No sustituye ni borra ningún documento de la wiki. La wiki se actualizará únicamente después de revisar y aprobar este contenido.

---

## 1. Objetivo del sprint

Mejorar de forma visible el frontend y continuar ampliando el backend, sin dejar de corregir errores ni de documentar correctamente el trabajo realizado.

Al terminar el sprint debemos tener:

1. Un frontend más completo y usable para consultar rutas, comparar alternativas y consultar llegadas.
2. Mejoras en la planificación por hora y en el tratamiento de errores del backend.
3. Pruebas automáticas mínimas para las funcionalidades nuevas y para los casos problemáticos.
4. Un backlog priorizado y estimado, con las historias que realmente se han trabajado claramente identificadas.
5. Documentación local ordenada, una sprint review escrita y una retrospectiva útil.
6. Una presentación de revisión preparada con tiempo y con evidencias de funcionamiento.

### Objetivo medible

Al final del sprint, una persona que clone el proyecto debe poder ejecutar el backend, abrir el frontend, probar al menos tres flujos principales y entender qué historias están implementadas, cuáles están en progreso y cuáles siguen pendientes.

---

## 2. Problemas detectados en el sprint anterior

El sprint anterior no debe repetirse con los mismos problemas. Las medidas correctoras son:

| Problema observado | Medida para este sprint |
|---|---|
| El trabajo se dividió mal y algunas personas podían quedarse con tareas poco claras | Cada persona tiene una responsabilidad técnica principal y una responsabilidad compartida de pruebas, integración o documentación |
| No estaba claro qué historias se hacían realmente | El sprint backlog incluye una tabla explícita de historias comprometidas, alcance y criterios de aceptación |
| Las historias no tenían tamaño, tiempo ni prioridad claros | Se usa prioridad P0-P3, puntos Fibonacci y horas orientativas |
| El planning, la review y la retrospective quedaron incompletos | Se definen entregables obligatorios y plantillas antes de empezar a trabajar |
| La documentación se dejó para el final | Cada tarea debe actualizar su documentación asociada antes de darse por terminada |
| Se podía perder información al reorganizar archivos o tocar la wiki | No se borra ningún documento. Se trabaja primero en local y se conserva una copia antes de actualizar la wiki |
| Las pruebas no estaban integradas en las tareas | Cada historia tiene pruebas asociadas. La Definition of Done exige al menos pruebas unitarias cuando haya lógica nueva |
| Se mezcló trabajo terminado con trabajo pendiente | En la review se separan claramente terminado, parcialmente terminado, no empezado y bloqueado |

---

## 3. Criterios de priorización

- **P0:** imprescindible para el objetivo del sprint.
- **P1:** importante, pero puede pasar al siguiente sprint si bloquea el objetivo principal.
- **P2:** necesario para completar el producto, pero no prioritario ahora.
- **P3:** mejora futura o funcionalidad que requiere decisiones previas.

La prioridad no significa que una historia se pueda hacer sin calidad. Una historia P0 que no cumpla sus criterios de aceptación no se presenta como terminada.

---

## 4. Product backlog estimado

Las horas son una estimación de trabajo total, incluyendo implementación, pruebas, revisión y documentación mínima. Los puntos representan tamaño relativo, no una promesa de horas exactas.

| Historia | Resumen | Prioridad | Tamaño | Tiempo orientativo | Estado para este sprint |
|---|---|---:|---:|---:|---|
| US-001 | Encontrar una ruta entre dos ubicaciones | P0 | 8 | 16 h | Incluida, alcance acotado a la integración actual |
| US-002 | Comparar rutas alternativas | P0 | 5 | 12 h | Incluida |
| US-003 | Obtener datos de servicios externos | P1 | 8 | 20 h | Preparación y decisiones, no implementación completa |
| US-004 | Consultar próximas llegadas | P0 | 5 | 10 h | Incluida |
| US-005 | Añadir líneas y estaciones | P2 | 5 | 14 h | Pendiente |
| US-006 | Añadir y modificar paradas y conexiones | P2 | 8 | 18 h | Pendiente |
| US-007 | Analizar desplazamientos | P2 | 8 | 20 h | Pendiente |
| US-008 | Identificar zonas con mala comunicación | P3 | 8 | 20 h | Pendiente |
| US-009 | Proponer nuevas paradas o líneas | P3 | 13 | 32 h | Pendiente |
| US-010 | Calcular rutas según horarios | P0 | 8 | 20 h | Incluida, con validación y pruebas |
| US-011 | Planificar un viaje a una hora determinada | P0 | 8 | 18 h | Incluida, con alcance mínimo viable |
| US-012 | Ver trenes en tiempo real en un mapa | P2 | 13 | 30 h | Pendiente, depende de fuentes disponibles |
| US-013 | Registrarse e iniciar sesión | P2 | 8 | 20 h | Pendiente |
| US-014 | Guardar estaciones favoritas | P3 | 3 | 6 h | Pendiente |
| US-015 | Guardar rutas | P3 | 5 | 10 h | Pendiente |
| US-016 | Suscribirse a avisos de líneas | P3 | 5 | 12 h | Pendiente |
| US-017 | Detectar incidencias | P1 | 8 | 18 h | Pendiente, requiere concretar fuentes |
| US-018 | Recibir emails de incidencias | P3 | 5 | 10 h | Pendiente |

### Historias comprometidas en este sprint

El sprint no pretende completar todo el backlog. Las historias comprometidas son:

- **US-001:** completar y estabilizar el flujo actual de búsqueda de rutas entre estaciones, incluyendo estados de error y conexión con el frontend. La búsqueda de ubicaciones arbitrarias y estaciones cercanas queda como ampliación posterior si no hay geocodificación disponible.
- **US-002:** mostrar y ordenar rutas alternativas por tiempo, precio y número de transbordos cuando esos datos estén disponibles.
- **US-004:** permitir consultar próximas llegadas desde el frontend, con filtro opcional por línea y mensaje claro sobre el origen y la actualización de los datos.
- **US-010:** validar la planificación dependiente de horarios, calendarios y transbordos, con al menos cinco trayectos conocidos comprobados manualmente.
- **US-011:** añadir una primera versión de planificación por fecha y hora, diferenciando salir a partir de una hora y llegar antes de una hora.

### Historias no comprometidas

US-003, US-005, US-006, US-007, US-008, US-009, US-012, US-013, US-014, US-015, US-016, US-017 y US-018 quedan en el product backlog. Se pueden preparar tareas técnicas, pero no se deben presentar como implementadas durante este sprint.

---

## 5. Criterios de aceptación del alcance comprometido

### US-001

- El usuario puede indicar origen y destino.
- El frontend llama al endpoint correcto y muestra carga, resultado, ruta vacía y error.
- Se gestionan estaciones inexistentes y búsquedas ambiguas.
- Se deja documentado que las ubicaciones arbitrarias todavía requieren una decisión sobre geocodificación.

### US-002

- Se pueden seleccionar los criterios de tiempo, precio y transbordos.
- Las rutas se muestran ordenadas según el criterio elegido.
- Si un dato no está disponible, se muestra como no disponible y no se inventa.
- Se muestran los principales tramos y transbordos.

### US-004

- Se puede indicar una estación y, opcionalmente, una línea.
- Se muestran las próximas llegadas disponibles.
- Se informa de la hora o fuente de actualización cuando exista.
- Se muestran mensajes útiles cuando no hay datos.

### US-010

- La hora de salida se tiene en cuenta en el cálculo.
- Se respetan los servicios disponibles para el día consultado.
- Se aplica el tiempo mínimo de transbordo configurado.
- Hay al menos cinco pruebas de trayectos conocidos y verificadas manualmente.

### US-011

- El usuario puede seleccionar fecha y hora.
- Se distinguen los modos "salir a partir de" y "llegar antes de".
- Se muestran hasta tres alternativas cuando existan.
- Se informa de que los horarios son planificados y pueden no reflejar retrasos reales.

---

## 6. Sprint backlog y reparto entre cinco personas

El reparto está equilibrado a **13 puntos por persona**. Nadie se queda únicamente con documentación. Todas las personas tienen una tarea de producto o código, una tarea de calidad y una colaboración transversal.

Las personas se mantienen como Persona 1-5 para que el equipo pueda asignarlas en la reunión. Como orientación, se puede elegir a la persona que mejor encaje con cada perfil, pero la asignación definitiva se decide entre todos y no se presupone por el nombre.

### Persona 1: frontend de búsqueda e integración inicial

**Carga orientativa: 13 puntos**

- 8 puntos: implementar el flujo frontend de US-001.
  - Formulario de origen y destino.
  - Estados de carga, éxito, ruta vacía, estación inexistente y ambigüedad.
  - Renderizado de los pasos principales de la ruta.
- 3 puntos: preparar pruebas de los estados de error del frontend y comprobar el flujo en navegador.
- 2 puntos: documentar el contrato utilizado por el frontend para `/api/rutas` y `/api/estaciones`.

**Colaboración:** revisar con Persona 2 que el contrato de la API no cambie sin avisar.

### Persona 2: backend de rutas y horarios

**Carga orientativa: 13 puntos**

- 8 puntos: completar y estabilizar US-010.
  - Revisar cálculo dependiente de la hora.
  - Revisar calendarios y transbordos.
  - Detectar casos sin servicio.
  - Preparar los cinco trayectos de referencia.
- 3 puntos: pruebas unitarias de `ServicioBuscadorRutas`, calendarios, comparadores y casos sin ruta.
- 2 puntos: revisar y estimar técnicamente las historias del product backlog relacionadas con backend.

**Colaboración:** trabajar con Persona 5 para evitar que `files/Java` y `files/backendAPI` queden desincronizados.

### Persona 3: frontend de comparación y llegadas

**Carga orientativa: 13 puntos**

- 5 puntos: terminar la presentación frontend de US-002.
  - Selector de criterio.
  - Orden visual de alternativas.
  - Transbordos, duración y datos no disponibles.
- 5 puntos: terminar el flujo frontend de US-004.
  - Búsqueda de estación.
  - Filtro por línea.
  - Número de llegadas.
  - Mensajes de datos no disponibles.
- 3 puntos: pruebas de caja negra de los endpoints de rutas y llegadas, usando peticiones reales al backend.

**Colaboración:** revisar accesibilidad básica, textos y consistencia visual con Persona 1.

### Persona 4: backend de API, errores e integración con el frontend

**Carga orientativa: 13 puntos**

- 8 puntos: completar US-011 en backend y su contrato con frontend.
  - Parámetros de fecha y hora.
  - Modo de salida y modo de llegada.
  - Límite de alternativas.
  - Respuestas claras cuando no exista servicio.
- 3 puntos: mejorar errores HTTP, validación de parámetros y mensajes de ambigüedad o estación inexistente.
- 2 puntos: preparar la estructura y el guion técnico de la presentación de revisión.

**Colaboración:** revisar con Persona 3 que los errores del backend se muestran correctamente en la interfaz.

### Persona 5: integración, calidad y documentación aplicada

**Carga orientativa: 13 puntos**

- 5 puntos: integración completa frontend-backend.
  - Probar los flujos principales desde una instalación limpia.
  - Resolver incompatibilidades entre las dos copias del código Java.
  - Confirmar instrucciones de ejecución.
- 5 puntos: plan y ejecución de regresión.
  - Pruebas unitarias que falten.
  - Pruebas de caja negra de los flujos principales.
  - Pruebas de caja blanca de ramas críticas, especialmente errores y ambigüedades.
- 3 puntos: documentación aplicada y organización local.
  - Mantener el sprint backlog actualizado.
  - Registrar decisiones y riesgos.
  - Comprobar que la review y la retrospective tienen evidencias.

**Importante:** Persona 5 no es la persona que hace "los documentos". Su tarea principal es integración y calidad. La documentación se reparte entre todas las personas en cada tarea.

---

## 7. Trabajo común obligatorio

Estas tareas no pertenecen exclusivamente a una persona:

- Cada commit debe indicar qué historia o tarea aborda.
- Cada persona actualiza la documentación de su propia tarea.
- Toda funcionalidad nueva debe tener al menos una prueba o una justificación explícita de por qué no se puede probar todavía.
- Ninguna historia se marca como terminada sin revisar sus criterios de aceptación.
- Todo bloqueo se registra el mismo día, indicando causa, impacto y siguiente acción.
- Al final de cada sesión se actualiza el estado del sprint backlog.
- Antes de modificar la wiki se guarda una copia local del documento.

---

## 8. Plan temporal propuesto

| Momento | Resultado esperado |
|---|---|
| Día 1 | Confirmar alcance, asignar Personas 1-5, revisar criterios y dejar el backlog estimado |
| Días 2-3 | Primer incremento de frontend y backend. Cada persona debe tener una rama o commit revisable |
| Día 4 | Primera integración de frontend con backend y detección de bloqueos |
| Días 5-6 | Completar funcionalidades principales y pruebas unitarias |
| Día 7 | Pruebas de caja negra, regresión y corrección de errores |
| Día 8 | Pruebas de caja blanca de ramas críticas, documentación y organización local |
| Día 9 | Congelación de alcance, preparación de demo y redacción de sprint review |
| Día 10 | Sprint review, recogida de evidencias y retrospective |

Si el sprint no dura exactamente diez días, se mantiene el orden de fases y se ajustan los días, no los criterios de calidad.

---

## 9. Definition of Ready

Una tarea entra en el sprint solo si:

- Tiene una historia o tarea técnica asociada.
- Tiene prioridad, tamaño y tiempo orientativo.
- Tiene responsable principal y persona de apoyo.
- Tiene criterios de aceptación o resultado verificable.
- Se conocen sus dependencias.
- Se ha decidido dónde se documentará.

## 10. Definition of Done

Una tarea está terminada solo si:

- El código está integrado en la rama acordada.
- La funcionalidad se ha probado manualmente cuando procede.
- Existen pruebas automáticas para la lógica nueva o se ha registrado una justificación.
- Se han revisado errores y casos límite razonables.
- La documentación de uso o decisión está actualizada.
- No se han borrado archivos de forma accidental.
- Otra persona del equipo ha revisado el resultado.
- La historia cumple sus criterios de aceptación o se marca explícitamente como parcialmente terminada.

---

## 11. Plan de pruebas

### 11.1 Pruebas unitarias obligatorias

Como mínimo se cubrirán:

- Búsqueda y normalización de estaciones.
- Estaciones inexistentes y búsquedas ambiguas.
- Cálculo de rutas sin servicio.
- Ordenación por tiempo, precio y transbordos.
- Cálculo dependiente de fecha y hora.
- Calendarios de servicio y tiempos mínimos de transbordo.
- Respuestas vacías y límites de número de resultados.

### 11.2 Pruebas de caja negra

Se probarán los endpoints como un usuario o cliente externo:

- `GET /api/estaciones`
- `GET /api/estaciones/{id}/llegadas`
- `GET /api/rutas`
- Los casos de éxito, parámetros incompletos, estación inexistente, ambigüedad y ausencia de resultados.

### 11.3 Pruebas de caja blanca

Se revisarán especialmente las ramas críticas del backend:

- Coincidencia exacta frente a coincidencia parcial.
- Alias de Atocha y Chamartín.
- Ambigüedad con varias estaciones.
- Ruta vacía.
- Criterios de ordenación desconocidos o no informados.
- Fecha sin servicios y transbordo no válido.

### 11.4 Evidencias

La carpeta local de documentación debe conservar:

- Resultado de las pruebas.
- Fecha de ejecución.
- Datos utilizados.
- Capturas o respuestas relevantes para la presentación.
- Incidencias descubiertas y su estado.

---

## 12. Gestión de riesgos

| Riesgo | Probabilidad | Impacto | Prevención | Responsable inicial |
|---|---:|---:|---|---|
| `files/Java` y `files/backendAPI` se desincronizan | Alta | Alto | Definir cuál es el cambio original y revisar ambas copias en cada modificación | Personas 2 y 5 |
| Los datos GTFS son grandes o no están disponibles | Media | Alto | No depender de una descarga nueva para cada tarea. Documentar datos de prueba y hacer una prueba mínima | Persona 5 |
| El alcance crece hacia mapas, EMT o tiempo real | Alta | Alto | Mantener US-003 y US-012 fuera del compromiso salvo preparación | Todo el equipo |
| No hay tiempo para pruebas y documentación | Alta | Alto | Reservar esos trabajos desde el día 1 dentro de cada tarea | Todo el equipo |
| Una API externa no responde | Media | Medio | Usar datos locales y marcar claramente la información estimada | Personas 2 y 4 |
| Se borran documentos o archivos al reorganizar | Media | Alto | No borrar. Mover solo con revisión y guardar copia local antes de actualizar la wiki | Persona 5 |
| Las historias se presentan como terminadas sin cumplir aceptación | Media | Alto | Revisión de criterios en la Definition of Done | Personas 1 y 4 |
| Una persona queda bloqueada por otra | Media | Medio | Cada tarea tiene apoyo y se revisan bloqueos diariamente | Todo el equipo |
| La demo falla por problemas de entorno | Media | Alto | Preparar una instalación limpia y una demo reproducible el día 8 | Persona 5 |

---

## 13. Organización local de archivos

Durante este sprint se usará el repositorio local como fuente de trabajo organizada. La propuesta es crear o mantener esta estructura sin borrar lo existente:

```text
docs/
  sprints/
    sprint_4_planning.md
    sprint_4_review.md
    sprint_4_retrospective.md
  product-backlog.md
  sprint-backlog.md
  risk-register.md
  test-plan.md
  decisions/
```

Reglas:

1. Primero se escribe y revisa localmente.
2. Después se copia o publica en la wiki.
3. No se sustituye un documento sin conservar su versión anterior.
4. No se borran páginas de la wiki para reorganizarla.
5. Los nombres siguen el patrón `sprint_N_tipo.md`.
6. La documentación del sprint se incluye en la revisión del código.
7. Antes de hacer cambios masivos se comprueba `git status`.
8. Los PDFs, datos pesados y archivos temporales no se suben al repositorio salvo decisión explícita.

---

## 14. Preparación de la sprint review

La sprint review debe escribirse como texto, no dejarse solo para explicarla oralmente. Se rellenará con datos reales, sin presentar como terminado aquello que no cumpla la Definition of Done.

### Plantilla de texto para la review

> Durante el Sprint 4 el objetivo era mejorar el frontend, ampliar el backend, corregir errores y establecer una forma más rigurosa de trabajar con pruebas y documentación.
>
> Se completaron las siguientes historias: **[indicar US y estado]**. En cada una se verificaron estos criterios: **[indicar criterios]**.
>
> La demostración se organizó en los siguientes flujos: **[búsqueda de ruta]**, **[comparación]**, **[próximas llegadas]** y **[planificación por hora]**.
>
> Las pruebas realizadas fueron: **[unitarias]**, **[caja negra]** y **[caja blanca, si procede]**. Las evidencias se encuentran en **[ruta local]**.
>
> Quedaron parcialmente terminadas o pendientes las historias **[indicar]**, debido a **[motivo]**. No se presentan como terminadas.
>
> La documentación actualizada incluye **[planning, backlog, riesgos, pruebas, review y retrospective]**.
>
> Las decisiones que pasan al siguiente sprint son **[indicar]**.

### Orden recomendado de la presentación

1. Objetivo y alcance del sprint.
2. Qué historias se comprometieron.
3. Qué historias se terminaron y cuáles no.
4. Demo del frontend.
5. Demo de la API y backend.
6. Pruebas y evidencias.
7. Riesgos e incidencias.
8. Documentación y organización del repositorio.
9. Trabajo pendiente y siguientes pasos.
10. Preguntas y comentarios.

---

## 15. Preparación de la retrospective

La retrospective debe responder con ejemplos concretos:

### Mantener

- ¿Qué práctica ayudó a integrar frontend y backend?
- ¿Qué pruebas evitaron errores?
- ¿Qué parte de la documentación fue realmente útil?

### Dejar de hacer

- ¿Qué tareas quedaron ambiguas?
- ¿Qué se empezó sin criterios de aceptación?
- ¿Qué se dejó para el último día?
- ¿Qué archivos o documentos estuvieron en riesgo?

### Empezar a hacer

- Actualizar el sprint backlog diariamente.
- Revisar el contrato de API antes de conectar el frontend.
- Hacer una integración a mitad del sprint.
- Redactar la review antes del último día.
- Guardar evidencias de pruebas desde que se ejecutan.

### Compromisos verificables para el siguiente sprint

Cada compromiso debe tener responsable, fecha y evidencia. No se aceptan compromisos genéricos como "mejorar la organización" sin indicar cómo se comprobará.

---

## 16. Decisiones pendientes para la reunión de planning

1. Confirmar la duración real del sprint.
2. Asignar nombres a Persona 1-5 según disponibilidad y fortalezas.
3. Confirmar si la planificación por hora será solo de salida o también de llegada en esta iteración.
4. Confirmar el criterio de precio cuando no exista un precio real en los datos.
5. Elegir la herramienta concreta para pruebas de caja negra.
6. Confirmar dónde se guardarán las evidencias de la presentación.
7. Revisar que la wiki tenga una copia local antes de actualizarse.
8. Aceptar o modificar las estimaciones, sin cambiar el compromiso sin registrar el motivo.

---

## 17. Resumen de compromiso

El compromiso del sprint no es hacer muchas funcionalidades superficialmente. Es entregar un incremento visible del producto, con frontend y backend conectados, pruebas mínimas, historias identificadas y documentación que permita repetir la demo y continuar el trabajo sin perder información.
