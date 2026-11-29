# Estado real de las historias de usuario (29/11/2026)

Fuentes: wiki (historiasdeusuario.md v1.3, product_backlog.md, planning y review de los sprints 1 a 5, diario_de_trabajo.md) contrastada con el código de `files/backendAPI` (controladores, servicios y `static/index.html`).
Los hallazgos marcados con (P) vienen de la prueba anterior ejecutando la app, en la que pasaron los 164 tests.

Estados: **Completada** (cumple todos sus criterios de aceptación), **Parcial** (hay código, pero faltan criterios), **Pendiente** (no hay código).

## EP-01 Planificación de viajes y horarios

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 001 | Ruta entre dos ubicaciones | S2: fase inicial terminada (55 %) | `GET /api/rutas`, `ServicioBuscadorRutas`, pestaña Rutas | Parcial | Solo de estación a estación. No hay ubicaciones arbitrarias, estaciones cercanas ni tramos a pie de acceso (criterios 2, 3 y 5). |
| 002 | Comparar alternativas | S2: 60 %. S3: criterio 5 terminado | Hasta 5 alternativas, orden por tiempo, precio o transbordos | Parcial | No indica la ventaja de cada opción, no tiene en cuenta incidencias ni dice qué es estimado (criterios 1, 4 y 6). |
| 011 | Viajar a una hora | S2: en curso (55 %) | La API acepta `salida`, pero la web no la envía | Parcial | No existe «llegar antes de». La web no tiene campo de fecha ni hora. Sin aviso de horarios planificados. Hoy no hay rutas porque el GTFS caducó el 21/11 (P). |
| 028 | Accesibilidad de la ruta | Sin sprint | Nada | Pendiente | Solo existe un tipo de incidencia «ascensores o escaleras», que no es lo mismo. |
| 004 | Próximas llegadas | S2: terminada salvo criterio 5 (90 %) | `GET /api/estaciones/{id}/llegadas`, pestaña Llegadas | Parcial | Las llegadas planificadas salen marcadas como tiempo real (P), contra el criterio 6. Hoy salen vacías sin aviso por el GTFS caducado (P), contra el criterio 7. |

## EP-04 Administración de la red

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 005 | Añadir líneas y estaciones | Sin sprint | Solo existen los roles de gestor | Pendiente | No hay endpoints de alta. |
| 006 | Paradas y conexiones | Sin sprint | Nada | Pendiente | |

## EP-05 Análisis de movilidad

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 007 | Analizar desplazamientos | S5: propuesta alternativa | Nada | Pendiente | |
| 008 | Zonas mal comunicadas | S5: propuesta | Nada | Pendiente | El sprint 5 termina el 1/12. |
| 009 | Nuevas paradas o líneas | Sin sprint | Nada | Pendiente | |
| 029 | Comparar periodos | Sin sprint | Nada | Pendiente | |
| 030 | Impacto de incidencias | Sin sprint | Nada | Pendiente | |

## EP-07 Interfaz y tiempo real

| US | Título corto | Qué dice la wiki | Qué hay en el código | Estado real | Nota |
|---|---|---|---|---|---|
| 012 | Trenes en el mapa (general) | S4: no se estima, se solapa con 023 y 024 | Mismo código que 023 y 024 | Parcial | Igual que US-024. |
| 019 | Pantalla principal | S3: terminada | Pestañas Rutas, Llegadas, Estaciones y Mapa | Completada | |
| 020 | Buscar estaciones | S3: terminada (solo Cercanías) | `GET /api/estaciones?nombre=`, sin tildes ni mayúsculas, aviso de ambigüedad | Parcial | La búsqueda con erratas no funciona (P), aunque el S3 la prometía. No busca direcciones y el formulario de rutas no da sugerencias mientras se escribe (solo el mapa tiene lista). |
| 021 | Formulario de ruta | S3: en curso | Intercambiar origen y destino, criterio, indicador de carga | Parcial | No hay hora ni «salir/llegar». Los mensajes de error del backend se pierden por una propiedad renombrada en Spring Boot 4 (P). |
| 022 | Resultados legibles | S3: en curso | Tarjetas con tramos, líneas, horas, duración, precio y transbordos | Parcial | No distingue planificado de tiempo real (criterio 5). Explicación pobre cuando no hay ruta. |
| 023 | Mapa interactivo | S4: terminada | Mapa SVG con zoom, filtros, búsqueda, ficha de estación y leyenda | Parcial | Casi completa. Falta marcar las estaciones con incidencias o datos antiguos (criterio 6): la web no consulta incidencias. |
| 024 | Trenes en tiempo real | S4: retirada del sprint | `GET /api/trenes/mapa` y capa de trenes en la web | Parcial | El campo de datos antiguos (`obsoleto`) siempre vale false y `destino` siempre sale vacío. El feed es nacional y no se filtra a Madrid (P). |
| 025 | Detalle de estación | S3: en curso | Llegadas con filtro de línea y botón de favorita | Parcial | No muestra incidencias (criterio 5). Lo planificado sale como tiempo real (P). No explica por qué no hay llegadas (criterio 7). |
| 026 | Dispositivos y accesibilidad | S3: aplazada | Etiquetas ARIA, foco, teclado y diseño adaptable (mejoras del S4) | Parcial | Nunca se ha hecho la revisión completa ni se ha fijado un nivel WCAG. |
| 031 | Avisos de incidencias en la app | S5: propuesta | `GET /api/incidencias?linea=` y finalizadas recientes | Parcial | Solo backend: la web no llama a `/api/incidencias` (P). No se filtra por las líneas del usuario porque US-016 no existe. |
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
| 003 | Datos externos (T-API) | S4: terminada en alcance | `ClienteApiRenfe`, `ActualizadorTiempoReal` (cada 60 s), `GTFSLoader` robusto | Parcial | El GTFS caducó y la app sigue sin avisar (P), contra el criterio 7. La fecha de actualización solo se registra a medias (criterio 5). |
| 010 | Rutas con horarios | S2: en curso (55 %) | Buscador con calendario y transbordos | Parcial | El transbordo mínimo es fijo (2 min, no configurable). Solo Cercanías. No he comprobado si hay tests con 5 trayectos verificados (criterio 6). |
| 017 | Detectar incidencias | S5: propuesta. Diario: hecha 22-27/11 | `ServicioIncidencias`: 3 trenes con 10 min o más, avisos oficiales, cierre automático | Parcial | La lógica cumple los 5 criterios, pero al no filtrar el feed a Madrid se registran incidencias de toda España (P). |

## Recuento

- Completadas: 4 (US-013, 014, 015, 019)
- Parciales: 17 (US-001, 002, 003, 004, 010, 011, 012, 017, 020, 021, 022, 023, 024, 025, 026, 031, 032)
- Pendientes: 11 (US-005, 006, 007, 008, 009, 016, 018, 027, 028, 029, 030)

## Lo que no está claro

- La wiki no tiene un estado final de US-001, 002, 004, 010 y 011 después del sprint 2, ni de US-021, 022 y 025 después del sprint 3.
- La selección definitiva del sprint 5 debía estar en el Kanban de GitHub, que no he podido ver.
- US-023 y US-003 figuran en la wiki como «terminadas en alcance», pero no cumplen todos sus criterios de aceptación.
