# CU 4 · Consultar resultados

[Índice de casos de uso](../README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #30](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/30)

Al cerrar el plazo de la encuesta, un profesor que imparte clase en Informática y en ADE consulta sus resultados. Ve las notas de Informática por un lado y las de ADE por otro. El administrador recibe esos mismos resultados a la vez, junto con los del resto de profesores.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `consultarResultados()` · Prioridad alta |
| Actor | `ConsultorResultados` |
| Objetivo | Ver el número de valoraciones, las 11 medias por ítem, la media global y los comentarios de cada profesor, separados por asignatura y por grado. |
| Precondición | El plazo de la encuesta ha cerrado y la convocatoria está cerrada. |
| Postcondición | El actor ha consultado los resultados que recibe. La convocatoria sigue cerrada. |

## Diagrama de especificación

<div align="center">

| [![Detalle de consultarResultados()](consultarResultados.svg)](consultarResultados.svg) |
| :-: |
| [Ampliar diagrama](consultarResultados.svg) · [Fuente PlantUML](consultarResultados.puml) |

</div>
