# Sprint Planning - Sprint 4

**Inicio del sprint:** 3 de noviembre de 2026  
**Final del sprint:** 17 de noviembre de 2026  
**Documento relacionado:** `historiasdeusuario.md`

---

## 1. Objetivo del sprint

### Sprint Goal

> Completar la integración de la fuente oficial de datos de Cercanías para que la aplicación web y la API REST consuman datos oficiales de extremo a extremo, sustituyendo los datos fijos actualmente utilizados. Integrar la información de tiempos y posiciones en tiempo real que Renfe proporcione y mostrar los trenes y el estado de actualización sobre el mapa. Permitir que los viajeros se registren, inicien y cierren sesión de forma segura, dejando preparada la estructura para ampliar las cuentas en un sprint posterior.

El sprint se centra en tres capacidades:

1. Integrar los datos oficiales de Cercanías en el flujo de la API y la aplicación web, con transformación al modelo interno, tratamiento de errores y pruebas.
2. Completar el mapa de Cercanías y mostrar posiciones en tiempo real únicamente cuando la fuente oficial las proporcione, indicando cuándo se actualizaron los datos.
3. Implementar el registro, inicio y cierre de sesión para viajeros. Preparar roles seguros para gestor/administrador y analista; el registro público solo podrá crear cuentas de viajero. Favoritos y otros datos personales quedan fuera de este sprint.

La disponibilidad, el formato y las condiciones de uso de la fuente oficial deben confirmarse al inicio. El README describe actualmente horarios locales/GTFS y no documenta una API oficial de posiciones en tiempo real. Si esa fuente no ofrece un feed accesible, el equipo no presentará horarios planificados como posiciones actuales: mantendrá el mapa y los horarios disponibles, y dejará el bloqueo y el alcance alternativo documentados.

---

## 2. Historias seleccionadas

Las tallas se convierten a Fibonacci según la equivalencia de `historiasdeusuario.md`: S=3, M=5, L=8 y XL=13 puntos. El tamaño de la historia completa no cambia aunque en el sprint se implemente solo un corte; los puntos de una historia parcial no se consideran terminados hasta cumplir todos sus criterios de aceptación.

| Historia / trabajo | Prioridad | Talla | Fibonacci | Estado inicial | Objetivo dentro del sprint |
|---|---:|---:|---:|---|---|
| **T-API** Integrar fuente oficial de Cercanías *(trabajo técnico; US-003 no aparece en la versión actual de `historiasdeusuario.md`)* | Must del sprint | XL | 13 | Integración específica pendiente | Consumir datos oficiales, normalizarlos, sustituir los datos fijos/locales del flujo acordado, exponerlos mediante la API y gestionar indisponibilidad y datos inválidos. |
| **US-023** Explorar la red de transporte en un mapa interactivo | Should | L | 8 | En curso | Integrar el mapa actualizado de Renfe; revisar líneas, estaciones, leyenda y servicios CIVIS, filtros, controles y adaptación a pantallas pequeñas. |
| **US-024** Visualizar los trenes en tiempo real sobre el mapa | Should | L | 8 | Pendiente; depende de T-API y US-023 | Mostrar trenes cuando haya posiciones oficiales disponibles, con línea/sentido/destino cuando existan, última actualización y estado obsoleto. |
| **US-013** Registrarse e iniciar sesión | Should | XL | 13 | Pendiente | Implementar en este sprint el corte mínimo de registro de viajeros, inicio/cierre de sesión y almacenamiento seguro. Dejar para después la eliminación de cuenta, recuperación de contraseña, favoritas, rutas y demás datos personales. |

**Total estimado del alcance seleccionado:** 42 puntos Fibonacci (13 + 8 + 8 + 13). Es una estimación inicial de todo el alcance; US-013 es un corte parcial, así que sus 13 puntos no se acreditan como completados si quedan criterios de la historia sin cumplir.

