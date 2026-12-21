> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/editarFechasConvocatoria/README.md) · [Índice de la v3](../../README.md)

# CU 11 · Modificar convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/modificarConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #35](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/35)

Una vez preparada la convocatoria, el gestor puede necesitar ajustar sus fechas (por ejemplo, retrasar la apertura antes de que empiece o ampliar la fecha de cierre mientras el plazo sigue abierto).

> **[Propuesta pendiente de validación](../../documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v3)** · Los cambios de fechas forman parte de las operaciones de gestión propuestas en el catálogo.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `modificarConvocatoria()` · Prioridad baja |
| Actor | Gestor de ordenación académica |
| Objetivo | Cambiar `fechaApertura` y/o `fechaCierre` de una convocatoria preparada, o ampliar `fechaCierre` de una convocatoria abierta. |
| Precondición | La convocatoria está en `CONVOCATORIA_PREPARADA` o en `CONVOCATORIA_ABIERTA`. |
| Postcondición | Si confirma, las fechas permitidas quedan actualizadas y la convocatoria conserva su estado de origen. Si cancela, no se aplica ningún cambio. |

## Diagrama de especificación

<div align="center">

| [![Detalle de modificarConvocatoria()](modificarConvocatoria.svg)](modificarConvocatoria.svg) |
| :-: |
| <a href="modificarConvocatoria.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de modificarConvocatoria() en SVG" height="32"></a> <a href="modificarConvocatoria.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de modificarConvocatoria()" height="32"></a> |

</div>

## Conversación

### Si la convocatoria está en `CONVOCATORIA_PREPARADA`

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita modificar la convocatoria. | Presenta `fechaApertura` y `fechaCierre` actuales y permite introducir nuevas fechas o solicitar cancelar la modificación. |
| 2 | Introduce nueva `fechaApertura` y nueva `fechaCierre`. | Valida el rango (`fechaApertura >= fechaActual` y `fechaApertura < fechaCierre`). Si es válido, presenta un resumen de las fechas propuestas y permite solicitar confirmar o cancelar. |
| 3 | Solicita confirmar cambios. | Actualiza las fechas y mantiene la convocatoria en `CONVOCATORIA_PREPARADA`. |

### Si la convocatoria está en `CONVOCATORIA_ABIERTA`

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita modificar la convocatoria. | Presenta `fechaApertura` (bloqueada) y `fechaCierre` actual, y permite introducir una nueva `fechaCierre` o solicitar cancelar la modificación. |
| 2 | Introduce nueva `fechaCierre`. | Valida el rango (`fechaCierre > fechaActual` y `fechaCierre > fechaApertura`). Si es válido, presenta un resumen de la nueva fecha de cierre y permite solicitar confirmar o cancelar. |
| 3 | Solicita confirmar cambios. | Actualiza `fechaCierre` y mantiene la convocatoria en `CONVOCATORIA_ABIERTA`. |

En ambos casos, si las fechas introducidas no son válidas, el sistema presenta un aviso de rango inválido y permite corregirlas o cancelar. Si el gestor solicita cancelar antes de confirmar, se descartan los cambios sin alterar la convocatoria.

> **Pendiente de validar con el cliente.** `modificarConvocatoria()` es una propuesta añadida en la v3 para completar la gestión de la campaña y queda pendiente de confirmación con el cliente.

## Criterios de aceptación

- **Edición en preparada.** En `CONVOCATORIA_PREPARADA` permite modificar `fechaApertura` y `fechaCierre` cumpliendo `fechaApertura >= fechaActual` y `fechaApertura < fechaCierre`.
- **Edición en abierta.** En `CONVOCATORIA_ABIERTA` mantiene bloqueada `fechaApertura` y solo permite modificar `fechaCierre` cumpliendo `fechaCierre > fechaActual` y `fechaCierre > fechaApertura`.
- **Validación de rangos.** Rechaza fechas incoherentes o pasadas y permite volver a introducirlas o cancelar.
- **Cancelación segura.** Si el gestor cancela en cualquier paso, no se guarda ningún cambio y la convocatoria conserva su estado original.
- **Solo el gestor.** El administrador es el único responsable de fijar las fechas de la convocatoria, según la [sesión 01](../../../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones).

## Referencias

[Minuta 01 · Calendario](../../../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones) · [Convocatoria en el dominio](../../../../../modelos/historico/v3/documentacion/glosario.md#conceptos-del-diagrama) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 10](../consultarParticipacion/README.md) · [Índice de detallado](../README.md) · [CU 12 →](../modificarAsignaciones/README.md) · [Volver arriba](#cu-11--modificar-convocatoria)
