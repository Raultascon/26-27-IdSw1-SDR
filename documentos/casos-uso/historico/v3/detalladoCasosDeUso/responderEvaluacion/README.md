> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/responderEvaluacion/README.md) · [Índice de la v3](../../README.md)

# CU 3 · Responder evaluación

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/responderEvaluacion/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #32](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/32)

Una alumna de Informática tiene pendientes las evaluaciones de Ana en Programación, de Ana en Bases de datos y de Luis en Programación. Abre la de Ana en Programación, puntúa los 11 ítems, deja un comentario y la envía. Después empieza la de Bases de datos, pero la abandona a mitad: esa evaluación sigue pendiente y lo que había respondido no se guarda.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `responderEvaluacion()` · Prioridad alta · Esqueleto |
| Actor | Alumno |
| Objetivo | Enviar de forma anónima la evaluación de una docencia pendiente. |
| Precondición | La convocatoria está abierta y el alumno, tras `consultarAsignaciones()`, ve al menos una asignación pendiente. |
| Postcondición | La evaluación queda guardada sin vínculo con el alumno y su asignación pasa a enviada. Si el alumno abandona o el envío se rechaza, no se guarda nada y la asignación sigue como estaba. En todos los casos el alumno vuelve a ver sus asignaciones. |

## Diagrama de especificación

<div align="center">

| [![Detalle de responderEvaluacion()](responderEvaluacion.svg)](responderEvaluacion.svg) |
| :-: |
| <a href="responderEvaluacion.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de responderEvaluacion() en SVG" height="32"></a> <a href="responderEvaluacion.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de responderEvaluacion()" height="32"></a> |

</div>

## Conversación

| Paso | Alumno | Sistema |
| :-: | :--- | :--- |
| 1 | Selecciona una asignación pendiente. | Presenta el cuestionario de la docencia elegida (profesor, asignatura y grado): los 11 ítems con puntuación de 1 a 5 y la pregunta de observaciones. Avisa de que el envío es anónimo y no se podrá modificar. Permite enviar o abandonar. |
| 2 | Puntúa los 11 ítems, escribe observaciones si lo desea y solicita enviar. | Guarda la evaluación, marca la asignación como enviada y presenta sus asignaciones actualizadas. |

Si en el segundo paso falta algún ítem o hay una puntuación no válida, el sistema indica qué corregir y mantiene lo ya respondido, porque es la misma sesión ([diagrama de actividad](../../../../../modelos/historico/v3/documentacion/dominio-v3.md#envío-y-conservación)). Si el alumno abandona, las respuestas parciales se descartan. Si al enviar el plazo ya ha vencido o la asignación ya consta como enviada, el sistema rechaza el envío. El texto exacto de los mensajes es una propuesta para revisar con el cliente.

## Criterios de aceptación

- **Una evaluación por docencia.** Cada envío corresponde a una sola combinación de profesor, asignatura y grado. Con los datos del [escenario E-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#e-01), Ana en Programación y Luis en Programación se evalúan por separado.
- **Cuestionario completo.** No se acepta el envío hasta que los 11 ítems tengan un valor entero del 1 al 5. Las observaciones son opcionales ([comprobación C-02](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-02)).
- **Envío individual y sin borradores.** Cada evaluación se guarda al enviarla, sin esperar a las demás. Si el alumno abandona una a mitad, sus respuestas parciales no se guardan y la asignación sigue pendiente; las ya enviadas se conservan ([comprobación C-03](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-03)).
- **Sin modificación ni reenvío.** Una asignación enviada no vuelve a pendiente ni admite otro envío ([comprobación C-04](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-04)).
- **Anonimato.** La evaluación guardada no incluye el nombre del alumno ni se enlaza con su asignación: el sistema solo sabe que esa asignación está enviada ([RN-03](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-03), [comprobación C-05](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-05)).
- **Dentro del plazo.** Tras `cerrarConvocatoria()` no se acepta ningún envío, aunque el alumno tuviera el cuestionario abierto ([comprobación C-07](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-07)).
- **Participación voluntaria.** Responder no es obligatorio: el alumno puede salir sin enviar ninguna evaluación.

## Referencias

[Minuta 01 · Cuestionarios y envío](../../../../../sesiones/sesion01.md#3-cuestionarios-respuestas-y-conservación-del-progreso) · [Ítems del cuestionario](../../../../../sesiones/sesion01.md#detalle-de-los-ítems-del-cuestionario) · [Envío y conservación](../../../../../modelos/historico/v3/documentacion/dominio-v3.md#envío-y-conservación) · [Contexto del alumno](../../diagramas/diagramaContexto-alumno.svg)

---

[← CU 2](../consultarAsignaciones/README.md) · [Índice de detallado](../README.md) · [CU 4 →](../consultarResultados/README.md) · [Volver arriba](#cu-3--responder-evaluación)
