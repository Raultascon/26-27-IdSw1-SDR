> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/cancelarConvocatoria/README.md) · [Índice de la v3](../../README.md)

# CU 13 · Cancelar convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/cancelarConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #36](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/36)

Ante una incidencia organizativa o un cambio en el calendario académico, el gestor puede anular una convocatoria que aún no haya finalizado, dejando sin efecto las encuestas asociadas.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `cancelarConvocatoria()` · Prioridad baja |
| Actor | Gestor de ordenación académica |
| Objetivo | Anular una convocatoria planificada o abierta registrando el motivo de la cancelación. |
| Precondición | Existe una convocatoria en estado preparada o abierta en el sistema. |
| Postcondición | La convocatoria pasa a estado cancelada y deja de admitir respuestas. Si el gestor desiste o la convocatoria ya estaba cerrada, permanece en su estado anterior. |

## Diagrama de especificación

<div align="center">

| [![Detalle de cancelarConvocatoria()](cancelarConvocatoria.svg)](cancelarConvocatoria.svg) |
| :-: |
| <a href="cancelarConvocatoria.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de cancelarConvocatoria() en SVG" height="32"></a> <a href="cancelarConvocatoria.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de cancelarConvocatoria()" height="32"></a> |

</div>

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita cancelar la convocatoria activa o en preparación. | Presenta la solicitud de confirmación y pide introducir el motivo de cancelación. |
| 2 | Introduce el motivo de la cancelación y solicita confirmar la operación. | Presenta la confirmación de convocatoria cancelada. |

Si la convocatoria ya se encuentra cerrada, el sistema bloquea la operación e informa del estado actual. Si el gestor cancela en el paso de confirmación, la convocatoria mantiene su estado sin cambios.

## Criterios de aceptación

- **Bloqueo sobre convocatorias cerradas.** Solo se pueden cancelar convocatorias en preparación o abiertas; una convocatoria cerrada es inmutable.
- **Motivo obligatorio.** El sistema exige registrar un motivo justificativo antes de confirmar la cancelación.
- **Invalidación de acceso.** Una vez cancelada la convocatoria, los alumnos no pueden responder ni consultar encuestas vinculadas a ella.

## Referencias

[Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 12](../modificarAsignaciones/README.md) · [Índice de detallado](../README.md) · [Volver arriba](#cu-13--cancelar-convocatoria)
