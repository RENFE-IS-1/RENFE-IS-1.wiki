# Historias de usuario — Plataforma de movilidad de Madrid

**Versión:** 1.3

**Estado:** Revisado

**Fecha:** 2026-11-05

## 1. Objetivo del documento

Este documento recoge las funcionalidades para una aplicación de planificación de rutas y análisis de la movilidad en Madrid.

Las historias de usuario son propuestas iniciales que podrán modificarse, dividirse, eliminarse o ampliarse durante el desarrollo.

No se presupone que todas las fuentes de datos necesarias estén disponibles ni que todas las funcionalidades sean técnicamente viables en su forma actual.

Las prioridades se expresan con **MoSCoW**: `Must`, `Should`, `Could` y `Won't` (fuera del alcance actual). No se usan `P0`, `P1` o `P2` para priorizar historias vigentes. Las etiquetas y estimaciones anteriores se conservan solo como registro histórico.

El tamaño se estima con tallas de camiseta: **S, M, L y XL**. La equivalencia histórica orientativa con Fibonacci es S = 3, M = 5, L = 8 y XL = 13 puntos. En las historias se consigna solo la talla. Las horas son una referencia aproximada: S, menos de 2; M, de 2 a menos de 5; L, de 5 a 7; XL, más de 7 y hasta 14. Si una historia supera 14 horas o 13 puntos de referencia, se divide.

