# Sprint Backlog - Sprint 2

**Fechas del sprint:** 02/10/2026 – 16/10/2026 · [Planning](sprint_2_planning) · [Review](sprint_2_review) · [Retrospective](sprint_2_retrospective)

> Redactado a posteriori (07/12/2026). Cada línea es una funcionalidad: criterio de [Historias de usuario](historiasdeusuario) (v1.4), tarea técnica del [Product Backlog](product_backlog) y estado al cierre del sprint (según la review) → estado actual. ✅ hecho · ❌ no hecho · `Won't` descartado el 06/12 (D-06).

## 1. US-003 — Obtener los datos de Renfe (Must, L; técnico vinculado) · 50 % al cierre

- Cargar los horarios oficiales (GTFS) y consultar las estaciones por terminal · crit. 1 · ✅ → ✅
- Convertir el GTFS a objetos de la app (estaciones, líneas, viajes, horarios, transbordos) · crit. 3 · ✅ → ✅
- Datos en tiempo real: posiciones, retrasos y avisos · crit. 1 · TT-003.1 · ❌ → ✅
- Documentar cada fuente: dirección, datos, frecuencia y condiciones · crit. 2 · TT-003.2 · ❌ → ✅
- No caerse con datos mal formados o si Renfe no responde · crit. 4 · TT-003.4 · ❌ → ✅
- Seguir con datos locales si falla una fuente · crit. 7 · TT-003.8 · ❌ → ✅
- Guardar la hora de actualización y marcar «Horario previsto» o «Tiempo real» · crit. 5, 6 · TT-003.5, TT-003.7 · ❌ → ✅

## 2. US-001 — Encontrar una ruta entre dos lugares (Must, XL) · fase inicial, 55 % al cierre

- Elegir la estación de origen y la de destino, avisando si hay varias parecidas · crit. 1 · T-001.1, T-001.2 · ✅ → ✅
- Calcular la ruta solo con los datos de Cercanías Madrid · crit. 4 · T-001.1 · ✅ → ✅
- Avisar cuando no hay ruta y explicar el motivo · crit. 6 · T-001.3 · sin detalle en la review → ✅
- Mostrar todos los tramos: línea, estaciones, horas y duración · crit. 7 · T-001.4 · sin detalle en la review → ✅
- Origen o destino que no son una estación · crit. 2 · T-001.5, T-001.8 · ❌ → `Won't`
- Proponer las estaciones a 1 km o menos · crit. 3 · T-001.6 · ❌ → `Won't`
- Añadir el tramo andando hasta la estación · crit. 5 · T-001.7, T-001.9 · ❌ → `Won't`

## 3. Tareas del planning sin historia

- Preparar la estructura inicial de carpetas y del repositorio · ✅
- Configurar el entorno de desarrollo en los equipos del grupo · ✅ (problemas de Eclipse y límite de Git LFS)
- Redactar el README, la memoria y la documentación inicial de la wiki · ✅

Fuera del sprint backlog (retrospectiva): US-004, US-002, US-010 y US-011.
