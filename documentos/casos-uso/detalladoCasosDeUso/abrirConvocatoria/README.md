# CU 5 · Abrir convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/abrirConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #32](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/32) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/abrirConvocatoria/README.md)

## Diagrama de especificación

<div align="center">

| [![Detalle de abrirConvocatoria()](abrirConvocatoria.svg)](abrirConvocatoria.svg) |
| :-: |
| <a href="abrirConvocatoria.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de abrirConvocatoria() en SVG" height="32"></a> <a href="abrirConvocatoria.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de abrirConvocatoria()" height="32"></a> |

</div>

El gestor preparó la convocatoria del primer semestre con apertura el lunes de la semana 10 y una semana de plazo. Ese lunes, sin que nadie intervenga, el sistema abre la encuesta y cada alumno recibe un aviso en el Panal y un correo con las docencias que puede evaluar. Un alumno ERASMUS+ de la misma clase no recibe nada.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `abrirConvocatoria()` · Prioridad media |
| Actor | Tiempo |
| Objetivo | Iniciar el plazo de respuesta y avisar a los alumnos de que la encuesta está disponible. |
| Precondición | La convocatoria está preparada, con sus asignaciones generadas, y no se ha cancelado. |
| Disparador | Se alcanza la fecha de apertura fijada por el Gestor en `prepararConvocatoria()` o `editarFechasConvocatoria()`. |
| Postcondición | La convocatoria queda abierta hasta su fecha de cierre y los alumnos con asignaciones han recibido la notificación inicial. |

## Conversación

| Paso | Tiempo | Sistema |
| :-: | :--- | :--- |
| 1 | Llega la fecha de apertura. | Abre el plazo y permite responder los cuestionarios pendientes. Cada alumno con asignaciones recibe un aviso en el campus y por correo con la fecha de cierre. |

Si ningún alumno tiene asignaciones, la convocatoria se abre igualmente sin enviar notificaciones. Esta salida es una propuesta para revisar con el cliente.

## Criterios de aceptación

- **Apertura automática.** La convocatoria se abre en la fecha fijada por el Gestor, sin que tenga que intervenir. Una convocatoria cancelada no se abre ([RN-08](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#rn-08)).
- **Aviso por los dos canales.** Cada alumno con asignaciones recibe la notificación en el Campus Virtual / Panal y por correo electrónico ([RN-09](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#rn-09)). Los avisos que se repiten hasta completar la encuesta corresponden a `enviarRecordatorios()`.
- **Solo a quien tiene algo que responder.** Un alumno ERASMUS+ no tiene asignaciones y, por tanto, no recibe la notificación ([comprobación C-01](../../../modelos/historico/v4/documentacion/escenarios-v4.md#c-01)).
- **Plantilla fija.** Desde la apertura no se pueden cambiar los ítems del cuestionario ([comprobación C-08](../../../modelos/historico/v4/documentacion/escenarios-v4.md#c-08)).
- **Sin respuestas antes de tiempo.** Hasta la apertura, el alumno no puede responder ninguna evaluación de esa convocatoria.

## Referencias

[Minuta 01 · Calendario y notificaciones](../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones) · [Actores v4 · Tiempo](../../documentacion/actores-casos-uso.md#actores-identificados-v4) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 13](../cancelarConvocatoria/README.md) · [Índice de detallado](../README.md) · [CU 2 →](../consultarAsignaciones/README.md) · [Volver arriba](#cu-5--abrir-convocatoria)
