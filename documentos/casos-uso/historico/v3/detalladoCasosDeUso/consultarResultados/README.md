> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/consultarResultados/README.md) · [Índice de la v3](../../README.md)

# CU 4 · Consultar resultados

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/consultarResultados/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #30](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/30)

Al cerrar el plazo de la encuesta, un profesor que imparte clase en Informática y en ADE consulta sus resultados. Ve las notas de Informática por un lado y las de ADE por otro. El administrador recibe esos mismos resultados a la vez, junto con los del resto de profesores.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `consultarResultados()` · Prioridad alta · Esqueleto |
| Actor | `ConsultorResultados` |
| Objetivo | Ver el número de valoraciones, las 11 medias por ítem, la media global y los comentarios de cada profesor, separados por asignatura y por grado. |
| Precondición | El plazo de la encuesta ha cerrado y la convocatoria está cerrada. |
| Postcondición | El actor ha consultado los resultados que recibe. La convocatoria sigue cerrada. |

## Diagrama de especificación

<div align="center">

| [![Detalle de consultarResultados()](consultarResultados.svg)](consultarResultados.svg) |
| :-: |
| <a href="consultarResultados.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de consultarResultados() en SVG" height="32"></a> <a href="consultarResultados.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de consultarResultados()" height="32"></a> |

</div>

## Conversación

| Paso | ConsultorResultados | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita consultar los resultados de la convocatoria. | Presenta los resultados que recibe el actor, separados por asignatura y por grado: el número de valoraciones, las 11 medias por ítem, la media global y los comentarios de la pregunta abierta. |

En la [sesión 02](../../../../../sesiones/sesion02.md#2-actores-del-sistema) el cliente nos dijo que podíamos mantener al director de grado y al departamento de calidad, pero no indicó qué resultados recibe cada uno. Queda pendiente de confirmar con el cliente.

## Criterios de aceptación

- **Resultados de cada profesor.** Se muestran el número de valoraciones, las 11 medias por ítem, la media global y el cuadro con los comentarios de la pregunta abierta, como se recoge en la [sesión 01](../../../../../sesiones/sesion01.md#5-resultados-medias-y-visualización).
- **Separados por asignatura y por grado.** Si un profesor imparte dos asignaturas, cada una tiene sus propios resultados. Las notas de Informática aparecen por un lado y las de ADE por otro.
- **Comentarios anónimos.** Los comentarios no muestran el nombre del alumno, porque las [encuestas son totalmente anónimas](../../../../../sesiones/sesion01.md#3-cuestionarios-respuestas-y-conservación-del-progreso).
- **Entrega al cierre.** Los resultados están disponibles una vez cerrado el plazo de la encuesta y llegan al mismo tiempo al administrador y a los profesores evaluados.
- **Quién recibe qué.** El profesor evaluado ve sus propios resultados y el administrador puede ver todas las respuestas, según la [sesión 01](../../../../../sesiones/sesion01.md#6-administración-y-control).

## Referencias

[Minuta 01 · Resultados](../../../../../sesiones/sesion01.md#5-resultados-medias-y-visualización) · [Minuta 01 · Administración](../../../../../sesiones/sesion01.md#6-administración-y-control) · [Cuestionario y resultados](../../../../../modelos/historico/v3/documentacion/dominio-v3.md#cuestionario-y-resultados) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 3](../responderEvaluacion/README.md) · [Índice de detallado](../README.md) · [CU 5 →](../abrirConvocatoria/README.md) · [Volver arriba](#cu-4--consultar-resultados)
