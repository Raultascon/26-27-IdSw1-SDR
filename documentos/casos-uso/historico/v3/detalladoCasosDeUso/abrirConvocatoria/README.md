> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/abrirConvocatoria/README.md) · [Índice de la v3](../../README.md)

# CU 5 · Abrir convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/abrirConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #32](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/32)

El gestor preparó la convocatoria del primer semestre con apertura el lunes de la semana 10 y una semana de plazo. Ese lunes, sin que nadie intervenga, el sistema abre la encuesta y cada alumno recibe un aviso en el Panal y un correo con las docencias que puede evaluar. Un alumno ERASMUS+ de la misma clase no recibe nada.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `abrirConvocatoria()` · Prioridad media |
| Actor principal | Tiempo |
| Actor secundario | Campus Virtual / Panal |
| Objetivo | Iniciar el plazo de respuesta y avisar a los alumnos de que la encuesta está disponible. |
| Precondición | La convocatoria está preparada, con sus asignaciones generadas, y no se ha cancelado. |
| Disparador | Se alcanza la fecha de apertura fijada por el Gestor en `prepararConvocatoria()` o `modificarConvocatoria()`. |
| Postcondición | La convocatoria queda abierta hasta su fecha de cierre y los alumnos con asignaciones han recibido la notificación inicial. |

## Diagrama de especificación

<div align="center">

| [![Detalle de abrirConvocatoria()](abrirConvocatoria.svg)](abrirConvocatoria.svg) |
| :-: |
| <a href="abrirConvocatoria.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de abrirConvocatoria() en SVG" height="32"></a> <a href="abrirConvocatoria.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de abrirConvocatoria()" height="32"></a> |

</div>

## Conversación

| Paso | Tiempo | Sistema |
| :-: | :--- | :--- |
| 1 | Se alcanza la fecha de apertura. | Inicia el plazo de respuesta hasta la fecha de cierre y permite responder las asignaciones pendientes. El cuestionario queda fijo durante toda la convocatoria. |
| 2 | | Identifica a los alumnos con asignaciones en la convocatoria. |
| 3 | | Notifica a cada uno, en el Campus Virtual / Panal y por correo electrónico, que la encuesta está abierta y hasta qué fecha puede responder. |

Si ningún alumno tiene asignaciones, la convocatoria se abre igualmente sin enviar notificaciones. Esta salida es una propuesta para revisar con el cliente.

## Criterios de aceptación

- **Apertura automática.** La convocatoria se abre en la fecha fijada por el Gestor, sin que tenga que intervenir. Una convocatoria cancelada no se abre ([RN-08](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-08)).
- **Aviso por los dos canales.** Cada alumno con asignaciones recibe la notificación en el Campus Virtual / Panal y por correo electrónico ([RN-09](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-09)). Los avisos que se repiten hasta completar la encuesta corresponden a `enviarRecordatorios()`.
- **Solo a quien tiene algo que responder.** Un alumno ERASMUS+ no tiene asignaciones y, por tanto, no recibe la notificación ([comprobación C-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-01)).
- **Plantilla fija.** Desde la apertura no se pueden cambiar los ítems del cuestionario ([comprobación C-08](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-08)).
- **Sin respuestas antes de tiempo.** Hasta la apertura, el alumno no puede responder ninguna evaluación de esa convocatoria.

## Referencias

[Minuta 01 · Calendario y notificaciones](../../../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones) · [Actores v3 · Campus Virtual / Panal](../../documentacion/actores-casos-uso.md#actores-identificados-v3) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 4](../consultarResultados/README.md) · [Índice de detallado](../README.md) · [CU 6 →](../cerrarConvocatoria/README.md) · [Volver arriba](#cu-5--abrir-convocatoria)
