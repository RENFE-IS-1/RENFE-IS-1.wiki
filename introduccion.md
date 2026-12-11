# Introducción: qué es la app

**Autor:** Rodrigo Antequera Díaz
**Fecha:** 11/12/2026

## Qué es

**RENFE · Optimización de Rutas** es una aplicación web para moverse por la red de **Cercanías de Madrid**. Usa los datos abiertos de Renfe (horarios GTFS y tiempo real GTFS-RT) para ayudar a tres tipos de usuario:

| Usuario | Qué puede hacer |
|---|---|
| **Viajero** | Buscar y comparar rutas entre dos estaciones, ver las próximas llegadas, consultar estaciones, el mapa y las incidencias. Con cuenta, guardar rutas, estaciones favoritas, líneas frecuentes y su título de transporte. |
| **Analista** | Consultar análisis de la red: accesibilidad por zona, impacto de las incidencias y comparación entre periodos. |
| **Gestor** | Revisar y cerrar las incidencias que declaran los viajeros. |

La idea principal está en el [Product Goal](product_goal): convertir los datos de la red en información útil y decir siempre **de dónde sale cada dato, hasta cuándo vale y si es planificado o en tiempo real**.

## Cómo funciona por dentro (resumido)

- **Backend:** Java 17 con Spring Boot. Carga los horarios una vez al arrancar y ofrece una API REST (se puede probar en `/swagger-ui.html`).
- **Web:** una sola página (`index.html`) que sirve el propio backend en http://localhost:8080/.
- **Horarios:** la app los descarga sola del portal de Renfe al arrancar y cada día a las 04:00, y avisa si van a caducar.
- **Tiempo real:** posiciones, retrasos y avisos del feed GTFS-RT de Renfe, filtrados a Madrid. Si Renfe no responde, se usan los horarios planificados y se avisa.
- **Cuentas:** base de datos H2 local y contraseñas cifradas con BCrypt.
- **Pruebas:** 404 pruebas JUnit que no necesitan Internet.

Cómo instalarla y arrancarla: ver el `README.md` del [repositorio](https://github.com/RENFE-IS-1/RENFE-IS-1).

## Recorrido por la app

### 1. Buscar una ruta

Se eligen origen, destino, día y hora. La app propone varias alternativas con etiquetas (más rápida, menos transbordos...), ordenadas por hora de salida, con la duración, los transbordos, el precio y las incidencias que afectan a cada una.

![Búsqueda de rutas](./captura_rutas.png)

### 2. Próximas llegadas

Para una estación, muestra los próximos trenes con su línea, su destino y si el dato es planificado o de tiempo real.

![Próximas llegadas](./captura_llegadas.png)

### 3. Estaciones

Buscador de estaciones con su ficha: líneas que paran, próximos trenes y opción de guardarla como favorita.

![Detalle de una estación](./captura_estaciones.png)

### 4. Mapa

Mapa de Cercanías con zoom, búsqueda de estaciones, filtros por línea y la posición de los trenes cuando Renfe la publica.

![Mapa de Cercanías](./captura_mapa.png)

### 5. Incidencias

Incidencias por línea: las detectadas por retrasos, los avisos oficiales de Renfe y las que declaran los viajeros, con su nivel de confianza.

![Incidencias](./captura_incidencias.png)

### 6. Análisis (rol analista)

Análisis de accesibilidad por zona, impacto de las incidencias y comparación entre periodos.

![Análisis](./captura_analisis.png)

### 7. Cuenta de usuario

Registro, inicio de sesión y perfil con rutas guardadas, estaciones favoritas, líneas frecuentes y título de transporte.

![Perfil de usuario](./captura_perfil.png)

## Más información

- Lo que pide cada función: [Historias de usuario](historiasdeusuario).
- De dónde salen los datos y su licencia: [Fuentes de datos](fuentes_de_datos).
- Lo que falta o no hace la app: [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro).
