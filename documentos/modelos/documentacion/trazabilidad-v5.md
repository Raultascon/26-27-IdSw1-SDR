# Reglas y trazabilidad · v5

[Índice del modelo](../README.md) · [Escenarios](escenarios-v5.md) · [Evolución](../seguimiento/evolucion.md) · [Ver la v4](../historico/v4/documentacion/trazabilidad-v4.md)

Las reglas del negocio proceden de la [sesión 01](../../sesiones/sesion01.md). Las modificaciones del modelo se trabajan en el [issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69), a partir de la [Discussion #68](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/68).

RN identifica las reglas del negocio y S las decisiones propuestas por el equipo. Los [escenarios](escenarios-v5.md#e-01) y las [comprobaciones de consistencia](escenarios-v5.md#comprobaciones-de-consistencia) enlazan con las reglas y decisiones que ilustran.

## Reglas del negocio

| ID | Regla | Representación en la v5 | Fuente |
| --- | --- | --- | --- |
| <a id="rn-01"></a>RN-01 | La encuesta se personaliza según las asignaturas del estudiante. Se excluye a los estudiantes Erasmus. | Estudiante, Docencia y Encuesta. | [§1](../../sesiones/sesion01.md#1-ideas-generales-y-prioridades) y [§2](../../sesiones/sesion01.md#2-profesores-alumnos-y-asignaturas). |
| <a id="rn-02"></a>RN-02 | Se evalúa por separado a cada profesor y asignatura, incluidos los sustitutos. | Cada cuestionario valora una docencia concreta. | [§2](../../sesiones/sesion01.md#2-profesores-alumnos-y-asignaturas). |
| <a id="rn-03"></a>RN-03 | La participación es voluntaria y las respuestas son anónimas. | Separación entre Participacion y Respuesta. | [§1](../../sesiones/sesion01.md#1-ideas-generales-y-prioridades) y [§3](../../sesiones/sesion01.md#3-cuestionarios-respuestas-y-conservación-del-progreso). |
| <a id="rn-04"></a>RN-04 | Cuestionario común con once preguntas obligatorias de 1 a 5 y una pregunta abierta opcional, fijado antes del lanzamiento. | Pregunta y Respuesta. Se mantiene provisionalmente la composición con Cuestionario. | [§2](../../sesiones/sesion01.md#2-profesores-alumnos-y-asignaturas) y [preguntas de la minuta](../../sesiones/sesion01.md#detalle-de-los-ítems-del-cuestionario). |
| <a id="rn-05"></a>RN-05 | Se conservan los cuestionarios enviados y se descartan las respuestas parciales al abandonar. | La aceptación del envío y la actualización de Participacion se realizan conjuntamente. La conservación posterior se propone en [S-05](#s-05). | [§3](../../sesiones/sesion01.md#3-cuestionarios-respuestas-y-conservación-del-progreso). |
| <a id="rn-06"></a>RN-06 | Las valoraciones enviadas no pueden modificarse. | El estado de participación pasa a enviada y no permite otro envío. | [§3](../../sesiones/sesion01.md#3-cuestionarios-respuestas-y-conservación-del-progreso). |
| <a id="rn-07"></a>RN-07 | Los resultados incluyen once medias, media global, número de valoraciones y comentarios, separados por grado. | Respuesta, Pregunta, Cuestionario y Docencia. | [§5](../../sesiones/sesion01.md#5-resultados-medias-y-visualización). |
| <a id="rn-08"></a>RN-08 | Existe una campaña por semestre, habitualmente en la semana 10 y durante una semana. El gestor fija las fechas. | CursoAcademico y Campaña. | [§4](../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones). |
| <a id="rn-09"></a>RN-09 | Se notifica por campus y correo. El aviso del campus se mantiene hasta completar la encuesta o cerrar el plazo. | Estados de Participacion y Campaña. | [§4](../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones). |
| <a id="rn-10"></a>RN-10 | Los resultados finales se entregan simultáneamente al administrador y a los profesores evaluados. | Cierre de Campaña. | [§5](../../sesiones/sesion01.md#5-resultados-medias-y-visualización). |
| <a id="rn-11"></a>RN-11 | El administrador consulta todas las respuestas. Se prefiere no permitir su borrado ni bloquear comentarios. | Consulta de resultados anónimos. | [§6](../../sesiones/sesion01.md#6-administración-y-control). |
| <a id="rn-12"></a>RN-12 | Se exportan resultados a PDF y Excel. No se mide el tiempo de respuesta. Se simula la integración con Panal o campus y la evaluación posterior queda fuera del alcance. | Exportación de resultados derivados, sin clases adicionales. | [§5](../../sesiones/sesion01.md#5-resultados-medias-y-visualización) y [§7](../../sesiones/sesion01.md#7-integración-y-herramientas). |

## Decisiones propuestas y restricciones de consistencia

| ID | Decisión | Justificación |
| --- | --- | --- |
| <a id="s-01"></a>S-01 | Docencia representa la combinación de profesor, asignatura, grado, curso académico y semestre. | Permite diferenciar las imparticiones y sus resultados. |
| <a id="s-02"></a>S-02 | Existe una Participacion por cada vínculo entre Encuesta y Cuestionario. | Permite conocer el estado de envío sin vincularlo con las respuestas. |
| <a id="s-03"></a>S-03 | Cada cuestionario contiene sus propios objetos Pregunta, con los enunciados comunes previstos en la minuta. | Permite conservar el contexto de cada respuesta. Pendiente de confirmar la gestión de las preguntas. |
| <a id="s-04"></a>S-04 | Los resultados se calculan por campaña y docencia mediante medias aritméticas. | Se propone calcular la media global como la media de las once medias por pregunta. Pendiente de validación. |
| <a id="s-05"></a>S-05 | Las respuestas se conservan de forma independiente, sin agruparlas por envío. | Simplifica el modelo y permite calcular los resultados solicitados. Pendiente de validación. |
| <a id="s-06"></a>S-06 | Campaña sustituye a Convocatoria y contiene el semestre. | Evita la ambigüedad del término anterior y mantiene el contexto temporal. |

### Restricciones

- La fecha de apertura debe ser anterior a la fecha de cierre.
- Solo puede existir una campaña por curso académico y semestre.
- Cada estudiante recibe como máximo una encuesta por campaña.
- Cada encuesta incluye un cuestionario por cada docencia elegible recibida en el periodo correspondiente.
- La encuesta y todos sus cuestionarios pertenecen a la misma campaña.
- La docencia valorada y su campaña corresponden al mismo curso académico y semestre.
- Cada cuestionario contiene once preguntas numéricas obligatorias y una abierta opcional.
- Cada envío válido aporta una respuesta a cada pregunta obligatoria y, opcionalmente, una respuesta abierta.
- Las respuestas de un envío aceptado y su cambio de estado se conservan conjuntamente o no se conserva ninguno.
- No se permite modificar ni repetir un envío aceptado.
- No existe un vínculo de autoría entre Respuesta y Participacion.
- El gestor no accede a los nombres de quienes han participado ni a sus estados individuales. Esta restricción recoge una aclaración del equipo pendiente de documentar formalmente con el cliente.

## Pendiente de confirmar con David

- Si los enunciados comunes de [RN-04](#rn-04) se mantienen en todas las campañas y cómo pueden modificarse.
- Si existe una plantilla gestionada dentro o fuera del sistema.
- Si es necesario conservar agrupadas las respuestas de un mismo envío.
- Cómo se calcula la media global de [RN-07](#rn-07) y cómo se distingue de la valoración de la pregunta 11.
- Si el gestor solo consulta la participación agregada y cómo se distingue esta consulta del acceso a todas las respuestas anónimas de [RN-11](#rn-11).
- Si una docencia puede tener más de un cuestionario. La multiplicidad propuesta es 0..1.
- Validación del término Campaña, de las demás multiplicidades y de las restricciones propuestas.

---

[Índice del modelo](../README.md) · [Escenarios](escenarios-v5.md) · [Evolución](../seguimiento/evolucion.md)
