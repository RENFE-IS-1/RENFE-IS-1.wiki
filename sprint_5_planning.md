# Sprint Planning - Sprint 5

**Inicio del sprint:** 17 de noviembre de 2026 (planificación consolidada el 20 de noviembre de 2026) --> **Final del sprint:** 1 de diciembre de 2026  

**Documentos relacionados:** `historiasdeusuario.md`, `product_backlog.md`, `sprint_3_planning.md`, `sprint_4_planning.md`

---

## 1. Sprint Goal

> Ampliar la plataforma en tres áreas: gestión y personalización de cuentas (EP-08), detección y notificación de incidencias y análisis de movilidad (EP-05), acompañando el desarrollo con pruebas, revisión del código, seguimiento del trabajo y coordinación con los otros grupos.

## 2. Alcance propuesto

El planning recoge un corte recomendado, no una selección final confirmada. **Pedro y Rodrigo deben acordar las historias y reflejar la selección definitiva en el Kanban.** Las estimaciones siguientes son orientativas:

| Área | Historias propuestas | Tallas estimadas |
|---|---|---|
| Usuarios (EP-08) | US-014 (S), US-015 (S), US-016 (M) | S, S, M |
| Incidencias | US-017 (L), US-031 (L) | L, L |
| Análisis de movilidad (EP-05) | US-008 (L) o, como alternativa, US-007 (XL) | L o XL |
| **Total del corte recomendado** | Con US-008 / con US-007 | No se suman tallas |

US-027 también figura como alternativa en el planning original. Si se elige, hay que revisar dependencias y ajustar el corte en el Kanban, no sumarla automáticamente al alcance recomendado. Los criterios de aceptación y dependencias de cada historia se mantienen en `historiasdeusuario.md` y `product_backlog.md`. Las tallas corresponden a la convención vigente de `historiasdeusuario.md`. El planning original sumaba 35/40 puntos para estos cortes; se conserva esa cifra solo como referencia histórica, ya que las tallas no se suman.

## 3. Responsabilidades

- **Sergio:** mantener Kanban, documentación y glosario; revisar riesgos en las reuniones; coordinar las revisiones externas; documentar decisiones y aprendizajes del proyecto; revisar con el equipo la licencia y titularidad antes de cualquier contacto externo.
- **Diego e Íñigo:** desarrollar con pruebas; revisar y documentar el código asistido por IA; realizar la revisión cruzada al grupo de estudio.
- **Pedro y Rodrigo:** confirmar el alcance de historias en el Kanban, coordinar su desarrollo con el equipo y realizar la revisión cruzada al grupo de sombras.

## 4. Acuerdos de trabajo y calidad

- Preparar pruebas automáticas junto con cada funcionalidad, incluidos casos normales y de error.
- Revisar manualmente y comentar el código asistido por IA antes de integrarlo, comprobando su propósito, supuestos y casos límite.
- Mantener actualizado el Kanban y registrar allí el estado real del trabajo.
- Coordinar las revisiones entre grupos con tiempo para incorporar el feedback al backlog.
- Actualizar el seguimiento de riesgos en las reuniones del sprint. Documentar también las decisiones y qué habría recomendado Scrum frente a lo realizado.

## 5. Definition of Done

La checklist común de terminado se mantiene en la página [Checklist de finalización](checklist_dod).

## 6. Riesgos principales

- **Alcance disperso (R07):** confirmar un corte asumible en el Kanban y posponer lo que exceda la capacidad.
- **Dependencias o fuentes de datos no disponibles (R01 y R02):** comprobar su estado y disponer de datos locales o *fixtures* como alternativa.
- **Errores en código asistido por IA (R11):** revisión humana y pruebas de casos límite antes de integrar.
- **Revisiones cruzadas tardías (riesgo propio del sprint, no está en el plan de riesgos):** acordar un intercambio intermedio para dejar margen a correcciones.
- **Datos insuficientes para el análisis de movilidad (relacionado con R02):** distinguir datos observados de estimaciones y documentar origen y supuestos.
