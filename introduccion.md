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

- **Backend:** Java 17 con Spring Boot. Carga los horarios una vez al arrancar y ofrece una API REST.
- **Web:** una sola página (`index.html`) que sirve el propio backend en http://localhost:8080/.
- **Horarios:** la app los descarga sola del portal de Renfe al arrancar y cada día a las 04:00, y avisa si van a caducar.
- **Tiempo real:** posiciones, retrasos y avisos del feed GTFS-RT de Renfe, filtrados a Madrid. Si Renfe no responde, se usan los horarios planificados y se avisa.
- **Cuentas:** base de datos H2 local y contraseñas cifradas con BCrypt. Hay tres roles: viajero, analista y gestor.
- **Pruebas:** 404 pruebas JUnit que no necesitan Internet.

Toda la API se puede ver y probar en Swagger UI (http://localhost:8080/swagger-ui.html):

![Swagger UI con los endpoints de la API](./capturas/captura_swagger.png)

Para programar usamos **Eclipse** con el proyecto Maven `files/backendAPI`. Desde ahí se arranca la app y se pasan las pruebas:

![El proyecto en Eclipse con la app arrancada](./capturas/eclipse.png)

Cómo instalarla y arrancarla: ver el `README.md` del [repositorio](https://github.com/RENFE-IS-1/RENFE-IS-1).

## Recorrido por la app

*Capturas tomadas el 11/12/2026 con la app en local y datos reales de Renfe.*

### 1. Buscar una ruta

Se eligen origen, destino, día, hora y qué priorizar (tiempo, precio o cambios). Cada alternativa muestra salida y llegada, duración, precio del billete sencillo, transbordos, si el dato es de tiempo real, si tu título de transporte cubre el viaje y las incidencias activas en sus líneas. La mejor se marca como «Opción recomendada» y se puede guardar.

![Búsqueda de rutas de Chamartín a Alcalá de Henares](./capturas/captura_rutas.png)

### 2. Próximas llegadas

Para una estación, muestra sus líneas, las incidencias activas y los próximos trenes agrupados por línea, con la hora prevista tachada y la hora real con el retraso cuando Renfe lo publica. Desde aquí se puede guardar la estación como favorita, verla en el mapa o buscar una ruta desde o hasta ella.

![Llegadas a Madrid-Atocha con retrasos en tiempo real](./capturas/captura_llegadas.png)

### 3. Estaciones

Directorio de todas las estaciones con buscador por nombre o código, coordenadas y acceso a su detalle y llegadas.

![Directorio de estaciones](./capturas/captura_estaciones.png)

### 4. Mapa

Plano esquemático de Cercanías con zoom, búsqueda de estaciones y filtro por líneas. Al pulsar una línea se ve su recorrido completo.

![Plano general de Cercanías](./capturas/captura_mapa.png)

Con la capa «Trenes en vivo» se ven los trenes que Renfe está publicando en ese momento. Al pulsar uno se ve su línea, su próxima parada y su retraso.

![Mapa con un tren en tiempo real y su retraso](./capturas/captura_mapa_tren.png)

### 5. Incidencias

Incidencias de toda la red o de una línea: las detectadas por la app cuando varios trenes acumulan retraso, los avisos oficiales de Renfe y las que declaran los viajeros, cuyo nivel de confianza sube cuantos más viajeros declaran lo mismo. El gestor puede cerrar las declaraciones.

![Lista de incidencias activas](./capturas/captura_incidencias.png)

### 6. Análisis (rol analista)

Tres herramientas: impacto de las incidencias, zonas mal comunicadas y comparación entre periodos. Cada análisis explica qué mide, qué supuestos usa y sus limitaciones.

![Análisis de zonas mal comunicadas](./capturas/captura_analisis.png)

### 7. Cuenta de usuario

Cualquiera puede crear una cuenta de viajero. Las consultas de rutas, llegadas, estaciones, mapa e incidencias funcionan sin iniciar sesión.

![Formulario de registro](./capturas/captura_registro.png)

Con sesión iniciada, el perfil guarda estaciones favoritas, rutas habituales, líneas frecuentes (para ver solo sus incidencias y, si das tu consentimiento, recibir avisos) y la tarjeta y el título de transporte, que la búsqueda de rutas usa para avisar si el viaje está cubierto.

![Perfil con líneas frecuentes y título de transporte](./capturas/captura_perfil.png)

## Más información

- Lo que pide cada función: [Historias de usuario](historias_de_usuario).
- De dónde salen los datos y su licencia: [Fuentes de datos](fuentes_de_datos).
- Lo que falta o no hace la app: [Limitaciones y trabajo futuro](limitaciones_y_trabajo_futuro).
