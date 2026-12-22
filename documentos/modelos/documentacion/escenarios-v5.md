# Escenarios y comprobación del modelo · v5

[Índice del modelo](../README.md) · [Glosario](glosario.md) · [Reglas y decisiones](trazabilidad-v5.md) · [Ver la v4](../historico/v4/documentacion/escenarios-v4.md)

Los siguientes escenarios utilizan datos ficticios para comprobar el funcionamiento del modelo del dominio.

<a id="e-01"></a>

## E-01 · Dos asignaturas, sustitución y abandono

<div align="center">

| [![Escenario de participación](../diagramas/objetos/objetos-01.svg)](../diagramas/objetos/objetos-01.svg) |
| :-: |
| <a href="../diagramas/objetos/objetos-01.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Escenario de participación" height="32"></a> <a href="../diagramas/objetos/objetos-01.puml"><img src="../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Escenario de participación" height="32"></a> |

</div>

Este caso ilustra la evaluación por separado de titulares y sustitutos de [RN-02](trazabilidad-v5.md#rn-02) y el estado de envío de [S-02](trazabilidad-v5.md#s-02).

Una estudiante recibe docencia de Ana en Programación y Bases de datos. Durante el semestre, Luis sustituye a Ana en Programación.

La estudiante recibe una encuesta con tres cuestionarios:

| Profesor | Asignatura | Estado de participación |
| --- | --- | --- |
| Ana | Programación | Enviada |
| Ana | Bases de datos | Pendiente |
| Luis | Programación | Pendiente |

La estudiante ha enviado el primer cuestionario y ha abandonado el segundo sin completarlo.

Las respuestas del primero se conservan anónimamente y las respuestas parciales del segundo se descartan.

La clase de asociación Participacion permite distinguir el estado de cada cuestionario sin establecer ninguna relación con las respuestas.

Mientras la campaña siga abierta, la estudiante puede recibir recordatorios por los cuestionarios pendientes.

<a id="e-02"></a>

## E-02 · Contenido anónimo y separación por grado

<div align="center">

| [![Escenario de respuestas anónimas](../diagramas/objetos/objetos-02.svg)](../diagramas/objetos/objetos-02.svg) |
| :-: |
| <a href="../diagramas/objetos/objetos-02.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Escenario de respuestas anónimas" height="32"></a> <a href="../diagramas/objetos/objetos-02.puml"><img src="../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Escenario de respuestas anónimas" height="32"></a> |

</div>

Este caso ilustra la separación por grado de [RN-07](trazabilidad-v5.md#rn-07) y la conservación propuesta en [S-05](trazabilidad-v5.md#s-05).

Ana imparte Estadística en los grados de Informática y ADE durante el mismo semestre.

Se representan dos docencias diferentes, cada una con su cuestionario.

En el siguiente ejemplo se ha recibido una valoración completa en cada grado. Las columnas muestran los valores recogidos por cada pregunta, no objetos que agrupen respuestas individuales.

| Pregunta | Informática | ADE |
| --- | --- | --- |
| 1 | 4 | 2 |
| 2 | 5 | 3 |
| 3 | 4 | 3 |
| 4 | 4 | 2 |
| 5 | 5 | 3 |
| 6 | 4 | 3 |
| 7 | 4 | 2 |
| 8 | 5 | 3 |
| 9 | 4 | 3 |
| 10 | 4 | 2 |
| 11 | 5 | 3 |
| Observaciones | Ejemplos útiles | Sin respuesta |

Los resultados se calculan independientemente para cada grado. El ejemplo utiliza la media de las once medias propuesta en [S-04](trazabilidad-v5.md#s-04), pendiente de validación.

- Informática: una valoración y media global aproximada de 4,36.
- ADE: una valoración y media global aproximada de 2,64.

El diagrama únicamente representa la primera pregunta de cada cuestionario para facilitar la lectura.

Las respuestas no contienen ninguna relación de autoría con los estudiantes. En grupos pequeños puede existir riesgo de identificación indirecta.

## Comprobaciones de consistencia

| ID | Situación | Resultado esperado | Referencias |
| --- | --- | --- | --- |
| <a id="c-01"></a>C-01 | Un estudiante Erasmus recibe docencia. | No recibe encuesta ni cuestionarios. | [RN-01](trazabilidad-v5.md#rn-01) |
| <a id="c-02"></a>C-02 | Un estudiante intenta enviar diez respuestas obligatorias o puntuaciones inválidas. | El envío no se acepta. | [RN-04](trazabilidad-v5.md#rn-04) |
| <a id="c-03"></a>C-03 | Un estudiante envía un cuestionario y abandona otro. | Se conserva el primero. El segundo permanece pendiente. | [RN-05](trazabilidad-v5.md#rn-05), [S-02](trazabilidad-v5.md#s-02) |
| <a id="c-04"></a>C-04 | Se intenta modificar o reenviar un cuestionario enviado. | No se admite otro envío. | [RN-06](trazabilidad-v5.md#rn-06), [S-02](trazabilidad-v5.md#s-02) |
| <a id="c-05"></a>C-05 | Se intenta identificar al autor de una respuesta. | No existe una relación directa de autoría. Se propone que el gestor solo consulte participación agregada, pendiente de confirmación con David. | [RN-03](trazabilidad-v5.md#rn-03), [RN-11](trazabilidad-v5.md#rn-11), [S-05](trazabilidad-v5.md#s-05) |
| <a id="c-06"></a>C-06 | Un profesor imparte una asignatura en varios grados o no recibe respuestas. | Los resultados se separan por grado. Sin valoraciones no se calculan medias. | [RN-07](trazabilidad-v5.md#rn-07), [S-04](trazabilidad-v5.md#s-04) |
| <a id="c-07"></a>C-07 | Se intenta responder después del cierre. | El envío se rechaza y cesan los recordatorios. | [RN-08](trazabilidad-v5.md#rn-08), [RN-09](trazabilidad-v5.md#rn-09) |
| <a id="c-08"></a>C-08 | Se intenta modificar las preguntas durante una campaña abierta. | Se mantienen las preguntas fijadas antes de su lanzamiento. | [RN-04](trazabilidad-v5.md#rn-04), [S-03](trazabilidad-v5.md#s-03) |
| <a id="c-09"></a>C-09 | Se incluye un cuestionario de una docencia de otro semestre o curso académico. | La asociación no es válida. | [S-01](trazabilidad-v5.md#s-01), [S-06](trazabilidad-v5.md#s-06) |

Estas comprobaciones son criterios de revisión conceptual, no pruebas de una aplicación implementada.

---

[Índice del modelo](../README.md) · [Glosario](glosario.md) · [Reglas y decisiones](trazabilidad-v5.md)
