# Sprint 4 · 16-11 al 27-11-2026 · v1.0.0

**Objetivo:** Dejar HouseFound listo para la entrega final: modelo de datos normalizado a 3FN y pruebas automatizadas de los servicios del backend.
**Sprint Backlog:** 4 ítems, 13 puntos (N4 M, N6 S, #24 parte 1 L, #24 parte 2 M). Los cuatro se terminaron.
**Quedan en el Product Backlog:** #19 (panel de resultados del refugio) y N5 (app instalable).

| # | Documento | Archivo | Estado |
|---|---|---|---|
| 01 | Product Backlog | `S4_01_Product_Backlog.xlsx` | ☑ Estado al 16-11, con N4 y N6 como ítems nuevos |
| 02 | Criterios de aceptación | `S4_02_Criterios_de_Aceptacion.docx` | ☑ 16 de 16 criterios cumplidos |
| 03 | Sprint Planning | `S4_03_Sprint_Planning.docx` | ☑ Objetivo, capacidad e ítems; sin acta |
| 04 | Sprint Backlog | `S4_04_Sprint_Backlog.xlsx` | ☑ 12 de 12 tareas en Hecho, con su commit |
| 05 | Scrumboard | `S4_05_Scrumboard_inicio.png`, `S4_05_Scrumboard_mitad.png`, `S4_05_Scrumboard_cierre.png` | ☑ Reconstruido desde el Sprint Backlog (04) |
| 06 | Burndown Chart | `S4_06_Burndown.xlsx`, `S4_06_Burndown.png` | ☑ 13 de 13 puntos terminados |
| 07 | Daily Meeting | `S4_07_Daily.xlsx` | ☑ Reconstruido desde los commits: 3 de 10 dailies |
| 08 | Registro de impedimentos | `S4_08_Registro_Impedimentos.xlsx` | ☑ 8 impedimentos: 2 resueltos y 6 abiertos |
| 09 | Release | `S4_09_Release_v1.0.0.md` | ☑ v1.0.0 sobre el commit 13a2ba5; falta crear el tag en Git |
| 10 | Sprint Review | `S4_10_Sprint_Review.docx` | ☑ Sin acta; revisión del incremento hecha el 28-11-2026 |
| 11 | Sprint Retrospective | `S4_11_Retrospective.docx` | ☑ Start / Stop / Continue, acciones para el trabajo futuro y estado de las 5 del Sprint 3 |

Todos los documentos están reconstruidos el 28-11-2026 a partir del historial de Git y lo informado por el equipo, y lo declaran al inicio.

**Métricas:** capacidad 40 días-persona (bruta), velocidad 13 puntos (0,33 por día-persona). 112 pruebas automatizadas en verde.

Commits del sprint, para armar el Release:

```bash
git log origin/main --no-merges --since="2026-11-16 00:00" --until="2026-11-27 23:59" --format="%ad %an %s" --date=short
```
