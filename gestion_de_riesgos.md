<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)</h1>
<p><strong>Proyecto:</strong> RENFE-IS-1, plataforma de movilidad de Cercanías Madrid
<strong>Autor:</strong> Íñigo Cueto Hernández
<strong>Versión:</strong> 1.1 (02/11/2026, final del sprint 3)</p>
<p><strong>Cambios respecto a la 1.0:</strong> R06 baja de H a M tras añadirse pruebas JUnit (31/10–01/11), y la planificación temporal pasa al sprint 4 porque el sprint 3 termina el 03/11.</p>
<hr>
<h2>1. Introducción</h2>
<p>Este documento recoge la gestión de riesgos del proyecto siguiendo la <strong>estrategia proactiva</strong> y el proceso de <strong>Boehm</strong> visto en clase:</p>
<ul>
<li><strong>Valoración del riesgo:</strong> identificación, análisis y priorización (apartado 2).</li>
<li><strong>Control del riesgo:</strong> planificación, resolución y monitorización (apartados 3 y 4).</li>
</ul>
<h3>1.1 Identificación</h3>
<p>Los riesgos se han identificado con dos técnicas:</p>
<ol>
<li><strong>Lista de comprobación:</strong> el <em>Top 10</em> de Boehm y los tipos de riesgo del tema (proyecto, técnicos y de negocio).</li>
<li><strong>Análisis de lo ocurrido</strong> en los sprints 1 y 2 y en lo que va del 3: historial de commits, retrospectivas y wiki. Varios riesgos de este plan ya se han hecho reales al menos una vez; se indica en la columna <em>Evidencia</em>.</li>
</ol>
<h3>1.2 Escalas utilizadas</h3>
<p>Se usa la tabla <strong>SQAS-SEI</strong>. Sus escalas originales están pensadas para proyectos de años (frecuencia anual, retrasos de meses), así que se han <strong>adaptado a la duración de este proyecto</strong>, de unos cuatro meses en sprints de dos semanas.</p>
<p><strong>Probabilidad</strong></p>

Nivel | Significado en este proyecto | Valor
-- | -- | --
Frecuente | Ya ha ocurrido varias veces u ocurrirá en casi todos los sprints | 5
Probable | Se espera que ocurra al menos una vez antes del final | 4
Ocasional | Puede ocurrir alguna vez | 3
Remota | Poco probable, aunque concebible | 2
Improbable | Probabilidad prácticamente nula | 1


<hr>
<h2>5. Resumen</h2>
<ul>
<li>Se han identificado <strong>17 riesgos</strong>: 2 intolerables, 6 altos, 7 medios y 2 bajos.</li>
<li>Los más graves son la <strong>caducidad de los horarios</strong> (R01) y la <strong>dependencia de una fuente en tiempo real</strong> que todavía no se ha probado (R02). De ellas dependen la demo de cada review y la parte de tiempo real del proyecto.</li>
<li>Les siguen tres riesgos de <strong>organización del equipo</strong>, que ya se han hecho reales: reparto desigual (R03), integración conflictiva (R04) y código duplicado (R05).</li>
<li>Las medidas con más efecto y menos coste son:
<ul>
<li>revisar la validez de los datos cada semana;</li>
<li>hacer pronto el prototipo de tiempo real;</li>
<li>hacer <code>pull</code> antes de cada <code>push</code>, con commits pequeños y revisados por otra persona;</li>
<li>dejar una sola copia del código.</li>
</ul>
</li>
<li>La monitorización ya ha tenido efecto: con las pruebas JUnit añadidas el 31/10, R06 ha bajado de H a M.</li>
<li>El plan es un documento vivo: se revisa en cada reunión semanal y se actualiza en cada review y retrospectiva.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>