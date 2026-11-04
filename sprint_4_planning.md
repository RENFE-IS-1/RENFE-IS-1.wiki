# Sprint Planning 4

**Fecha de planificación:** 4 de noviembre de 2026  
**Inicio previsto del sprint:** 3 de noviembre de 2026  
**Duración propuesta:** 10 días laborables  
**Equipo:** Sergio, Íñigo, Diego, Rodrigo y Pit  
**Documento relacionado:** `historiasdeusuario.md`

> Este planning se formaliza el 4 de noviembre aunque el trabajo del mapa actualizado ya haya comenzado. La historia se incluye como trabajo en curso y se evaluará según su resultado final, sin presentar como pendiente una tarea que ya está iniciada.

---

## 1. Objetivo del sprint

### Sprint Goal

> Una persona usuaria debe poder consultar la red de Cercanías con el mapa actualizado, recibir información de servicio en tiempo real cuando Renfe la proporcione, crear una cuenta y guardar estaciones favoritas para acceder rápidamente a sus consultas habituales.

El sprint se centra en cuatro capacidades:

1. Integrar la fuente de tiempos y posiciones en tiempo real de Renfe.
2. Mostrar los trenes y el estado de actualización sobre el mapa.
3. Permitir el registro, inicio y cierre de sesión de viajeros.
4. Permitir guardar y consultar estaciones favoritas.

**Total comprometido:** 35 puntos de historia.

La integración de la fuente en tiempo real y la actualización del mapa son las partes técnicas prioritarias. Las cuentas y las favoritas completan el primer flujo personalizado de la aplicación.

---

## 2. Historias seleccionadas

| Historia | Prioridad | Tamaño | Estado inicial | Objetivo dentro del sprint |
|---|---:|---:|---|---|
| **US-003** Obtener datos de servicios externos de transporte | P0 | 8 | Pendiente de integración específica | Integrar la fuente de datos de Renfe, normalizar respuestas y gestionar errores o datos no disponibles. |
| **US-024** Visualizar los trenes en tiempo real sobre el mapa | P1 | 8 | Dependiente de US-003 y US-023 | Mostrar posiciones, línea, sentido, destino, última actualización y estado de obsolescencia. |
| **US-013** Registrarse e iniciar sesión | P2 | 8 | Pendiente | Permitir registro de viajeros, autenticación, cierre de sesión y protección de los datos personales. |
| **US-014** Guardar estaciones favoritas | P2 | 3 | Pendiente | Permitir guardar, consultar y eliminar estaciones favoritas para usuarios autenticados. |
| **US-023** Explorar la red de transporte en un mapa interactivo | P1 | 8 | En curso | Finalizar la incorporación del mapa actualizado de Renfe, sus capas, leyenda, estaciones y filtros. |

### Dependencias

- **US-003** es la base de la información en tiempo real.
- **US-024** depende de US-003 y de la capa funcional del mapa de US-023.
- **US-014** depende de US-013 y reutiliza la consulta de próximas llegadas de US-004.
- La consulta de rutas y llegadas sin iniciar sesión debe seguir disponible.

---

## 3. Alcance por historia

### US-003: integración de la fuente de Renfe

- Identificar el formato y los endpoints disponibles para tiempos, posiciones, incidencias o actualizaciones de viaje.
- Crear un adaptador separado del modelo interno para no acoplar el resto de la aplicación a la respuesta externa.
- Normalizar identificadores de tren, línea, estación, destino, posición, retraso y hora de actualización.
- Gestionar respuestas vacías, errores HTTP, datos inválidos, límites de consulta y pérdida de conexión.
- Mantener los horarios GTFS como fallback cuando no haya datos en tiempo real.
- Indicar siempre si un dato es planificado, estimado o recibido en tiempo real.
- Añadir pruebas con respuestas válidas, incompletas, obsoletas y erróneas.

### US-024: trenes en tiempo real sobre el mapa

