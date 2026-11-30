# Sprint Retrospective — Sprint 5

**Período planificado:** 17/11/2026–01/12/2026  
**Fecha de esta retrospectiva:** 30/11/2026  
**Base:** historial visible del código y la wiki hasta el 30/11/2026, incluido el último trabajo de incidencias, actualización de GTFS y revisión del registro de riesgos.

## Resumen

El sprint consiguió avances concretos en incidencias: el backend las detecta y registra, la aplicación las presenta y permite declaraciones de viajeros. También se implementaron dos análisis para el rol ANALISTA y se automatizó la actualización de horarios. La revisión de los últimos cambios encontró y corrigió problemas reales de integración: el feed nacional mezclaba trenes de otros núcleos con Madrid, la interfaz podía quedarse esperando datos hasta media hora y un selector ofrecía una línea que no existía en el GTFS.

El resultado global es **parcialmente satisfactorio**. Hay mejoras útiles y varias respaldadas por pruebas, pero siguen fuera de la entrega la suscripción personalizada a líneas y el flujo completo de consulta de US-031; los análisis nuevos se ofrecen como API, sin interfaz acreditada. El planning conserva un corte recomendado, no una selección final de historias. La retrospectiva evalúa por ello el producto y el proceso observables, sin presentar ese corte recomendado como compromiso acordado.

## Qué ha funcionado bien

- La detección de incidencias pasó de retrasos a incluir avisos oficiales, deduplicación y cierre de incidencias que dejan de estar activas.
- Se incorporó una pantalla de incidencias conectada a la API. Informa de origen, línea, estado y marcas de tiempo; muestra estados vacíos y errores; permite declaraciones con sesión de viajero y cierre de declaraciones por gestor.
- Se añadieron los servicios de accesibilidad por zona y de impacto de incidencias, con control de acceso y pruebas con H2. Los mensajes de los commits informan 214/214 y 193/193 pruebas, respectivamente.
- La ejecución de `mvnw.cmd test -q` en un worktree limpio del último `origin/main` (commit 7fec70a, 30/11) terminó con 260 pruebas, 0 fallos, 0 errores y 0 omitidas. El commit de US-033 informaba 258 pruebas al integrarse; el recuento 260 corresponde a la suite completa en el estado posterior.
- La revisión de los datos nacionales de Renfe corrigió la asignación de incidencias y trenes de mapa a Madrid; se compartió la regla de filtrado y se añadieron pruebas que evitan mezclar líneas homónimas de otros núcleos.
- La interfaz ahora se recupera sin intervención manual cuando arranca sin horarios. También se corrigió el selector C8 para impedir una consulta inválida.
- Se realizaron dos revisiones cruzadas con otros equipos y se publicaron sus actas: Planificador de Estudios (Íñigo y Diego, 31 observaciones y pruebas del sistema revisado) y SombrApp (Pedro y Rodrigo, aplicación probada y suite backend 45/45 según el informe). Quedaron recomendaciones concretas de documentación, planificación y calidad para ambos proyectos.
- El registro de riesgos sí tuvo una actualización formal: versión 1.2 del 30/11, que rebaja R01, cierra R09 y eleva R10 a alto con evidencia y plan de respuesta.

## Qué conviene mejorar

- **Definir y registrar el alcance:** el planning propone historias, pero no conserva el corte final del Kanban. Esto impide comparar con precisión lo comprometido y lo terminado, aunque no impide evaluar los cambios que sí están en Git.
- **Cerrar historias de extremo a extremo:** US-031 ya tiene backend y panel, pero la selección de líneas del usuario depende de US-016, que no está implementada; tampoco aparece la navegación desde un aviso hasta una alternativa de ruta. Los análisis US-008 y US-030 tienen API y pruebas, pero no una interfaz de analista demostrada.
- **Usar una fuente única para el dominio de líneas:** las líneas homónimas de distintas regiones y la opción C8 mostraron el riesgo de mantener identificadores de red en listas o servicios separados. El código ya corrige estos casos; el aprendizaje es derivar y validar las opciones desde los datos vigentes.
- **Probar el arranque en frío y los datos ausentes:** el intervalo de 30 minutos dejó la interfaz aparentemente vacía y generó respuestas 404 antes de que terminara la carga. El refresco de 10 segundos y la recarga automática resuelven ese caso en el código integrado; debe permanecer como caso de regresión.
- **Aislar dependencias de entorno y datos:** el R10 actualizado recoge problemas reproducibles de copias locales antiguas, horarios eliminados al sincronizar y configuración de errores incompatible con Spring Boot 4. La automatización de GTFS mitiga parte del riesgo de datos, no los problemas de configuración de cada entorno.

