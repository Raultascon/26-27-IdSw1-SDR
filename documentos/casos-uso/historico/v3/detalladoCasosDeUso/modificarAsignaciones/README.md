> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/editarAsignacion/README.md) · [Índice de la v3](../../README.md)

# CU 12 · Modificar asignaciones

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/modificarAsignaciones/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #36](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/36)

Antes o durante la preparación de la convocatoria, el gestor revisa y corrige las relaciones entre alumnos, asignaturas y profesores importadas desde Panal para evitar errores en las encuestas.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `modificarAsignaciones()` · Prioridad baja |
| Actor | Gestor de ordenación académica |
| Objetivo | Corregir o actualizar las asignaciones alumno-asignatura-profesor de la convocatoria. |
| Precondición | La convocatoria está en preparación y existen asignaciones cargadas en el sistema. |
| Postcondición | La asignación queda actualizada en el sistema. Si el gestor cancela o los datos son inconsistentes, la asignación mantiene su estado anterior. |

## Diagrama de especificación

<div align="center">

| [![Detalle de modificarAsignaciones()](modificarAsignaciones.svg)](modificarAsignaciones.svg) |
| :-: |
| <a href="modificarAsignaciones.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de modificarAsignaciones() en SVG" height="32"></a> <a href="modificarAsignaciones.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de modificarAsignaciones()" height="32"></a> |

</div>

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Selecciona la asignación alumno-asignatura-profesor que desea modificar. | Presenta los datos actuales de la asignación y permite introducir cambios o cancelar. |
| 2 | Introduce las modificaciones en la asignación y solicita guardar los cambios. | Presenta la confirmación de la asignación actualizada. |

Si el gestor cancela durante la edición, la operación termina sin aplicar cambios. Si los datos introducidos generan una asignación duplicada o inconsistente, el sistema presenta un mensaje de error y mantiene los datos previos.

## Criterios de aceptación

- **Integridad de la asignación.** No se permite registrar una combinación duplicada de alumno, asignatura y profesor dentro de la misma convocatoria.
- **Trazabilidad de cambios.** Las modificaciones aplicadas sobre las asignaciones quedan reflejadas antes de abrir la convocatoria a los alumnos.
- **Aislamiento entre convocatorias.** Ajustar una asignación en la convocatoria actual no altera los registros históricos de semestres anteriores.

## Referencias

[Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 11](../modificarConvocatoria/README.md) · [Índice de detallado](../README.md) · [CU 13 →](../cancelarConvocatoria/README.md) · [Volver arriba](#cu-12--modificar-asignaciones)