US-012 se solapa con el mapa y la visualización en tiempo real. Para este sprint, su representación de la red queda cubierta por US-023 y la capa de posiciones por US-024; no se suma una segunda estimación para la misma funcionalidad.

### Dependencias

- **T-API** es requisito para recibir y normalizar datos de posiciones en tiempo real; la API local actual usa los datos de `files/Java/data` según el README.
- **US-024** depende de T-API y de la capa de mapa de US-023.
- **US-013** puede desarrollarse en paralelo; las consultas de rutas, estaciones y llegadas deben seguir disponibles sin iniciar sesión.
- Las cuentas de gestor/administrador y analista no se crean mediante el registro público. Su alta y autorización se preparan con un mecanismo controlado.

### Fuera de este sprint

- US-014 estaciones favoritas, US-015 rutas guardadas, US-027 títulos de transporte y alertas personalizadas.
- Recuperación de contraseña, eliminación de cuenta y perfil avanzado, salvo que el equipo cierre antes el alcance imprescindible de US-013.
- Alta pública de cuentas de gestor/administrador o analista.
- Integración de Metro, EMT u otros operadores.
- Análisis de movilidad (EP-05) y posiciones en tiempo real de líneas sin datos oficiales disponibles.

---

## 3. Alcance por historia

### T-API: integración de la fuente oficial

- Confirmar la fuente concreta, formato, autenticación, permisos/licencia, límites y frecuencia de actualización.
- Crear un adaptador separado del modelo interno para evitar acoplar la aplicación al formato externo.
- Normalizar únicamente los campos realmente proporcionados: identificadores de tren, línea, estación, destino, posición y hora de actualización, cuando estén disponibles.
- Conectar el adaptador con la API REST de Spring Boot y el recorrido de consulta en la web.
- Gestionar respuestas vacías, errores HTTP, datos inválidos, pérdida de conexión y datos obsoletos.
- Mantener los horarios GTFS disponibles como información planificada cuando falle o no exista el feed en tiempo real; etiquetarlos claramente como horarios planificados.
- Añadir pruebas con respuestas válidas, incompletas, obsoletas y erróneas. Las pruebas automatizadas usarán fixtures y no dependerán de la red externa.

### US-023: mapa interactivo de Cercanías

- Integrar y terminar el mapa actualizado que ya está en desarrollo.
- Verificar que las líneas, estaciones, leyenda y servicios especiales como CIVIS se muestren de forma coherente.
- Mantener controles de zoom, desplazamiento, centrado, búsqueda/selección de estación y filtros que ya estén en el alcance.
- Preparar la capa del mapa para que US-024 pueda superponer posiciones sin recargar toda la vista.
- Comprobar legibilidad y funcionamiento en pantallas pequeñas; no ampliar a cartografía u operadores no disponibles.

### US-024: trenes en tiempo real sobre el mapa

- Mostrar solo las posiciones recibidas de una fuente oficial disponible.
- Mostrar línea, sentido y destino cuando esos campos formen parte de los datos.
- Actualizar la capa automáticamente sin recargar la página y mostrar la hora de la última actualización.
- Marcar los datos obsoletos y evitar presentarlos como actuales.
- Informar en la leyenda o detalle cuando una línea no ofrezca posiciones.
- No interpolar ni inventar la posición de un tren si no la proporciona la fuente.

### US-013: registro e inicio de sesión de viajeros

- Permitir registrar una cuenta de viajero con email no registrado y contraseña de al menos 8 caracteres, conforme a la historia actual.
- Almacenar contraseñas mediante un hash seguro; nunca en texto claro.
- Permitir iniciar y cerrar sesión, invalidando la sesión al salir.
- Mostrar errores de autenticación genéricos que no revelen si el email o la contraseña fueron incorrectos.
- Mantener públicas las consultas de rutas, estaciones y llegadas.
- Incluir la aceptación/información de privacidad necesaria para los datos que se guarden en este corte.
- Preparar los roles de viajero, gestor/administrador y analista con autorización segura. Gestor/administrador y analista no se podrán dar de alta desde el formulario público.
- No implementar favoritas, rutas guardadas, títulos, preferencias adicionales, recuperación de contraseña ni eliminación de cuenta en este corte.

