# Métricas ágiles observables

**Corte de datos:** 30 de noviembre de 2026  
**Fuentes:** historias y Pull Requests públicos de GitHub, más la asignación de
historias a sprint registrada en los documentos del proyecto.

## Velocity: historias completadas como proxy

El repositorio no registra Story Points completados en todos los sprints. Por
eso, este gráfico muestra cantidad de historias de usuario cerradas por sprint,
no la velocity formal en puntos. Sprint 1 se cuenta desde los PR de HU-01 y
HU-02; los sprints 2 a 8 se cuentan desde los issues cerrados de HU-03 a HU-15.

| Sprint | HUs completadas | Gráfico | Evidencia |
|---|---:|---|---|
| 1 | 2 | `##` | [PR #5](https://github.com/JD8329/Ingenieria-de-software-2/pull/5), [PR #6](https://github.com/JD8329/Ingenieria-de-software-2/pull/6) |
| 2 | 2 | `##` | [issues #7](https://github.com/JD8329/Ingenieria-de-software-2/issues/7) y [#8](https://github.com/JD8329/Ingenieria-de-software-2/issues/8) |
| 3 | 2 | `##` | [issues #9](https://github.com/JD8329/Ingenieria-de-software-2/issues/9) y [#10](https://github.com/JD8329/Ingenieria-de-software-2/issues/10) |
| 4 | 2 | `##` | [issues #11](https://github.com/JD8329/Ingenieria-de-software-2/issues/11) y [#12](https://github.com/JD8329/Ingenieria-de-software-2/issues/12) |
| 5 | 2 | `##` | [issues #13](https://github.com/JD8329/Ingenieria-de-software-2/issues/13) y [#14](https://github.com/JD8329/Ingenieria-de-software-2/issues/14) |
| 6 | 2 | `##` | [issues #15](https://github.com/JD8329/Ingenieria-de-software-2/issues/15) y [#16](https://github.com/JD8329/Ingenieria-de-software-2/issues/16) |
| 7 | 2 | `##` | [issues #17](https://github.com/JD8329/Ingenieria-de-software-2/issues/17) y [#18](https://github.com/JD8329/Ingenieria-de-software-2/issues/18) |
| 8 | 1 | `#` | [issue #19](https://github.com/JD8329/Ingenieria-de-software-2/issues/19) |

Las planificaciones de Sprint 1 y Sprint 2 registran 10 y 8 puntos planeados,
respectivamente. No se encontró un registro consistente de puntos completados
para todos los sprints, así que no se convierten estas cantidades de HUs a
Story Points.

## Lead Time registrado en issues

Para los 13 issues de HU-03 a HU-15 se calculó `closed_at - created_at`. El
resultado observado es:

| Issues | Promedio | Mediana | Rango |
|---:|---:|---:|---:|
| 13 | 45,76 días | 44,65 días | 27,48–53,95 días |

Este dato es solo un proxy de antigüedad del issue, no un Lead Time operativo:
los issues se crearon el 29 de septiembre, antes de que empezara el trabajo de
cada sprint, y varias fechas de cierre se registraron en lote. No debe
interpretarse como tiempo efectivo de trabajo.

## Cycle Time observable en Pull Requests

En 25 PRs fusionados se calculó `merged_at - created_at`. La mediana fue
**0,02 días** (aproximadamente 29 minutos), el promedio **1,05 días** y el rango
**0–5,07 días**.

Esto mide el tiempo desde que se abre un PR hasta que se fusiona; sirve como
Cycle Time de revisión del PR, no como Cycle Time de la historia completa. No
hay marcas de tiempo confiables para el inicio del trabajo de cada historia.

## CFD

No se construyó un Cumulative Flow Diagram. El repositorio conserva el estado
final de los issues y límites WIP documentados, pero no un historial fechado de
cuándo cada elemento entró o salió de columnas como `In Progress`, `Code
Review` y `Done`. Sin esos eventos o capturas periódicas no se puede reconstruir
el flujo histórico sin inventar datos.

## Datos necesarios para métricas formales

- Registrar Story Points completados al cierre de cada sprint.
- Registrar la fecha real de inicio de trabajo y la fecha de finalización de
  cada historia.
- Conservar transiciones de estado fechadas o capturas periódicas del tablero
  para elaborar el CFD.
