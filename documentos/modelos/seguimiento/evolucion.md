# Evolución del modelo del dominio

[Índice del modelo](../README.md) · [← Reglas y decisiones](../documentacion/trazabilidad-v5.md) · [Uso de IA →](../../AI-uso.md#preparación-del-modelo-del-dominio-v5)

La [v5](../documentacion/dominio-v5.md) está pendiente de revisión y validación con David. La [v4](../historico/v4/README.md) conserva el modelo previo a esta revisión.

## Versiones y evidencia

| Versión | Evidencia original                                                                                                                                                                                                                                      | Artefactos y situación                                                                                                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| v1      | [Issue #8](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/8), [commit aa93fa7](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/aa93fa78f59a17c95670d932ddb26ebf58cecece), [PR #9](https://github.com/Raultascon/26-27-IdSw1-SDR/pull/9).     | [PUML recuperado](../historico/v1/dominio-v1.puml), [SVG original](../historico/v1/dominio-v1.svg), [glosario original](../historico/v1/glosario.md). Copias exactas del commit de creación.                      |
| v2      | [Issue #12](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/12), [commit 71298ae](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/71298ae44a8dc99bd5cab9b9c6fbfc7701697fd2), [PR #13](https://github.com/Raultascon/26-27-IdSw1-SDR/pull/13). | [PUML](../historico/v2/dominio-v2.puml) y [SVG](../historico/v2/dominio-v2.svg) conservados en el histórico de v2; [glosario v2](../historico/v2/glosario.md) preservado antes de actualizar el glosario vigente. |
| v3 | [Discussion #14](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/14), [issue #16](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/16) y [estado previo al #66](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/33b251b0331fbf48185dc4e1fb14b3b0c1795d1c). | [Guía v3](../historico/v3/README.md) · [Clases](../historico/v3/diagramas/clases/clases.svg) · [PlantUML](../historico/v3/diagramas/clases/clases.puml) · [Glosario](../historico/v3/documentacion/glosario.md) · [Reglas](../historico/v3/documentacion/trazabilidad-v3.md) |
| v4 | [Discussion #64](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/64), [issue #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66) y [PR #67](https://github.com/Raultascon/26-27-IdSw1-SDR/pull/67). | [Vista simple](../historico/v4/README.md#vista-del-modelo) · [Modelo detallado](../historico/v4/documentacion/dominio-v4.md) · [Secuencia](../historico/v4/documentacion/dominio-v4.md#secuencia-de-una-encuesta) · [Glosario](../historico/v4/documentacion/glosario.md) · [Reglas](../historico/v4/documentacion/trazabilidad-v4.md) |
| v5 | [Issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69) · Pendiente de validación. | [Vista simple](../README.md#vista-del-modelo) · [Modelo detallado](../documentacion/dominio-v5.md) · [Glosario](../documentacion/glosario.md) · [Escenarios](../documentacion/escenarios-v5.md) · [Reglas](../documentacion/trazabilidad-v5.md) |

### Revisión del modelo v5

La v5 parte de las observaciones realizadas por Manuel Masías en la reunión del 21 de diciembre, recogidas en la [Discussion #68](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/68).

Las modificaciones se desarrollan en el [issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69).

La [v4 archivada](../historico/v4/README.md) corresponde al [commit 7841ee0](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/7841ee03f8e57ad5512f4cc860f932c4375f3df8).

#### Cambios de v4 a v5

| v4 | v5 | Justificación |
| --- | --- | --- |
| Semestre | CursoAcademico | Se representa el curso académico y se mantiene el semestre como atributo. |
| Convocatoria | Campaña | Se propone un término menos ambiguo. |
| AsignacionEvaluacion | Participacion | El estado de envío pasa a formar parte de la asociación entre Encuesta y Cuestionario. |
| PlantillaCuestionario | Eliminada provisionalmente | Se simplifica la estructura mientras se confirma la gestión de las preguntas. |
| Item | Pregunta | Permite representar tanto preguntas numéricas como abiertas. |
| Puntuacion | Respuesta | Permite representar puntuaciones y observaciones. |
| Evaluacion | Eliminada provisionalmente | Se propone conservar las respuestas de manera independiente. |
| Cuatro paquetes | Dos paquetes | Se simplifica la organización visual del modelo. |

La v4 estaba formada por 14 clases. La v5 propone 12, incluyendo Participacion como clase de asociación.

Se ha tomado como referencia el uso de clases de asociación en el [modelo del dominio de pyCelda](https://github.com/mmasias/pyCeldaPublico).

El modelo mantiene la separación entre el control de participación y el contenido anónimo de las respuestas.

#### Pendiente de validación

- Gestión y reutilización de las preguntas.
- Conservación agrupada o independiente de las respuestas.
- Denominación de Campaña.
- Relación entre Cuestionario y Docencia.
- Revisión de las multiplicidades propuestas.

El cálculo de la media global y el acceso del gestor a la participación también figuran entre las [cuestiones pendientes para David](../documentacion/trazabilidad-v5.md#pendiente-de-confirmar-con-david).

### Revisión del 21 de diciembre

A partir de la [revisión con el profesor](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/64) y del [issue #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66), separamos la [vista simple](../historico/v4/README.md#vista-del-modelo) de la [detallada](../historico/v4/documentacion/dominio-v4.md#clases-conceptuales). Tomamos como referencia el [modelo de pyCelda](https://github.com/mmasias/pyCeldaPublico/tree/77dde580af89af3112b1b603bcfd26e8d4f7b781/RUP/00-modelo-del-dominio) para organizar los conceptos en paquetes.

La [secuencia](../historico/v4/documentacion/dominio-v4.md#secuencia-de-una-encuesta) muestra cómo se pasa de una encuesta con varios cuestionarios a envíos independientes. Mantenemos las referencias de v3 para poder seguir las mismas reglas y escenarios.

| En la v3 | En la v4 |
| --- | --- |
| Un diagrama de clases agrupado por colores. | Dos vistas por paquetes. La simple solo muestra los atributos de Docencia. |
| Cuestionario representaba la plantilla común. La encuesta se deducía de las asignaciones. | Encuesta agrupa los cuestionarios de cada alumno. PlantillaCuestionario reúne los enunciados comunes. |
| Una asignación relacionaba estudiante y docencia. | Se mantiene la relación directa de AsignacionEvaluacion con Estudiante y Docencia. Cada asignación indica si el estudiante ya ha enviado el cuestionario de esa docencia. La respuesta anónima sigue separada. |
| La actividad explicaba el envío de una evaluación. | La secuencia añade el recorrido completo, desde la preparación hasta la consulta de resultados. |

Para comparar el mismo ejemplo, consulta la sustitución de Ana en la [v3](../historico/v3/documentacion/escenarios-v3.md#e-01) y en la [v4](../historico/v4/documentacion/escenarios-v4.md#e-01).

### Commits principales de v3

- Modelo conceptual y glosario: [`431cb3d`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/431cb3db5ca17d9ef5feecb8b18e8de1922e0be6).
- Escenarios y reglas trazables: [`aab2ca0`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/aab2ca06d6aba8775ce2154670b967f9bf1118d6).
- Organización de la carpeta y revisión de la redacción: [`ddd5cf7`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/ddd5cf7a3c25d453bf0af5e63db7aa0d72a95128) · [Versión integrada `146c662`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/146c662de17cb2e72d9949f4847256227c243c5d).
- Enlaces entre referencias: [`4e8ff72`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/4e8ff729dbeb96db02582e8605f72472bb1eee88) · [Versión integrada `0f8fb0d`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/0f8fb0d6557c7f3d0770d2284e4a02398c5a88f4).

El commit de v2 eliminó los archivos de v1. Recuperarlos en `documentos/modelos/historico/v1/` permite comparar sin reescribir el historial ni alterar la autoría original. Su contenido, incluidas agregaciones y composiciones antiguas, se conserva como evidencia histórica: **v3 no utiliza esas relaciones**. No se regeneran las imágenes antiguas ni se corrigen sus errores retrospectivamente.

El registro central conserva las entradas de IA de [v1](../../AI-uso.md#modelo-del-dominio-v1) y [v3](../../AI-uso.md#modelo-del-dominio-v3). En el [índice del registro](../../AI-uso.md#índice) se pueden consultar también las revisiones posteriores.

## Revisión de v1 y v2

| Aspecto observado                                                                                                                              | Consecuencia                                                                                                | Cambio en v3                                                                                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| v1 utiliza relaciones de parte–todo para acciones como entrar, consultar o responder y apenas expresa multiplicidades.                         | Mezcla el vocabulario del dominio con navegación y operaciones; dificulta verificar cardinalidades.         | Asociaciones simples con nombres y multiplicidades justificadas. Las capacidades se documentan como reglas.                                                                                       |
| v2 añade multiplicidades y vincula las valoraciones a los ítems.                                                                               | Mejora la precisión respecto a v1; esa intención se conserva.                                               | Se explicita además que los once ítems de una evaluación son distintos y pertenecen al cuestionario de su convocatoria.                                                                           |
| En v2 se puede recorrer Estudiante → EncuestaSemestral → EvaluacionDocente.                                                                    | El contenido tiene un vínculo de autoría, contrario al anonimato recogido en la minuta.                     | Separación conceptual entre AsignacionEvaluacion y Evaluacion.                                                                                                                                    |
| EstudianteOrdinario/Erasmus y ProfesorFijo/Temporal introducen cuatro subclases sin diferencias estructurales suficientes en sus evaluaciones. | Añaden complejidad e inducen a tratar las sustituciones como jerarquía de tipos.                            | Estudiante con condición Erasmus; Profesor único y varias Docencia para las imparticiones.                                                                                                        |
| Semestre organiza directamente Asignatura en v2.                                                                                               | Puede interpretarse que una materia del catálogo pertenece a un único semestre.                             | Semestre sitúa Docencia; Asignatura conserva su identidad independiente.                                                                                                                          |
| ResumenDocente tiene grado, pero la evaluación no determina inequívocamente el grado de la docencia mediante sus asociaciones.                 | La procedencia de la agrupación de resultados queda insuficientemente expresada.                            | Grado forma parte del contexto de Docencia, según [S-01](../historico/v3/documentacion/trazabilidad-v3.md#s-01 "Decisión propuesta 01").                                                                       |
| Los resúmenes, medias, comentario, pregunta abierta y calendario aparecen como numerosas clases.                                               | Mezcla información derivada con contenido básico y amplía el diagrama sin aportar siempre identidad propia. | Resultados derivados; observaciones y fechas como atributos. Se conserva su significado en reglas y glosario.                                                                                     |
| La escala añade etiquetas de acuerdo/desacuerdo no especificadas; el glosario presenta la semana 10 como fija.                                 | Convierte interpretaciones en requisitos.                                                                   | Valores 1..5 sin etiquetas añadidas y fechas configurables. Fórmulas y ambigüedades se marcan como propuestas.                                                                                    |
| No había escenarios de objetos ni vista dinámica del envío.                                                                                    | Era difícil contrastar los casos de sustitución y abandono con la estructura.                               | [E-01](../historico/v3/documentacion/escenarios-v3.md#e-01 "Escenario 01"), [E-02](../historico/v3/documentacion/escenarios-v3.md#e-02 "Escenario 02") y actividad de envío individual, con comprobaciones de consistencia. |

## Referencias consultadas y aplicación

Consulta realizada el 20/11/2026. Las referencias orientan la forma de trabajar; la fuente de requisitos de este proyecto sigue siendo su propia minuta.

| Referencia                                                                                                                        | Qué aporta                                                                                                            | Aplicación y límites                                                                                                                                                                         |
| --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Repositorio de la asignatura 26–27: «A día de hoy»](https://github.com/mmasias/26-27-idsw1/blob/main/temario/aDiaDeHoy.md)       | Sitúa el modelo del dominio entre los contenidos trabajados.                                                          | Se mantiene el alcance inicial. No se presupone que el equipo deba entregar ya todas las disciplinas o fases.                                                                                |
| [Apuntes generales: modelo del dominio](https://github.com/mmasias/idsw1/blob/main/temario/contenidos/00004-MdD.md)               | Conceptos del mundo real, asociaciones necesarias, atributos relevantes, distintas vistas y revisión de consistencia. | Lenguaje conceptual, ausencia de claves y métodos técnicos, estructura mínima justificada.                                                                                                   |
| [Apuntes generales: disciplina de requisitos](https://github.com/mmasias/idsw1/blob/main/temario/00003-disciplinaDeRequisitos.md) | Distingue encontrar, priorizar, detallar y prototipar casos de uso.                                                   | No se amplía el issue #16 al trabajo de casos de uso del #15.                                                                                                                                |
| [Rúbrica de MdD del repositorio 25–26](https://github.com/mmasias/25-26-IdSw1-SdR/blob/main/documents/l%27Rubrica.MdD.md)         | Glosario, dos escenarios, vista dinámica y validación explícita.                                                      | Se añaden las vistas y se reconoce que falta validación. Se consulta como referencia histórica, no como confirmación de los criterios vigentes de 26–27.                                     |
| [Rúbrica de trazabilidad 25–26](https://github.com/mmasias/25-26-IdSw1-SdR/blob/main/documents/l%27Rubrica.T.md)                  | Historia Git, issues, PR y referencias entre artefactos.                                                              | Se enlaza evidencia real y se explica la evolución sin fabricar aprobaciones, reuniones o actividad retroactiva.                                                                             |
| [Modelo de Martín López](https://github.com/martinlopez7/25-26-IdSw1-SdR/tree/main/documents/modelos/diagramas)                   | Separación de clases, objetos y estados, más explicación de cardinalidades.                                           | Se adopta la separación de vistas y sus fuentes/SVG. Su dominio es generación de exámenes: no se trasladan sus entidades, multiplicidades, claves de corrección ni estructura de navegación. |

El ejemplo de Martín es útil como organización, pero no es una plantilla semántica: por ejemplo, sus supuestos sobre un profesor por asignatura no encajan con nuestra minuta. Sus asociaciones y la tabla de cardinalidades tampoco deben copiarse sin contrastarlas.

## Qué faltaba y qué queda para después

Esta tabla recoge el estado al preparar la v3 del modelo. El [estado de los entregables](../../../README.md#estado-de-los-entregables) incluye el trabajo posterior.

| Elemento observado en las referencias                         | Situación tras esta propuesta                                                                                                                                        |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Glosario consistente con las clases.                          | Actualizado para los conceptos de la primera propuesta de v3, los términos derivados y los nombres propuestos.                                                                                |
| Multiplicidades explicadas y decisiones visibles.             | Documentadas en v3, separando reglas y decisiones propuestas.                                                                                                        |
| Dos escenarios de objetos y vista dinámica.                   | Añadidos con datos ficticios y omisiones gráficas expresas. Se elige actividad porque explica mejor el abandono y el envío que un simple estado «pendiente/enviada». |
| Evolución verificable y fuentes editables.                    | v1 recuperada, v2 conservada y v3 acompañada de PUML/SVG.                                                                                                            |
| Validación explícita del cliente.                             | Sigue pendiente. La aprobación interna para trabajar en el issue #16 no equivale a validar el modelo.                                                                |
| Encontrar, priorizar, detallar y prototipar casos de uso.     | La identificación comenzó en el [issue #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15). El trabajo posterior se recoge en la [guía de casos de uso](../../casos-uso/README.md), fuera del alcance del modelo del dominio.                                                   |
| Navegación, índices generales y presentación del repositorio. | El [README del modelo](../README.md) contiene la guía de lectura del modelo. La [portada del repositorio](../../../README.md) conservaba entonces su contenido original.                       |

La v4 mantiene las asociaciones simples de la v3. En las dos vistas, las flechas y los verbos indican cómo leer cada relación. La vista detallada añade los atributos y las multiplicidades en ambos extremos.

---

[Índice del modelo](../README.md) · [← Reglas y decisiones](../documentacion/trazabilidad-v5.md) · [Uso de IA →](../../AI-uso.md#preparación-del-modelo-del-dominio-v5) · [Volver arriba](#evolución-del-modelo-del-dominio)
