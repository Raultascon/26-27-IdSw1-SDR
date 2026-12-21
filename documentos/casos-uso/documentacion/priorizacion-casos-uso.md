# Priorización de casos de uso

[Casos de uso](../README.md) · [Catálogo v4](actores-casos-uso.md#catálogo-de-casos-de-uso-v4) · [Detallado](../detalladoCasosDeUso/README.md) · [Prototipado](../prototipadoCasosDeUso/README.md)

[Consultar la tabla de la v3](../historico/v3/documentacion/priorizacion-casos-uso.md#resumen-de-la-priorización)

## Criterios de priorización

En la [sesión 02](../../sesiones/sesion02.md#3-priorización-de-los-casos-de-uso) quedamos en que el cliente nos indicaría qué casos de uso consideraba más importantes. En su [respuesta al issue #27](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/27#issuecomment-7589631490) destacó los cuatro que forman el **esqueleto del sistema**.

El equipo les dio prioridad alta y los ordenó según el recorrido de una encuesta, desde que se prepara la convocatoria hasta que se consultan los resultados. El orden de los demás casos es una propuesta del equipo.

## Resumen de la priorización

| CU | Caso de uso | Actor | Prioridad | Justificación |
| :-: | :--- | :--- | :-: | :--- |
| 1 | [`prepararConvocatoria()`](../detalladoCasosDeUso/prepararConvocatoria/README.md) | Gestor | **Alta** · Esqueleto | Punto de partida del sistema: crea la convocatoria y genera las asignaciones personalizadas por alumno (excluyendo ERASMUS+). Sin ella no hay nada que responder. |
| 2 | [`consultarAsignaciones()`](../detalladoCasosDeUso/consultarAsignaciones/README.md) | Alumno | **Alta** · Esqueleto | Cada alumno ve solo los cuestionarios de su encuesta, uno por docencia. |
| 3 | [`responderEvaluacion()`](../detalladoCasosDeUso/responderEvaluacion/README.md) | Alumno | **Alta** · Esqueleto | Objetivo central del sistema: registrar la evaluación anónima de cada docencia, enviada y guardada de una en una. |
| 4 | [`consultarResultados()`](../detalladoCasosDeUso/consultarResultados/README.md) | ConsultadorResultados | **Alta** · Esqueleto | Cierra el ciclo: muestra medias por ítem, media global, número de valoraciones y comentarios, separados por grado. Es el fin último del sistema («sacar datos»). |
| 5 | [`abrirConvocatoria()`](../detalladoCasosDeUso/abrirConvocatoria/README.md) | Tiempo | **Media** | Automatiza la apertura y la notificación inicial (campus y correo). Necesario para que la encuesta llegue a todos los alumnos. |
| 6 | [`cerrarConvocatoria()`](../detalladoCasosDeUso/cerrarConvocatoria/README.md) | Tiempo | **Media** | Automatiza el cierre del plazo y la entrega simultánea de resultados al administrador y a los profesores. |
| 7 | [`enviarRecordatorios()`](../detalladoCasosDeUso/enviarRecordatorios/README.md) | Tiempo | **Media** | Aviso recurrente hasta completar la encuesta o finalizar el plazo, pedido expresamente para maximizar la participación. |
| 8 | [`exportarResultados()`](../detalladoCasosDeUso/exportarResultados/README.md) | ConsultadorResultados | **Media** | Requisito explícito (PDF o Excel), pero depende de que `consultarResultados()` ya exista. |
| 9 | [`editarCuestionario()`](../detalladoCasosDeUso/editarCuestionario/README.md) | Gestor | **Media** | El gestor puede corregir los enunciados de la plantilla común antes de preparar la convocatoria. Se puede partir de los textos de la sesión 01. |
| 10 | [`consultarParticipacion()`](../detalladoCasosDeUso/consultarParticipacion/README.md) | Gestor | **Baja** | Útil para supervisar la campaña, pero no fue pedido expresamente y no bloquea el recorrido principal. |
| 11 | [`editarFechasConvocatoria()`](../detalladoCasosDeUso/editarFechasConvocatoria/README.md) | Gestor | **Baja** · Pendiente de validar | Permite corregir las fechas o ajustar el cierre durante el plazo. |
| 12 | [`editarAsignacion()`](../detalladoCasosDeUso/editarAsignacion/README.md) | Gestor | **Baja** · Pendiente de validar | Permite corregir una asignación errónea antes de abrir la convocatoria. |
| 13 | [`cancelarConvocatoria()`](../detalladoCasosDeUso/cancelarConvocatoria/README.md) | Gestor | **Baja** · Pendiente de validar | Caso excepcional y menos frecuente (una convocatoria por semestre). Propuesta pendiente de validar. |

## Esqueleto del sistema

El cliente destacó la preparación de la convocatoria, la consulta de las asignaciones, el envío de las evaluaciones y la consulta de resultados. Los números de la tabla identifican cada caso en las fichas y los prototipos.

El [recorrido de una encuesta](../README.md#recorrido-de-una-encuesta) muestra cuándo interviene cada caso. Por ejemplo, editar la plantilla tiene prioridad media porque se puede partir de una ya preparada. Si se edita, se hace antes de preparar la convocatoria.

## Agrupación por prioridad

| Prioridad | Casos de uso | Objetivo de la iteración |
| :-: | :--- | :--- |
| **Alta** | `prepararConvocatoria()`, `consultarAsignaciones()`, `responderEvaluacion()`, `consultarResultados()` | Recorrido completo de principio a fin. |
| **Media** | `abrirConvocatoria()`, `cerrarConvocatoria()`, `enviarRecordatorios()`, `exportarResultados()`, `editarCuestionario()` | Automatización, notificaciones y explotación de resultados. |
| **Baja** | `consultarParticipacion()`, `editarFechasConvocatoria()`, `editarAsignacion()`, `cancelarConvocatoria()` | Supervisión y gestión de situaciones excepcionales. |

---

[Casos de uso](../README.md) · [Catálogo v4](actores-casos-uso.md#catálogo-de-casos-de-uso-v4) · [Detallado](../detalladoCasosDeUso/README.md) · [Prototipado](../prototipadoCasosDeUso/README.md) · [Volver arriba](#priorización-de-casos-de-uso)
