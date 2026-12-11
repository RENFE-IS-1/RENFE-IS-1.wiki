# Limitaciones y trabajo futuro

**Autor:** Rodrigo Antequera Díaz
**Fecha:** 11/12/2026

Esta página recoge, de forma honesta, lo que la app **no hace o hace con límites** y lo que haríamos si el proyecto siguiera. El estado de cada historia está en el [Kanban](https://github.com/orgs/RENFE-IS-1/projects/1) y en [Estado de las historias](estado_historias); las decisiones, en [Mejoras y decisiones](mejoras_y_decisiones).

## Índice

- [1. Historias sin empezar](#1-historias-sin-empezar)
- [2. Lo que decidimos no hacer (Won't)](#2-lo-que-decidimos-no-hacer-wont)
- [3. Limitaciones de los datos](#3-limitaciones-de-los-datos)
- [4. Limitaciones técnicas](#4-limitaciones-técnicas)
- [5. Limitaciones del proceso](#5-limitaciones-del-proceso)
- [6. Trabajo futuro](#6-trabajo-futuro)

---

## 1. Historias sin empezar

Se quedan en el Backlog porque **no ha dado tiempo**, no porque no las queramos (decisiones D-02 a D-04 del 06/12/2026):

| Historia | Qué haría |
|---|---|
| US-005 | Añadir líneas y estaciones (gestor). |
| US-006 | Modificar y retirar estaciones y conexiones (gestor). |
| US-007 | Analizar los viajes más buscados (analista). |
| US-009 | Estudiar una parada nueva (analista). |
| US-018 | Recibir un email cuando hay una incidencia en mis líneas. |
| US-028 | Buscar rutas adaptadas a necesidades de accesibilidad. |

---

## 2. Lo que decidimos no hacer (Won't)

| Qué | Por qué |
|---|---|
| Buscar rutas por **dirección** o punto del mapa, no solo por estación (US-001, US-020) | Necesita un servicio externo de mapas (decisión D-06). |
| Pruebas con 5 trayectos reales comprobados a mano con la web de Renfe (US-010, criterio 5) | Decidido el 06/12/2026. La búsqueda de rutas sí tiene pruebas automáticas con datos de prueba. |
| Sacar del código las contraseñas iniciales de gestor y analista (TT-M.3) | La app no se va a publicar, así que queda como limitación conocida (decisión del 07/12/2026). Habría que hacerlo antes de publicarla. |

---

## 3. Limitaciones de los datos

- **Solo Cercanías de Madrid.** Ni Metro, ni EMT, ni otros núcleos de Renfe.
- **Dependemos de Renfe.** Si su portal o su feed en tiempo real fallan o cambian de formato, la app usa los horarios planificados y lo avisa, pero no puede mostrar retrasos ni posiciones.
- **El tiempo real no cubre todo.** Renfe no publica siempre posiciones o retrasos de todas las líneas.
- **No hay fecha oficial de publicación** de los horarios (falta `feed_info.txt`); se muestra hasta cuándo son válidos.
- **El precio es el del billete sencillo por zonas**, calculado con una tabla de tarifas configurada en la app, no con la venta real de Renfe.

---

## 4. Limitaciones técnicas

- **No está desplegada.** Solo funciona en local (`localhost:8080`). Carga unos 270 MB de horarios en memoria, así que un servidor gratuito podría no bastar (riesgo R14).
- **Base de datos local (H2).** Válida para clase, no para muchos usuarios a la vez.
- **Seguridad básica.** El inicio de sesión funciona y las contraseñas van cifradas, pero no ha tenido una revisión de seguridad completa.
- **Sin pruebas de extremo a extremo.** Las 404 pruebas cubren el backend; la web se ha comprobado a mano.
- **Una cosa por comprobar en la app:** la tarea T-032.3.
- **Material de terceros:** las fotos de la portada tienen derechos de sus autores y habría que cambiarlas si la app se publica fuera de la asignatura.

---

## 5. Limitaciones del proceso

- **No se registraron horas.** El esfuerzo se estima a partir de los commits, no se ha medido.
- **Sin ramas ni pull requests.** La revisión entre miembros no queda escrita en GitHub (ver [Uso de GitHub](uso_de_github)).
- **El Kanban y el código no siempre coincidieron**, sobre todo a principios del Sprint 6.
- **Comunicación, trabajo de última hora y reparto de tareas** fallaron al principio. Han mejorado mucho (ver [Equipo y funcionamiento Scrum](equipo_y_scrum#5-lo-que-teníamos-que-mejorar-y-cuánto-hemos-mejorado)), pero siguen siendo lo primero que vigilaríamos en un proyecto nuevo.
- **Riesgos que siguen altos** al cierre: reparto desigual del trabajo (R03), integración conflictiva (R04), alcance infraestimado (R07), poca disponibilidad a la vez por otras asignaturas (R08) y problemas de entorno (R10). Ver [Gestión de riesgos](gestion_de_riesgos).

---

## 6. Trabajo futuro

Si el proyecto siguiera, este sería el orden que proponemos:

1. **Terminar las historias sin empezar**, empezando por US-018 (avisos por email) y US-028 (rutas accesibles), que son las que más ayudan al viajero.
2. **Seguridad:** sacar las contraseñas iniciales del código (TT-M.3), una pantalla para gestionar cuentas de gestor y analista (propuesta US-035) y una revisión de seguridad.
3. **Más análisis:** ver qué cambia en los horarios nuevos (propuesta US-036) y la puntualidad de cada línea por franja horaria (propuesta US-037, con TEC-001).
4. **Más datos:** direcciones con un servicio de mapas, y Metro y EMT si hay datos abiertos adecuados.
5. **Desplegar la app** en un servidor, con una base de datos real en lugar de H2.
6. **Mejorar el proceso:** ramas y pull requests, pruebas automáticas en cada `push` con GitHub Actions, y apuntar las horas de cada historia.

Las propuestas US-035, US-036 y US-037 están descritas en [Mejoras y decisiones](mejoras_y_decisiones#3-historias-nuevas-propuestas).
