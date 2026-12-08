# Sprint Planning - Sprint 6

**Fechas del sprint:** 1–15 de diciembre de 2026
**Documentos relacionados:** `historiasdeusuario.md`, `product_backlog.md`, `estado_historias.md`, `diario_de_trabajo.md`, `memoria.md`, `gestion_de_riesgos.md`, `checklist_dod.md`

---

## 1. Sprint Goal

> Cerrar el proyecto con el estado real de las historias verificado en el producto y el Kanban, resolver las correcciones documentales pendientes y entregar una memoria final respaldada por commits, pruebas y diario de trabajo.

## 2. Trabajo planificado

| Área | Trabajo del sprint | Resultado esperado |
|---|---|---|
| **Historias y Kanban** | Revisar todas las HUs contra sus criterios de aceptación, implementación, pruebas y evidencia. Contrastar el Kanban con el repositorio y actualizar los estados solo cuando estén justificados. | Kanban y `estado_historias.md` reflejan el mismo estado verificable, con evidencia y criterios pendientes por HU. |
| **Cierre funcional** | Tras la auditoría, completar las HUs parciales cuyo trabajo restante permita terminar sus criterios y ejecutar sus pruebas. Revisar en particular las HUs parciales registradas en el estado del 30/11: US-001, 002, 003, 004, 008, 010, 011, 012, 020–026 y 030–032. Reexaminar US-016 y US-031 a la luz de los commits del 1/12; comprobar también las pantallas recientes de US-008 y US-030. | Historias cerradas de extremo a extremo cuando cumplan el DoD. Las demás quedan con criterios faltantes descritos, no marcadas como terminadas por tener código parcial. |
| **Correcciones de actas** | Resolver las observaciones pendientes de las actas de los grupos Apuestas y Taller: claridad, tamaño y criterios de las HUs, INVEST, alcance de las épicas, riesgos, backlog, roles e inconsistencias de documentación. Registrar la resolución de cada punto. | Acciones aplicadas y reflejadas en la wiki, o justificadas como no aplicables. |
| **Memoria y documentación** | Completar `memoria.md` como memoria final del proyecto. Incorporar resultados, decisiones, pruebas, limitaciones y aprendizajes. Desglosar para los cinco integrantes el porcentaje de trabajo y las horas dedicadas a wiki/documentación y producto, además de valorar calidad, correcciones y retrabajo, basándose en commits y diario. Actualizar diario, estado de HUs y review/retrospective del Sprint 5 con los cambios posteriores al 30/11. | Documentación de cierre coherente con el repositorio y el Kanban. Las horas no registradas se presentan como estimaciones y se distinguen de los datos observables. |
| **Estimaciones y esfuerzo** | Comparar la talla inicial de cada HU con el tiempo registrado, los cambios de código, pruebas, documentación y retrabajo observables. Conservar la estimación original y documentar desviaciones y una calibración para futuros trabajos. | Comparativa trazable. Las horas sin registro se identifican como estimadas, no como medidas; las líneas de código se usan solo como indicador auxiliar. |
| **Calidad y cierre** | Ejecutar la suite completa en la versión integrada, probar los flujos principales de las HUs que se cierren y verificar la [Checklist de finalización](checklist_dod). Comprobar enlaces, navegación de la wiki, README y sincronía entre documentación, Kanban y repositorio. | Pruebas y revisión registradas, incidencias de cierre corregidas y artefactos de entrega consistentes. |

La fotografía de `estado_historias.md` con fecha 30/11 registra 5 HUs completas, 18 parciales y 9 pendientes. Es solo el punto de partida: los cambios del 1/12 y la auditoría de criterios pueden cambiar el recuento. El objetivo es determinar y documentar el estado real, no alcanzar un número predeterminado de HUs completadas.

## 3. Acuerdos de trabajo y calidad

- El Kanban recoge todas las tareas de este planning y se actualiza conforme se completa cada una. No se requiere acordar un corte adicional para empezar el trabajo.
- El equipo se autoorganiza y puede redistribuir las tareas según avance el sprint; no se fijan asignaciones individuales en este planning.
- Cada HU que se cierre debe tener criterios satisfechos, pruebas relevantes, revisión e integración, con evidencia enlazada o documentada.
- En el análisis de esfuerzo se separan horas registradas de aproximaciones. El recuento de commits o líneas de código no se interpreta por sí solo como productividad.
- Las incidencias, decisiones y limitaciones que afecten al cierre se registran en el Kanban, el diario o la memoria, según corresponda.

## 4. Definition of Done

Se aplica la [Checklist de finalización](checklist_dod). Para el cierre documental, además, memoria, diario, Kanban y estado de HUs deben ser coherentes entre sí y estar respaldados por la evidencia disponible.

## 5. Riesgos principales

- **Diferencia entre Kanban y producto:** contrastar cada HU con criterios y evidencia antes de actualizar su estado.
- **Alcance de cierre mayor que el tiempo disponible (R07):** priorizar memoria, auditoría completa y correcciones que permitan cerrar HUs casi terminadas; dejar explícito el trabajo que siga pendiente.
- **Falta de registro horario:** no inventar horas; presentar claramente las estimaciones y sus límites.
- **Documentación desactualizada respecto a los últimos commits:** revisar el trabajo del 1/12 y repetir las pruebas sobre la versión integrada antes de cerrar.
- **Riesgos del proyecto sin sincronizar:** mantener las acciones y estado de riesgos alineados con [Gestión de riesgos](gestion_de_riesgos).
