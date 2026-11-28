# Estimación, capacidad y velocidad

> Preparado el 27-11-2026 y actualizado el 28-11-2026 con lo confirmado por el equipo: el trabajo del Sprint 3, la normalización separada en N4 y N6, y las 9 historias del período Kanban registradas después (N9 a N17).

| # | Archivo | Qué contiene |
|---|---|---|
| E_01 | `E_01_Story_Points_Capacidad_Velocidad.xlsx` | Escala Fibonacci, las 31 historias de usuario y los 12 ítems técnicos con su talla, story points y justificación; capacidad por sprint e integrante; velocidad por sprint con gráfico. Los totales son fórmulas: si cambian una talla o un estado, todo se recalcula |
| E_02 | `E_02_Estimacion_Capacidad_y_Velocidad.docx` | Respuestas a las preguntas de la defensa con los números del proyecto |
| E_03 | `E_03_Grafico_Velocidad.png` | Puntos comprometidos y terminados por sprint, con la velocidad promedio |

## Los números

| Sprint | Capacidad (días-persona) | Comprometidos | Velocidad | Puntos por día-persona |
|---|---|---|---|---|
| Sprint 1 | 36 | 18 | 5 | 0,14 |
| Sprint 2 | 39 | 13 | 13 | 0,33 |
| Sprint 3 | 40 (bruta) | 0 | 0 | 0,00 |
| Sprint 4 | 40 (bruta) | 13 | 13 | 0,33 |
| **Promedio** | | | **7,75** | **0,20** |

- **Escala:** XS = 1, S = 2, M = 3, L = 5, XL = 8 (Fibonacci). Historia ancla: #14 «postular a una mascota» = 3 puntos.
- **Velocidad:** suma de los puntos de los ítems terminados en el sprint; un ítem a medias suma 0.
- **Capacidad:** días hábiles × 4 integrantes − días que cada uno no pudo trabajar.
- **Sprint 3:** presentación, demo y revisión del proyecto. Trabajo académico: 0 puntos.
- **Sprint 4:** #24 parte 1 (5), #24 parte 2 (3), normalización N4 (3) e historia N6 «compatibilidad guardada al postular» (2).
- **Sin el Sprint 3:** la velocidad promedio es 10,3.

## Qué tiene que revisar el equipo

1. Las tallas retroactivas del incremento base, incluidas N9 a N17 (celdas amarillas de E_01).
2. Si #8 y #22 se cierran: el código ya los cubre, pero el backlog los tiene pendientes.
3. Cargar los story points en GitHub Projects: en el proyecto, **Settings → New field → Number**, con el nombre «Story Points». Después, llenarlo en cada issue con la columna «Story points» de E_01.
