# Revisión de accesibilidad (US-026)

**Fecha:** 07/12/2026 · **Objetivo:** norma WCAG 2.1, nivel AA.

## Cómo se ha hecho

- Programa axe-core 4.10.2, con las reglas de los niveles A y AA, en las seis pestañas, la ventana de cuenta, el perfil, el recorrido de una línea y el detalle de una incidencia.
- Teclado: Tab, Shift+Tab, Enter y Esc en el menú, el formulario de rutas, la ventana de una incidencia y el mapa.
- Anchos de 360, 768 y 1280 px.
- Conexión «3G lenta» imitada con un proxy: 400 kbit/s y 2 segundos de espera por petición.

Para medir el contraste se sustituyeron los fondos degradados por un color liso parecido, porque el programa no sabe medir sobre degradados.

## Resultado por criterio

| Criterio | Resultado |
|---|---|
| 1. Sin desplazarse a los lados a 360, 768 y 1280 px | Cumple: la página no se desborda en ninguna pestaña. A 360 px, las tablas del analista se desplazan dentro de su recuadro. |
| 2. Uso solo con teclado | Cumple en lo probado. |
| 3. Nombres para el lector de pantalla | axe no encuentra campos ni botones sin nombre. Falta probar con un lector de pantalla real. |
| 4. WCAG 2.1 AA | Sin fallos de axe pendientes. |
| 5. Texto además de color | Cumple: líneas, incidencias, errores y avisos llevan texto. |
| 6. Lista como alternativa al mapa | Cumple: pestaña «Estaciones». |
| 7. Búsqueda en menos de 10 s con «3G lenta» | Cumple: entre 2,2 y 2,4 s en tres búsquedas. |

## Fallos encontrados y corregidos

| Fallo | Corrección |
|---|---|
| Texto blanco sobre los colores claros de las líneas (C1, C2, C5, C8, C10 y CIVIS), con contraste desde 1,7:1 | El texto es negro o blanco según el color de la línea, siempre con 4,5:1 o más |
| Textos grises y verdes con menos de 4,5:1 y letras de las zonas del mapa muy claras | Tonos más oscuros |
| En la cabecera roja casi no se veía qué botón tenía el foco | Borde blanco |
| En la ventana de una incidencia, Tab se salía a la página de detrás | El foco se queda dentro hasta cerrarla |
| Al actualizarse el mapa se perdía el tren seleccionado con el teclado | Se vuelve a seleccionar el mismo tren |
| Los botones «Trenes en vivo» y «Destacar retrasos» no decían si estaban activados | Ahora lo indican al lector de pantalla |
| En el móvil, las tablas del analista no se podían desplazar con el teclado | Ahora se puede |

También se añadió el enlace «Saltar al contenido» y la compresión de las respuestas: la página ocupa 70 KB al descargarse en lugar de 338 KB.

## Pendiente

- Probar con un lector de pantalla (NVDA o el Narrador de Windows).
- Probar en un móvil con pantalla táctil.
