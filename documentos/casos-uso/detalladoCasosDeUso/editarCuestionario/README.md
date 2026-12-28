# CU 9 · Editar cuestionario

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/editarCuestionario/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #34](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/34) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/configurarCuestionario/README.md)

## Diagrama de especificación

<div align="center">

| [![Detalle de editarCuestionario()](editarCuestionario.svg)](editarCuestionario.svg) |
| :-: |
| <a href="editarCuestionario.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de editarCuestionario() en SVG" height="32"></a> <a href="editarCuestionario.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de editarCuestionario()" height="32"></a> |

</div>

Antes de preparar la convocatoria del semestre, el gestor revisa las preguntas que recibirán los alumnos. En Informática y en ADE se usa la misma plantilla, aunque cada alumno evalúe a profesores distintos.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `editarCuestionario()` · Prioridad media |
| Actor | Gestor de ordenación académica |
| Objetivo | Editar los enunciados de la plantilla común que se usará en los cuestionarios de todos los grados. |
| Precondición | El sistema está disponible y el gestor aún no ha preparado la convocatoria. |
| Postcondición | La plantilla queda lista para `prepararConvocatoria()`. Si el gestor cancela o falta algún enunciado, se conserva la plantilla anterior. |

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita editar el cuestionario. | Presenta los 11 ítems y la pregunta de observaciones. Permite completar o corregir los enunciados, guardar la plantilla o cancelar. |
| 2 | Completa o corrige los enunciados si hace falta y solicita guardar la plantilla. | Confirma que la plantilla se ha guardado. |

Si el gestor cancela en el primer paso, termina la edición sin cambios. Si al guardar falta un enunciado, el sistema indica cuál falta y termina sin guardar los cambios. Estas dos salidas son propuestas para revisar con el cliente.

## Criterios de aceptación

- **Alcance de la edición.** El gestor puede completar o corregir los enunciados de la sesión 01. Los 11 ítems obligatorios, su orden y la escala de 1 a 5 se mantienen.
- **Observaciones.** Si falta el enunciado de la pregunta abierta, la plantilla está incompleta. Lo que el alumno puede dejar en blanco es la respuesta.
- **Plantilla fija.** Una vez preparada la convocatoria, las preguntas se mantienen durante toda la campaña. Editar la plantilla del siguiente semestre tampoco cambia las evaluaciones anteriores.

## Referencias

[Regla del cuestionario · RN-04](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#rn-04) · [Reutilización de la plantilla · S-03](../../../modelos/historico/v4/documentacion/trazabilidad-v4.md#s-03) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[Índice de detallado](../README.md) · [CU 1 →](../prepararConvocatoria/README.md) · [Volver arriba](#cu-9--editar-cuestionario)
