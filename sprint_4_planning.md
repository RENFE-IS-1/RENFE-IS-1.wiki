# Sprint Planning - Sprint 4

**Fechas:** 3–17 de noviembre de 2026
**Base de la planificación:** Daily Scrum del 4 de noviembre de 2026
**Documento relacionado:** `historiasdeusuario.md`

## Objetivo del sprint

### Sprint Goal

Completar el mapa de Cercanías e integrar la fuente oficial de datos en la aplicación. Mostrar posiciones de trenes solo si la fuente las proporciona y permite consultarlas. Implementar el registro, inicio y cierre de sesión de viajeros, manteniendo públicas las consultas de transporte.

La disponibilidad y las condiciones de uso de la fuente debían confirmarse al inicio. Si no hubiera un feed accesible, los horarios planificados no se presentarían como posiciones en tiempo real.

## Historias y trabajo seleccionado

Las prioridades y tallas de esta tabla siguen MoSCoW y la escala de camiseta. La columna de puntos y el total reflejan la estimación original del planning y se conservan solo por trazabilidad. Para el tamaño vigente prevalece la talla indicada en `historiasdeusuario.md` o `product_backlog.md`.

| Historia o trabajo | Prioridad | Talla | Estimación original (puntos) | Objetivo del sprint |
|---|---:|---:|---:|---|
| **T-API**, integración de la fuente oficial | Must | XL | 13 puntos | Integrar los datos disponibles y gestionar los casos en que falten o no sean válidos. Es trabajo técnico: US-003 no figura en la versión actual de `historiasdeusuario.md`. |
| **US-023**, mapa interactivo | Should | L | 8 puntos | Completar el mapa, sus líneas, estaciones, leyenda y controles. |
| **US-024**, trenes en tiempo real | Should | L | 8 puntos | Mostrar posiciones oficiales disponibles y su estado de actualización. Depende de T-API y US-023. |
| **US-013**, registro e inicio de sesión | Should | XL | 13 puntos | Implementar el alcance mínimo de cuentas de viajeros y proteger sus credenciales. |

**Estimación inicial seleccionada:** 42 puntos. US-013 tenía alcance parcial previsto, por lo que no se consideraría terminada si quedaban criterios de aceptación pendientes. US-012 se solapa con US-023 y US-024 y no se estima por duplicado.

## Dependencias y límites

- Confirmar el acceso, formato y condiciones de uso de la fuente oficial. Si no ofrece posiciones, documentar el bloqueo y mantener diferenciados los horarios planificados.
- US-024 depende de la fuente y del mapa. US-013 puede avanzar en paralelo.
- Las consultas de rutas, estaciones y llegadas deben seguir disponibles sin iniciar sesión. El registro público solo crea cuentas de viajeros.
- Quedan fuera: favoritos, rutas guardadas, títulos y alertas, recuperación de contraseña, eliminación de cuenta, otros operadores y análisis de movilidad.

## Reparto orientativo

- **Sergio:** investigar e integrar la fuente oficial, coordinar el formato de datos con Diego y documentar sus limitaciones.
- **Diego:** implementar las cuentas de usuario y coordinar la revisión de seguridad con Pedro.
- **Íñigo:** completar el mapa y coordinar con Diego los formularios de registro, inicio y cierre de sesión.
- **Rodrigo:** trabajo de US-024 sobre posiciones y actualización. La planificación indica que la documentación ya estaba hecha y que el reparto de la implementación quedaba pendiente; coordinaría con Sergio e Íñigo.
- **Pedro:** pruebas, revisión de errores y datos desactualizados, accesibilidad y evidencias para la review.

El reparto era orientativo. El equipo debía revisar al inicio el trabajo de T-API y US-013 y redistribuirlo si aparecían bloqueos.

## Definition of Done (criterios de terminado)

- Cumple los criterios de aceptación acordados para el alcance del sprint y está integrado en la aplicación.
- Se han probado el flujo normal y los errores relevantes, sin depender de la conexión externa para las pruebas automáticas.
- Se distingue la información planificada de las posiciones en tiempo real y se indica cuándo los datos están desactualizados.
- Las contraseñas no se guardan en texto claro y las funciones restringidas no quedan abiertas al público.
- Otra persona del equipo lo ha revisado y hay documentación y evidencias para la sprint review.

## Riesgos principales

- **Fuente oficial inaccesible o limitada:** confirmar su disponibilidad al principio y acordar una alternativa sin simular posiciones reales.
- **Datos incompletos o desactualizados:** mostrar solo la información recibida e indicar su vigencia.
- **Alcance y dependencias de US-024:** priorizar entregas pequeñas y no presentarla como terminada si falta su integración con la fuente y el mapa.
- **Coordinación entre mapa, datos y cuentas:** acordar el reparto y revisar los cambios compartidos antes de integrarlos.
- **Privacidad y seguridad de las cuentas:** limitar los datos guardados y no permitir que el registro público cree cuentas con permisos especiales.
