# CU 12 · Editar asignación

## Diagrama de especificación

<div align="center">

| [![Detalle de editarAsignacion()](editarAsignacion.svg)](editarAsignacion.svg) |
| :-: |
| <a href="editarAsignacion.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de editarAsignacion() en SVG" height="32"></a> <a href="editarAsignacion.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de editarAsignacion()" height="32"></a> |

</div>

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/editarAsignacion/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #36](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/36) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/modificarAsignaciones/README.md)

Con la convocatoria preparada y antes de que se abra el plazo, el gestor puede corregir una asignación errónea. Por ejemplo, si un alumno aparece con el profesor equivocado, puede editar esa asignación.

> [Propuesta pendiente de validación con el cliente](../../documentacion/actores-casos-uso.md#para-confirmar-con-david)

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `editarAsignacion()` · Prioridad baja |
| Actor | Gestor de ordenación académica |
| Objetivo | Corregir el alumno, la asignatura o el profesor de una asignación concreta dentro del mismo grado. |
| Precondición | La convocatoria está preparada y tiene asignaciones. |
| Postcondición | La asignación queda actualizada en el sistema. Si el gestor cancela o los datos son inconsistentes, la asignación mantiene su estado anterior. |

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita editar una asignación. | Presenta el listado de asignaciones de la convocatoria. |
| 2 | Selecciona la asignación que quiere corregir. | Muestra los datos actuales y permite editar alumno, asignatura y profesor o cancelar. |
| 3 | Corrige los datos y solicita guardar los cambios. | Confirma la actualización de la asignación. |

Si el gestor cancela durante la edición, la operación termina sin aplicar cambios. Si los datos introducidos generan una asignación duplicada o inconsistente, el sistema presenta un mensaje de error y mantiene los datos previos.

## Criterios de aceptación

- **Integridad de la asignación.** El alumno debe ser elegible y haber recibido esa docencia. No puede tener dos asignaciones para la misma docencia en la convocatoria.
- **Trazabilidad de cambios.** Las modificaciones aplicadas sobre las asignaciones quedan reflejadas antes de abrir la convocatoria a los alumnos.
- **Aislamiento entre convocatorias.** Ajustar una asignación en la convocatoria actual no altera los registros históricos de semestres anteriores.

## Referencias

[Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 11](../editarFechasConvocatoria/README.md) · [Índice de detallado](../README.md) · [CU 13 →](../cancelarConvocatoria/README.md) · [Volver arriba](#cu-12--editar-asignación)
