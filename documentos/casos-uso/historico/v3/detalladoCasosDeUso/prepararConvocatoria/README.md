> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/prepararConvocatoria/README.md) · [Índice de la v3](../../README.md)

# CU 1 · Preparar convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/prepararConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #31](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/31)

Antes de la décima semana del primer semestre de 2026/27, el gestor fija el plazo de la convocatoria y genera las asignaciones a partir de los datos académicos del Campus Virtual / Panal. Cada alumno elegible recibe una asignación por cada docencia que ha cursado, mientras que los alumnos ERASMUS+ quedan excluidos.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `prepararConvocatoria()` · Prioridad alta · Esqueleto |
| Actor principal | Gestor de ordenación académica |
| Actor secundario | Campus Virtual / Panal |
| Objetivo | Crear la convocatoria semestral con su plazo, vincular el cuestionario común y generar las asignaciones personalizadas para los alumnos elegibles. |
| Precondición | El sistema está disponible, el cuestionario común está configurado y el semestre no tiene aún ninguna convocatoria preparada ni activa. |
| Postcondición | La convocatoria queda preparada con el cuestionario vinculado y las asignaciones en estado `pendiente`, a la espera de abrirse en la fecha fijada. Si el gestor cancela o se produce un error, el sistema sigue disponible sin crear la convocatoria. |

## Diagrama de especificación

<div align="center">

| [![Detalle de prepararConvocatoria()](prepararConvocatoria.svg)](prepararConvocatoria.svg) |
| :-: |
| <a href="prepararConvocatoria.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de prepararConvocatoria() en SVG" height="32"></a> <a href="prepararConvocatoria.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de prepararConvocatoria()" height="32"></a> |

</div>

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita preparar la convocatoria del semestre. | Presenta el cuestionario común configurado y permite indicar el semestre, fijar la fecha de apertura y la fecha de cierre, confirmar la preparación o cancelar. |
| 2 | Indica el semestre, establece las fechas de apertura y cierre y solicita preparar la convocatoria. | Consulta en Campus Virtual / Panal los alumnos y docencias del semestre, vincula el cuestionario común, crea la convocatoria, genera las asignaciones pendientes excluyendo alumnos ERASMUS+ y presenta el resumen de la convocatoria preparada. |

Si el gestor cancela en el primer paso, la preparación termina sin cambios. Si la fecha de apertura no es anterior a la de cierre, si el semestre ya tiene convocatoria o si falla la consulta al Campus Virtual / Panal, el sistema avisa al gestor y termina sin crear la convocatoria. Estas salidas de cancelación y error son propuestas para revisar con el cliente.

## Criterios de aceptación

- **Una convocatoria por semestre y fechas válidas.** Cada semestre admite como máximo una convocatoria y debe cumplirse `fechaApertura < fechaCierre`. Aunque la referencia habitual es la 10.ª semana con una semana de plazo, el gestor fija la fecha exacta según la [sesión 01](../../../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones).
- **Asignaciones personalizadas por docencia.** Se genera una `AsignacionEvaluacion` en estado `pendiente` por cada combinación de estudiante elegible y docencia recibida en ese semestre (profesor, asignatura y grado). Como en el [escenario E-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#e-01), un mismo profesor en dos asignaturas y una sustitución generan asignaciones independientes; un mismo profesor en dos grados distintos también mantiene docencias separadas ([escenario E-02](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#e-02)).
- **Exclusión de alumnos ERASMUS+.** Los estudiantes con `esErasmus = verdadero` figuran en el contexto académico, pero no reciben ninguna asignación ([comprobación C-01](../../../../../modelos/historico/v3/documentacion/escenarios-v3.md#c-01)).
- **Plantilla vinculada y sin notificaciones previas.** La convocatoria queda vinculada al cuestionario común configurado y en estado preparado; las notificaciones a los alumnos se difieren a `abrirConvocatoria()` cuando llega `fechaApertura`.

## Referencias

[Regla de personalización · RN-01](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-01) · [Calendario · RN-08](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-08) · [Asignaciones · S-02](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#s-02) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[Índice de detallado](../README.md) · [CU 2 →](../consultarAsignaciones/README.md) · [Volver arriba](#cu-1--preparar-convocatoria)
