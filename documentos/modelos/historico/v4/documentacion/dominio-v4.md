> **Histórico · v4** · [Ver la versión actual](../../../documentacion/dominio-v5.md) · [Índice de la v4](../README.md)

# Modelo del dominio · v4

[Índice del modelo](../README.md) · [Glosario →](glosario.md)

## Clases conceptuales

<div align="center">

| [![Clases conceptuales del modelo del dominio v4](../diagramas/clases/clases.svg)](../diagramas/clases/clases.svg) |
| :-: |
| <a href="../diagramas/clases/clases.svg"><img src="../../../../recursos/imagen.svg" alt="Ampliar Clases conceptuales del modelo del dominio v4 en SVG" height="32"></a> <a href="../diagramas/clases/clases.puml"><img src="../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Clases conceptuales del modelo del dominio v4" height="32"></a> |

</div>

La v4 corresponde al [issue #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66) y a la [revisión del 21/12/2026](../seguimiento/evolucion.md#revisión-del-21-de-diciembre). Parte de la [v3](../../v3/documentacion/dominio-v3.md), elaborada el 20/11/2026 a partir de la [sesión 01](../../../../sesiones/sesion01.md), la [discussion #14](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/14) y el [issue #16](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/16).

## Alcance y lectura

El modelo describe las encuestas de evaluación del profesorado por estudiantes: a quién se evalúa, qué se pregunta, qué respuesta se conserva y cómo se distingue su contexto académico. Es una propuesta conceptual basada en la primera sesión.

La estructura se expresa en el diagrama de clases de esta página. Los [escenarios con objetos](escenarios-v4.md) concretan dos situaciones y el diagrama de actividad explica el envío individual. El [glosario](glosario.md) fija el vocabulario, la [trazabilidad](trazabilidad-v4.md) relaciona las reglas con la minuta y la [evolución](../seguimiento/evolucion.md) permite comparar las cuatro versiones y consultar sus referencias.

La [vista simple](../README.md#vista-del-modelo) deja a la vista solo los dos datos que aclaran qué es una docencia. Aquí se añaden los demás atributos y las multiplicidades. Los paquetes agrupan el contexto académico, la participación, el calendario y las preguntas, y las respuestas anónimas.

Las relaciones se leen siguiendo las flechas. Por ejemplo, un estudiante tiene una asignación que le permite evaluar una docencia. El orden de los pasos se puede seguir en la [secuencia](#secuencia-de-una-encuesta) y en la [actividad](#envío-y-conservación).

**Docencia** indica quién imparte qué asignatura, en qué grado y durante qué semestre. Los atributos `asignatura` y `profesor` señalan a la misma Asignatura y al mismo Profesor que aparecen en las asociaciones. Si Ana imparte Programación y Bases de datos y Luis la sustituye en Programación, hay tres docencias.

**Convocatoria** es la campaña de encuestas de un semestre, con sus fechas de apertura y cierre. Dentro de ella, la **Encuesta** de cada alumno agrupa los **Cuestionarios** que le corresponden. En el [ejemplo de Ana y Luis](escenarios-v4.md#e-01), la alumna recibe una encuesta con tres cuestionarios. Todos usan la misma **PlantillaCuestionario** con las once preguntas y el enunciado de observaciones.

**AsignacionEvaluacion** relaciona directamente a un estudiante con una docencia. Al preparar la convocatoria se crea una sola asignación por cada docencia que el estudiante puede evaluar. Su `estadoEnvio` empieza como `pendiente` y pasa a `enviada` cuando se acepta el envío. Así, dos estudiantes de la misma clase pueden tener estados distintos ([S-02](trazabilidad-v4.md#s-02)).

**Evaluacion** es la respuesta anónima que se acepta al enviar un cuestionario. Pertenece a la docencia y a la convocatoria. De ahí se obtiene la plantilla con la que se respondió. El envío marca la asignación como enviada, pero la evaluación no queda ligada al estudiante, a su encuesta ni a la asignación. Ese enlace permitiría identificar al autor ([RN-03](trazabilidad-v4.md#rn-03)).

El modelo describe la separación conceptual entre participación y contenido; esta separación por sí sola no garantiza el anonimato frente a inferencias ([C-05](escenarios-v4.md#c-05 "Comprobación 05")). No se diseñan identificadores, sesiones, credenciales ni almacenamiento en esta propuesta.

## Asociaciones y multiplicidades

La multiplicidad se interpreta en el extremo junto al que aparece. `0..*` permite preparar catálogos, no haber recibido respuestas o no participar; no obliga a una persona a responder.

| Asociación                        | Lectura y justificación                                                                                                                                                                                                                                          |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Profesor — Docencia               | Cada docencia tiene 1 profesor; un profesor puede tener 0..* docencias. Se representa por separado a cada profesor que impartió clase ([RN-02](trazabilidad-v4.md#rn-02 "Regla de negocio 02")).                                                                 |
| Asignatura — Docencia             | Cada docencia corresponde a 1 asignatura; una asignatura puede aparecer en 0..* docencias de distintos profesores y periodos ([RN-02](trazabilidad-v4.md#rn-02 "Regla de negocio 02")).                                                                          |
| Grado — Docencia                  | Cada docencia se contextualiza en 1 grado; un grado tiene 0..* docencias. Se propone separar contextos para obtener resultados por grado ([S-01](trazabilidad-v4.md#s-01 "Decisión propuesta 01")).                                                              |
| Semestre — Docencia               | Cada docencia ocurre en 1 semestre; un semestre tiene 0..* docencias. La asignatura no queda ligada para siempre a ese semestre ([S-01](trazabilidad-v4.md#s-01 "Decisión propuesta 01")).                                                                       |
| Estudiante — Docencia             | Un estudiante recibe enseñanza en 0..* docencias; una docencia puede tener 0..* estudiantes. Incluye estudiantes Erasmus, aunque no reciben asignaciones de evaluación ([RN-01](trazabilidad-v4.md#rn-01 "Regla de negocio 01")).                                |
| Estudiante — AsignacionEvaluacion | Cada asignación corresponde a 1 estudiante. Un estudiante puede tener 0..* asignaciones. Los alumnos Erasmus reciben clase, pero quedan fuera de la encuesta ([RN-01](trazabilidad-v4.md#rn-01)). |
| AsignacionEvaluacion — Docencia | Cada asignación permite evaluar 1 docencia. Una docencia puede tener 0..* asignaciones, como máximo una por estudiante ([S-02](trazabilidad-v4.md#s-02)). |
| Estudiante — Encuesta | Un estudiante puede recibir varias encuestas a lo largo de los semestres, como máximo una por convocatoria. Cada encuesta corresponde a un estudiante elegible ([RN-01](trazabilidad-v4.md#rn-01)). |
| Convocatoria — Encuesta | Una convocatoria reúne las encuestas de sus estudiantes. Puede no tener ninguna si no hay alumnos elegibles. Cada encuesta pertenece a una convocatoria. |
| Encuesta — Cuestionario | Una encuesta incluye 1..* cuestionarios, uno por cada docencia que el estudiante tiene asignada en ese semestre. El mismo cuestionario puede aparecer en las encuestas de varios estudiantes ([S-02](trazabilidad-v4.md#s-02)). |
| Docencia — Cuestionario | Cada cuestionario se refiere a una docencia. Una docencia tiene como máximo un cuestionario en su semestre. Solo lo reciben quienes hayan tenido clase con ese profesor en esa asignatura y grado ([RN-02](trazabilidad-v4.md#rn-02)). |
| Semestre — Convocatoria           | Cada convocatoria es de 1 semestre; un semestre tiene 0..1 convocatoria mientras se prepara, y 1 cuando se realiza la campaña prevista. No se contemplan convocatorias extraordinarias ([RN-08](trazabilidad-v4.md#rn-08 "Regla de negocio 08")).                |
| Convocatoria — PlantillaCuestionario | Cada convocatoria usa una plantilla común. Varias convocatorias pueden reutilizarla si se mantienen los mismos enunciados ([S-03](trazabilidad-v4.md#s-03)). |
| PlantillaCuestionario — Item               | Cada plantilla contiene exactamente 11 ítems; cada ítem pertenece a 1 plantilla. Sus números son distintos y van de 1 a 11 ([RN-04](trazabilidad-v4.md#rn-04 "Regla de negocio 04")).                                                                       |
| Convocatoria — Evaluacion         | Cada evaluación aceptada pertenece a 1 convocatoria; una convocatoria recibe 0..* evaluaciones por la participación voluntaria ([RN-03](trazabilidad-v4.md#rn-03 "Regla de negocio 03")).                                                                        |
| Docencia — Evaluacion             | Cada evaluación valora 1 docencia; una docencia recibe 0..* evaluaciones anónimas. Su semestre debe coincidir con el de la convocatoria ([RN-02](trazabilidad-v4.md#rn-02 "Regla de negocio 02"), [S-01](trazabilidad-v4.md#s-01 "Decisión propuesta 01")).      |
| Evaluacion — Puntuacion           | Cada evaluación aceptada recoge exactamente 11 puntuaciones; cada puntuación pertenece a 1 evaluación. Una respuesta a medio rellenar no es una Evaluacion conservada ([RN-05](trazabilidad-v4.md#rn-05 "Regla de negocio 05")).                                 |
| Item — Puntuacion                 | Cada puntuación responde a 1 ítem; un ítem puede recibir 0..* puntuaciones. Los ítems deben ser los de la plantilla de la convocatoria y no repetirse en una evaluación ([RN-04](trazabilidad-v4.md#rn-04 "Regla de negocio 04")).                              |

## Atributos del modelo

La convocatoria puede estar preparada, abierta, cerrada o cancelada. El motivo se pide solo al cancelar, según la propuesta del [CU 13](../../../../casos-uso/detalladoCasosDeUso/cancelarConvocatoria/README.md). La encuesta se distingue por su estudiante y su convocatoria, y el cuestionario por su docencia.

En `Encuesta` y `Cuestionario` basta con esas relaciones. Los enunciados comunes están en `PlantillaCuestionario` y sus once ítems. El estado de envío se guarda en cada asignación.

## Cuestionario y resultados

Los enunciados normativos son los de la [tabla de ítems de la minuta](../../../../sesiones/sesion01.md#detalle-de-los-ítems-del-cuestionario). Los once ítems numéricos son obligatorios para enviar cada evaluación, con valores enteros entre 1 y 5. No se inventan etiquetas como «muy de acuerdo», porque no constan en la minuta. La pregunta abierta se expresa como `PlantillaCuestionario.enunciadoObservaciones` y su respuesta como `Evaluacion.observaciones [0..1]`.

Las medias, el número de valoraciones y los comentarios son información derivada de las evaluaciones, sin clases de informes ni de exportación. Para cada combinación de **convocatoria, profesor, asignatura y grado** se obtiene el conjunto de evaluaciones correspondiente. Esta agrupación conserva la independencia pedida para cada asignatura y grado.

Según la propuesta [S-04](trazabilidad-v4.md#s-04 "Decisión propuesta 04"), si ese conjunto tiene `N > 0` evaluaciones, el cálculo es:

- Número de valoraciones: `N` (número de evaluaciones, no número de puntuaciones).
- Media del ítem `j`: suma de las `N` puntuaciones del ítem `j`, dividida por `N`.
- Media global: media aritmética de las 11 medias por ítem, equivalente a promediar las `11 × N` puntuaciones, antes de redondear.
- Comentarios: observaciones presentes en esas evaluaciones, sin identificación del estudiante.

La **media del ítem 11, «Valoración global del profesor»**, se obtiene únicamente de las puntuaciones de esa pregunta. La **media global calculada** resume las puntuaciones de los once ítems según [S-04](trazabilidad-v4.md#s-04 "Decisión propuesta 04"). Son dos resultados distintos y pueden tener valores diferentes.

Con `N = 0`, el número de valoraciones es cero y las medias no tienen valor; no se dividen entre cero ni se representan como una puntuación cero ([C-06](escenarios-v4.md#c-06 "Comprobación 06")).

## Secuencia de una encuesta

<a href="../diagramas/secuencia/encuesta.svg"><img src="../diagramas/secuencia/encuesta.svg" alt="Secuencia de una encuesta desde la preparación hasta la consulta de resultados" width="1000"></a>

<a href="../diagramas/secuencia/encuesta.svg"><img src="../../../../recursos/imagen.svg" alt="Ampliar Secuencia de una encuesta desde la preparación hasta la consulta de resultados" height="32"></a> <a href="../diagramas/secuencia/encuesta.puml"><img src="../../../../recursos/codigo.svg" alt="Abrir fuente de Secuencia de una encuesta desde la preparación hasta la consulta de resultados" height="32"></a>

El alumno decide qué cuestionarios contestar. Si sale del segundo sin enviarlo, el primero sigue enviado. Al cierre, el gestor y el profesor pueden consultar los resultados a la vez, cada uno dentro de su ámbito. El ejemplo muestra un orden posible de consulta.

## Envío y conservación

<div align="center">

| [![Actividad de respuesta y envío individual](../diagramas/actividad/actividad.svg)](../diagramas/actividad/actividad.svg) |
| :-: |
| <a href="../diagramas/actividad/actividad.svg"><img src="../../../../recursos/imagen.svg" alt="Ampliar Actividad de respuesta y envío individual en SVG" height="32"></a> <a href="../diagramas/actividad/actividad.puml"><img src="../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Actividad de respuesta y envío individual" height="32"></a> |

</div>

El diagrama se limita a una evaluación individual. Si un envío contiene errores, se completan o corrigen las respuestas durante la misma sesión sin descartarlas. Una asignación pendiente puede abandonarse y retomarse empezando de nuevo; sus respuestas parciales no se conservan. El envío aceptado conserva las once puntuaciones y marca la asignación como enviada, sin enlazar participación y contenido. No hay modificación ni segundo envío. Las evaluaciones anteriores permanecen si se abandona el resto.

El cierre de convocatoria es independiente del final de esta actividad. Los resultados finales se entregan al administrador y al profesorado al mismo tiempo después del cierre.

---

[Índice del modelo](../README.md) · [Glosario →](glosario.md) · [Volver arriba](#modelo-del-dominio--v4)