- Mostrar los trenes que tengan posición disponible.
- Asociar cada tren a su línea, sentido y destino cuando esos datos existan.
- Actualizar la capa sin recargar toda la página.
- Mostrar la hora de la última actualización.
- Marcar los datos obsoletos y evitar presentarlos como actuales.
- Permitir ocultar y volver a mostrar la capa de trenes.
- Informar cuando una línea no tenga posiciones disponibles.

### US-013: cuenta de usuario

- Crear una cuenta de viajero mediante email y contraseña.
- Validar que el email no esté registrado y que la contraseña cumpla la longitud mínima.
- Guardar únicamente un hash seguro de la contraseña.
- Permitir iniciar sesión, cerrar sesión y mostrar errores genéricos de autenticación.
- Mantener públicas las consultas de rutas, estaciones y llegadas.
- Proteger las funciones que guardan información personal.
- Incluir una indicación de la política de privacidad y de los datos almacenados.

El registro público solo creará cuentas de viajero. Los roles de gestor y analista quedan fuera de este sprint.

### US-014: estaciones favoritas

- Permitir marcar una estación como favorita desde su ficha o desde el mapa.
- Mostrar las favoritas en el panel del usuario autenticado.
- Abrir la consulta de próximas llegadas al seleccionar una favorita.
- Permitir eliminar una estación de la lista.
- Solicitar inicio de sesión si una persona intenta guardar una favorita sin autenticarse.
- Evitar duplicados y mantener las favoritas asociadas únicamente a su propietario.

### US-023: mapa actualizado de Renfe

- Integrar el mapa actualizado que ya se encuentra en desarrollo.
- Revisar que las líneas, estaciones, leyenda y servicios especiales como CIVIS sean visibles y coherentes.
- Mantener los controles de zoom, desplazamiento, centrado y selección de estación.
- Añadir o conservar filtros de líneas y capas.
- Preparar la capa de trenes para que US-024 pueda reutilizarla.
- Comprobar legibilidad, rendimiento y uso desde pantallas pequeñas.

---

## 4. Tareas principales

### Backend e integración

- [ ] Documentar el contrato interno para posiciones, llegadas, retrasos y actualización.
- [ ] Implementar el adaptador de datos de Renfe.
- [ ] Implementar el fallback a los horarios GTFS.
- [ ] Añadir control de antigüedad de los datos.
- [ ] Añadir endpoints o ampliar los existentes para exponer el tiempo real.
- [ ] Implementar el modelo de usuario y la persistencia necesaria.
- [ ] Implementar registro, autenticación y cierre de sesión.
- [ ] Implementar la relación usuario-estación favorita.
- [ ] Añadir validación de entradas y respuestas de error.

### Frontend y mapa

- [ ] Finalizar la integración del mapa actualizado de Renfe.
- [ ] Mostrar la fecha y hora de actualización de cada tipo de dato.
- [ ] Crear la capa visual de trenes en tiempo real.
- [ ] Añadir estados de carga, error, desconexión y datos obsoletos.
- [ ] Crear las pantallas o componentes de registro e inicio de sesión.
- [ ] Crear el panel de estaciones favoritas.
- [ ] Añadir acciones de guardar y eliminar favoritas desde el mapa y el detalle de estación.
- [ ] Mantener accesibles las funciones públicas sin necesidad de cuenta.

### Pruebas

- [ ] Probar la integración con respuestas reales o representativas de la fuente de Renfe.
- [ ] Probar respuestas vacías, errores, datos incompletos y datos obsoletos.
- [ ] Comprobar que el fallback a horarios planificados funciona si falla la fuente externa.
- [ ] Probar registro, inicio de sesión, cierre de sesión y credenciales incorrectas.
- [ ] Comprobar que las contraseñas nunca se almacenan en texto claro.
- [ ] Verificar que un usuario no puede consultar ni modificar favoritas de otra cuenta.
- [ ] Probar crear, consultar y eliminar estaciones favoritas.
- [ ] Probar el mapa actualizado y la capa de trenes en varias resoluciones.
- [ ] Verificar que CIVIS y las demás capas del mapa siguen siendo visibles.

### Documentación y seguimiento

