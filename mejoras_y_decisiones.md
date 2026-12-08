# Mejoras y decisiones pendientes

**Fecha:** 2026-12-04

Esta página reúne lo que salió de la revisión de las historias del 04/12/2026 y **todavía no se ha aplicado** porque cambia el alcance del proyecto o el estado de alguna historia: historias nuevas, fusiones, historias que pasarían a `Won't` y otras decisiones del equipo. Lo que no cambia el alcance ya está aplicado en [Historias de usuario](historiasdeusuario) (v1.4), [Product Backlog](product_backlog) y [Estado de las historias](estado_historias).

Cuando el equipo decida un punto, se aplica en la página que corresponda, se anota en su registro de cambios y se marca aquí como «Decidido».

## Índice

- [1. Resumen de la revisión](#1-resumen-de-la-revisión)
- [2. Decisiones pendientes](#2-decisiones-pendientes)
- [3. Historias nuevas propuestas](#3-historias-nuevas-propuestas)
- [4. Propuestas de división](#4-propuestas-de-división)
- [5. Sugerencias y mejoras](#5-sugerencias-y-mejoras)
- [6. Comprobación con las actas de revisión](#6-comprobación-con-las-actas-de-revisión)

## 1. Resumen de la revisión

### 1.1 Historias ambiguas

Tenían criterios que se podían responder con «parcialmente». En la v1.4 se han cambiado por listas cerradas, textos exactos o números.

| Palabra o expresión que se quitó | Dónde estaba | Por qué se cambió |
|---|---|---|
| «los principales pasos» | US-001 | No decía qué pasos ni qué datos. Ahora: todos los tramos con 6 datos cada uno. |
| «varias», «sus ventajas», «información suficiente» | US-002, US-020, US-027 | Sin número ni lista. Ahora: 5 rutas, 4 etiquetas, listas de tarjetas y títulos. |
| «cuando corresponda», «cuando sea posible», «cuando los datos estén disponibles» | Casi todas | Con esa coletilla cualquier criterio se da por cumplido sin hacer nada. Ahora se dice qué pasa si hay datos y si no los hay. |
| «claramente», «comprensible», «de forma clara» | US-019, US-023, US-025, US-031, US-032 | Subjetivo. Ahora: el texto exacto o el color del mensaje. |
| «razonable», «sin barreras innecesarias», «no justificado» | US-023, US-026 | Subjetivo. Ahora: segundos, píxeles, contraste 4,5:1. |
| «relevantes», «necesarios», «adecuada» | US-005, US-028, US-030, US-031 | Lista abierta. Ahora: lista cerrada. |
| «fácilmente», «rápidamente» | US-014, US-020 | Subjetivo. Ahora: la acción concreta. |
| «desactualizado», «datos antiguos» | US-023, US-024, US-032 | Sin umbral. Ahora: más de 2 minutos para el tiempo real; fuera del periodo de validez para los horarios. |
| «determinados criterios», «fuentes autorizadas», «otros criterios disponibles» | US-007, US-008, US-009 | Imposibles de comprobar. Ahora: umbrales y franjas concretos. |

### 1.2 Historias demasiado largas

| Historia | Talla | Criterios | Estado | Qué se propone |
|---|---|---|---|---|
| US-001 | XL | 7 | En curso | No se divide porque está empezada. Si se decide D-06 (direcciones a `Won't`), se reduce a la parte hecha. |
| US-007 | XL | 8 | Pendiente | Sustituir por US-037 (D-03) o dividir en tres (sección 4). |
| US-009 | XL | 5 | Pendiente | Pasar a `Won't` (D-04) o dividir en dos (sección 4). |
| US-012 | XL | 7 | Fusionada | Fusionada en US-023 y US-024 el 06/12/2026 (D-01). |
| US-013 | XL | 8 | Completada | No se divide (ya está terminada). |
| US-027 | L | 8 | En revisión | En la práctica roza XL. No se divide (ya está hecha). |
| US-005 y US-006 | L | 7 y 6 | Pendiente | Sustituir por US-036 (D-02) o dividir (sección 4). |
| 🔗 US-010 | XL | 6 | En revisión | Criterio 4 quitado el 06/12/2026 (D-05). |

### 1.3 Historias que ya estaban bien escritas

US-014, US-015, US-016, US-018 y US-034. Todos sus criterios se podían responder con sí o no. US-034 es el mejor modelo: cada criterio tiene cifras exactas.

## 2. Decisiones pendientes

| # | Decisión | Opciones | Recomendación | Efecto en el estado | Efecto en el tamaño |
|---|---|---|---|---|---|
| D-01 | ✅ **Decidido el 06/12/2026: fusionada.** **Fusionar US-012 en US-023 y US-024.** Sus criterios 1 y 2 están en US-023, y del 3 al 6 en US-024. Lo pide el acta del grupo Taller (27/11). | a) Fusionar. b) Mantenerla y no sumar sus puntos dos veces. | a). No reutilizar el número 012. Llevar a US-023 su cifra de 360 px solo después de comprobarla en la app. | Desaparece una historia en curso. US-023 y US-024 siguen igual. | −13 puntos |
| D-02 | ❌ **Decidido el 06/12/2026: no se aplica.** La historia se queda en el Backlog como no completada porque no ha dado tiempo; no es `Won't`, porque el equipo sí la querría hacer. **Sustituir US-005 y US-006 por US-036** («Revisar qué ha cambiado en los horarios nuevos»). Toda la red llega en los horarios oficiales y US-033 los instala solos: lo editado a mano se perdería en la siguiente descarga. | a) Sustituir. b) Mantenerlas y dividirlas (sección 4). | a). | Desaparecen dos pendientes y entra una pendiente. | −16 +5 = −11 puntos |
| D-03 | ❌ **Decidido el 06/12/2026: no se aplica.** La historia se queda en el Backlog como no completada porque no ha dado tiempo; no es `Won't`, porque el equipo sí la querría hacer. **Sustituir US-007 por US-037** («Ver la puntualidad de cada línea»), con el elemento técnico TEC-001. US-007 necesita saber de dónde a dónde viaja la gente, un dato que el proyecto no tiene. La puntualidad sale de los retrasos que la app ya recibe cada 30 s. | a) Sustituir. b) Mantenerla usando las búsquedas de la app (versión v1.4). | a). | Desaparece una pendiente y entran una historia y un elemento técnico pendientes. | −13 +5 +3 = −5 puntos |
| D-04 | ❌ **Decidido el 06/12/2026: no se aplica.** La historia se queda en el Backlog como no completada porque no ha dado tiempo; no es `Won't`, porque el equipo sí la querría hacer. **Pasar US-009 a `Won't`** (fuera del alcance de este curso). Necesita estimar la demanda de paradas que no existen y es la más cara del proyecto. | a) `Won't`, sin borrarla, con la nota «Se retomará si hay datos de demanda». b) Mantenerla limitada a una parada (versión v1.4). | a). | Sigue pendiente, pero sale del plan. | −13 puntos |
| D-05 | ✅ **Decidido el 06/12/2026: quitado.** **Quitar el criterio 4 de 🔗 US-010** («horarios de distintas fuentes oficiales de Cercanías») y su cuestión sobre servicios por frecuencias. Vienen de cuando se pensaba incluir Metro y EMT. Lo pide el acta del grupo Taller. | a) Quitarlo. b) Mantenerlo. | a). | Sigue en revisión, pero le falta una cosa menos (solo las pruebas de los antiguos criterios 5 y 6, ahora 4 y 5). Después, el 06/12: criterio 5 (trayectos reales) en `Won't` y criterio 4 medido (máximo 0,27 s). | 0 |
| D-06 | ✅ **Decidido el 06/12/2026: b), `Won't`.** Criterios 2, 3 y 5 de US-001 y la parte de direcciones de los criterios 1 y 2 de US-020 (Historias de usuario v1.8). **Direcciones en US-001 y US-020.** Son lo único que les falta y necesitan un servicio externo de mapas. | a) Mantenerlas. b) Pasar a `Won't` los criterios de direcciones y puntos del mapa. | Decidir según el tiempo del Sprint 6. | Con b), US-020 y US-001 cumplirían todos sus criterios. **Cambia el estado de dos historias.** | b) quita trabajo de unas 10 horas |
| D-07 | ✅ **Decidido el 08/12/2026: a), se mantiene.** US-034 es la historia de precios y US-027 es una historia general que solo coincide en un criterio; no se toca nada más. **Precio en US-027 (criterio 6).** Se solapa con US-034. | a) Mantenerlo (ya está hecho y usa la tabla de US-034). b) Quitarlo y bajar US-027 de L a M. | a): ya está hecho y quitarlo no ahorra trabajo. | Ninguno con a). | 0 con a); −3 con b) |
| D-08 | ✅ **Decidido el 06/12/2026: b), nombrar el primer tren.** La app lo hace desde `e441fea` y el criterio 6 se reescribe en la v1.6. **US-011, criterio 6.** ¿Bastan los tres botones (1 hora más tarde, desde las 06:00, día siguiente) o tiene que decir qué tren es y a qué hora sale? | a) Botones. b) Nombrar el primer tren. | a): es lo que hace la app y la v1.4 lo escribe así. | Con b), US-011 tendría una falta más. | 0 |
| D-09 | ✅ **Decidido el 07/12/2026: b), se dejan los criterios como en la v1.4.** No hay dos estaciones con el mismo nombre, así que el nombre completo ya las distingue, y se puede borrar escribiendo. **US-020, criterios 3 y 6.** ¿Cada sugerencia debe mostrar las líneas de la estación? ¿Hace falta un botón «✕» en el campo? | a) Sí a las dos. b) Dejar los criterios como están en la v1.4. | Decidir el equipo. | Con a), US-020 tendría dos faltas más (T-020.6 y T-020.9). | +1 hora con a) |
| D-10 | ✅ **Resuelto en el código** (`aba945a`): la tarjeta se elige de una lista y, sin trayecto guardado, la ruta dice «No se puede comprobar tu título». **US-027: tarjeta y trayecto.** ¿La tarjeta debe ser una lista cerrada (hoy es texto libre)? ¿Es obligatorio guardar el trayecto con Bonotren o ida y vuelta? | a) Lista cerrada y trayecto obligatorio. b) Dejarlo como está. | a): con el trayecto obligatorio desaparece la falta del criterio 8. | Con a), US-027 solo necesitaría sus pruebas. | Menos de 1 hora |
| D-11 | ✅ **Decidido el 06/12/2026: la de la wiki (M) en los dos sitios.** **Tallas distintas en la wiki y el Kanban:** US-002 (M en la wiki, L en el Kanban) y US-020 (M en la wiki, L en el Kanban). | a) La de la wiki. b) La del Kanban. | Decidir el equipo y dejar la misma en los dos sitios. | Ninguno. | +6 puntos con b) |
| D-12 | ✅ **Resuelto el 06/12/2026: recuperado** (`c1456a7`). El archivo se borró porque dejó de compilar al añadir `UsuarioRepository` al constructor del controlador; se recupera adaptado y con el nombre corregido, y pasan las 375 pruebas. **Commit `1fb7102` (US-027, 03/12).** Borró el archivo de pruebas de favoritas y rutas guardadas y muchos comentarios, y rompió el criterio 5 de US-034. ¿Fue a propósito (por ejemplo, porque la prueba ya no compilaba) o al resolver un conflicto? | a) Recuperar del commit anterior. b) Rehacer. | Preguntar a quien hizo el commit; según la respuesta, TT-M.6 y TT-M.7 son «recuperar» o «rehacer». | Ninguno. | Menos de 2 horas |
| D-13 | ✅ **Resuelto el 08/12/2026:** los cambios están hechos y las historias en Done. **Cambios de columna en el Kanban** propuestos en [Estado de las historias, sección 5](estado_historias#5-diferencias-entre-el-kanban-y-el-código) (US-004 y US-016 a En revisión; US-034, US-027, US-020 y US-010 no pasar a Done hasta arreglarlas). | — | Revisarlas en la reunión del Sprint 6. | Sí, en el Kanban. | 0 |
| D-14 | ✅ **Resuelto el 06/12/2026: tarjeta borrada.** **Tarjeta duplicada de US-030** en Backlog. | — | Borrar la de Backlog. | Ninguno. | 0 |

**Resultado (06/12/2026):** solo se aplicó D-01. D-02, D-03 y D-04 no se aplican, así que US-035, US-036, US-037 y TEC-001 no se añaden; US-038 sí se añadió (ya estaba hecha). Lo que sigue es el balance que se calculó antes de decidir.

**Balance si se aceptan D-01 a D-04:** entran 18 puntos (US-035, US-036, US-037 y TEC-001) y salen 55. El proyecto **no crece**. Todas las historias que salen estaban sin empezar, salvo US-012, cuyo trabajo ya está en US-023 y US-024. US-038 no suma trabajo porque ya está hecha en el código; solo la documenta.

## 3. Historias nuevas propuestas

Siguen el formato de la v1.4. Ninguna depende de otra historia; si necesitan trabajo técnico, lo indican en «Se apoya en (backlog técnico)». Si se aceptan, se copian a [Historias de usuario](historiasdeusuario) en su épica y se crea su tarjeta en el Kanban.

### US-035 — Gestionar las cuentas de gestores y analistas

**Tipo:** 👤 Historia de usuario · **Épica:** EP-08 · **Estado:** propuesta (sin tarjeta en el Kanban)

**Por qué hace falta:** US-013 dice que estas cuentas no se crean desde el registro público, pero nadie dice cómo se crean. Hoy el programa crea una cuenta de gestor y otra de analista con contraseñas escritas dentro del propio código, y el repositorio es público. Ya existen funciones de analista (pestaña «Análisis») y de gestor (cerrar incidencias declaradas), así que el problema es actual.

**Historia de usuario**

Como gestor de la red, quiero dar de alta, cambiar de tipo y desactivar las cuentas de gestores y analistas para que solo las personas autorizadas puedan cambiar la red o ver los análisis.

**Prioridad:** Must — hoy cualquiera que lea el repositorio puede entrar como gestor o analista.

**Talla:** M — un formulario y tres acciones (crear, cambiar tipo, desactivar) sobre cuentas que ya existen.

**Criterios de aceptación**

1. Un gestor con la sesión iniciada puede crear una cuenta de gestor o de analista indicando nombre, email y una contraseña temporal de al menos 8 caracteres.
2. Una cuenta creada así debe cambiar la contraseña temporal en su primer inicio de sesión; hasta entonces no puede usar ninguna otra función.
3. Un gestor puede cambiar el tipo de cualquier cuenta entre viajero, analista y gestor, y puede desactivarla. Una cuenta desactivada no puede iniciar sesión y recibe el mismo mensaje que con un email o una contraseña incorrectos.
4. Si solo queda un gestor activo, la app no le deja desactivarse ni quitarse el tipo de gestor, y se lo explica con un mensaje.
5. Un viajero o un analista no ve esta opción en el menú, y si intenta usarla recibe acceso denegado.
6. La primera cuenta de gestor se crea con el email y la contraseña indicados en la configuración del servidor, no escritos en el código. Si no se indican, no se crea ninguna cuenta de gestor y el servidor anota un aviso.

**Cuestiones pendientes**

- ¿Hace falta guardar quién creó o cambió cada cuenta y cuándo?
- ¿Las contraseñas temporales caducan si no se usan en unos días?

**Se apoya en (backlog técnico):** ninguno. Sustituye a la tarea de mantenimiento TT-M.3.

**INVEST**

- **I:** sí. Solo necesita cuentas con tipo, que ya existen.
- **N:** sí. El registro de cambios y la caducidad quedan abiertos.
- **V:** sí. Quita contraseñas públicas del código y permite usar de verdad los tipos de cuenta.
- **E:** sí. Un formulario y tres acciones.
- **S:** sí. M, de 2 a 5 horas.
- **T:** sí. Cada criterio es un sí o no (por ejemplo, un viajero recibe acceso denegado).

**¿Cambia el estado de otra historia?** No. US-013 sigue completada: su criterio 6 se sigue cumpliendo.

### US-036 — Revisar qué ha cambiado en los horarios nuevos

**Tipo:** 👤 Historia de usuario · **Épica:** EP-04 · **Estado:** propuesta · **Sustituye a:** US-005 y US-006 (decisión D-02)

**Por qué hace falta:** US-005 y US-006 piden editar la red a mano, pero toda la red llega en los horarios oficiales de Renfe y se instalan solos (US-033). Lo que de verdad necesita el gestor es saber qué ha cambiado y cómo afecta a los viajeros.

**Historia de usuario**

Como gestor de la red, quiero ver qué ha cambiado en la red cada vez que se instalan horarios nuevos para saber cómo afecta a las rutas que consultan los viajeros.

**Prioridad:** Could — útil para el gestor, pero no la usa el viajero.

**Talla:** M — comparar dos recuentos y dos listas.

**Criterios de aceptación**

1. El gestor ve, de la última actualización de horarios instalada, su fecha, su periodo de validez y el número de líneas, estaciones y viajes antes y después de instalarla.
2. Se listan por nombre las estaciones añadidas y retiradas, y las líneas añadidas y retiradas.
3. Para cada línea se muestra el número de viajes de un día laborable antes y después, y se marcan las líneas cuya variación supera el 20 %.
4. Si la última descarga fue rechazada por las comprobaciones automáticas, se muestran la fecha y el motivo del rechazo.
5. Si no ha habido ninguna actualización desde que arrancó la aplicación, se muestra el texto «Sin actualizaciones registradas».
6. Solo las cuentas de gestor pueden ver esta pantalla; el resto recibe acceso denegado.

**Cuestiones pendientes**

- ¿Se guarda solo la última comparación o un historial de las últimas N?
- ¿Debe poder el gestor volver a los horarios anteriores? (Si se añade, la talla pasa a L.)

**Se apoya en (backlog técnico):** ⚙️ US-033. Si se acepta, US-033 pasa a ser 🔗 vinculado («Da soporte a: US-036»).

**INVEST**

- **I:** sí. Solo lee lo que la actualización automática ya guarda.
- **N:** sí. El historial y la vuelta atrás quedan abiertos.
- **V:** sí. Da al gestor una función útil que no rompe la actualización automática.
- **E:** sí. Comparar recuentos y listas.
- **S:** sí. M, frente a las dos L que sustituye.
- **T:** sí. Números, listas y un umbral fijo del 20 %.

### US-037 — Ver la puntualidad de cada línea por franja horaria

**Tipo:** 👤 Historia de usuario · **Épica:** EP-05 · **Estado:** propuesta · **Sustituye a:** US-007 (decisión D-03)

**Por qué hace falta:** US-007 necesita saber desde dónde y hasta dónde viaja la gente, un dato que el proyecto no tiene. La puntualidad sale de los retrasos que la app ya recibe cada 30 segundos, así que la épica de análisis tiene una historia que se puede terminar con datos reales.

**Historia de usuario**

Como analista de movilidad, quiero ver con qué puntualidad circula cada línea según el día y la hora para comparar la fiabilidad del servicio y saber dónde conviene mejorarlo.

**Prioridad:** Should — es el indicador más útil que se puede sacar de los datos reales.

**Talla:** M — un filtro, una agrupación por hora y dos cálculos.

**Criterios de aceptación**

1. El analista elige una línea o todas, un rango de fechas de hasta 31 días y un tipo de día: laborable, sábado, o domingo y festivo.
2. Para cada franja de una hora entre las 5:00 y las 24:00 se muestran el porcentaje de trenes que llegaron con menos de 3 minutos de retraso y el retraso medio en minutos.
3. Junto a cada franja se muestra cuántos trenes se han observado. Las franjas con menos de 20 trenes se marcan como «Muestra insuficiente» y no se pintan como buenas ni como malas.
4. Solo se usan retrasos recibidos en tiempo real de trenes de Cercanías Madrid. Nunca se rellenan huecos con los horarios previstos.
5. Se listan los periodos en los que no se recibieron datos durante más de 15 minutos seguidos.
6. Solo las cuentas de analista y gestor pueden usarlo; el resto recibe acceso denegado.

**Cuestiones pendientes**

- ¿Cuántos meses de datos se conservan?
- ¿Se mide la puntualidad en la llegada a la estación final o en cada estación?

**Se apoya en (backlog técnico):** 🔗 TEC-001.

**INVEST**

- **I:** sí. Solo necesita los datos que guarda TEC-001.
- **N:** sí. El periodo de conservación y el punto de medida quedan abiertos.
- **V:** sí. El analista obtiene un indicador real.
- **E:** sí. Filtro, agrupación y dos cálculos.
- **S:** sí. M, frente al XL que sustituye.
- **T:** sí. Umbrales fijos (3 minutos, 20 trenes, 15 minutos).

### US-038 — Avisar de una incidencia que estoy viendo

**Tipo:** 👤 Historia de usuario · **Épica:** EP-07 · **Estado:** ✅ **aceptada el 06/12/2026** con talla S y copiada a [Historias de usuario](historiasdeusuario#us-038--avisar-de-una-incidencia-que-estoy-viendo); en el Kanban, en Done. **El código ya lo hace** sin ninguna historia que lo cubra (formulario «Declarar incidencia» de la pestaña «Incidencias»).

**Por qué hace falta:** los viajeros ya pueden declarar incidencias y el gestor cerrarlas, y US-013 y US-030 mencionan las declaraciones, pero no hay ninguna historia con sus criterios. Sin historia, no se puede revisar ni probar contra nada.

**Historia de usuario**

Como viajero, quiero avisar de una incidencia que estoy viendo en una línea para que los demás viajeros lo sepan antes de que salga en los avisos oficiales.

**Prioridad:** Could — completa los avisos oficiales, pero la app funciona sin ella.

**Talla:** M — formulario, agrupación de declaraciones iguales y cierre por el gestor.

**Criterios de aceptación**

1. Con la sesión iniciada como viajero, en la pestaña «Incidencias» hay un formulario «Declarar incidencia» con línea, tipo, «¿Qué ocurre?» (hasta 200 caracteres) y un comentario opcional.
2. Sin sesión, en lugar del formulario aparece «Inicia sesión como viajero para declarar una incidencia.». Con una cuenta de gestor o analista no se puede declarar y se explica por qué.
3. Si ya hay una incidencia declarada activa en esa línea y de ese tipo, la declaración se suma a ella y su nivel de confianza sube con cada viajero distinto; si no, se crea una nueva.
4. Las incidencias declaradas aparecen en la lista de incidencias con la etiqueta «Declarada por viajeros».
5. Solo una cuenta de gestor puede cerrar una incidencia declarada; las demás reciben acceso denegado.

**Cuestiones pendientes**

- ¿Se cierran solas las declaraciones que nadie confirma en un tiempo?
- ¿Se mostrará el nivel de confianza al viajero?

**Se apoya en (backlog técnico):** 🔗 US-017.

**INVEST**

- **I:** sí. Solo necesita una cuenta de viajero.
- **N:** sí. El cierre automático queda abierto.
- **V:** sí. Los viajeros se avisan entre ellos.
- **E:** sí. Ya está hecha.
- **S:** sí. M.
- **T:** sí. Textos, límite de caracteres y etiqueta concretos. Hay que comprobarlos en la app antes de darla por completada.

**¿Cambia el estado de otra historia?** No.

### 🔗 TEC-001 — Guardar un resumen de los retrasos observados *(técnico vinculado)*

**Da soporte a:** US-037. **Estado:** propuesta (decisión D-03).

**Descripción**

Elemento técnico del Product Backlog: guardar, a partir de los datos en tiempo real que la app ya recibe, un resumen de los retrasos de cada tren de Cercanías Madrid para poder calcular la puntualidad.

**Prioridad:** Should · **Talla:** S

**Criterios de aceptación**

1. Cada vez que llega un dato en tiempo real (cada 30 s), se guarda por tren el identificador del viaje, la línea, la última estación con retraso conocido, el retraso en minutos y la hora de recepción.
2. Un mismo tren no genera más de una fila por estación; si llegan varios datos, se guarda el último.
3. Solo se guardan trenes del núcleo de Madrid, con el mismo filtro que ya usa la detección de incidencias (US-017).
4. Los datos de más de 90 días se borran solos una vez al día.
5. Hay pruebas automáticas, sin conexión a Renfe, que comprueban los criterios 2, 3 y 4 con datos de ejemplo.

## 4. Propuestas de división

Solo para historias largas que **no** se han empezado, y solo si se mantienen (si se aceptan D-02, D-03 o D-04, sobran). Ninguna aumenta el tamaño total.

| Historia | División | Criterios (v1.4) | Talla |
|---|---|---|---|
| US-005 (L) | US-005a — Dar de alta una estación | 1, 2 (estaciones), 5 y 7 | M |
| | US-005b — Dar de alta una línea con sus estaciones en orden | 2 (líneas), 3 y 4 | M |
| | US-005c — Publicar los cambios en borrador | 6 | S |
| US-006 (L) | US-006a — Cambiar o retirar estaciones y líneas | 1, 3, 4 y 6 | M |
| | US-006b — Definir cambios andando entre estaciones | 2 | S |
| | US-006c — Ver el historial de cambios | 5 | S |
| US-007 (XL) | US-007a — Guardar las búsquedas sin datos personales | 1 y 8 | S |
| | US-007b — Ver los viajes más buscados en un periodo | 2, 3 y 6 | M |
| | US-007c — Ver su duración por franja horaria | 4, 5 y 7 | M |
| US-009 (XL) | US-009a — Crear un escenario con una parada nueva | 1 y 2 | M |
| | US-009b — Comparar la red actual con el escenario | 3, 4 y 5 | M |

**US-001 (XL, en curso):** sería la primera candidata a dividirse en «Ruta de estación a estación» (criterios 1, 4, 6 y 7, hecha) y «Ruta desde cualquier punto con tramos andando» (criterios 2, 3 y 5, sin hacer). No se aplica porque está empezada y moverla cambiaría el recuento. Si se acepta D-06, la segunda parte pasa a `Won't`.

## 5. Sugerencias y mejoras

En orden de prioridad. Ninguna hace crecer el proyecto.

1. **Arreglar los fallos de la sección 3 del [Product Backlog](product_backlog#3-fallos-que-hay-que-arreglar-primero)** (T-034.7, TT-M.8, T-011.6, T-027.10, TT-M.7 y TT-M.6) antes de empezar nada nuevo. Así vuelven a pasar todas las pruebas y US-034, US-011 y US-027 cumplen sus criterios.
2. **Hacer T-012.5 y T-024.4 una sola vez:** calcular en el servidor si los datos de los trenes son antiguos mejora a la vez US-012, US-024 y US-032.
3. **Hacer las comprobaciones en la app** de [Estado de las historias, sección 7](estado_historias#7-comprobaciones-que-hay-que-hacer-en-la-app) (unos 30 minutos) y quitar los 🔍.
4. **Una tarjeta del Kanban por cada tarea ⬜** con su identificador (por ejemplo, `T-001.5`), y que cada commit nombre la tarea que cierra. Así los commits son pequeños y se puede seguir qué falta, como pidió el acta.
5. **Etiquetas en el Kanban** iguales a las marcas de la wiki (`historia`, `técnica-vinculada`, `técnica-backlog`) y una columna o etiqueta `Won't`.
6. **Apuntar las horas** dedicadas a cada historia. Todas las reflexiones sobre la estimación dicen que «no hay horas registradas», y sin horas no se puede comprobar si la talla era buena.
7. **Investigación corta antes de estimar las historias de análisis pendientes** (2 horas como máximo cada una): es la letra de INVEST que más falla en EP-05.
8. **Pasar a la configuración los números que hoy están en el código:** precios de US-034 (T-034.6) y umbrales de incidencias de US-017 (TT-017.7). Así los criterios no se quedan viejos si cambian.
9. **Contraseñas fuera del código:** hacer US-035 o, como mínimo, TT-M.3. *El 07/12/2026 se decidió no hacerlo: la app no se va a publicar, así que queda como limitación conocida.*
10. **Limpiar la wiki:** `sprint_6_retrospective.md` es una copia exacta de `sprint_6_planning.md`; hay que escribir la retrospectiva real.
11. **Historias que se dejaron fuera** para no hacer crecer el proyecto (se pueden retomar si sobra tiempo): tabla de horarios de una línea, ruta con los retrasos ya aplicados, exportar los análisis y recuperar la contraseña.

## 6. Comprobación con las actas de revisión

| Lo que pidió el acta | Dónde se cumple |
|---|---|
| Historias sin dependencias entre ellas, solo con su épica (Apuestas, 26/11) | [Historias de usuario](historiasdeusuario): «Dependencias» sustituida por «Épica» y «Se apoya en (backlog técnico)». |
| Épicas con definición formal (Apuestas) | [Historias de usuario, sección 3](historiasdeusuario#3-épicas). |
| Sin palabras técnicas en las historias (Apuestas) | Texto y criterios de la v1.4; los términos técnicos están en el [glosario del Product Backlog](product_backlog#8-glosario-de-términos-técnicos). |
| Backlog completo, ordenado y con las historias transformadas en tareas técnicas (Apuestas) | [Product Backlog](product_backlog), secciones 2 y 6. |
| Criterios INVEST, prioridad y tamaño aclarados (Taller, 27/11) | Cada historia tiene su bloque INVEST y la razón de su prioridad y su talla. |
| Resolver el solapamiento entre US-012 y US-024 (Taller) | Decisión D-01: fusionada el 06/12/2026. |
| Quitar Metro y EMT (Taller) | Quitadas las preguntas de otros transportes; el criterio 4 de US-010 se quitó el 06/12/2026 (decisión D-05). |
| Índice en la wiki (Taller) | Las cuatro páginas tienen índice; el de historias enlaza cada historia. |
| Revisar los riesgos R01, R02, R05 y R06 (Taller) | [Gestión de riesgos](gestion_de_riesgos), versión 1.3 (08/12/2026): R05 cerrado, R02 baja de IN a M, R06 baja a L y R01 baja a L. La proporción de Pareto se recalcula en el apartado 2.2, y los riesgos del [Sprint 5 Planning](sprint_5_planning) nombran su riesgo del plan. |
| Actualizar el diario hasta los commits del 29/11 (Taller) | El [diario](diario_de_trabajo) recoge los commits del código y de la wiki hasta el 08/12/2026. |
