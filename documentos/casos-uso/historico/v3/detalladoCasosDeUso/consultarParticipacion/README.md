> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/consultarParticipacion/README.md) · [Índice de la v3](../../README.md)

# CU 10 · Consultar participación

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/consultarParticipacion/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #35](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/35)

Mientras el plazo de la encuesta está abierto, el gestor de ordenación académica necesita comprobar cómo avanza la participación. Consulta cuántas evaluaciones se han enviado frente a las asignadas y el porcentaje global, con opción de filtrar por grado o asignatura, sin ver en ningún momento qué alumno ha enviado cada respuesta.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `consultarParticipacion()` · Prioridad baja |
| Actor | Gestor de ordenación académica |
| Objetivo | Consultar el recuento y porcentaje de evaluaciones enviadas frente a asignadas durante la campaña, sin vincular identidades con respuestas. |
| Precondición | La convocatoria está abierta (`CONVOCATORIA_ABIERTA`). |
| Postcondición | El actor ha consultado los datos agregados de participación. La convocatoria sigue abierta y sin modificaciones. |

## Diagrama de especificación

<div align="center">

| [![Detalle de consultarParticipacion()](consultarParticipacion.svg)](consultarParticipacion.svg) |
| :-: |
| <a href="consultarParticipacion.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de consultarParticipacion() en SVG" height="32"></a> <a href="consultarParticipacion.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de consultarParticipacion()" height="32"></a> |

</div>

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita consultar la participación de la convocatoria. | Si existen `AsignacionEvaluacion`, presenta el recuento global (asignadas, enviadas, pendientes y porcentaje) y permite solicitar filtrar por `Grado` o `Asignatura`, o finalizar consulta. Si no existen asignaciones, presenta un aviso y finaliza sin cambios. |
| 2 | Solicita filtrar por `Grado` o `Asignatura`. | Presenta la lista de grados y asignaturas de la convocatoria y permite introducir un criterio de filtrado. |
| 3 | Introduce el criterio de filtrado. | Presenta el recuento y porcentaje del contexto seleccionado y permite solicitar un nuevo filtrado o finalizar consulta. |
| 4 | Solicita finalizar consulta. | Cierra la consulta manteniendo la convocatoria en `CONVOCATORIA_ABIERTA` sin cambios. |

Si el gestor solicita cancelar el filtrado en el paso 3, el sistema presenta de nuevo el recuento global de participación.

## Criterios de aceptación

- **Solo datos agregados.** Muestra únicamente el total de asignaciones, enviadas, pendientes y el porcentaje de participación.
- **Anonimato garantizado.** No vincula la identidad del alumno con el contenido de las evaluaciones enviadas ni muestra respuestas individuales.
- **Filtrado opcional.** Permite consultar la participación por `Grado` o `Asignatura` y cancelar el filtro para volver al recuento global.
- **Sin asignaciones.** Si la convocatoria no tiene asignaciones registradas, avisa al gestor sin producir errores ni alterar el estado.
- **Sin efectos colaterales.** La convocatoria permanece en `CONVOCATORIA_ABIERTA` sin modificar ningún dato.

## Referencias

[Minuta 01 · Administración](../../../../../sesiones/sesion01.md#6-administración-y-control) · [Participación y anonimato](../../../../../modelos/historico/v3/documentacion/dominio-v3.md#clases-conceptuales) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 9](../configurarCuestionario/README.md) · [Índice de detallado](../README.md) · [CU 11 →](../modificarConvocatoria/README.md) · [Volver arriba](#cu-10--consultar-participación)
