# Estado real de las historias de usuario (30/11/2026)

Fuentes: wiki (historiasdeusuario.md v1.3, product_backlog.md, plannings y reviews de los sprints 1 a 5, diario_de_trabajo.md) contrastada con el código y los commits publicados hasta el 30/11/2026. Se incorporan los cambios recientes de `static/index.html`, controladores y servicios. Las marcas (P) se refieren a observaciones de una ejecución anterior, no a una repetición manual de todos los flujos el 30/11. La suite Maven ejecutada en un worktree limpio de `origin/main` (7fec70a) terminó con 260 pruebas, 0 fallos, 0 errores y 0 omitidas.


Estados: **Completada** (cumple todos sus criterios de aceptación), **Parcial** (hay código, pero faltan criterios), **Pendiente** (no hay código).

## EP-01 Planificación de viajes y horarios

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 001 | Ruta entre dos ubicaciones | S2: fase inicial terminada (55 %) | `GET /api/rutas`, `ServicioBuscadorRutas`, pestaña Rutas | Parcial | Solo de estación a estación. No hay ubicaciones arbitrarias, estaciones cercanas ni tramos a pie de acceso (criterios 2, 3 y 5). |
| 002 | Comparar alternativas | S2: 60 %. S3: criterio 5 terminado | Hasta 5 alternativas, orden por tiempo, precio o transbordos | Parcial | No indica la ventaja de cada opción, no tiene en cuenta incidencias ni dice qué es estimado (criterios 1, 4 y 6). |
| 011 | Viajar a una hora | S2: en curso (55 %) | La API acepta `salida`, pero la web no la envía | Parcial | No existe «llegar antes de». La web no tiene campo de fecha ni hora. La actualización automática de GTFS (US-033) mitiga la caducidad de los horarios, pero no completa estos criterios de planificación. |
| 028 | Accesibilidad de la ruta | Sin sprint | Nada | Pendiente | Solo existe un tipo de incidencia «ascensores o escaleras», que no es lo mismo. |
| 004 | Próximas llegadas | S2: terminada salvo criterio 5 (90 %) | `GET /api/estaciones/{id}/llegadas`, pestaña Llegadas | Parcial | Las llegadas planificadas salen marcadas como tiempo real (P), contra el criterio 6. US-033 ahora renueva horarios y comunica su estado; no se mantiene como vigente la observación antigua de que no había resultados por caducidad del GTFS. |

## EP-04 Administración de la red

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 005 | Añadir líneas y estaciones | Sin sprint | Solo existen los roles de gestor | Pendiente | No hay endpoints de alta. |
| 006 | Paradas y conexiones | Sin sprint | Nada | Pendiente | |

## EP-05 Análisis de movilidad

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 007 | Analizar desplazamientos | S5: propuesta alternativa | Nada | Pendiente | |
| 008 | Zonas mal comunicadas | S5: propuesta | `POST /api/analisis/accesibilidad`, `ServicioAccesibilidadZonas`, informes y pruebas con H2 | Parcial | El backend calcula indicadores, motivos y comparación por franjas y documenta supuestos; no hay una interfaz de análisis acreditada. El commit informa 214/214 pruebas. |
| 009 | Nuevas paradas o líneas | Sin sprint | Nada | Pendiente | |
| 029 | Comparar periodos | Sin sprint | Nada | Pendiente | |
| 030 | Impacto de incidencias | No figura en el corte recomendado de S5 | `GET /api/analisis/incidencias`, servicio, informes y pruebas con H2 | Parcial | Backend implementado: filtros, duración afectada sin solapes, cobertura y separación de observados/estimados; compara con periodo equivalente cuando hay histórico. No hay interfaz de analista acreditada. El commit informa 193/193 pruebas. |

