# CU 7 · Enviar recordatorios

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/enviarRecordatorios/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #33](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/33) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/enviarRecordatorios/README.md)

## Diagrama de especificación

<div align="center">

| [![Detalle de enviarRecordatorios()](enviarRecordatorios.svg)](enviarRecordatorios.svg) |
| :-: |
| <a href="enviarRecordatorios.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de enviarRecordatorios() en SVG" height="32"></a> <a href="enviarRecordatorios.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de enviarRecordatorios()" height="32"></a> |

</div>

Durante el periodo de respuesta, un alumno ha completado las evaluaciones de algunos profesores, pero todavía tiene otras pendientes. El sistema continúa enviándole recordatorios hasta que complete todas sus evaluaciones o finalice el plazo.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `enviarRecordatorios()` · Prioridad media |
| Actor | Tiempo |
| Objetivo | Recordar a los alumnos que tienen evaluaciones pendientes. |
| Precondición | La convocatoria está abierta y el plazo de respuesta no ha finalizado. |
| Postcondición | Los alumnos con asignaciones pendientes reciben un recordatorio. Si no existen pendientes, no se envía ningún aviso. La convocatoria permanece abierta. |

## Conversación

| Paso | Tiempo | Sistema |
| :-: | :--- | :--- |
| 1 | Llega el momento del recordatorio. | Muestra en el campus un aviso solo a los alumnos que aún tienen cuestionarios pendientes. |

Si no existen alumnos con asignaciones pendientes, el caso de uso finaliza sin enviar recordatorios.

## Criterios de aceptación

- **Personalización.** Solo reciben recordatorios los alumnos con al menos una asignación de evaluación pendiente.

- **Evaluaciones completadas.** Los alumnos que han completado todas sus evaluaciones dejan de recibir recordatorios.

- **Anonimato.** Los destinatarios se identifican mediante el estado de sus asignaciones, sin relacionar al alumno con el contenido de sus evaluaciones.

- **Participación voluntaria.** El recordatorio no obliga al alumno a responder.

- **Alumnos ERASMUS+.** No reciben recordatorios porque no disponen de asignaciones de evaluación.

- **Plazo de respuesta.** No se envían recordatorios una vez alcanzada la fecha de cierre de la convocatoria.

## Referencias

[Minuta 01 · Notificaciones](../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones) · [Minuta 02 · Priorización](../../../sesiones/sesion02.md#3-priorización-de-los-casos-de-uso) · [Regla RN-09](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#rn-09) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 3](../responderEvaluacion/README.md) · [Índice de detallado](../README.md) · [CU 10 →](../consultarParticipacion/README.md) · [Volver arriba](#cu-7--enviar-recordatorios)