---

## 4. Tareas principales

### Backend e integración

- [ ] Confirmar y documentar la fuente oficial, su formato, acceso, licencia, límites y periodicidad.
- [ ] Definir el contrato interno para datos planificados y posiciones/actualizaciones en tiempo real.
- [ ] Implementar el adaptador/cargador de Renfe y la transformación al modelo interno.
- [ ] Conectar la API REST existente a los datos integrados y retirar los datos fijos del flujo acordado.
- [ ] Añadir control de antigüedad, gestión de fallos y fallback claramente etiquetado a horarios GTFS.
- [ ] Añadir el modelo de cuenta y persistencia mínima de viajeros.
- [ ] Implementar registro, inicio/cierre de sesión y autorización por rol; restringir el alta de roles privilegiados.
- [ ] Añadir validación de entradas y respuestas de error.

### Frontend y mapa

- [ ] Finalizar la integración del mapa actualizado de Cercanías.
- [ ] Verificar estaciones, líneas, leyenda, filtros y servicios CIVIS.
- [ ] Crear la capa de trenes en tiempo real y conectarla con los datos normalizados.
- [ ] Mostrar hora de actualización, datos obsoletos, ausencia de feed y estados de error/desconexión.
- [ ] Crear los formularios de registro e inicio de sesión y la acción de cierre de sesión.
- [ ] Mantener visibles y utilizables las consultas públicas sin cuenta.

### Pruebas

- [ ] Probar la transformación de respuestas de la fuente oficial mediante fixtures representativos.
- [ ] Probar respuestas vacías, errores, campos incompletos y posiciones obsoletas.
- [ ] Comprobar el fallback a horarios planificados y sus etiquetas.
- [ ] Probar el recorrido completo fuente → API → web con datos oficiales cuando el proveedor esté disponible.
- [ ] Probar mapa y capa de trenes en resoluciones acordadas; verificar que CIVIS siga visible.
- [ ] Probar registro, inicio/cierre de sesión, credenciales erróneas y almacenamiento de contraseñas.
- [ ] Comprobar que las funciones de rutas/estaciones/llegadas no requieren cuenta y que los roles no viajeros no se crean públicamente.
- [ ] Ejecutar `mvnw.cmd test` desde `files/backendAPI` con JDK 17, según el README, y registrar el resultado.

### Documentación y seguimiento

- [ ] Documentar fuente, formato, limitaciones y configuración local.
- [ ] Documentar endpoints nuevos o modificados y estados de actualización.
- [ ] Actualizar instrucciones locales solo si cambian respecto a las del README.
- [ ] Registrar decisiones/bloqueos de seguridad, autenticación y roles.
- [ ] Preparar evidencias para la sprint review.

---

## 5. Reparto orientativo

| Persona | Responsabilidad principal | Apoyo / entregable compartido |
|---|---|---|
| **Sergio** | Fuente oficial y adaptador T-API: investigar acceso/formato e integrar el feed en el backend. | Contrato de datos y fallback GTFS con Íñigo; dejar documentadas las limitaciones reales del feed. |
| **Íñigo** | US-013 backend: modelo mínimo de cuenta, persistencia, hash de contraseñas, sesiones y roles. | Revisar seguridad del flujo con Pit; asegurar que las consultas públicas no quedan protegidas por error. |
| **Diego** | US-023: integración visual del mapa actualizado, estaciones/líneas, leyenda y filtros. | Añadir formularios de registro/inicio/cierre de sesión coordinado con Íñigo. |
| **Rodrigo** | US-024: capa de posiciones, actualización, estados de vigencia y conexión mapa/API. | Coordinar con Sergio el formato normalizado y con Diego el mapa ya iniciado. |
| **Pit** | Pruebas automatizadas de integración, datos erróneos/obsoletos y flujos de cuenta. | Revisar accesibilidad/estados visuales, ejecutar pruebas del backend y preparar evidencias. |

