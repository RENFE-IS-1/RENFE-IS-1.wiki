# Diario de trabajo del proyecto

## Criterio del diario

Este diario resume los cambios relevantes identificados en los commits visibles del proyecto. Se han consultado:

- El repositorio anterior `pedrovipo2007-design/proyectoIS1`, desde el 29/09/2026.
- El repositorio actual `RENFE-IS-1/RENFE-IS-1`, desde el 06/10/2026.
- La wiki del proyecto, desde el 24/10/2026.

Las asociaciones entre commits e historias de usuario son orientativas cuando el mensaje del commit no menciona una HU de forma explícita. Se agrupan cambios relacionados del mismo día y se omiten correcciones triviales, pruebas temporales y modificaciones puramente mecánicas.

---

## 29/09/2026

- **Pedro:** Creó la base del repositorio, el README y el primer documento de historias de usuario.
- **Pit:** Revisó y reorganizó el contenido inicial de las historias de usuario.
- **Íñigo:** Amplió el documento de historias de usuario hasta la versión 0.2.

## 30/09/2026

- **Diego:** Incorporó los primeros datos GTFS de Cercanías y preparó un script inicial para consultar o probar esos datos.

## 01/10/2026

- **Diego:** Preparó la primera subida completa del proyecto con los datos GTFS, la estructura inicial y el script de prueba.

## 02/10/2026

- **Íñigo:** Actualizó el README y preparó materiales para la primera presentación.
- **Sergio:** Reorganizó el proyecto en carpetas y trasladó la documentación a una estructura con memoria y planificación del Sprint 1.

## 04/10/2026

- **Sergio:** Integró datos de horarios de Cercanías, añadió una nota de trabajo sobre esos datos y ajustó el gitignore.

## 06/10/2026

- **Sergio:** Trasladó el proyecto al repositorio actual y creó la base Java para cargar datos GTFS y modelar estaciones, líneas, viajes, horarios y transbordos. Trabajo técnico relacionado con la integración de datos y la planificación de rutas.
- **Íñigo:** Integró los calendarios de servicio y desarrolló la consulta de próximas llegadas de estaciones, incluyendo líneas, sentidos, ausencia de datos y pruebas iniciales. **US-004.**
- **Diego:** Preparó la primera estructura interna para calcular rutas, tramos y comparaciones. Trabajo relacionado con **US-001** y **US-002**.

## 07/10/2026

- **Sergio:** Mejoró la búsqueda de rutas para priorizar resultados y soportar varios transbordos. **US-001 y US-002.**
- **Íñigo:** Añadió alternativas de ruta con duraciones reales. **US-002.**

## 09/10/2026

- **Sergio:** Añadió la selección de hora y el cálculo del primer tren real disponible. **US-011.**
- **Íñigo:** Incorporó la comparación de rutas con trenes reales a partir de la hora indicada. **US-002 y US-011.**

## 18/10/2026

- **Rodrigo:** Reorganizó la estructura del repositorio y separó los archivos Java y los datos para facilitar el mantenimiento.
- **Rodrigo:** Ajustó el gitignore y corrigió la organización de archivos generados o propios del entorno de desarrollo.
- **Pit:** Preparó el uso de Git LFS y documentó la descarga automática de datos y horarios.
- **Pit:** Retiró del repositorio de código la documentación que ya se estaba trasladando a la wiki.

## 22/10/2026

- **Íñigo:** Implementó el backend Spring Boot con API REST, Swagger UI, carga de datos, consultas de estaciones, llegadas y rutas. Trabajo relacionado con **EP-02**, **EP-03** y **EP-01**.
- **Diego:** Añadió una primera versión rudimentaria de la web para el usuario. Trabajo inicial relacionado con la futura **EP-10** de frontend.

## 23/10/2026

- **Diego:** Continuó el prototipo web del cliente y añadió la primera integración visible de la interfaz. Trabajo relacionado con la futura **EP-10** de frontend.

## 24/10/2026

- **Rodrigo:** Organizó la documentación de la wiki, incorporando la memoria, los documentos de sprint, presentaciones y el documento de historias de usuario.
- **Sergio:** Revisó y reorganizó la documentación del Sprint 3.
- **Sergio:** Añadió la **EP-10** de frontend con las historias **US-019 a US-026**.
- **Sergio:** Añadió la prioridad `P0-P3` y el tamaño relativo a las historias **US-001 a US-026**.

## 24/10/2026

- **Sergio:** Comenzo la US-23, incorporando un mapa interactivo provisional (desactualizado).

## 31/10/2026

- **Pedro:** Implementación de los tests sobre funciones básicas.
## 01/11/2026

- **Pedro:** Añadió pruebas del cargador GTFS y del buscador de rutas.
- **Pedro:** Hizo más robusto el cargador GTFS: lectura en UTF-8, campos entre comillas y columnas localizadas por la cabecera. **US-003**.

## 02/11/2026

- **Íñigo:** Redactó el plan de gestión de riesgos del proyecto y lo enlazó desde el menú y la portada de la wiki.
---

## Observaciones

- Las fechas corresponden a la fecha de los commits visibles, no necesariamente al momento exacto en que se hizo cada push.
- Un commit puede representar varios cambios realizados durante el mismo periodo de trabajo.
- Las HUs indicadas expresamente en los mensajes de commit se han asociado directamente. En los demás casos se ha usado una asociación orientativa basada en los archivos modificados y el contenido del commit.
