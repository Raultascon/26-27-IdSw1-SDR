# CU 1 · Preparar convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/prepararConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #31](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/31) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/prepararConvocatoria/README.md)

## Diagrama de especificación

<div align="center">

| [![Detalle de prepararConvocatoria()](prepararConvocatoria.svg)](prepararConvocatoria.svg) |
| :-: |
| <a href="prepararConvocatoria.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de prepararConvocatoria() en SVG" height="32"></a> <a href="prepararConvocatoria.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de prepararConvocatoria()" height="32"></a> |

</div>

El gestor elige el semestre y el plazo para responder. Cada alumno elegible recibe una encuesta con un cuestionario por docencia. La convocatoria queda preparada hasta que llegue la fecha de apertura.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `prepararConvocatoria()` · Prioridad alta · Esqueleto |
| Actor | Gestor de ordenación académica |
| Objetivo | Dejar preparada la convocatoria del semestre con su plazo, la plantilla común y las asignaciones de cada estudiante. |
| Precondición | La plantilla común está lista y el semestre aún no tiene convocatoria. |
| Postcondición | La convocatoria queda preparada con las asignaciones pendientes. Si el gestor cancela o se produce un error, el semestre sigue sin convocatoria. |

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita preparar la convocatoria del semestre. | Presenta la plantilla común y permite indicar el semestre, fijar la fecha de apertura y la fecha de cierre, confirmar la preparación o cancelar. |
| 2 | Indica el semestre y las fechas de apertura y cierre. Confirma la preparación. | Muestra el resumen de la convocatoria preparada con el plazo y las asignaciones pendientes. |

Si el gestor cancela en el primer paso, la preparación termina sin cambios. Si la fecha de apertura no es anterior a la de cierre, si el semestre ya tiene convocatoria o si no están disponibles los datos académicos, el sistema avisa al gestor y termina sin crear la convocatoria. Estas salidas de cancelación y error son propuestas para revisar con el cliente.

## Criterios de aceptación

- **Una convocatoria por semestre y fechas válidas.** Cada semestre admite como máximo una convocatoria y debe cumplirse `fechaApertura < fechaCierre`. Aunque la referencia habitual es la 10.ª semana con una semana de plazo, el gestor fija la fecha exacta según la [sesión 01](../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones).
- **Asignaciones personalizadas por docencia.** Se genera una `AsignacionEvaluacion` en estado `pendiente` por cada combinación de estudiante elegible y docencia recibida en ese semestre (profesor, asignatura y grado). Como en el [escenario E-01](../../../modelos/historico/v4/documentacion/escenarios-v4.md#e-01), un mismo profesor en dos asignaturas y una sustitución generan asignaciones independientes; un mismo profesor en dos grados distintos también mantiene docencias separadas ([escenario E-02](../../../modelos/historico/v4/documentacion/escenarios-v4.md#e-02)).
- **Exclusión de alumnos ERASMUS+.** Los estudiantes con `esErasmus = verdadero` figuran en el contexto académico, pero no reciben ninguna asignación ([comprobación C-01](../../../modelos/historico/v4/documentacion/escenarios-v4.md#c-01)).
- **Plantilla vinculada y sin notificaciones previas.** La convocatoria queda vinculada a la plantilla común. Los alumnos reciben el primer aviso en `abrirConvocatoria()` cuando llega `fechaApertura`.

## Referencias

[Regla de personalización · RN-01](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#rn-01) · [Calendario · RN-08](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#rn-08) · [Asignaciones · S-02](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#s-02) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 9](../editarCuestionario/README.md) · [Índice de detallado](../README.md) · [CU 11 →](../editarFechasConvocatoria/README.md) · [Volver arriba](#cu-1--preparar-convocatoria)
