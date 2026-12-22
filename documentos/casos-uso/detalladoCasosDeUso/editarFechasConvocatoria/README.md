# CU 11 · Editar fechas de la convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/editarFechasConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #35](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/35) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/modificarConvocatoria/README.md)

## Diagrama de especificación

<div align="center">

| [![Detalle de editarFechasConvocatoria()](editarFechasConvocatoria.svg)](editarFechasConvocatoria.svg) |
| :-: |
| <a href="editarFechasConvocatoria.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de editarFechasConvocatoria() en SVG" height="32"></a> <a href="editarFechasConvocatoria.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de editarFechasConvocatoria()" height="32"></a> |

</div>

Una vez preparada la convocatoria, el gestor puede necesitar ajustar sus fechas (por ejemplo, retrasar la apertura antes de que empiece o ampliar la fecha de cierre mientras el plazo sigue abierto).

> **[Propuesta pendiente de validación](../../documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v4)** · Los cambios de fechas forman parte de las operaciones de gestión propuestas en el catálogo.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `editarFechasConvocatoria()` · Prioridad baja |
| Actor | Gestor de ordenación académica |
| Objetivo | Editar las fechas de apertura y cierre si la convocatoria está preparada, o solo el cierre si ya está abierta. |
| Precondición | La convocatoria está en `CONVOCATORIA_PREPARADA` o en `CONVOCATORIA_ABIERTA`. |
| Postcondición | Si confirma, las fechas permitidas quedan actualizadas y la convocatoria conserva su estado de origen. Si cancela, no se aplica ningún cambio. |

## Conversación

### Si la convocatoria está en `CONVOCATORIA_PREPARADA`

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita editar las fechas de la convocatoria. | Presenta `fechaApertura` y `fechaCierre` actuales y permite introducir nuevas fechas o solicitar cancelar la modificación. |
| 2 | Introduce las dos fechas y solicita revisarlas. | Muestra el resumen de las fechas propuestas y permite confirmar o cancelar. |
| 3 | Confirma el cambio. | Muestra las nuevas fechas. La convocatoria sigue preparada. |

### Si la convocatoria está en `CONVOCATORIA_ABIERTA`

| Paso | Gestor | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita editar las fechas de la convocatoria. | Presenta `fechaApertura` (bloqueada) y `fechaCierre` actual, y permite introducir una nueva `fechaCierre` o solicitar cancelar la modificación. |
| 2 | Introduce la nueva fecha de cierre y solicita revisarla. | Muestra el resumen con la apertura original y el cierre propuesto. Permite confirmar o cancelar. |
| 3 | Confirma el cambio. | Muestra la nueva fecha de cierre. La convocatoria sigue abierta. |

En ambos casos, si las fechas introducidas no son válidas, el sistema presenta un aviso de rango inválido y permite corregirlas o cancelar. Si el gestor solicita cancelar antes de confirmar, se descartan los cambios sin alterar la convocatoria.

## Criterios de aceptación

- **Edición en preparada.** En `CONVOCATORIA_PREPARADA` permite modificar `fechaApertura` y `fechaCierre` cumpliendo `fechaApertura >= fechaActual` y `fechaApertura < fechaCierre`.
- **Edición en abierta.** En `CONVOCATORIA_ABIERTA` mantiene bloqueada `fechaApertura` y solo permite modificar `fechaCierre` cumpliendo `fechaCierre > fechaActual` y `fechaCierre > fechaApertura`.
- **Validación de rangos.** Rechaza fechas incoherentes o pasadas y permite volver a introducirlas o cancelar.
- **Cancelación segura.** Si el gestor cancela en cualquier paso, no se guarda ningún cambio y la convocatoria conserva su estado original.
- **Solo el gestor.** El administrador es el único responsable de fijar las fechas de la convocatoria, según la [sesión 01](../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones).

## Referencias

[Minuta 01 · Calendario](../../../sesiones/sesion01.md#4-calendario-lanzamiento-y-notificaciones) · [Convocatoria en el dominio](../../../modelos/documentacion/glosario.md#conceptos-del-diagrama) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 1](../prepararConvocatoria/README.md) · [Índice de detallado](../README.md) · [CU 12 →](../editarAsignacion/README.md) · [Volver arriba](#cu-11--editar-fechas-de-la-convocatoria)
