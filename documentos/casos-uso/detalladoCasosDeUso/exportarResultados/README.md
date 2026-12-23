# CU 8 · Exportar resultados

[Índice de detallado](../README.md) · [Prototipo](../../prototipadoCasosDeUso/exportarResultados/README.md) · [Priorización](../../documentacion/priorizacion-casos-uso.md) · [Issue #34](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/34) · [Ver en v3](../../historico/v3/detalladoCasosDeUso/exportarResultados/README.md)

## Diagrama de especificación

<div align="center">

| [![Detalle de exportarResultados()](exportarResultados.svg)](exportarResultados.svg) |
| :-: |
| <a href="exportarResultados.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Detalle de exportarResultados() en SVG" height="32"></a> <a href="exportarResultados.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de Detalle de exportarResultados()" height="32"></a> |

</div>

Ana imparte Estadística en Informática y en ADE. Al terminar la convocatoria, solicita un informe en Excel. Aunque la asignatura sea la misma, en el informe aparecen los resultados de cada grado por separado.

## Información del caso de uso

| Atributo | Valor |
| :--- | :--- |
| Nombre | `exportarResultados()` · Prioridad media |
| Actor | `ConsultadorResultados` |
| Objetivo | Descargar en PDF o Excel los mismos resultados que el actor puede consultar. |
| Precondición | La convocatoria ha cerrado y el actor tiene acceso a sus resultados. |
| Postcondición | El actor dispone del informe en el formato elegido. Si cancela o se produce un error, termina sin informe. En todos los casos la convocatoria sigue cerrada. |

## Conversación

| Paso | ConsultadorResultados | Sistema |
| :-: | :--- | :--- |
| 1 | Solicita exportar los resultados. | Presenta los resultados de cada docencia por grado y permite elegir PDF o Excel, o cancelar. |
| 2 | Selecciona el formato y solicita la descarga. | Presenta el informe en el formato elegido para su descarga. |

Si el actor cancela en el primer paso, la exportación termina. Si falla la generación del informe en el segundo, el sistema avisa al actor. Estas dos salidas son propuestas para revisar con el cliente.

## Criterios de aceptación

- **Mismos datos en los dos formatos.** Tanto el PDF como el Excel incluyen el número de valoraciones, las 11 medias por ítem, la media global y las observaciones anónimas. Si una docencia tiene 0 valoraciones, las medias quedan sin valor.
- **Mismo acceso que en `consultarResultados()`.** El profesor solo exporta sus docencias y el gestor puede exportar toda la convocatoria. Tras la [sesión 02](../../../sesiones/sesion02.md#2-actores-del-sistema) mantenemos también al director de grado y al departamento de calidad. Queda por confirmar si el director puede exportar los resultados de su titulación y el departamento los de toda la institución, como propone el [catálogo v4](../../documentacion/actores-casos-uso.md#catálogo-de-casos-de-uso-v4).
- **Resultados separados.** Con los datos del [ejemplo de Ana](../../../modelos/historico/v4/documentacion/escenarios-v4.md#e-02), el informe muestra una valoración en Informática y otra en ADE. El comentario de Informática aparece solo en ese grado.

## Referencias

[Minuta 01 · Resultados](../../../sesiones/sesion01.md#5-resultados-medias-y-visualización) · [Cuestionario y resultados](../../../modelos/historico/v4/documentacion/dominio-v4.md#cuestionario-y-resultados) · [Contexto del gestor](../../diagramas/diagramaContexto-gestor.svg)

---

[← CU 4](../consultarResultados/README.md) · [Índice de detallado](../README.md) · [Volver arriba](#cu-8--exportar-resultados)
