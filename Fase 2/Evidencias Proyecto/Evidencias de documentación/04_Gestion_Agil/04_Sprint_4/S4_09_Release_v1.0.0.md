# Release v1.0.0 · Sprint 4

| | |
|---|---|
| **Versión** | v1.0.0 (entrega final) |
| **Sprint** | Sprint 4 (16-11-2026 al 27-11-2026) |
| **Fecha del release** | 27-11-2026, al cierre del sprint |
| **Commit de la versión** | `13a2ba5`: último commit del sprint en `main` (27-11-2026) |
| **App publicada** | https://frontend-zavd.onrender.com |
| **API Gateway** | https://housefound-gateway.onrender.com |
| **Infraestructura** | Render (6 Web Services con Docker y un Static Site, región Virginia), PostgreSQL en Neon y Cloudinary |

> Notas de versión reconstruidas el 28-11-2026 a partir del historial de commits y del Sprint Backlog (S4_04).

## Resumen

Versión final del proyecto: el modelo de datos queda normalizado a 3FN, la postulación guarda la compatibilidad con la que se postuló y el backend pasa de 43 a 112 pruebas automatizadas. Se terminaron los 4 ítems trabajados en el sprint, que suman 13 puntos.

## Novedades

### N6 · Compatibilidad guardada al postular (S · 2 pts)
- Al postular se guardan el porcentaje y su desglose (`score_al_postular`, migración 011) (`cb683c4`).
- El refugio ve ese porcentaje aunque el adoptante cambie después su cuestionario. Las postulaciones antiguas muestran el porcentaje vigente.

### N4 · Modelo de datos normalizado a 3FN (M · 3 pts)
- **1FN:** las preferencias de tamaño y etapa del adoptante pasan a tablas puente (migración 008, `0260782`).
- **3FN:** región → comuna → organización en tablas separadas, y el rol del autor del chat sale de `usuarios` (migración 009, `fb1f03a`).
- Catálogos `especies`, `razas`, `tamanos` y `etapas_vida`. Las demás listas cerradas quedan como `CHECK` (migraciones 010 a 012, `cb683c4` y `f5b92fc`).
- Script SQL, diagrama, SPEC, README de la base y guías actualizados (`c9e2b10`).

### #24 (partes 1 y 2) · Pruebas automatizadas (L · 5 pts y M · 3 pts)

| Servicio | Pruebas | Nuevas en este sprint |
|---|---|---|
| auth-service | 38 | 38 (`a1aaa73`) |
| matching-service | 27 | 3 (`da6ac36`) |
| seguimiento-service | 23 | 4 (`da6ac36`) |
| postulaciones-service | 11 | 11 (`da6ac36`) |
| api-gateway | 7 | 7 (`da6ac36`) |
| mascotas-service | 6 | 6 (`da6ac36`) |
| **Total** | **112** | **69** |

**Resultado:** 112 de 112 pasaron en una ejecución con pytest del 28-11-2026 sobre el commit `13a2ba5`. Las pruebas de integración usan SQLite en memoria o servicios simulados: no prueban PostgreSQL, la concurrencia ni la comunicación entre microservicios reales.

## Otros cambios incluidos (no suman puntos)
- Evidencias de gestión ágil del período Kanban y de los Sprints 1 a 4 (`0ace60e`, `c8afd3f`, `ee0e6f1`, `9d7eda1`).
- Estimación, capacidad y velocidad del equipo (`13a2ba5`).

## No incluido en esta versión

| Ítem | Talla | Qué pasa con él |
|---|---|---|
| #19 · Resumen de resultados de adopción para el refugio | L · 5 pts | Trabajo futuro: el backend (`GET /seguimientos/metricas`) existe, falta la pantalla |
| N5 · App instalable en el teléfono (PWA) | M · 3 pts | Trabajo futuro |
| N7 · Código de acceso por correo para los refugios reales | Sin estimar | Trabajo futuro: hoy solo entra la organización de prueba |

## Seguridad
- Las migraciones 008 a 012 están aplicadas en Neon y las credenciales de Cloudinary se cambiaron (N8). Ambas cosas las confirmó el equipo el 28-11-2026.

## Problemas conocidos
- **Primera carga lenta:** en el plan gratis de Render los servicios se duermen sin uso; la primera petición puede tardar cerca de un minuto.
- **Documentación desactualizada:** el README y la guía del proyecto dicen 74 pruebas y describen un orden de las recomendaciones que no es el del código.

## Commits del sprint

| Commit | Fecha | Autor | Cambio | Ítem |
|---|---|---|---|---|
| `0260782` | 16-11 | Orlando Espinoza | Preferencias en tablas puente (1FN) | N4 |
| `fb1f03a` | 16-11 | Orlando Espinoza | Normalización 3FN | N4 |
| `cb683c4` | 16-11 | Orlando Espinoza | Catálogos, porcentaje guardado al postular, sin `mascotas.origen` | N4 y N6 |
| `f5b92fc` | 16-11 | Orlando Espinoza | Listas cerradas a `CHECK` y diagrama | N4 |
| `c9e2b10` | 22-11 | Martín Guzmán | SQL, SPEC y guías con la base normalizada | N4 |
| `9ab413e` | 22-11 | Martín Guzmán | Se quita la Definition of Done de los documentos | Fuera del backlog |
| `0ace60e` | 22-11 | Orlando Espinoza | Evidencias del Sprint 1 | Fuera del backlog |
| `c8afd3f` | 22-11 | Orlando Espinoza | Evidencias del período Kanban | Fuera del backlog |
| `ee0e6f1` | 23-11 | Martín Guzmán | Evidencias del Sprint 2 | Fuera del backlog |
| `da6ac36` | 27-11 | Martín Guzmán | Pruebas de 5 componentes | #24 partes 1 y 2 |
| `9d7eda1` | 27-11 | Martín Guzmán | Evidencias de los Sprints 3 y 4 | Fuera del backlog |
| `a1aaa73` | 27-11 | Patricio Cárcamo | 38 pruebas de auth-service | #24 parte 1 |
| `13a2ba5` | 27-11 | Benjamín Ormazábal | Estimación, capacidad y velocidad | Fuera del backlog |

Los 13 commits entraron directo a `main`, sin Pull Request (impedimento 4).

## Cómo verificar esta versión
1. Abrir https://frontend-zavd.onrender.com (la primera carga puede tardar cerca de un minuto).
2. Postular a una mascota, cambiar el cuestionario y revisar la postulación como refugio: el porcentaje debe ser el de la postulación.
3. Ejecutar las pruebas de cada servicio desde su carpeta: `python -m pytest`.

## Etiquetas en Git

```bash
git tag -a v1.0.0 13a2ba5 -m "Release v1.0.0 · Sprint 4"
git tag -a v0.2.0 9afcf54 -m "Release v0.2.0 · Sprint 2"
git tag -a v0.1.0 69035fa -m "Release v0.1.0 · Sprint 1"
git push origin v0.1.0 v0.2.0 v1.0.0
```
