# Fuentes de datos

Esta página cumple el criterio 2 de US-003 (tarea TT-003.2). Para cada fuente se indica su dirección, qué datos da, cada cuánto se actualiza y sus condiciones de uso. La app usa solo datos abiertos de Renfe, publicados en [Renfe Data](https://data.renfe.com).

## 1. Resumen

| Fuente | Dirección | Formato | Qué da | Cada cuánto la actualiza Renfe | Cada cuánto la pide la app |
|---|---|---|---|---|---|
| Horarios oficiales de Cercanías | `https://ssl.renfe.com/ftransit/Fichero_CER_FOMENTO/fomento_transit.zip` ([ficha](https://data.renfe.com/dataset/horarios-cercanias)) | GTFS (ZIP con archivos `.txt`) | Estaciones, líneas, viajes, horas de paso, calendario de servicio y transbordos | No lo dice la ficha; cada archivo tiene su periodo de validez (el de ahora, del 01/12 al 30/12/2026) | Una vez al día (04:00); se descarga si quedan menos de 7 días de validez o la copia tiene más de 7 días |
| Posiciones de los trenes | `https://gtfsrt.renfe.com/vehicle_positions.json` | GTFS-RT (JSON) | Posición GPS de cada tren, su viaje y la hora a la que se tomó | Cada 20 segundos | Cada 20 segundos |
| Retrasos | `https://gtfsrt.renfe.com/trip_updates.json` ([ficha](https://data.renfe.com/dataset/horarios-viaje-cercanias)) | GTFS-RT (JSON) | Retraso de cada viaje y, a veces, de cada parada | Cada 20 segundos (lo dice la ficha) | Cada 20 segundos |
| Avisos e incidencias | `https://gtfsrt.renfe.com/alerts.json` | GTFS-RT (JSON) | Avisos oficiales: texto, líneas y estaciones afectadas y periodo | Cada 20 segundos | Cada 20 segundos |

Las direcciones y los tiempos están en `files/backendAPI/src/main/resources/application.properties` (`renfe.gtfs.*` y `renfe.api.*`).

## 2. Horarios oficiales (GTFS)

- **Qué archivos usa la app:** `stops.txt` (estaciones), `routes.txt` (líneas), `trips.txt` (viajes), `stop_times.txt` (horas de paso), `calendar.txt` (días de servicio) y `transfers.txt` (tiempo de transbordo).
- **Para qué sirve:** buscar rutas (EP-01), próximas llegadas cuando no hay tiempo real (US-004), mapa de líneas (US-023) y trenes por hora en los análisis (US-008, US-029).
- **Descarga (US-033):** `DescargadorGTFS` descarga el ZIP, comprueba que tenga un mínimo de estaciones y viajes y lo cambia por el anterior sin parar la app. Si falla, sigue con los horarios que tenía y vuelve a probar al día siguiente.
- **Validez:** se puede consultar en `GET /api/estado-datos`. Si los horarios han caducado, la web lo avisa (US-003, criterio 7).

## 3. Tiempo real (GTFS-RT)

- **Cómo se pide:** `ClienteApiRenfe` pide los tres archivos y espera 20 segundos como máximo a cada uno. `ActualizadorTiempoReal` repite la petición cada 20 segundos y, si alguna falla, vuelve a probar cada 10 segundos.
- **Qué hace con los datos:**
  - Las posiciones van al mapa (US-024). La hora que enseña el mapa es la que manda Renfe en el feed, no la de la descarga (TT-003.6).
  - Los retrasos se suman a los horarios en las llegadas (US-004) y en las rutas (US-022), y sirven para detectar incidencias (US-017).
  - Los avisos se guardan como incidencias oficiales (US-017, US-031).
- **Si falla:** la app sigue con los horarios previstos y cada dato dice si es «Horario previsto» o «Tiempo real» (US-003, criterios 6 y 7). La hora de la última descarga correcta se puede consultar en `GET /api/estado-tiempo-real`.
- **Qué guarda la app y qué pide cada vez:** las posiciones, los retrasos y los avisos solo se guardan en memoria hasta la siguiente descarga. Lo único que queda guardado en la base de datos es el historial de incidencias, porque lo necesitan los análisis (US-029, US-030).

## 4. Condiciones de uso

Las fichas de los conjuntos de datos de Renfe Data indican la licencia **Creative Commons Reconocimiento 4.0 (CC BY 4.0)**. Las condiciones de reutilización están en el [aviso legal de Renfe Data](https://data.renfe.com/legal), que se basa en la Ley 37/2007 sobre reutilización de la información del sector público. En resumen:

- Se permite el uso comercial y no comercial: copiar, difundir, modificar y combinar los datos.
- Hay que **citar la fuente**. La app pone «Origen de los datos: Renfe Operadora» en el pie de la web.
- Si el original incluye la fecha de la última actualización, hay que mencionarla. La app enseña la validez de los horarios y la hora de los datos en tiempo real.
- No se puede cambiar el sentido de los datos ni dar a entender que Renfe patrocina o apoya la app.
- Renfe no garantiza que los datos sean correctos ni que el servicio esté siempre disponible. Por eso la app avisa cuando los datos fallan o son antiguos (US-032).

## 5. Limitaciones conocidas

- La app solo conoce los horarios que tiene cargados ahora; no guarda los de periodos anteriores. Por eso el aviso de cambio de horarios de US-029 se basa en la fecha de inicio de validez y en la de descarga.
- Los feeds de tiempo real son de toda España. La app se queda con los viajes de Cercanías Madrid por el prefijo del identificador del viaje.
- No se usan las versiones `.pb` (protobuf) de los feeds, solo las JSON.
