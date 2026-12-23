# Modelo del dominio · v5

[Índice del modelo](../README.md) · [Glosario](glosario.md) · [Ver la v4](../historico/v4/README.md)

La v5 surge a partir de las observaciones realizadas por Manuel Masías en la reunión del 21 de diciembre, recogidas en la [Discussion #68](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/68) y trabajadas en el [issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69).

Esta versión es una propuesta pendiente de revisión y validación con el cliente.

## Clases conceptuales

<div align="center">

| [![Modelo del dominio v5](../diagramas/clases/clases.svg)](../diagramas/clases/clases.svg) |
| :-: |
| <a href="../diagramas/clases/clases.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Modelo del dominio v5" height="32"></a> <a href="../diagramas/clases/clases.puml"><img src="../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Modelo del dominio v5" height="32"></a> [Vista simple](../diagramas/clases/clases-simple.svg) |

</div>

## Alcance y lectura

El modelo se divide en dos paquetes: contexto académico y encuestas.

El contexto académico permite conocer las docencias que recibe cada estudiante. El paquete de encuestas representa las campañas, los cuestionarios, la participación y las respuestas.

### Contexto académico

Docencia representa la impartición de una asignatura por un profesor dentro de un grado, curso académico y semestre determinados.

Un profesor puede impartir varias asignaturas y una asignatura puede ser impartida por varios profesores. Cada una de estas imparticiones se representa mediante una docencia diferente.

Esto permite evaluar por separado a los profesores titulares y sustitutos, así como diferenciar los resultados de una misma asignatura entre distintos grados.

### Encuestas

Cada estudiante elegible recibe una encuesta con los cuestionarios correspondientes a las docencias que ha recibido durante el semestre.

El cuestionario está asociado a una docencia concreta y puede formar parte de las encuestas de varios estudiantes.

La campaña agrupa las encuestas y cuestionarios de un semestre y establece el periodo durante el que pueden responderse.

### Participación

Participacion es una clase de asociación entre Encuesta y Cuestionario.

Su atributo estadoEnvio permite conocer si un cuestionario está pendiente o ha sido enviado por un estudiante concreto.

Este concepto permite evitar envíos duplicados, consultar el progreso individual y determinar qué estudiantes deben recibir recordatorios.

La propuesta limita la consulta de participación del gestor a datos agregados. Queda pendiente confirmar este alcance con David y distinguirlo del acceso del administrador a todas las respuestas anónimas previsto en [RN-11](trazabilidad-v5.md#rn-11).

### Preguntas y respuestas

Cada cuestionario contiene once preguntas numéricas obligatorias y una pregunta abierta opcional.

Provisionalmente, cada cuestionario contiene sus propios objetos Pregunta. La posible reutilización de las preguntas entre diferentes cuestionarios queda pendiente de aclaración.

Cada respuesta está asociada a una pregunta y no contiene ninguna relación con el estudiante o su participación.

Se propone conservar las respuestas independientemente, sin agruparlas por envío. Esta decisión queda pendiente de validación con el cliente.

## Asociaciones y multiplicidades

| Asociación | Justificación |
| --- | --- |
| Docencia - Profesor | Cada docencia es impartida por un profesor. Un profesor puede impartir varias docencias. |
| Docencia - Asignatura | Cada docencia corresponde a una asignatura. |
| Docencia - Grado | Cada docencia se desarrolla dentro de un grado determinado. |
| Docencia - CursoAcademico | Cada docencia pertenece a un curso académico. |
| Estudiante - Docencia | Un estudiante puede recibir varias docencias y una docencia puede ser recibida por varios estudiantes. |
| Estudiante - Encuesta | Cada encuesta corresponde a un estudiante. Un estudiante puede recibir varias encuestas a lo largo de su vida académica. |
| CursoAcademico - Campaña | Un curso académico puede comprender hasta dos campañas, una por semestre. |
| Campaña - Encuesta | Una campaña agrupa las encuestas de los estudiantes elegibles. |
| Campaña - Cuestionario | Una campaña ofrece los cuestionarios correspondientes a las docencias evaluadas. |
| Encuesta - Cuestionario | Una encuesta contiene uno o varios cuestionarios. Un cuestionario puede aparecer en varias encuestas. |
| Cuestionario - Docencia | Cada cuestionario permite valorar una docencia concreta. La multiplicidad propuesta de cero o un cuestionario por docencia está pendiente de revisión. |
| Cuestionario - Pregunta | Cada cuestionario contiene doce preguntas. |
| Pregunta - Respuesta | Una pregunta puede recoger varias respuestas anónimas. |

Por cada asociación entre una encuesta y un cuestionario existe una única Participacion.

## Atributos del modelo

Los atributos representan información significativa para el dominio.

- Estudiante.esErasmus determina su exclusión de las encuestas.
- Docencia.semestre identifica su periodo de impartición.
- Campaña establece las fechas y el estado del periodo de evaluación.
- Participacion.estadoEnvio distingue cuestionarios pendientes y enviados.
- Pregunta identifica el enunciado, tipo y obligatoriedad de cada cuestión.
- Respuesta.valor representa una puntuación numérica o un comentario.

## Cuestionario y resultados

Las once preguntas numéricas admiten valores enteros de 1 a 5. La pregunta abierta permite incluir observaciones de forma opcional.

La participación es voluntaria, pero para enviar un cuestionario deben responderse todas sus preguntas obligatorias.

El cálculo propuesto en [S-04](trazabilidad-v5.md#s-04) ofrece los siguientes resultados por campaña y docencia.

- Número de valoraciones aceptadas.
- Media de cada pregunta numérica.
- Media global de las once medias.
- Observaciones anónimas.

El número de valoraciones puede obtenerse contando las respuestas de cualquiera de las preguntas obligatorias, siempre que cada envío aceptado aporte exactamente una respuesta a cada una.

Si no existen valoraciones, las medias quedan sin valor.

La fórmula de la media global se mantiene como propuesta pendiente de validación. No debe confundirse con la media de la pregunta 11.

## Envío y conservación

<div align="center">

| [![Diagrama de actividad](../diagramas/actividad/actividad.svg)](../diagramas/actividad/actividad.svg) |
| :-: |
| <a href="../diagramas/actividad/actividad.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Diagrama de actividad" height="32"></a> <a href="../diagramas/actividad/actividad.puml"><img src="../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Diagrama de actividad" height="32"></a> |

</div>

Al aceptar un envío se conservan todas sus respuestas y se actualiza el estado de participación como un único hecho de negocio ([RN-05](trazabilidad-v5.md#rn-05)). La propuesta de conservar después las respuestas por separado ([S-05](trazabilidad-v5.md#s-05)) implica que el modelo no permite reconstruir el envío para comprobar a posteriori si estaba completo.

No se establece ningún vínculo de autoría entre las respuestas y la participación.

Si el estudiante abandona el cuestionario sin enviarlo, sus respuestas parciales no se conservan y la participación permanece pendiente.

Los cuestionarios enviados no pueden modificarse ni volver a enviarse.

## Secuencia de una encuesta

<div align="center">

| [![Secuencia de una encuesta](../diagramas/secuencia/encuesta.svg)](../diagramas/secuencia/encuesta.svg) |
| :-: |
| <a href="../diagramas/secuencia/encuesta.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Secuencia de una encuesta" height="32"></a> <a href="../diagramas/secuencia/encuesta.puml"><img src="../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Secuencia de una encuesta" height="32"></a> |

</div>

Los estudiantes reciben las notificaciones correspondientes y pueden responder a los cuestionarios durante el periodo establecido.

Una vez cerrada la campaña, los resultados finales están disponibles simultáneamente para el gestor y los profesores evaluados.

## Anonimato

El modelo separa el control de participación del contenido de las respuestas.

Esta separación evita almacenar una relación directa de autoría, pero no garantiza por sí sola el anonimato frente a inferencias, especialmente cuando existen pocos participantes.

## Pendiente de validación

- Confirmar si los enunciados comunes de [RN-04](trazabilidad-v5.md#rn-04) se mantienen en todas las campañas.
- Confirmar si las preguntas pueden modificarse entre campañas.
- Confirmar cómo se proporcionan y gestionan las preguntas.
- Confirmar si es necesario conservar agrupadas las respuestas de un mismo envío.
- Revisar la relación entre Cuestionario y Docencia propuesta por el profesor.
- Validar el término Campaña y las multiplicidades propuestas.
- Confirmar la fórmula de la media global y el acceso del gestor a los datos de participación.

Véanse las [cuestiones pendientes para David](trazabilidad-v5.md#pendiente-de-confirmar-con-david).

---

[Índice del modelo](../README.md) · [Glosario](glosario.md) · [Escenarios](escenarios-v5.md)
