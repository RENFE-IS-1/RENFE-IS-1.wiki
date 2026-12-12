# Sprint Retrospective — Sprint 6

**Período:** 01/12/2026–15/12/2026
**Fecha de esta retrospectiva:** 08/12/2026

## Qué ha funcionado bien

- La revisión de historias (v1.4) cambió criterios ambiguos por criterios comprobables.
- El Product Backlog dividido en tareas permitió ver qué faltaba en cada historia.
- Las decisiones de alcance quedaron escritas en [Mejoras y decisiones](mejoras_y_decisiones).
- La suite llegó a 404 pruebas sin servicios externos.

## Qué no ha funcionado bien

- El commit `1fb7102` borró pruebas y comentarios y rompió un criterio de US-034; hubo que recuperarlos.
- El Kanban y el código no coincidían a 04/12. Se corrigió antes del cierre: al terminar el sprint, el Kanban coincide con el código.
- Siguen sin registrarse las horas.
- Seis historias no se han empezado.

## Acciones para un próximo proyecto

1. Ejecutar las pruebas antes de cada `push`.
2. Actualizar el Kanban al terminar cada tarea y nombrarla en el commit.
3. Apuntar las horas de cada historia.
4. Usar la calibración de tallas de [Historias de usuario](historiasdeusuario) al estimar.

## Actualización de riesgos

Según [Gestión de riesgos 1.3](gestion_de_riesgos) (08/12/2026):

| Riesgo | Cambio |
|---|---|
| R01 Caducidad de horarios | De M a L: descarga automática y horarios válidos hasta el 28/12. |
| R02 Tiempo real | De IN a M: fuente conectada y aviso de datos antiguos. |
| R05 Código duplicado | Cerrado: solo queda `files/backendAPI`. |
| R06 Pruebas insuficientes | De M a L: 404 pruebas. |

Siguen altos R03, R04, R07, R08 y R10.