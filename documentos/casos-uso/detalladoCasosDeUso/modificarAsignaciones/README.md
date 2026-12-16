# CU 12 · Modificar asignaciones

[Índice de casos de uso](../README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #36](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/36)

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
| [Ampliar diagrama](modificarAsignaciones.svg) · [Fuente PlantUML](modificarAsignaciones.puml) |

</div>