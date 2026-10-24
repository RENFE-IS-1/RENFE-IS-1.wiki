# Sprint Planning 3

**Objetivo:** dar prioridad al frontend, ampliar el backend y corregir la organización del proyecto, las pruebas y la documentación.

**Duración propuesta:** 10 días laborables  
**Equipo:** 5 personas  
**Documento local:** este planning se revisa antes de copiar nada a la wiki.

---

## 1. Historias seleccionadas

Las prioridades, tamaños y tiempos deben aparecer en `historiasdeusuario.md`, no desarrollarse en este documento.

### Historias existentes del producto

- **US-001:** búsqueda de una ruta entre origen y destino.
- **US-002:** comparación de rutas alternativas.
- **US-004:** consulta de próximas llegadas.
- **US-010:** cálculo de rutas según horarios.
- **US-011:** planificación de un viaje a una hora determinada.

### Nuevas historias de usuario del frontend

Estas historias deben añadirse a `historiasdeusuario.md` y recibir allí prioridad, tamaño y tiempo:

- **HU-FE-001:** como viajero, quiero introducir origen y destino en el frontend y ver el resultado de la ruta de forma clara.
- **HU-FE-002:** como viajero, quiero comparar rutas desde el frontend por tiempo, precio o transbordos.
- **HU-FE-003:** como viajero, quiero consultar las próximas llegadas de una estación desde el frontend y filtrar por línea.
- **HU-FE-004:** como viajero, quiero indicar una fecha y hora para planificar cuándo salir o llegar.

### Compromiso del sprint

Se trabajará en las historias existentes y frontend que permitan completar estos flujos:

1. Buscar una ruta.
2. Comparar alternativas.
3. Consultar próximas llegadas.
4. Planificar por fecha y hora.
5. Probar y corregir los errores de esos flujos.

No se comprometen en este sprint las funcionalidades de cuentas, favoritos, tiempo real, incidencias, análisis avanzado ni integración completa con nuevas fuentes externas.

---

## 2. Reparto del trabajo

El reparto combina código, pruebas y documentación. Nadie queda asignado únicamente a documentos.

| Persona | Trabajo principal | Trabajo compartido |
|---|---|---|
| **Persona 1** | HU-FE-001 y conexión del formulario con `/api/rutas` | Pruebas del flujo de búsqueda y documentación de su contrato |
| **Persona 2** | US-010: horarios, calendarios y transbordos | Pruebas unitarias del cálculo de rutas |
| **Persona 3** | HU-FE-002 y US-002: comparación visual de rutas | Pruebas de caja negra de rutas y revisión de usabilidad |
| **Persona 4** | HU-FE-003, US-004 y errores de la API | Pruebas de llegadas y corrección de respuestas HTTP |
| **Persona 5** | HU-FE-004, US-011 e integración frontend-backend | Regresión, organización local y apoyo a la presentación |

### Reglas del reparto

- Cada persona debe tener al menos una tarea de código y una tarea de pruebas.
- Cada persona documenta su propio trabajo.
- Las tareas se pueden dividir o intercambiar en la reunión de planning.
- Si una persona termina antes, ayuda con pruebas o integración, no empieza una historia nueva sin acordarlo.
- Se hará una integración conjunta a mitad del sprint.

---

## 3. Tareas obligatorias del sprint

### Historias y backlog

- [ ] Añadir las nuevas historias frontend a `historiasdeusuario.md`.
- [ ] Poner en `historiasdeusuario.md` prioridad, tamaño y tiempo estimado de todas las historias.
- [ ] Dejar claro en ese documento qué historias están propuestas, en progreso o terminadas.
- [ ] Mantener actualizado el **product backlog**.
- [ ] Mantener actualizado este **sprint backlog**.
- [ ] Indicar expresamente en la sprint review qué historias se han hecho y cuáles no.

### Desarrollo y pruebas

- [ ] Priorizar el frontend de búsqueda, comparación, llegadas y planificación por hora.
- [ ] Ampliar el backend necesario para soportar esos flujos.
- [ ] Corregir errores encontrados durante la integración.
- [ ] Hacer pruebas unitarias como mínimo.
- [ ] Hacer pruebas de caja negra de los endpoints principales si el tiempo lo permite.
- [ ] Hacer pruebas de caja blanca de las ramas críticas si el tiempo lo permite.

### Documentación y gestión

- [ ] Redactar correctamente este sprint planning antes de comenzar.
- [ ] Preparar la sprint review como texto, no solo como exposición oral.
- [ ] Preparar la presentación de revisión y organizar quién explica cada parte.
- [ ] Crear o actualizar una gestión de riesgos breve y útil.
- [ ] Organizar los archivos en local sin borrar información.
- [ ] Mantener una copia local antes de modificar la wiki.
- [ ] No borrar páginas de la wiki para reorganizarlas.
- [ ] Apuntar en la sprint review las pruebas, decisiones, problemas y trabajo pendiente.
- [ ] Dejar preparada la retrospective con hechos concretos del sprint.

---

## 4. Gestión de riesgos mínima

| Riesgo | Medida |
|---|---|
| Se intenta hacer demasiado | Mantener solo las historias seleccionadas y registrar lo que quede fuera |
| Frontend y backend se desincronizan | Acordar los endpoints antes de integrar y probarlos conjuntamente |
| Se dejan pruebas o documentación para el final | Incluirlas dentro de cada tarea, no como tarea aislada del último día |
| Se borra información al ordenar archivos o wiki | Trabajar primero en local y conservar copias antes de publicar |
| Una persona queda bloqueada | Revisar bloqueos a mitad del sprint y reasignar apoyo |
| La presentación no refleja el trabajo real | Prepararla con evidencias y separar terminado, parcial y pendiente |

---

## 5. Entregables del sprint

Al finalizar deben existir:

1. Historias frontend añadidas y estimadas en `historiasdeusuario.md`.
2. Product backlog y sprint backlog actualizados.
3. Frontend conectado con los flujos seleccionados.
4. Backend ampliado y corregido donde sea necesario.
5. Pruebas unitarias y, si es posible, de caja negra y caja blanca.
6. Sprint review redactada como texto.
7. Presentación de revisión organizada.
8. Gestión de riesgos actualizada.
9. Archivos locales ordenados sin borrar información.
10. Copia local de la documentación antes de actualizar la wiki.

**Criterio principal:** no se considera terminada una historia solo porque exista código. Debe estar probada, documentada y marcada claramente en la sprint review.