## Calidad, revisión y retrabajo observados

Hubo retrabajo correctivo acotado y respaldado por commits, no evidencia de que se reescribiera una funcionalidad completa por otra persona. Íñigo corrigió la clasificación geográfica de incidencias y trenes, con pruebas de regresión; Pit resolvió el arranque sin datos y la frecuencia de refresco; después Íñigo retiró la opción C8 inválida del panel. Son defectos reales encontrados durante la integración, corregidos antes de cerrar esta documentación. La revisión de Íñigo a US-017 también añadió casos límite.

Los commits de las nuevas historias incluyen pruebas, y los cambios de GTFS y análisis informan resultados de suite. La existencia de pruebas no sustituye a verificar la experiencia completa: en particular, no hay evidencia registrada de una prueba de aceptación manual de US-031 ni de una interfaz para los informes de US-008/US-030. No se convierte esa ausencia de evidencia en una afirmación de que la aplicación haya fallado.

## Revisión de acuerdos y prácticas

- **Pruebas junto a las funcionalidades:** hay pruebas de servicios, controladores e integración para incidencias, filtros geográficos, análisis y carga de datos; esto mejora la trazabilidad frente a cambios sin pruebas.
- **Revisión humana y casos límite:** la corrección del feed nacional y la revisión de US-017 muestran valor en revisar supuestos sobre origen, región y formato de datos, no solo el camino normal.
- **Seguimiento de riesgos:** el RSGR se actualizó a versión 1.2 con decisiones concretas y planes asociados. La evidencia más importante es que se cerró el riesgo operativo de Git LFS, se redujo el de caducidad automática y se elevó el riesgo de entorno al aparecer fallos reales.
- **Documentación y estado:** se publicaron checklist, evidencias de pruebas, estado de historias y enlaces de navegación. La evaluación de Sprint 5 distingue los endpoints realmente incorporados de las historias todavía parciales.
- **Coordinación entre grupos:** hay dos revisiones cruzadas fechadas el 30/11. Íñigo y Diego revisaron el Planificador de Estudios; su acta contrasta navegador y backend y registra 31 observaciones y 203 pruebas reportadas como correctas. Pedro y Rodrigo revisaron SombrApp y documentaron 45/45 pruebas, fortalezas y recomendaciones. La primera acta conserva el estado de borrador y no se presenta como decisión final de aceptación; ambas son trabajo de revisión realizado por nuestro equipo, no feedback externo recibido sobre RENFE.

## Aprendizajes aplicables al siguiente ciclo

1. Registrar el corte y los cambios de alcance en el tablero en el momento en que se acuerdan, para que la review mida compromisos reales además de producto entregado.
2. Considerar terminada una historia de interfaz solo cuando estén conectados API, estados de carga/vacío/error y criterios de aceptación; para capacidades de backend, documentar explícitamente que la entrega es de API.
3. Mantener pruebas con datos de varios núcleos, fechas caducadas, primera carga sin datos y opciones que no existan en GTFS.
4. Tratar la suscripción a líneas como dependencia explícita de la notificación personalizada, en vez de presentar el filtro manual como sustituto.
5. Mantener RSGR y estado de historias sincronizados con los cambios integrados, registrando las mitigaciones y los riesgos que siguen activos.

## Conclusión

La mejora principal del sprint fue llevar las incidencias desde la detección hasta una primera experiencia visible para el usuario, acompañada por correcciones de integración que reducen falsos positivos y errores de uso. La automatización de GTFS y los servicios analíticos elevan la base técnica y tienen pruebas registradas. El resultado queda evaluado como **parcialmente satisfactorio**, con limitaciones identificadas y explicadas: personalización todavía no implementada, análisis sin interfaz acreditada y seguimiento del alcance insuficientemente registrado en el tablero.
