> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/consultarAsignaciones/README.md) · [Índice de la v3](../../README.md)

# CU 2 · Consultar asignaciones

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/consultarAsignaciones/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #31](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/31)

Una alumna de Informática ha recibido clase de Ana en Programación y Bases de datos, y de Luis cuando sustituyó a Ana en Programación. Al entrar en la encuesta con la convocatoria abierta, ve una pestaña por cada docencia y distingue cuáles siguen pendientes y cuáles ya ha enviado.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `consultarAsignaciones()` · Prioridad alta · Esqueleto |
| Actor | Alumno |
| Objetivo | Mostrar al alumno sus docencias asignadas en la convocatoria activa, distinguiendo las pendientes de las ya enviadas. |
| Precondición | El sistema está disponible y el alumno está autenticado en el Campus Virtual / Panal. |
| Postcondición | El alumno visualiza sus asignaciones personalizadas y puede elegir cualquier asignación pendiente para responderla, o salir sin responder. Si no hay convocatoria abierta o el alumno no es elegible, el sistema le informa y sigue disponible sin mostrar asignaciones. |

## Diagrama de especificación

<div align="center">

| [![Detalle de consultarAsignaciones()](consultarAsignaciones.svg)](consultarAsignaciones.svg) |
| :-: |
| <a href="consultarAsignaciones.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de consultarAsignaciones() en SVG" height="32"></a> <a href="consultarAsignaciones.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de consultarAsignaciones()" height="32"></a> |

</div>

## Conversación

| Paso | Alumno | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita consultar sus asignaciones de evaluación. | Presenta sus docencias asignadas en la convocatoria activa (una entrada por cada combinación de profesor, asignatura y grado), el estado de cada una (`pendiente` o `enviada`) y la fecha de cierre. Permite acceder a `responderEvaluacion()` en las pendientes o salir sin responder. |

Si no hay ninguna convocatoria abierta o si el alumno es ERASMUS+ (o no tiene docencias asignadas en la convocatoria activa), el sistema le informa y la consulta termina sin mostrar asignaciones. Estas salidas informativas son propuestas para revisar con el cliente.

## Criterios de aceptación

- **Personalización por docencia.** El alumno ve únicamente las docencias que ha cursado en el semestre, con una entrada independiente por cada combinación de profesor, asignatura y grado. Con los datos del [escenario E-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#e-01), aparecen tres entradas separadas: Ana en Programación, Ana en Bases de datos y Luis en Programación.
- **Distinción entre pendientes y enviadas.** Las asignaciones enviadas constan como completadas y no permiten edición ni reenvío ([comprobación C-04](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-04)), ni muestran el contenido anónimo ya remitido. Si el alumno abandonó a mitad una evaluación anterior, esa asignación sigue `pendiente` sin respuestas parciales guardadas ([comprobación C-03](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-03)). Si todas constan como enviadas, se muestra la lista sin opción de responder.
- **Exclusión de alumnos ERASMUS+ y control de plazo.** Un estudiante con `esErasmus = verdadero` no recibe asignaciones aunque figure matriculado en docencias ([comprobación C-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-01)). Fuera del plazo de la convocatoria abierta no se habilitan asignaciones para responder ([comprobación C-07](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-07)).
- **Participación voluntaria.** Consultar las asignaciones no obliga al alumno a responder ninguna evaluación; puede abandonar en cualquier momento conservando intactas las ya enviadas ([RN-03](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-03)).

## Referencias

[Minuta 01 · Profesores y asignaturas](../../../../../sesiones/sesion01.md#2-profesores-alumnos-y-asignaturas) · [Escenario E-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#e-01) · [Contexto del alumno](../../diagramas/diagramaContexto-alumno.svg)

---

[← CU 1](../prepararConvocatoria/README.md) · [Índice de detallado](../README.md) · [CU 3 →](../responderEvaluacion/README.md) · [Volver arriba](#cu-2--consultar-asignaciones)
