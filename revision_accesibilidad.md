# Revisión de accesibilidad (US-026)

**Fecha:** 07/12/2026 · **Objetivo:** norma WCAG 2.1, nivel AA.

**Resultado:** axe no encuentra ningún fallo en las seis pestañas, así que no queda ningún fallo grave pendiente de los que detecta la herramienta.

## Cómo se ha hecho

- Programa axe-core 4.10.2, con las reglas de los niveles A y AA, en las seis pestañas, la ventana de cuenta, el perfil, el recorrido de una línea y el detalle de una incidencia.
- Teclado: recorrido con Tab por las seis pestañas y la ventana de cuenta. Shift+Tab, Enter y Esc, probados en la ventana de una incidencia (Shift+Tab y Esc), la de cuenta (Esc) y el mapa (Enter).
- Nombres para el lector de pantalla: se leyó el árbol de accesibilidad de Chrome, que es la información que el navegador entrega a los lectores de pantalla.
- Pantalla táctil: toques y arrastres en un móvil de 360 × 740 px emulado con Chrome.
- Anchos de 360, 768 y 1280 px.
- Conexión «3G lenta»: Chrome 158 con la red limitada con los valores del perfil «Slow 3G» de DevTools (400 kbit/s y 2 segundos de espera por petición).

Para medir el contraste se sustituyeron los fondos degradados por un color liso parecido, porque el programa no sabe medir sobre degradados.

## Resultado por criterio

| Criterio | Resultado |
|---|---|
| 1. Sin desplazarse a los lados a 360, 768 y 1280 px | Cumple: la página no se desborda en ninguna pestaña. A 360 px, las tablas del analista se desplazan dentro de su recuadro. |
| 2. Uso solo con teclado | Cumple: Tab llega a todos los controles visibles, en el orden de la pantalla, y no se sale de las ventanas abiertas. El logotipo solo se pulsa con el ratón, pero hace lo mismo que el botón «Comparar Rutas». |
| 3. Nombres para el lector de pantalla | Cumple: ningún campo, botón ni enlace sin nombre en el árbol de accesibilidad de las seis pestañas y de la ventana de cuenta. |
| 4. WCAG 2.1 AA | Sin fallos de axe pendientes. |
| 5. Texto además de color | Cumple: líneas, incidencias, errores y avisos llevan texto. |
| 6. Lista como alternativa al mapa | Cumple: pestaña «Estaciones». |
| 7. Búsqueda en menos de 10 s con «3G lenta» | Cumple: entre 2,1 y 4,5 s en tres búsquedas (ver la tabla siguiente). |

### Búsqueda de rutas con «3G lenta» (T-026.8)

Tiempo desde que se pulsa buscar hasta que se ven las rutas:

| Búsqueda | Tiempo | Respuesta del servidor |
|---|---:|---:|
| Atocha → Alcalá de Henares | 2,1 s | 1,2 KB |
| Móstoles → Aranjuez | 4,5 s | 1,3 KB |
| Parla → Cercedilla | 2,1 s | 1,5 KB |

La primera carga completa de la web, sin nada guardado en el navegador, tarda unos 16 s con esta conexión. El criterio 7 solo mide la búsqueda.

### Pantalla táctil (T-026.8)

En el móvil emulado funciona con el dedo: elegir origen y destino en las sugerencias, buscar, abrir un tramo, cambiar de pestaña, acercar y arrastrar el mapa y abrir la ficha de una estación.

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

## Comprobación final

- Repetida el 07/12/2026 sobre el commit `7096115` de `main`: axe sin fallos y 404 de 404 pruebas automáticas correctas.
- Un miembro del equipo revisó la historia el 07/12/2026 y señaló lo que faltaba en los criterios 4 y 7. Las dos cosas están en esta página.

## Límites de la revisión

No se ha escuchado la web con un lector de pantalla (NVDA o Narrador) ni se ha usado un móvil físico. Esas dos partes se comprobaron con el árbol de accesibilidad y con la emulación de Chrome.