- [ ] Registrar la fuente de Renfe, su formato, frecuencia y limitaciones.
- [ ] Documentar las decisiones sobre autenticación y almacenamiento de cuentas.
- [ ] Documentar el contrato de los endpoints nuevos o modificados.
- [ ] Actualizar las instrucciones de ejecución y configuración local.
- [ ] Registrar bloqueos y decisiones durante el sprint.
- [ ] Preparar evidencias para la sprint review.

---

## 5. Reparto orientativo

El reparto definitivo se ajustará según la disponibilidad y el estado del trabajo ya iniciado. La responsabilidad principal propuesta es:

| Persona | Responsabilidad principal |
|---|---|
| **Sergio** | Integración técnica de la fuente de Renfe, modelo de datos en tiempo real y fallback GTFS. |
| **Íñigo** | Registro, autenticación, seguridad básica y persistencia de usuarios. |
| **Diego** | Mapa actualizado, capas, leyenda, filtros y estaciones favoritas desde la interfaz. |
| **Rodrigo** | Capa de trenes en tiempo real, actualización automática y conexión con el frontend. |
| **Pit** | Pruebas de integración, revisión visual, estados de error, responsive y documentación. |

Las historias se revisarán conjuntamente antes de cerrarlas. El reparto no impide que una persona ayude a desbloquear otra historia.

---

## 6. Criterios de terminado

Una historia solo se considera terminada cuando:

1. Cumple todos sus criterios de aceptación.
2. Está integrada con el resto del sistema y no solo implementada de forma aislada.
3. Tiene pruebas para el flujo normal y los errores relevantes.
4. Informa correctamente del origen y antigüedad de los datos.
5. No expone contraseñas ni datos privados de otros usuarios.
6. Ha sido revisada por otra persona del equipo.
7. Está documentada y cuenta con evidencias para la sprint review.

El mapa se considerará terminado cuando el archivo actualizado esté integrado en la web, se pueda utilizar desde el flujo principal y quede preparado para superponer la información en tiempo real.

---

## 7. Riesgos y medidas

| Riesgo | Medida |
|---|---|
| La fuente de Renfe requiere autenticación o cambia su formato | Encapsularla en un adaptador, documentar la configuración y conservar un fallback local. |
| No hay posiciones disponibles para todos los trenes | Mostrar únicamente los trenes disponibles e informar de las líneas sin tiempo real. |
| Los datos llegan con retraso o quedan obsoletos | Guardar la hora de recepción, definir un umbral de obsolescencia y mostrar un aviso. |
| La integración del mapa ya está empezada | Tratar US-023 como trabajo en curso, cerrar primero la versión mínima integrada y después pulir detalles. |
| La autenticación retrasa la funcionalidad principal | Mantener rutas, estaciones y horarios públicos y limitar el alcance inicial al rol viajero. |
| Se almacenan datos personales innecesarios | Guardar solo los datos necesarios para autenticación y favoritas, con política de privacidad clara. |
| El tiempo real provoca demasiadas peticiones | Centralizar la actualización, limitar la frecuencia y reutilizar datos recientes. |

---

## 8. Entregables del sprint

1. Adaptador de la fuente de tiempos y posiciones en tiempo real de Renfe.
2. API interna con datos normalizados y fallback a horarios planificados.
3. Mapa actualizado de Renfe integrado en la aplicación.
4. Capa de trenes en tiempo real con hora de actualización y aviso de obsolescencia.
5. Registro, inicio y cierre de sesión para cuentas de viajeros.
6. Panel de estaciones favoritas con acciones de guardar y eliminar.
7. Pruebas de integración, autenticación, favoritas, mapa y datos obsoletos.
8. Documentación de la fuente externa, configuración y decisiones técnicas.
9. Evidencias de la sprint review y lista de trabajo pendiente.

**Criterio principal:** el resultado debe poder demostrarse ejecutando la aplicación, consultando el mapa actualizado, simulando o recibiendo una actualización de Renfe, creando una cuenta y guardando una estación favorita.
