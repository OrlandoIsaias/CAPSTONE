# Incremento base con Kanban · 28-08 al 04-10-2026

El plan de la Fase 1 era Scrum, con 6 sprints y un servicio por sprint. En la práctica, como los servicios dependen unos de otros, construimos primero una versión base de todos a la vez con un tablero **Kanban** (flujo continuo, sin sprints). El 30-09 pasamos el tablero a **Scrum** y el 05-10 partió el Sprint 1. Por qué hicimos el cambio está en el documento K_03.

| Fecha | Hito |
|---|---|
| 28-08 | Se crea el repositorio en GitHub |
| 30-08 | Se registran en GitHub Projects las historias de usuario (#1 a #19) y las tareas técnicas (#20 a #25) |
| 31-08 y 01-09 | Primeros módulos integrados con ramas `feature/*` y Pull Requests #26 a #30 |
| 08-09 al 20-09 | Receso de Fiestas Patrias, sin avance en el repositorio |
| 21-09 | Se retoma el trabajo y se instaura la Daily |
| 30-09 | El tablero pasa de Kanban a Scrum y se definen roles, sprints y eventos |
| 05-10 | Parte el Sprint 1 (ver [01_Sprint_1](../01_Sprint_1/)) |

## Historias construidas sin issue

Durante el período Kanban el producto creció más rápido que el tablero: además de las historias #1 a #16, se construyeron 9 funcionalidades que nunca tuvieron issue. Se registraron el 28-11-2026 a partir de sus commits (detalle en K_04):

| ID | Historia | Commit |
|---|---|---|
| N9 | Como refugio, quiero confirmar que entregué la mascota, para que quede adoptada y empiece su seguimiento | 19ad21d |
| N10 | Como refugio, quiero ver al entrar qué requiere mi atención (entregas por coordinar, mascotas sin fotos o sin solicitudes), para priorizar mi trabajo | 19ad21d y 38dc585 |
| N11 | Como adoptante, quiero guardar mascotas en favoritos, para volver a verlas antes de postular | d1749a9 |
| N12 | Como adoptante, quiero ver el estado de mis postulaciones, para saber si me aprobaron | d1749a9 |
| N13 | Como adoptante o refugio con una postulación aprobada, quiero abrir WhatsApp con un mensaje listo, para coordinar la entrega | d1749a9 y 67ef880 |
| N14 | Como usuario, quiero subir una foto de perfil y ajustar el encuadre de las fotos, para que mi perfil y mis publicaciones se vean bien | 4a3a584 y 00742a1 |
| N15 | Como adoptante, quiero ver todas las fotos de una mascota en un carrusel, para conocerla mejor | 93edc4d |
| N16 | Como adoptante, quiero filtrar por especie, edad, tamaño, sexo, espacio y energía, para encontrar más rápido lo que busco | a8c2141 |
| N17 | Como adoptante, quiero deslizar mis recomendaciones como tarjetas y ver un tutorial, para entender cómo funciona la app | 1f342b4 |

Sus tallas son una estimación retroactiva y no entran en la velocidad, porque no pertenecen a ningún sprint (ver `05_Estimacion_Capacidad_Velocidad`).

El registro de impedimentos del período se quitó del repositorio el 27-11 (commit `da6ac36`). Los problemas principales del período siguen en K_03, sección 5.

## Evidencias de esta carpeta

En Kanban no hay sprints, así que no hay Sprint Planning, Review, Retrospective ni Burndown. La evidencia muestra el tablero, el flujo de trabajo, el cambio de metodología y los problemas del período.

| # | Documento | Qué demuestra | Archivo | Listo |
|---|---|---|---|---|
| K_01 | Tablero de GitHub Projects | Captura del 22-11-2026: las 19 historias y tareas en «Listo» son las del incremento base; columnas Backlog, Por hacer, En progreso y Listo | `K_01_Tablero_GitHub_Projects.png` | ☑ |
| K_02 | Flujo de trabajo | Commits por semana e integrante, y los Pull Requests #26 a #30 | `K_02_Flujo_de_Trabajo.xlsx` | ☑ |
| K_03 | Transición de Kanban a Scrum | Cómo trabajábamos, por qué cambiamos, qué cambió y qué costó el cambio | `K_03_Transicion_Kanban_a_Scrum.docx` | ☑ |
| K_04 | Historias sin issue | Las 9 historias que se construyeron sin issue (N9 a N17), los 6 cambios de reglas que no se anotaron y el trabajo técnico sin ítem, cada uno con su commit | `K_04_Historias_Sin_Issue.xlsx` | ☑ |

Commits del período:

```bash
git log origin/main --no-merges --since="2026-08-28 00:00" --until="2026-10-04 23:59" --format="%ad %an %s" --date=short
```