## EP-07 Interfaz y tiempo real

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 012 | Trenes en el mapa (general) | S4: no se estima, se solapa con 023 y 024 | Mismo código que 023 y 024 | Parcial | Igual que US-024. |
| 019 | Pantalla principal | S3: terminada | Pestañas Rutas, Llegadas, Estaciones y Mapa | Completada | |
| 020 | Buscar estaciones | S3: terminada (solo Cercanías) | `GET /api/estaciones?nombre=`, sin tildes ni mayúsculas, aviso de ambigüedad | Parcial | La búsqueda con erratas no funciona (P), aunque el S3 la prometía. No busca direcciones y el formulario de rutas no da sugerencias mientras se escribe (solo el mapa tiene lista). |
| 021 | Formulario de ruta | S3: en curso | Intercambiar origen y destino, criterio, indicador de carga | Parcial | No hay hora ni «salir/llegar». Los mensajes de error del backend se pierden por una propiedad renombrada en Spring Boot 4 (P). |
| 022 | Resultados legibles | S3: en curso | Tarjetas con tramos, líneas, horas, duración, precio y transbordos | Parcial | No distingue planificado de tiempo real (criterio 5). Explicación pobre cuando no hay ruta. |
| 023 | Mapa interactivo | S4: terminada | Mapa SVG con zoom, filtros, búsqueda, ficha de estación y leyenda | Parcial | Casi completa. Falta marcar las estaciones con incidencias o datos antiguos (criterio 6): la web no consulta incidencias. |
| 024 | Trenes en tiempo real | S4: retirada del sprint | `GET /api/trenes/mapa` y capa de trenes en la web | Parcial | El filtro del 30/11 ya limita el mapa al núcleo de Madrid y añade prueba de regresión. Siguen señalados `obsoleto` siempre falso y `destino` vacío; esos criterios no quedan resueltos por el filtro geográfico. |
| 025 | Detalle de estación | S3: en curso | Llegadas con filtro de línea y botón de favorita | Parcial | No muestra incidencias (criterio 5). Lo planificado sale como tiempo real (P). No explica por qué no hay llegadas (criterio 7). |
| 026 | Dispositivos y accesibilidad | S3: aplazada | Etiquetas ARIA, foco, teclado y diseño adaptable (mejoras del S4) | Parcial | Nunca se ha hecho la revisión completa ni se ha fijado un nivel WCAG. |
| 031 | Avisos de incidencias en la app | S5: propuesta | `/api/incidencias?linea=` y pestaña web con lista, estados, marcas de tiempo, filtro manual, formulario de declaración y cierre por gestor | Parcial | La web ya consume el endpoint y comunica estados vacíos y errores. No filtra automáticamente por líneas frecuentes (US-016 no está implementada) ni ofrece el flujo completo de detalle y vuelta a rutas. |
| 032 | Errores, vacíos y datos antiguos | Sin sprint | Algunos mensajes («No hay rutas disponibles») | Parcial | Los errores se pierden (P). No avisa de datos caducados (P). No distingue «sin resultados» de «fallo». |

## EP-08 Cuentas, personalización y alertas

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 013 | Registro e inicio de sesión | S4: terminada en alcance | `AuthController` (registro, login, logout, `/usuarios/me`, borrar cuenta), BCrypt, roles, privacidad | Completada | El criterio 5 no se puede comprobar porque todavía no existen funciones de EP-04 ni EP-05. La review pide una revisión de seguridad. |
| 014 | Estaciones favoritas | S5: propuesta | `/api/usuarios/favoritos`, estrella en llegadas, estaciones y mapa, panel personal | Completada | Ya está hecha aunque el planning solo la proponía. Si no hay sesión, invita a entrar. |
| 015 | Guardar rutas | S5: propuesta | `/api/usuarios/rutas` (crear, renombrar, borrar), guarda origen, destino y criterio y recalcula | Completada | Igual que US-014. |
| 027 | Tarjeta y título de transporte | S5: alternativa | Nada | Pendiente | |
| 016 | Suscribirse a líneas | S5: propuesta | Nada (no hay modelo ni endpoint) | Pendiente | |
| 018 | Email por incidencia | Sin sprint | Nada (no hay librería de correo) | Pendiente | |

## Técnicas (product_backlog.md)

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 003 | Datos externos (T-API) | S4: terminada en alcance | `ClienteApiRenfe`, `ActualizadorTiempoReal`, `ActualizadorHorarios`, `GET /api/estado-datos`, validación y copia de respaldo GTFS | Parcial | La descarga automática al arrancar y cada día y el fallback mitigan la caducidad. La separación entre horarios planificados y tiempo real todavía presenta problemas en llegadas y resultados; véanse US-004/022. La suite actual ejecutada en 7fec70a pasa 260/260. |
| 010 | Rutas con horarios | S2: en curso (55 %) | Buscador con calendario y transbordos | Parcial | El transbordo mínimo es fijo (2 min, no configurable). Solo Cercanías. No he comprobado si hay tests con 5 trayectos verificados (criterio 6). |
| 017 | Detectar incidencias | S5: propuesta. Diario: hecha 22-30/11 | `ServicioIncidencias`: umbral de retrasos, avisos oficiales, deduplicación, cierre automático y filtro compartido del núcleo de Madrid | Completada | La prueba añadida el 30/11 comprueba que trenes de otros núcleos no generen incidencias de Madrid. Se incorporaron casos límite y pruebas en el servicio. |

## Recuento

- Completadas: 5 (US-013, 014, 015, 017, 019)
- Parciales: 18 (US-001, 002, 003, 004, 008, 010, 011, 012, 020, 021, 022, 023, 024, 025, 026, 030, 031, 032)
- Pendientes: 9 (US-005, 006, 007, 009, 016, 018, 027, 028, 029)

## Límites de esta fotografía

- Las valoraciones históricas de varias historias de Sprints 1 a 3 proceden de documentos anteriores y pueden no reflejar una revisión reciente de todos sus criterios.
- El planning de Sprint 5 documenta un corte recomendado, no una selección final registrada en la wiki. Los estados de arriba describen el código observable y no afirman qué historias se comprometieron formalmente.
- Para US-008 y US-030 se confirma la implementación del backend y las pruebas mencionadas en sus commits; no se afirma que exista una interfaz de analista o una demo completa de aceptación.