El estado de las historias se sigue en el [Kanban del proyecto](https://github.com/orgs/RENFE-IS-1/projects/1).

## Índice

- [Actores principales](#2-actores-principales)
- [Épicas](#3-épicas)
- [EP-01 — Planificación de viajes y consulta de horarios](#ep-01--planificación-de-viajes-y-consulta-de-horarios)
- [EP-04 — Administración de la red de transporte](#ep-04--administración-de-la-red-de-transporte)
- [EP-05 — Análisis y mejora de la movilidad](#ep-05--análisis-y-mejora-de-la-movilidad)
- [EP-07 — Interfaz de movilidad y seguimiento en tiempo real](#ep-07--interfaz-de-movilidad-y-seguimiento-en-tiempo-real)
- [EP-08 — Cuentas, personalización y alertas](#ep-08--cuentas-personalización-y-alertas)
- [Registro de cambios](#registro-de-cambios)

## 2. Actores principales

- **Viajero:** persona que consulta rutas y horarios para desplazarse.
- **Analista de movilidad:** persona que estudia los desplazamientos y evalúa posibles mejoras de la red.
- **Gestor de la red:** persona que administra los servicios y que ejecuta cambios en la infraestructura o la aplicación.

## 3. Épicas

- **EP-01:** Planificación de viajes y consulta de horarios (integra las antiguas EP-01 y EP-03).
- **EP-04:** Administración de la red de transporte.
- **EP-05:** Análisis y mejora de la movilidad (integra el análisis de patrones, la evaluación de zonas mal comunicadas y el estudio de escenarios de mejora; reúne las antiguas EP-05 y EP-06).
- **EP-07:** Interfaz de movilidad y seguimiento en tiempo real (integra las antiguas EP-07 y EP-10; reúne mapa, información en tiempo real, navegación, usabilidad y accesibilidad).
- **EP-08:** Cuentas, personalización y alertas (integra las antiguas EP-08 y EP-09; reúne la gestión de cuenta, preferencias y avisos personales).

---

## EP-01 — Planificación de viajes y consulta de horarios

### US-001 — Encontrar una ruta entre dos ubicaciones

**Historia de usuario**

Como viajero, quiero indicar un origen y un destino para conocer cómo desplazarme entre ambos utilizando los medios de transporte registrados en la aplicación.

**Prioridad:** Must

**Talla:** XL

**Criterios de aceptación iniciales**

1. El usuario puede seleccionar o introducir un origen y un destino.
2. El origen y el destino pueden ser ubicaciones arbitrarias, no necesariamente estaciones.
3. El sistema identifica las paradas o estaciones próximas a las ubicaciones de origen y destino.
4. El sistema calcula rutas utilizando las líneas, paradas, conexiones y servicios disponibles en la base de datos.
5. La ruta contempla, cuando corresponda, los desplazamientos a pie hasta las paradas de acceso y desde las paradas finales hasta el destino.
6. Si no se encuentra una ruta válida, el sistema informa al usuario.
7. Se muestran los principales pasos necesarios para completar el trayecto.

**Cuestiones pendientes**

- ¿Cómo se representarán las ubicaciones: coordenadas, direcciones, puntos seleccionados en un mapa u otros métodos?
- ¿Qué distancia máxima a pie se permitirá hasta una estación?
- ¿Se incorporarán servicios distintos de Cercanías en una versión posterior?
- ¿Qué algoritmo de búsqueda de rutas se utilizará?
- ¿Cuál es el tiempo máximo entre transbordos?

### US-002 — Comparar rutas alternativas

**Historia de usuario**

Como viajero, quiero comparar distintas rutas entre un origen y un destino para elegir la que mejor se adapte a mis necesidades.

**Prioridad:** Should

**Talla:** M

**Criterios de aceptación iniciales**

1. El sistema puede mostrar varias alternativas cuando existan y sus respectivas ventajas(solo tren, no hay que moverse caminando entre paradas, menos intercambios, menor precio).
2. Las alternativas incluyen una estimación de la duración total del viaje.
3. Se muestran los transbordos y los desplazamientos a pie.
4. Cuando los datos estén disponibles, se tienen en cuenta los tiempos de espera y las incidencias.
5. El usuario puede comparar las rutas según criterios como duración, número de transbordos o distancia a pie.
6. Se indica qué información es estimada y qué información procede de datos observados o actualizados.

**Cuestiones pendientes**

- ¿Qué criterios de comparación son prioritarios?
- ¿Se calculará la ruta más rápida, la que tenga menos transbordos o varias alternativas?
- ¿Se tendrá en cuenta el coste del viaje?
- ¿Qué pasa si coinciden todos los parámetros? (Propuesto por Carlos en clase)

### US-011 — Planificar un viaje a una hora determinada

**Historia de usuario**

Como viajero, quiero indicar a qué hora quiero salir o llegar para saber qué servicios concretos debo coger.

**Prioridad:** Should

**Talla:** L

**Criterios de aceptación iniciales**

1. El usuario puede elegir entre "salir a partir de" y "llegar antes de", e indicar fecha y hora. Por defecto, se planifica saliendo en el momento actual.
2. El origen y el destino se seleccionan de la misma forma que en US-001.
3. En el modo "salir a partir de", se muestran hasta 3 opciones ordenadas por hora de llegada.
4. En el modo "llegar antes de", se muestran hasta 3 opciones que llegan antes de la hora indicada, ordenadas de la salida más tardía a la más temprana.
5. Cada opción muestra la hora de salida y de llegada, los servicios utilizados, los transbordos, los tiempos de espera y los tramos a pie.
6. Si no hay servicio en la franja solicitada (por ejemplo, de madrugada), se informa al usuario y se propone el primer servicio disponible.
7. Se indica que las horas proceden de horarios planificados y pueden variar por retrasos.

**Cuestiones pendientes**

- ¿Con cuánta antelación se podrá planificar? Depende del periodo de validez de los horarios de cada fuente.
- ¿Se incorporarán los retrasos en tiempo real a la estimación? (Relacionado con el criterio 4 de US-002.)
- ¿La planificación por hora y la comparación de alternativas de US-002 estarán en la misma pantalla o en pantallas distintas?
- ¿Qué pasa si para llegar a una hora concreta tengo que dormir en la estación de Cercanías (combinación irreal)?

**Dependencias:** US-001, US-010.

### US-028 — Consultar la accesibilidad de una ruta

**Historia de usuario**

Como viajero, quiero indicar necesidades de accesibilidad para encontrar rutas compatibles con ellas.

**Prioridad:** Should

**Talla:** M

**Criterios de aceptación iniciales**

1. El usuario puede indicar necesidades relevantes, como evitar escaleras o limitar los tramos a pie.
2. Las rutas muestran qué datos de accesibilidad se conocen y cuáles no están disponibles.
3. Una ruta no se presenta como accesible si faltan datos necesarios para comprobarlo.
4. Si no existe una ruta que cumpla los criterios, se informa al usuario y se pueden relajar sus preferencias.

**Cuestiones pendientes**

- ¿Qué necesidades y criterios se admitirán en la primera versión?
- ¿Qué fuentes proporcionan datos fiables sobre ascensores, accesos y andenes?

**Dependencias:** US-001, US-020, US-022.

---

### US-004 — Consultar las próximas llegadas a una estación

**Historia de usuario**

Como viajero, quiero consultar cuándo llegan los próximos trenes a una estación para decidir cuándo desplazarme y qué servicio utilizar.

**Prioridad:** Should

**Talla:** M

**Criterios de aceptación iniciales**

1. El usuario puede seleccionar una estación o parada.
2. Se muestran los servicios que pasan por ella y cuya información esté disponible.
3. Se indica la hora prevista de llegada de los siguientes servicios.
4. Se identifica la línea y el sentido de circulación cuando estos datos estén disponibles.
5. Se indica la fecha y hora de actualización de la información.
6. Si solo se dispone de horarios planificados, se presentan como tales y no como predicciones en tiempo real.
7. Si no hay información disponible, se informa al usuario.

**Cuestiones pendientes**

- ¿Se mostrarán las próximas llegadas de todas las líneas o solo de una seleccionada?
- ¿Cómo se tratarán los retrasos y las cancelaciones?
- ¿Con qué frecuencia se actualizarán los datos?

---

## EP-04 — Administración de la red de transporte

### US-005 — Añadir líneas y estaciones

**Historia de usuario**

Como gestor de la red, quiero añadir líneas y estaciones a la base de datos para representar nuevos servicios o ampliar la red existente.

**Prioridad:** Could

**Talla:** L

**Criterios de aceptación iniciales**

1. Los usuarios autorizados pueden crear líneas y estaciones.
2. Cada elemento tiene un identificador y los atributos necesarios para describirlo.
3. Se pueden asociar estaciones a las líneas correspondientes.
4. Se comprueba que las referencias entre elementos sean válidas.
5. Se detectan posibles identificadores duplicados y datos incompletos.
6. Los cambios pueden revisarse antes de publicarse.
7. Los gestores tienen que estar verificados.

**Cuestiones pendientes**

- ¿Qué atributos tendrá una línea o estación?
- ¿Cómo se representarán las líneas con distintos ramales?
- ¿Cómo se distinguirán una estación física, una parada de servicio y un punto de intercambio?
- ¿Se creará una interfaz adicional?

### US-006 — Añadir y modificar paradas y conexiones

**Historia de usuario**

Como gestor de la red, quiero añadir, modificar y relacionar paradas para mantener actualizado el modelo de la red de transporte.

**Prioridad:** Could

**Talla:** L

**Criterios de aceptación iniciales**

1. Se pueden registrar las paradas y su ubicación geográfica.
2. Se puede establecer el orden de las paradas de una línea.
3. Se pueden representar conexiones entre líneas y servicios.
4. Se pueden modificar o retirar elementos existentes.
5. Antes de publicar un cambio se comprueba si afecta a rutas o conexiones dependientes.
6. Los cambios quedan registrados para poder identificar qué se modificó y cuándo.

**Cuestiones pendientes**

- ¿Se permitirá que un gestor cree una red hipotética además de modificar una red existente?
- ¿Cómo se validará la correspondencia entre la base de datos y la red real?
- ¿Cómo se conservarán las versiones anteriores de la red?

---

## EP-05 — Análisis y mejora de la movilidad

### US-007 — Analizar los desplazamientos entre ubicaciones

**Historia de usuario**

Como analista de movilidad, quiero conocer entre qué zonas se desplazan las personas y cuánto tardan en realizar sus viajes para comprender los patrones de movilidad.

**Prioridad:** Could

**Talla:** XL

**Criterios de aceptación iniciales**

1. El sistema puede trabajar con datos de desplazamientos procedentes de fuentes autorizadas.
2. Se pueden analizar los orígenes y destinos de los viajes mediante ubicaciones geográficas o zonas agregadas.
3. Se pueden calcular estadísticas de duración para los desplazamientos que dispongan de información temporal suficiente.
4. Se pueden agrupar los resultados por zona, periodo temporal u otros criterios disponibles.
5. Se indica el tamaño de la muestra, el periodo analizado y las limitaciones de los datos.
6. Se distingue entre los tiempos realmente observados y los estimados por un modelo.
7. El tratamiento de los datos respeta las restricciones de privacidad aplicables.

**Cuestiones pendientes**

- ¿Qué fuentes permiten conocer los orígenes y destinos de los viajeros(yo diria que cada vez que alguien utilice el buscador de origen/destino se guarde la busqueda)?
- ¿Los datos incluirán coordenadas, zonas agregadas, tiempos de entrada y salida u otras variables?
- ¿Cómo se obtendrán los tiempos de viaje puerta a puerta?
- ¿Qué tamaño de muestra será suficiente para realizar comparaciones fiables?
- ¿Se creará una tercera interfaz adicional?

---

### US-008 — Identificar zonas con mala comunicación

**Historia de usuario**

Como analista de movilidad, quiero identificar zonas con pocas opciones de transporte público o con tiempos de acceso y desplazamiento elevados para estudiar posibles mejoras de conectividad.

**Prioridad:** Could

**Talla:** L

**Criterios de aceptación iniciales**

1. El sistema permite analizar una zona geográfica o un conjunto de ubicaciones.
2. Se pueden calcular indicadores de accesibilidad utilizando la red disponible.
3. Se pueden estimar los tiempos necesarios para alcanzar estaciones o destinos de interés cuando existan datos suficientes.
4. Se identifican las zonas que cumplen determinados criterios de baja accesibilidad.
5. Se pueden comparar los resultados entre zonas y franjas temporales.
6. Se documentan los indicadores, umbrales y supuestos empleados.
7. Los resultados se presentan como análisis basados en criterios explícitos, no como una clasificación universal de las zonas.

**Cuestiones pendientes**

- ¿Qué significa exactamente que una zona esté mal comunicada?
- ¿Se utilizarán tiempos de acceso a estaciones, duración de los viajes, frecuencia del servicio o combinación de indicadores?
- ¿Se tendrá en cuenta la distribución de la población y de los principales destinos?
- ¿Cómo se representarán los resultados en el mapa?

**Reflexión sobre la estimación:** La talla L (8 puntos) parece ajustada a la baja: `9dba111` añadió 925 líneas de backend y pruebas, incluidas 21 pruebas nuevas, y `819f3f8` incorporó una interfaz compartida con US-030. Las líneas no miden horas y no hay un registro horario suficiente para cuantificar el desvío.

### US-009 — Proponer nuevas paradas o líneas

**Historia de usuario**

Como analista de movilidad, quiero estudiar posibles nuevas paradas o líneas para evaluar si podrían reducir los tiempos de desplazamiento y mejorar la accesibilidad.

**Prioridad:** Could

**Talla:** XL

**Criterios de aceptación iniciales**

1. El sistema permite definir escenarios hipotéticos de ampliación de la red.
2. Se pueden añadir paradas y conexiones propuestas sin alterar la red actualmente publicada.
3. Se calculan las rutas y los indicadores de accesibilidad del escenario cuando el modelo y los datos lo permiten.
4. Se comparan los resultados con los de la red de referencia.
5. Se identifican las zonas y los desplazamientos que podrían beneficiarse de cada escenario.
6. Se explicitan los supuestos, las limitaciones y las incertidumbres del análisis.
7. Las propuestas se presentan como alternativas para evaluar, no como decisiones automáticas de construcción.

**Cuestiones pendientes**

- ¿Qué objetivo se quiere minimizar: tiempo medio, tiempo total, tiempo máximo o alguna combinación?
- ¿Cómo se estimará la demanda de una línea que todavía no existe?
- ¿Se tendrán en cuenta costes, capacidad, viabilidad técnica e impacto ambiental?
- ¿Cómo se evitará mejorar una zona a costa de empeorar otras?

### US-029 — Comparar indicadores de movilidad entre periodos

**Historia de usuario**

Como analista de movilidad, quiero comparar los indicadores de desplazamiento y accesibilidad entre distintos periodos para detectar cambios y evaluar tendencias.

**Prioridad:** Should

**Talla:** L

**Criterios de aceptación iniciales**

1. El analista puede seleccionar dos o más periodos comparables y una zona o conjunto de zonas.
2. Se muestran los mismos indicadores y unidades para los periodos seleccionados.
3. Se indica el tamaño y la cobertura de los datos de cada periodo.
4. Las diferencias se presentan junto con las limitaciones y cambios en las fuentes de datos.
5. El sistema no atribuye causalidad a una variación observada sin evidencia suficiente.

**Cuestiones pendientes**

- ¿Qué indicadores y granularidad temporal son prioritarios?
- ¿Qué mínimo de cobertura de datos se exigirá para comparar periodos?

**Dependencias:** US-007, US-008.

### US-030 — Evaluar el impacto de una incidencia en la accesibilidad

**Historia de usuario**

Como analista de movilidad, quiero analizar cómo afectan las incidencias del servicio a los tiempos de viaje y a la accesibilidad para identificar las zonas y trayectos más perjudicados.

**Prioridad:** Should

**Talla:** M

**Criterios de aceptación iniciales**

1. Se pueden seleccionar incidencias y periodos para analizar.
2. Se comparan los indicadores observados durante la incidencia con una referencia temporal adecuada cuando los datos lo permiten.
3. Se muestran las zonas, líneas o trayectos afectados y la cobertura de los datos utilizados.
4. Se distinguen resultados observados de estimaciones y se describen sus limitaciones.

**Cuestiones pendientes**

- ¿Qué datos históricos de incidencias y servicio estarán disponibles?
- ¿Qué periodo de referencia permite una comparación razonable?

**Dependencias:** US-007, US-008, US-017, US-029.

---

## EP-07 — Interfaz de movilidad y seguimiento en tiempo real

### US-012 — Ver la posición de los trenes en tiempo real en un mapa

**Historia de usuario**

Como viajero, quiero ver en un mapa la red de transporte y la posición actual de los trenes para saber si me da tiempo a llegar a la estación y cómo está funcionando el servicio.

**Prioridad:** Should

**Talla:** XL

**Criterios de aceptación iniciales**

1. El mapa muestra las líneas incluidas en la aplicación, con su color oficial, y sus estaciones.
2. Al seleccionar una estación, se muestran su nombre y las líneas que pasan por ella.
3. En las líneas cuya fuente de datos ofrezca posiciones en tiempo real, cada tren aparece en su posición según el último dato recibido.
4. Las posiciones se actualizan sin recargar la página, con un intervalo máximo de 30 segundos.
5. Si los datos tienen más de 2 minutos de antigüedad, se muestra un aviso visible de datos no actualizados con la hora de la última actualización correcta.
6. Las líneas sin datos de posición en tiempo real se identifican como tales en la leyenda del mapa.
7. El mapa es interactivo en menos de 3 segundos con una conexión estándar y se puede utilizar en pantallas de 360 px de ancho.

**Cuestiones pendientes**

- ¿Qué fuentes oficiales de Cercanías ofrecen posiciones en tiempo real? ¿Hay feeds públicos verificados para todas las líneas?
- ¿Se mostrarán únicamente las posiciones de los trenes de Cercanías?
- ¿Al seleccionar un tren se mostrará su detalle (destino, próxima parada, retraso)?
- ¿Se podrá filtrar el mapa por línea?

**Dependencias:** US-003.

---

## EP-08 — Cuentas, personalización y alertas

### US-013 — Registrarse e iniciar sesión

**Historia de usuario**

Como viajero, quiero crear una cuenta e iniciar sesión para conservar mis datos, preferencias, favoritos, rutas habituales y títulos de transporte entre sesiones.

**Prioridad:** Should

**Talla:** XL

**Criterios de aceptación iniciales**

1. El usuario puede registrarse con un email no registrado previamente y una contraseña de al menos 8 caracteres.
2. La contraseña se almacena mediante un algoritmo de hash seguro, nunca en texto claro.
3. Si las credenciales son incorrectas, se muestra un error sin indicar si falla el email o la contraseña.
4. El usuario puede cerrar sesión, y la sesión queda invalidada.
5. Cada cuenta tiene un rol (viajero, gestor de la red o analista de movilidad), y solo los roles autorizados acceden a las funciones de EP-04 y EP-05.
6. Las cuentas de gestor y de analista no pueden crearse desde el registro público.
7. Al registrarse, el usuario acepta una política de privacidad que indica qué datos se guardan y con qué finalidad.
8. El usuario puede eliminar su cuenta junto con sus datos asociados.

**Cuestiones pendientes**

- ¿Cómo se darán de alta los gestores y los analistas?
- ¿Se ofrecerá recuperación de contraseña?
- ¿Qué funciones podrán usarse sin cuenta? En principio, la consulta de rutas y llegadas debería ser pública.
- Si se guardan las búsquedas para US-007, ¿se asociarán a la cuenta o se anonimizarán?

**Dependencias:** ninguna.

**Reflexión sobre la estimación:** XL (13 puntos) parece defendible por el alcance de registro, autenticación, roles, sesiones y borrado seguro. `c96bad8` (701 altas) y `f986468` (+364/−29) mezclan cambios de US-013 con preferencias de US-014/015, así que las líneas no se pueden atribuir de forma exacta; tampoco hay horas registradas.

### US-014 — Guardar estaciones favoritas

**Historia de usuario**

Como viajero, quiero marcar estaciones o paradas como favoritas para consultar sus próximas llegadas rápidamente.

**Prioridad:** Could

**Talla:** S

**Criterios de aceptación iniciales**

1. Con la sesión iniciada, el usuario puede marcar una estación o parada como favorita desde su ficha o desde el mapa.
2. Las estaciones favoritas aparecen en el panel personal del usuario.
3. Al seleccionar una favorita, se abre la consulta de sus próximas llegadas (US-004).
4. El usuario puede desmarcar una favorita, y esta desaparece del panel.
5. Si el usuario no ha iniciado sesión e intenta marcar una favorita, se le invita a iniciar sesión.

**Cuestiones pendientes**

- ¿Habrá un número máximo de favoritas?
- ¿Se podrá guardar una línea o un sentido concreto dentro de una estación favorita?

**Dependencias:** US-004, US-013.

**Reflexión sobre la estimación:** S (3 puntos) parece corta para el recorrido completo de marcar, consultar y quitar favoritas desde la ficha o el mapa: `affed6c` modifica el frontend (+781/−231 líneas) y `c96bad8` concentra 701 altas de backend compartidas con US-013/015. Como esos cambios no se aíslan por HU y no hay horas registradas, S solo parece razonable si se estimó un alcance más limitado.

### US-015 — Guardar rutas

**Historia de usuario**

Como viajero, quiero guardar las rutas que hago habitualmente para no tener que introducirlas cada vez.

**Prioridad:** Could

**Talla:** S

**Criterios de aceptación iniciales**

1. Con la sesión iniciada, el usuario puede guardar una ruta calculada asignándole un nombre (por ejemplo, "Casa - Universidad").
2. Se guardan el origen, el destino y los criterios de búsqueda utilizados, no el resultado del cálculo.
3. Al seleccionar una ruta guardada, se recalcula con los datos actuales.
4. El usuario puede renombrar y eliminar sus rutas guardadas.

**Cuestiones pendientes**

- ¿Se podrá asociar una hora habitual de viaje a una ruta guardada, para planificarla con US-011?
- ¿Se usarán las rutas guardadas para sugerir líneas frecuentes en US-016?

**Dependencias:** US-001, US-013.

**Reflexión sobre la estimación:** S (3 puntos) parece optimista para guardar, seleccionar y recalcular una ruta, además de renombrarla y eliminarla. `affed6c` (+781/−231 líneas de frontend) y `c96bad8` (701 altas de backend) agrupan US-015 con autenticación y favoritos, por lo que las LOC no se aíslan por historia; no hay horas registradas para confirmar el esfuerzo.

### US-027 - Indicar la tarjeta y el ámbito de validez del título 

**Historia de usuario**

Como viajero, quiero indicar en mi cuenta qué tipo de tarjeta y título de transporte utilizo y qué zonas o trayecto cubren para que la aplicación compruebe si mis rutas están cubiertas y me avise cuando necesite otro título o me salga de su zona de validez.
(Propuesta por Gonzalo)

**Prioridad:** Should

**Talla:** L

**Criterios de aceptación iniciales**

1. Con la sesión iniciada, el usuario puede añadir, modificar o eliminar la tarjeta o el título de transporte que utiliza.
2. El formulario distingue la modalidad de la tarjeta soporte, como +Renfe & Tú personalizada o no personalizada, del título cargado, como un billete de ida o regreso, Bonotren, multiviaje o abono, cuando corresponda.
3. El usuario puede indicar el ámbito de validez del título mediante sus zonas, estaciones o trayecto de origen y destino, así como su periodo de validez cuando sea necesario.
4. Al calcular una ruta, el sistema compara las zonas y los tramos del itinerario con el ámbito de validez indicado por el usuario.
5. Si una ruta queda fuera de la zona o del trayecto cubierto, se muestra un aviso claro antes de iniciar el viaje y se identifica el tramo que no está cubierto.
6. Cuando exista información tarifaria suficiente, el sistema utiliza el título indicado para mostrar el coste estimado y los descuentos o condiciones aplicables.
7. El usuario puede consultar desde su cuenta la información guardada y desactivar los avisos relacionados con la validez de su título.
8. Si el título está caducado, no tiene una zona configurada o la información tarifaria no está disponible, el sistema lo indica y no presenta la ruta como completamente cubierta.

**Cuestiones pendientes**

- ¿Se comprobará únicamente la validez zonal de Cercanías de Madrid o también la de otros núcleos y títulos integrados?
- ¿El aviso se mostrará solo en la pantalla de resultados o también se enviará mediante email o notificación push?
- ¿Cómo se tratarán los títulos no zonales, los billetes de ida y regreso, los Bonotren y los títulos multiviaje?
- ¿Se permitirá guardar varias tarjetas o títulos para que el usuario elija uno distinto en cada consulta?
- ¿Cómo se calculará ahora el precio del trayecto?

**Dependencias:** US-001, US-011, US-013, US-022.

---

### US-016 — Suscribirse a avisos de líneas frecuentes

**Historia de usuario**

Como viajero, quiero indicar qué líneas utilizo con frecuencia para recibir avisos solo de las incidencias que me afectan.

**Prioridad:** Could

**Talla:** M

**Criterios de aceptación iniciales**

1. Con la sesión iniciada, el usuario puede seleccionar una o varias líneas como frecuentes.
2. Para activar los avisos por email, el usuario debe dar su consentimiento explícito; sin él no se envía ningún email.
3. El usuario puede modificar sus líneas o desactivar los avisos en cualquier momento.
4. El panel personal muestra las líneas suscritas y si los avisos están activos.

**Cuestiones pendientes**

- ¿Las líneas frecuentes se eligen manualmente o se sugieren a partir de las rutas guardadas?
- ¿Se podrán limitar los avisos a franjas horarias (por ejemplo, solo días laborables de 7:00 a 9:00)?

**Dependencias:** US-013.


### US-018 — Recibir un email cuando una línea frecuente tiene una incidencia

**Historia de usuario**

Como viajero, quiero recibir un email cuando una de mis líneas frecuentes sufra una incidencia para buscar alternativas a tiempo.

**Prioridad:** Could

**Talla:** M

**Criterios de aceptación iniciales**

1. Cuando se registra una incidencia nueva en una línea suscrita con avisos activos, se envía un email en menos de 10 minutos.
2. El email indica la línea afectada, el tipo de incidencia, la descripción y la hora de inicio.
3. No se envía más de un email por incidencia y usuario.
4. Cada email incluye un enlace para darse de baja sin necesidad de iniciar sesión.
5. Los fallos de envío se registran y se reintentan hasta 3 veces.

**Cuestiones pendientes**

- ¿Qué servicio de envío de emails se utilizará y qué límites tiene su plan gratuito?
- ¿Se avisará también cuando la incidencia finalice?
- ¿Se agruparán en un solo email varias incidencias simultáneas?

**Dependencias:** US-016, US-017.

---

### US-019 — Acceder a una pantalla principal estructurada

**Historia de usuario**

Como viajero, quiero acceder a una pantalla principal con las funciones de movilidad claramente organizadas para saber dónde buscar una ruta, consultar una estación o abrir el mapa.

**Prioridad:** Must

**Talla:** S

**Criterios de aceptación iniciales**

1. La pantalla principal ofrece accesos visibles a la búsqueda de rutas, el mapa de la red y la consulta de estaciones o llegadas.
2. Cada función tiene un nombre y un icono comprensibles, sin depender únicamente del color o de un icono sin texto.
3. La acción principal de buscar una ruta se distingue visualmente del resto de acciones.
4. La navegación mantiene una estructura coherente al pasar entre la pantalla principal, el mapa, la búsqueda y el detalle de una estación.
5. El usuario puede volver a la pantalla principal desde cualquier vista sin perder innecesariamente los datos que ya haya introducido.
6. La distribución se adapta a pantallas de ordenador, tableta y móvil sin ocultar las funciones principales.

**Cuestiones pendientes**

- ¿La pantalla inicial mostrará también las incidencias activas y las estaciones favoritas?
- ¿Se utilizará una barra de navegación fija, un menú lateral o una combinación de ambos?
- ¿Qué función debe aparecer como acción principal cuando el usuario no ha iniciado sesión?

**Reflexión sobre la estimación:** No se puede concluir si la estimación fue razonable mientras haya discrepancia: Kanban indica XL (13 puntos) y esta ficha S (3). El commit `7d9ef4b` añade 521 líneas al `index.html`, pero forma parte de un prototipo amplio y no basta para atribuir esfuerzo a esta HU; conviene acordar una estimación única antes de recalibrarla.

### US-020 — Buscar estaciones, paradas y ubicaciones

**Historia de usuario**

Como viajero, quiero buscar una estación, una parada o una dirección mediante un campo de búsqueda con sugerencias para seleccionar rápidamente el lugar que necesito.

**Prioridad:** Must

**Talla:** M

**Criterios de aceptación iniciales**

1. El usuario puede buscar estaciones, paradas y ubicaciones escribiendo parte de su nombre o dirección.
2. Mientras escribe, se muestran sugerencias ordenadas por relevancia y se identifica el tipo de cada resultado.
3. Cuando una estación pertenece a varias líneas, la sugerencia muestra información suficiente para distinguirla de otras estaciones con nombres parecidos.
4. El usuario puede seleccionar una sugerencia con el ratón, mediante una pantalla táctil o utilizando el teclado.
5. El sistema informa de forma clara cuando no hay resultados y permite modificar la búsqueda sin abandonar la pantalla.
6. El campo de búsqueda permite borrar o sustituir fácilmente el valor seleccionado.
7. La misma interacción puede reutilizarse para seleccionar origen, destino, estación de consulta y ubicación del mapa.

**Cuestiones pendientes**

- ¿Cómo se distinguirán los datos de las distintas fuentes oficiales de Cercanías?
- ¿Se ofrecerá la ubicación actual del dispositivo como sugerencia si el usuario concede permiso?
- ¿Se guardarán búsquedas recientes? En caso afirmativo, ¿se asociarán a la cuenta o se almacenarán de forma local?

**Dependencias:** US-001, US-003.

### US-021 — Búsqueda de ruta con preferencias

**Historia de usuario**

Como viajero, quiero configurar una búsqueda de ruta desde un formulario claro para indicar origen, destino, hora y preferencias antes de solicitar el itinerario.

**Prioridad:** Must

**Talla:** M

**Criterios de aceptación iniciales**

1. El formulario diferencia visualmente los campos de origen y destino y permite intercambiarlos con una acción directa.
2. El usuario puede indicar si quiere salir a partir de una hora o llegar antes de una hora determinada.
3. Se pueden modificar la fecha, la hora y las preferencias disponibles sin tener que volver a la pantalla principal.
4. Antes de enviar la consulta, se validan los campos obligatorios y se indica junto al campo correspondiente qué debe corregirse.
5. Mientras se calcula la ruta, la interfaz muestra que la solicitud está en curso y evita enviar accidentalmente varias consultas iguales.
6. Si la consulta se completa, el usuario pasa a una vista de resultados que conserva los criterios introducidos.
7. Si la consulta falla, el formulario conserva los datos válidos para que el usuario pueda reintentarlo o modificarlos.

**Cuestiones pendientes**

- ¿Qué preferencias se mostrarán inicialmente: menos tiempo, menos transbordos, menos tramo a pie o un modo de transporte concreto?
- ¿Se permitirá seleccionar el origen y el destino directamente sobre el mapa?
- ¿Se conservarán los criterios al cambiar entre los resultados y el mapa?

**Dependencias:** US-001, US-010, US-011, US-020.

### US-022 — Consultar los resultados de una ruta de forma comprensible

**Historia de usuario**

Como viajero, quiero consultar una ruta en una vista ordenada y fácil de leer para entender los pasos del trayecto, sus tiempos y sus transbordos.

**Prioridad:** Must

**Talla:** M

**Criterios de aceptación iniciales**

1. El resultado muestra el origen, el destino, la hora de salida o llegada solicitada y la duración total estimada.
2. Cada itinerario presenta sus tramos en orden, incluyendo desplazamientos a pie, estaciones, líneas, sentidos y transbordos cuando proceda.
3. La interfaz diferencia visualmente los medios de transporte y los tramos a pie sin depender únicamente del color.
4. Cuando hay alternativas, se muestran sus diferencias principales, como duración, número de transbordos y distancia a pie.
5. Se distingue la información planificada, estimada y recibida en tiempo real, junto con la hora de actualización cuando esté disponible.
6. El usuario puede abrir el detalle de cada tramo sin perder la visión general del itinerario.
7. Si no existe una ruta válida, se explica el motivo conocido y se ofrecen acciones para modificar la búsqueda.

**Cuestiones pendientes**

- ¿Los resultados se mostrarán como lista, como línea temporal o mediante una combinación de ambas?
- ¿Qué información debe permanecer visible al desplazar la pantalla por un itinerario largo?
- ¿Se podrá centrar cada tramo en el mapa desde su detalle?

**Dependencias:** US-001, US-002, US-011, US-021.

### US-023 — Explorar la red de transporte en un mapa interactivo

**Historia de usuario**

Como viajero, quiero explorar la red de transporte en un mapa interactivo para localizar estaciones, líneas y conexiones antes de elegir una ruta.

**Prioridad:** Should

**Talla:** L

**Criterios de aceptación iniciales**

1. El mapa representa las líneas y estaciones disponibles con una leyenda que permite identificar cada operador o tipo de servicio.
2. El usuario puede acercar, alejar, desplazar y volver a centrar el mapa mediante controles visibles y gestos habituales.
3. Al seleccionar una estación, se muestra su nombre, las líneas asociadas y un acceso a sus próximas llegadas cuando exista información.
4. El usuario puede buscar una estación desde el mapa sin tener que recorrer manualmente toda la red.
5. Se pueden activar o desactivar capas o filtros de líneas para reducir la información visible.
6. Las estaciones con incidencias o información desactualizada se identifican de forma comprensible y accesible.
7. El mapa conserva un rendimiento y una legibilidad razonables cuando se muestra una zona amplia de la red.

**Cuestiones pendientes**

- ¿Se utilizará un mapa geográfico, un esquema de la red o ambos según el nivel de zoom?
- ¿Qué biblioteca de mapas y qué proveedor de cartografía se utilizarán?
- ¿Qué capas estarán activadas por defecto?

**Dependencias:** US-003, US-004, US-012, US-020.

### US-024 — Visualizar los trenes en tiempo real sobre el mapa

**Historia de usuario**

Como viajero, quiero ver la posición de los trenes en tiempo real sobre el mapa para comprender cómo se está moviendo el servicio y decidir cuándo dirigirme a una estación.

**Prioridad:** Should

**Talla:** L

**Criterios de aceptación iniciales**

1. Los trenes con una posición disponible aparecen sobre la línea que están recorriendo y se distinguen de las estaciones.
2. Cada representación indica, cuando esté disponible, la línea, el sentido y el destino del tren.
3. Las posiciones se actualizan automáticamente sin recargar la página y la interfaz muestra la hora de la última actualización.
4. Si los datos están desactualizados, la interfaz muestra un aviso visible y evita presentar la posición como actual.
5. El usuario puede seleccionar un tren para consultar su información disponible, como próxima parada, destino o retraso.
6. El usuario puede ocultar o mostrar la capa de trenes en tiempo real para consultar mejor el resto del mapa.
7. Cuando una línea no ofrece posiciones en tiempo real, la interfaz lo indica en la leyenda o en el detalle de la línea.

**Cuestiones pendientes**

- ¿Qué nivel de precisión tendrá la posición mostrada y cómo se representará la incertidumbre?
- ¿Se animará el movimiento de los trenes o se actualizará su posición directamente?
- ¿Qué debe ocurrir si la conexión se pierde mientras el usuario está consultando el mapa?

**Dependencias:** US-012, US-017, US-023.

### US-025 — Consultar el detalle de una estación y sus próximas llegadas

**Historia de usuario**

Como viajero, quiero abrir el detalle de una estación desde la búsqueda o el mapa para consultar sus líneas, próximas llegadas e incidencias en un mismo lugar.

**Prioridad:** Should

**Talla:** M

**Criterios de aceptación iniciales**

1. La vista de detalle muestra el nombre de la estación, su ubicación y las líneas o servicios que pasan por ella.
2. Se muestran las próximas llegadas agrupadas por línea o sentido cuando la información lo permita.
3. Cada llegada indica si procede de datos en tiempo real o de un horario planificado.
4. La vista muestra la hora de actualización y permite solicitar una actualización manual cuando sea posible.
5. Las incidencias que afectan a la estación o a sus líneas aparecen claramente diferenciadas de la información habitual.
6. Desde el detalle se puede abrir la estación en el mapa, iniciar una búsqueda de ruta o marcarla como favorita si corresponde.
7. Si no hay llegadas disponibles, se explica si el problema se debe a la ausencia de servicio, a la falta de datos o a una incidencia técnica.

**Cuestiones pendientes**

- ¿Se mostrará la información de accesibilidad, andenes, entradas y correspondencias de cada estación?
- ¿La actualización manual tendrá un límite para evitar demasiadas consultas?
- ¿Se priorizarán las llegadas en tiempo real frente a los horarios planificados cuando existan ambas?

**Dependencias:** US-004, US-014, US-020, US-023.

### US-026 — Utilizar la interfaz desde distintos dispositivos y con ayudas de accesibilidad

**Historia de usuario**

Como usuario de la aplicación, quiero poder utilizar sus funciones principales desde mi dispositivo y con distintas necesidades de accesibilidad para consultar la red sin barreras innecesarias.

**Prioridad:** Must

**Talla:** L

**Criterios de aceptación iniciales**

1. Las funciones principales se pueden utilizar en pantallas pequeñas, medianas y grandes sin desplazamiento horizontal no justificado.
2. Todos los controles interactivos se pueden utilizar con teclado y tienen un orden de foco lógico.
3. Los formularios, mensajes, resultados y controles del mapa tienen nombres accesibles para lectores de pantalla cuando sea aplicable.
4. El contraste, el tamaño del texto y los estados de foco permiten distinguir la información y las acciones principales.
5. La interfaz no depende exclusivamente del color para comunicar líneas, incidencias, errores o estados de actualización.
6. La aplicación proporciona alternativas textuales para la información esencial representada visualmente en el mapa.
7. Las operaciones habituales siguen siendo utilizables con una conexión lenta y en dispositivos táctiles.

**Cuestiones pendientes**

- ¿Qué nivel de conformidad con WCAG se adoptará como objetivo del proyecto?
- ¿Qué alternativa detallada se ofrecerá a las funciones que dependen de la interacción con el mapa?
- ¿Qué navegadores y tamaños de pantalla se considerarán compatibles en la primera versión?

**Dependencias:** US-019, US-020, US-022, US-023, US-025.

### US-031 — Recibir avisos de incidencias dentro de la aplicación

**Historia de usuario**

Como viajero, quiero consultar dentro de la aplicación las incidencias que afectan a mis líneas o rutas habituales para decidir si necesito buscar una alternativa.

**Prioridad:** Should

**Talla:** L

**Criterios de aceptación iniciales**

1. La aplicación presenta las incidencias activas relevantes para las líneas seleccionadas por el usuario.
2. Cada aviso muestra la línea afectada, la descripción, el inicio y la última actualización disponible.
3. El usuario puede abrir una incidencia para consultar más detalles y volver a sus resultados de ruta.
4. Las incidencias finalizadas se distinguen de las activas.
5. Si no hay incidencias o no hay datos actuales, la interfaz comunica ese estado claramente.

**Cuestiones pendientes**

- ¿Se mostrarán avisos también a usuarios sin cuenta?
- ¿Cómo se ordenarán y priorizarán incidencias que afecten a varias líneas?

**Dependencias:** US-016, US-017, US-019.

**Reflexión sobre la estimación:** L (8 puntos) parece razonable, aunque ajustada, para integrar y presentar incidencias con sus estados. Los commits `ce9ca22`, `48336ac`, `6bdf0e1`, `1cdec49` y `051b479` suman 868 altas y 23 bajas en código, interfaz y pruebas; no hay horas registradas y las LOC no permiten medir por sí solas el esfuerzo.

### US-032 — Consultar estados vacíos, errores y actualización de datos

**Historia de usuario**

Como viajero, quiero entender qué ocurre cuando una búsqueda no tiene resultados, falla o utiliza datos antiguos para decidir qué hacer a continuación.

**Prioridad:** Must

**Talla:** L

**Criterios de aceptación iniciales**

1. Los errores se explican con un mensaje comprensible y una acción posible, como reintentar o cambiar la búsqueda.
2. Los valores introducidos se conservan cuando sea seguro hacerlo.
3. La interfaz distingue la ausencia de resultados de un fallo del servicio.
4. Cuando los datos estén desactualizados, se muestra su última hora de actualización y se evita presentarlos como actuales.
5. Los mensajes y acciones pueden utilizarse con teclado y lectores de pantalla.

**Cuestiones pendientes**

- ¿Qué errores se podrán reintentar automáticamente?
- ¿Qué antigüedad se considerará aceptable para cada tipo de dato?

**Dependencias:** US-019, US-020, US-021, US-022.

### US-034 — Consultar el precio del billete de una ruta

**Historia de usuario**

Como viajero, quiero ver cuánto cuesta el billete sencillo de cada ruta propuesta para saber lo que voy a pagar y elegir la opción más barata si me interesa.

**Prioridad:** Should

**Talla:** S

**Criterios de aceptación iniciales**

1. Cada ruta muestra el precio del billete sencillo de Cercanías según la tabla oficial de Renfe por número de zonas (1-2 zonas 1,70 €, 3 zonas 1,85 €, 4 zonas 2,60 €, 5 zonas 3,40 €, 6 zonas 4,05 €, 7 zonas 5,50 €).
2. El número de zonas es el de zonas atravesadas, de la más interior a la más exterior de las estaciones por las que pasa el viaje, incluidas las intermedias, y se muestra junto al precio.
3. Una ruta con transbordos entre líneas de Cercanías tiene un único precio para todo el viaje, no la suma de un billete por tramo.
4. Los tramos de la C9 se cobran con el billete de Zona Verde (8,70 €).
5. Si alguna estación no tiene zona conocida, la ruta indica que el precio no está disponible en lugar de mostrar uno inventado, y al ordenar por precio queda al final.

**Cuestiones pendientes**

- ¿Se mostrarán también el billete de ida y vuelta y los abonos?
- ¿Cómo se avisará si Renfe cambia la tabla de precios o la zona de alguna estación?

**Dependencias:** US-001, US-022. Relacionada con US-027, que usa el título del usuario para calcular el coste.

**Reflexión sobre la estimación:** S (3 puntos) parece razonable, aunque ajustada, para calcular y mostrar tarifas por zonas y tratar casos especiales como la C9 o estaciones sin zona. `4ad46b8` añade 334 líneas de implementación/pruebas y 101 filas de datos de zonas; ese volumen no equivale directamente a tiempo y no hay horas registradas para confirmar la estimación.


---

## Registro de cambios

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 2026-09-29 | Creación del borrador inicial |
| 0.2 | 2026-09-29 | Añadidas US-010 a US-018 y las épicas EP-07 a EP-09: planificación por hora, mapa en tiempo real, cuentas de usuario y alertas de incidencias |
| 1.1 | 2026-11-03 | Añadida US-027 para registrar la tarjeta o el título de transporte y comprobar la validez zonal de las rutas |
| 1.2 | 2026-11-05 | Revisados los actores; reclasificadas las historias técnicas como elementos del Product Backlog; unificadas EP-05 y EP-06; ampliado el alcance de EP-08 para incluir la personalización de la cuenta |
| 1.3 | 2026-11-05 | Fusionadas EP-01 con EP-03, EP-07 con EP-10 y EP-08 con EP-09; retirada EP-02 de esta copia; añadidas historias de accesibilidad de rutas, análisis temporal e impacto de incidencias, avisos dentro de la aplicación y estados de error y actualización |
