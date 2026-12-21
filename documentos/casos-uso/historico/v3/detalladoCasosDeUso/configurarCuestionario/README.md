> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/editarCuestionario/README.md) · [Índice de la v3](../../README.md)

# CU 9 · Configurar cuestionario

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/configurarCuestionario/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #34](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/34)

Antes de preparar la convocatoria del semestre, el gestor revisa las preguntas que recibirán los alumnos. En Informática y en ADE se usa la misma plantilla, aunque cada alumno evalúe a profesores distintos.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `configurarCuestionario()` · Prioridad media |
| Actor | Gestor de ordenación académica |
| Objetivo | Dejar listo el cuestionario común para todos los grados. |
| Precondición | El sistema está disponible y el gestor aún no ha preparado la convocatoria. |
| Postcondición | La plantilla queda lista para `prepararConvocatoria()`. Si el gestor cancela o falta algún enunciado, la configuración queda como estaba. |

## Diagrama de especificación

<div align="center">

| [![Detalle de configurarCuestionario()](configurarCuestionario.svg)](configurarCuestionario.svg) |
| :-: |
| <a href="configurarCuestionario.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de configurarCuestionario() en SVG" height="32"></a> <a href="configurarCuestionario.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de configurarCuestionario()" height="32"></a> |

</div>

## Conversación

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita configurar el cuestionario. | Presenta los 11 ítems y la pregunta de observaciones. Permite completar o corregir los enunciados, guardar la plantilla o cancelar. |
| 2 | Completa o corrige los enunciados si hace falta y solicita guardar la plantilla. | Presenta el cuestionario guardado. |

Si el gestor cancela en el primer paso, la configuración termina. Si al guardar falta un enunciado, el sistema indica cuál falta y termina sin guardar los cambios. Estas dos salidas son propuestas para revisar con el cliente.

## Criterios de aceptación

- **Una plantilla para todos los grados.** Se mantienen los [enunciados de la sesión 01](../../../../../sesiones/sesion01.md#detalle-de-los-ítems-del-cuestionario). Los 11 ítems son obligatorios y se puntúan con números enteros del 1 al 5.
- **Observaciones.** Si falta el enunciado de la pregunta abierta, la plantilla está incompleta. Lo que el alumno puede dejar en blanco es la respuesta.
- **Plantilla fija.** Una vez abierta la convocatoria, las preguntas se mantienen durante toda la campaña. Configurar el cuestionario del siguiente semestre tampoco cambia las evaluaciones anteriores.

## Referencias

[Regla del cuestionario · RN-04](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-04) · [Reutilización de la plantilla · S-03](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#s-03) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 8](../exportarResultados/README.md) · [Índice de detallado](../README.md) · [CU 10 →](../consultarParticipacion/README.md) · [Volver arriba](#cu-9--configurar-cuestionario)