El mapa ya iniciado debe integrarse primero en una versión mínima funcional. El equipo revisará conjuntamente T-API y US-013 al inicio y redistribuirá trabajo si la fuente oficial requiere más esfuerzo o hay bloqueos.

---

## 6. Criterios de terminado

Una historia o corte de trabajo se considera terminado cuando:

1. Cumple los criterios de aceptación correspondientes al alcance seleccionado.
2. Está integrado con el resto del sistema, no solo implementado de forma aislada.
3. Tiene pruebas para el flujo normal y los errores relevantes; las pruebas automatizadas no dependen de la disponibilidad del proveedor externo.
4. Informa correctamente del origen y antigüedad de los datos y distingue tiempo real de horario planificado.
5. No almacena contraseñas en texto claro ni permite acceso público a funciones de roles restringidos.
6. Ha sido revisado por otra persona del equipo.
7. Está documentado y cuenta con evidencias para la sprint review.

El mapa queda terminado cuando está integrado en la web, es utilizable desde el flujo principal y puede mostrar la capa de posiciones que la fuente realmente proporcione. US-013 solo se marcará completa cuando se satisfagan todos sus criterios; si el sprint entrega únicamente el corte descrito, se registrará como trabajo parcial y se reestimará el resto.

---

## 7. Riesgos y medidas

| Riesgo | Medida |
|---|---|
| La fuente de Renfe no ofrece un endpoint/feed público accesible o requiere autenticación | Confirmarlo al inicio. No asumir disponibilidad ni inventar posiciones; registrar el bloqueo y acordar un resultado alternativo con el equipo. |
| El formato oficial difiere del modelo local | Aislarlo en un adaptador, mapear solo campos disponibles y documentar datos ausentes. |
| Los datos llegan tarde o quedan obsoletos | Guardar hora de recepción, definir el umbral de obsolescencia y avisar claramente. |
| Las pruebas dependen de Internet | Usar fixtures para las pruebas automáticas y separar de ellas la comprobación manual contra el proveedor. |
| US-013 se amplía demasiado por roles y seguridad | Limitar el sprint a viajeros registrados, sesiones y protección mínima; provisionar roles privilegiados fuera del registro público. |
| Se almacenan datos personales innecesarios | Guardar solo datos imprescindibles para autenticación; dejar favoritas y demás perfiles fuera del sprint. |
| El backend duplica clases de `files/Java` en `files/backendAPI` | Coordinar cambios en ambos árboles cuando corresponda y verificar que la API compila y arranca. |
| El mapa ya está en desarrollo y puede entrar en conflicto con cambios de la capa realtime | Integrar primero la versión base y acordar el contrato de la capa antes de que ambos cambios confluyan. |

---

## 8. Entregables del sprint

1. Adaptador documentado de la fuente oficial y datos normalizados para la API.
2. Flujo acordado de datos oficiales desde el backend hasta la web; si existe feed accesible, posiciones en tiempo real con hora/estado de actualización.
3. Mapa actualizado de Cercanías integrado, con líneas/estaciones y capas acordadas.
4. Registro, inicio y cierre de sesión de viajeros con contraseñas protegidas y roles restringidos.
5. Pruebas de fuente, transformación, errores, antigüedad de datos, autenticación y permisos.
6. Documentación breve de configuración/fuente y evidencias para la sprint review.

**Criterio principal:** una persona puede abrir la aplicación, consultar el mapa de Cercanías actualizado y, si la fuente oficial lo permite, ver posiciones reales con su vigencia; también puede crear una cuenta de viajero, iniciar sesión y cerrar sesión, mientras las consultas de transporte siguen disponibles públicamente.
