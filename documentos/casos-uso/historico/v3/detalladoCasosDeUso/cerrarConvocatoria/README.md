> **Histórico · v3** · [Ver la versión actual](../../../../detalladoCasosDeUso/cerrarConvocatoria/README.md) · [Índice de la v3](../../README.md)

# CU 6 · Cerrar convocatoria

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/cerrarConvocatoria/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #33](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/33)

Finaliza el plazo de respuesta de una convocatoria, aunque algunos alumnos todavía tengan evaluaciones pendientes. El sistema cierra la convocatoria y pone los resultados a disposición de los actores correspondientes.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `cerrarConvocatoria()` · Prioridad media |
| Actor | Tiempo |
| Objetivo | Finalizar el periodo de respuesta y poner a disposición los resultados de la convocatoria. |
| Precondición | La convocatoria se encuentra abierta. |
| Disparador | Se alcanza la fecha de cierre establecida por el Gestor. |
| Postcondición | La convocatoria queda cerrada, no se permiten nuevos envíos ni recordatorios y los resultados están disponibles. |

## Diagrama de especificación

<div align="center">

| [![Detalle de cerrarConvocatoria()](cerrarConvocatoria.svg)](cerrarConvocatoria.svg) |
| :-: |
| <a href="cerrarConvocatoria.svg"><img src="../../../../../recursos/imagen.svg" alt="Ampliar Detalle de cerrarConvocatoria() en SVG" height="32"></a> <a href="cerrarConvocatoria.puml"><img src="../../../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de cerrarConvocatoria()" height="32"></a> |

</div>

## Conversación

| Paso | Tiempo | Sistema |
| :-: | :--- | :--- |
| 1 | Se alcanza la fecha de cierre. | Finaliza el plazo de respuesta e impide nuevos envíos y recordatorios. |
| 2 | | Consolida las evaluaciones recibidas por docencia y grado. |
| 3 | | Pone los resultados a disposición de los ConsultoresResultados simultáneamente, según su ámbito de acceso. |

## Criterios de aceptación

- **Cierre automático.** La convocatoria se cierra al alcanzar la fecha establecida por el Gestor, sin que este tenga que intervenir.
- **Participación voluntaria.** La existencia de evaluaciones pendientes no impide cerrar la convocatoria.
- **Conservación de las evaluaciones.** Se mantienen las evaluaciones enviadas dentro del plazo. Las respuestas parciales no forman parte de los resultados.
- **Fin de la participación.** Una vez finalizado el plazo, no se aceptan nuevas evaluaciones ni se envían recordatorios.
- **Resultados separados.** Los resultados se agrupan por docencia y grado.
- **Publicación simultánea.** El Gestor y los profesores evaluados disponen de los resultados al mismo tiempo.
- **Ausencia de valoraciones.** Si una docencia no ha recibido evaluaciones, el número de valoraciones es cero y las medias quedan sin valor.


## Referencias

[Minuta 01 · Resultados](../../../../../sesiones/sesion01.md#5-resultados-medias-y-visualización) · [Minuta 02 · Priorización](../../../../../sesiones/sesion02.md#3-priorización-de-los-casos-de-uso) · [Regla RN-10](../../../../../modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-10) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 5](../abrirConvocatoria/README.md) · [Índice de detallado](../README.md) · [CU 7 →](../enviarRecordatorios/README.md) · [Volver arriba](#cu-6--cerrar-convocatoria)
