# Sprint Backlog - Sprint 4

**Fechas del sprint:** 03/11/2026 – 17/11/2026 · [Planning](sprint_4_planning) · [Review](sprint_4_review) · [Retrospective](sprint_4_retrospective)

> Redactado a posteriori (07/12/2026). Criterios de [Historias de usuario](historiasdeusuario) (v1.4) y tareas del [Product Backlog](product_backlog). «Cierre» es el estado según la review; «Hoy», el del Product Backlog. ✅ hecho · ◐ parcial · ❌ no hecho ·`Retirada` criterio quitado por el equipo el 06/12.

## US-003 — Obtener los datos de Renfe · Must, L · T-API, terminada en el alcance del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Cliente de Renfe con datos en tiempo real (posiciones, retrasos y avisos) | TT-003.1 | ✅ | ✅ |
| 2 | Documentar cada fuente | TT-003.2 | ❌ | ✅ |
| 3 | Convertir los datos de Renfe a clases propias | TT-003.3 | ✅ | ✅ |
| 4 | Límites de espera y tratamiento de errores, con pruebas sin Internet | TT-003.4 | ✅ | ✅ |
| 5 | Guardar la hora real de actualización de los datos | TT-003.5, .6 | ◐ | ✅ |
| 6 | Marcar «Horario previsto» o «Tiempo real» | TT-003.7 | ✅ | ✅ |
| 7 | Seguir con los horarios GTFS si falla el tiempo real | TT-003.8 | ✅ | ✅ |

## US-013 — Crear una cuenta e iniciar sesión · Should, XL · terminada en el alcance del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Registro público de viajeros | T-013.1 | ✅ | ✅ |
| 2 | Contraseñas guardadas con BCrypt | T-013.2 | ✅ | ✅ |
| 3 | Inicio de sesión con un único mensaje de error | T-013.3 | ✅ | ✅ |
| 4 | Cierre de sesión y sesiones que caducan | T-013.4 | ✅ | ✅ |
| 5 | Tipos de cuenta viajero, gestor y analista | T-013.5 | ✅ | ✅ |
| 6 | Gestor y analista no se crean desde el registro público | T-013.6 | ✅ | ✅ |
| 7 | Aceptar la política de privacidad | T-013.7 | ❌ | ✅ |
| 8 | Borrar la cuenta y sus datos | T-013.8 | ❌ | ✅ |

## US-023 — Explorar la red en un mapa interactivo · Should, L · terminada en el alcance del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Mapa con líneas, estaciones y leyenda | T-023.1 | ✅ | ✅ |
| 2 | Zoom, desplazamiento, centrado y «ver todo» | T-023.2 | ✅ | ✅ |
| 3 | Ficha de estación con sus líneas | T-023.3 | ✅ | ✅ |
| 4 | Buscar una estación desde el mapa | T-023.4 | ✅ | ✅ |
| 5 | Filtrar las líneas visibles | T-023.5 | ✅ | ✅ |
| 6 | Marcar las estaciones con incidencia | T-023.6 | ❌ | `Retirada` |
| 7 | Rendimiento con toda la red visible | T-023.8 | ❌ | `Retirada` |

## US-024 — Ver los trenes en tiempo real en el mapa · Should, L · retirada del sprint

| Criterio | Funcionalidad | Tarea | Cierre | Hoy |
|:-:|---|---|:-:|:-:|
| 1 | Trenes en el mapa con símbolo propio | T-024.1 | ◐ | ✅ |
| 2 | Destino de cada tren | T-024.2 | ❌ | ✅ |
| 3 | Refresco automático y hora de la última actualización | T-024.3 | ◐ | ✅ |
| 4 | Atenuar los trenes con datos de más de 2 minutos | T-024.4 | ❌ | ✅ |
| 5 | Ficha del tren: línea, próxima parada y retraso | T-024.5 | ❌ | ✅ |
| 6 | Botón para mostrar u ocultar los trenes | T-024.6 | ❌ | ✅ |
| 7 | Leyenda «sin tiempo real» en las líneas sin datos | T-024.7 | ❌ | ✅ |

◐ en US-024: según la review, la capa visual y el refresco periódico quedaron preparados.

## Tareas técnicas sin historia

| Tarea | Detalle | Cierre |
|---|---|:-:|
| Validación de datos de Renfe | Descartar posiciones incompletas o con coordenadas inválidas; pruebas de fallos de actualización sin Internet | ✅ |
| Normalización de llegadas | Distinguir hora planificada, estimada, retraso y origen del dato | ✅ |
| Persistencia de usuarios | JPA con H2 y consultas de perfil, favoritos y rutas guardadas | ✅ |
| Accesibilidad de la interfaz | Foco visible, teclado, etiquetas ARIA, mensajes de estado y diálogos accesibles | ✅ |
| Evidencias de pruebas | Suite del backend ejecutada y recogida en la página [Evidencias de pruebas del Sprint 4](S4_Tests) (15/11) | ✅ |
| Prioridad MoSCoW | Las prioridades P0–P2 pasan a Must, Should, Could y Won't (06/11) | ✅ |
| Gestión del sprint | Primera vez con Kanban en GitHub Projects y reuniones diarias; diagramas UML de clases del backend (06/11); retirada de la versión de terminal (09/11) | ✅ |

Fuera del sprint (planning): favoritos, rutas guardadas, títulos y alertas, recuperación de contraseña, eliminación de cuenta, otros operadores y análisis de movilidad. US-012 se fusionó después en US-023 y US-024.
