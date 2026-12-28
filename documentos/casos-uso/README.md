<p align="center">
  <img src="../recursos/cabecera-casos.svg" alt="Encuestas de evaluación docente · Casos de uso · Guía de lectura · UNEATLANTICO" width="1200">
</p>

<p align="center">
<a href="../modelos/README.md"><img src="../recursos/modelo.svg" alt="Modelo del dominio" height="32"></a>
<a href="README.md"><img src="../recursos/casos.svg" alt="Casos de uso" height="32"></a>
<a href="../sesiones/README.md"><img src="../recursos/sesiones.svg" alt="Sesiones" height="32"></a>
<a href="../modelos/documentacion/glosario.md"><img src="../recursos/glosario.svg" alt="Glosario" height="32"></a>
<a href="../../README.md"><img src="../recursos/inicio.svg" alt="Inicio" height="32"></a>
</p>

# Casos de uso · Guía de lectura

<p align="center">
<a href="documentacion/priorizacion-casos-uso.md"><img src="../recursos/priorizacion.svg" alt="Priorización" height="32"></a>
<a href="detalladoCasosDeUso/README.md"><img src="../recursos/detallado.svg" alt="Detallado" height="32"></a>
<a href="prototipadoCasosDeUso/README.md"><img src="../recursos/prototipado.svg" alt="Prototipado" height="32"></a>
</p>

## Actores y casos de uso v5

<a href="diagramas/actoresCasosUso.svg"><img src="diagramas/actoresCasosUso.svg" alt="Actores y casos de uso de las encuestas" width="680"></a>

<a href="diagramas/actoresCasosUso.svg"><img src="../recursos/imagen.svg" alt="Ampliar Actores y casos de uso de las encuestas" height="32"></a> <a href="diagramas/actoresCasosUso.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente de Actores y casos de uso de las encuestas" height="32"></a>

El **gestor** prepara la campaña del semestre y define sus fechas de apertura y cierre. Al alcanzarse la fecha de apertura, cada **estudiante** puede consultar sus encuestas pendientes y responder un cuestionario por docencia. Al alcanzarse la fecha de cierre, el gestor y los **profesores** pueden consultar y exportar los resultados de su ámbito.

[Recorrido](#recorrido-de-una-encuesta) · [Orden de lectura](#orden-de-lectura) · [Contexto](#diagramas-de-contexto) · [Versiones](#versiones-y-seguimiento)

## Recorrido de una encuesta

| Momento | Casos de uso |
| --- | --- |
| Preparación | [Editar cuestionario](detalladoCasosDeUso/editarCuestionario/README.md) · [Preparar campaña](detalladoCasosDeUso/prepararConvocatoria/README.md) |
| Cambios o cancelación | [Editar fechas](detalladoCasosDeUso/editarFechasConvocatoria/README.md) · [Editar participación](detalladoCasosDeUso/editarAsignacion/README.md) · [Cancelar campaña](detalladoCasosDeUso/cancelarConvocatoria/README.md) |
| Respuesta | [Consultar encuestas pendientes](detalladoCasosDeUso/consultarAsignaciones/README.md) · [Responder cuestionario](detalladoCasosDeUso/responderEvaluacion/README.md) |
| Durante el plazo | [Enviar recordatorios](detalladoCasosDeUso/enviarRecordatorios/README.md) · [Consultar participación](detalladoCasosDeUso/consultarParticipacion/README.md) |
| Resultados | [Consultar resultados](detalladoCasosDeUso/consultarResultados/README.md) · [Exportar resultados](detalladoCasosDeUso/exportarResultados/README.md) |

La apertura y el cierre de la campaña ya no se modelan como casos de uso, sino como **transiciones automáticas de estado** disparadas por `fechaApertura` y `fechaCierre` en el diagrama de contexto del gestor. Los avisos y la consulta de participación pueden coincidir con las respuestas. Durante el plazo también se pueden editar las fechas. La cancelación pone fin al recorrido.

## Orden de lectura

| Paso | Contenido | Acceso |
| :--- | :--- | :-: |
| 1 | Actores y alcance del sistema | <a href="documentacion/actores-casos-uso.md#actores-identificados-v4"><img src="../recursos/leer.svg" alt="Leer Actores y alcance del sistema" height="32"></a> |
| 2 | Catálogo de casos de uso | <a href="documentacion/actores-casos-uso.md#catálogo-de-casos-de-uso-v4"><img src="../recursos/leer.svg" alt="Leer Catálogo de casos de uso" height="32"></a> |
| 3 | Glosario de actores y casos de uso | <a href="documentacion/actores-casos-uso.md#glosario-de-actores-y-casos-de-uso"><img src="../recursos/glosario.svg" alt="Consultar Glosario de actores y casos de uso" height="32"></a> |
| 4 | Trazabilidad y exclusiones del dominio | <a href="documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v4"><img src="../recursos/leer.svg" alt="Leer Trazabilidad y exclusiones del dominio" height="32"></a> |
| 5 | Priorización de los casos de uso | <a href="documentacion/priorizacion-casos-uso.md"><img src="../recursos/leer.svg" alt="Leer Priorización de los casos de uso" height="32"></a> |
| 6 | Detallado y criterios de aceptación | <a href="detalladoCasosDeUso/README.md"><img src="../recursos/leer.svg" alt="Leer Detallado y criterios de aceptación" height="32"></a> |
| 7 | Prototipos de los casos de uso | <a href="prototipadoCasosDeUso/README.md"><img src="../recursos/prototipo.svg" alt="Abrir el índice de prototipos" height="32"></a> |
| 8 | Asistencia con IA | <a href="../AI-uso.md#índice"><img src="../recursos/ia.svg" alt="Consultar Asistencia con IA" height="32"></a> |

El rol `ConsultadorResultados` agrupa a quienes consultan y exportan los resultados. El alcance del director de grado y del departamento de calidad sigue [pendiente de confirmar con David](documentacion/actores-casos-uso.md#para-confirmar-con-david).

## Diagramas de contexto

### Gestor

<a href="diagramas/diagramaContexto-gestor.svg"><img src="diagramas/diagramaContexto-gestor.svg" alt="Contexto del gestor" width="710"></a>

<a href="diagramas/diagramaContexto-gestor.svg"><img src="../recursos/imagen.svg" alt="Ampliar Contexto del gestor" height="32"></a> <a href="diagramas/diagramaContexto-gestor.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente de Contexto del gestor" height="32"></a>

### Estudiante

<a href="diagramas/diagramaContexto-alumno.svg"><img src="diagramas/diagramaContexto-alumno.svg" alt="Contexto del estudiante" width="790"></a>

<a href="diagramas/diagramaContexto-alumno.svg"><img src="../recursos/imagen.svg" alt="Ampliar Contexto del estudiante" height="32"></a> <a href="diagramas/diagramaContexto-alumno.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente de Contexto del estudiante" height="32"></a>

## Versiones y seguimiento

| Versión | Contenido | Diagrama | Fuente |
| :--- | :--- | :--- | :--- |
| [v1 · Issue #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15) | Asociaciones directas | <a href="historico/v1/actoresCasosUso-v1.svg"><img src="../recursos/imagen.svg" alt="Ver diagrama histórico v1" height="32"></a> | <a href="historico/v1/actoresCasosUso-v1.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente histórica v1" height="32"></a> |
| [v2 · Issue #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15) | Generalización desde Profesor, conservada como referencia | <a href="historico/v2/actoresCasosUso-v2.svg"><img src="../recursos/imagen.svg" alt="Ver diagrama histórico v2" height="32"></a> | <a href="historico/v2/actoresCasosUso-v2.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente histórica v2" height="32"></a> |
| [v3 · Issue #22](historico/v3/README.md) | ConsultorResultados, campus como actor secundario y contextos originales | <a href="historico/v3/diagramas/actoresCasosUso.svg"><img src="../recursos/imagen.svg" alt="Ver diagrama histórico v3" height="32"></a> | <a href="historico/v3/diagramas/actoresCasosUso.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente histórica v3" height="32"></a> |
| [v4 · Issue #66](historico/v4/README.md) | ConsultadorResultados y gestión de la convocatoria | <a href="historico/v4/diagramas/actoresCasosUso.svg"><img src="../recursos/imagen.svg" alt="Ver diagrama histórico v4" height="32"></a> | <a href="historico/v4/diagramas/actoresCasosUso.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente histórica v4" height="32"></a> |
| [v5 · Issue #72](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/72) | Alineación con modelo v5 (`Campaña`, `Estudiante`, `Cuestionario`, `Participación`), limpieza de prefijos `CU` y paso de apertura/cierre a guardas de estado | <a href="diagramas/actoresCasosUso.svg"><img src="../recursos/imagen.svg" alt="Ver diagrama vigente v5" height="32"></a> | <a href="diagramas/actoresCasosUso.puml"><img src="../recursos/codigo.svg" alt="Abrir fuente vigente v5" height="32"></a> |

[Comparar v3 y v4](documentacion/actores-casos-uso.md#cambios-de-v3-a-v4) · [Fichas v3](historico/v3/detalladoCasosDeUso/README.md) · [Prototipos v3](historico/v3/prototipadoCasosDeUso/README.md)

Seguimiento: [identificación inicial · #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15), [refactor · #22](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/22) e [integración · PR #24](https://github.com/Raultascon/26-27-IdSw1-SDR/pull/24). [Revisión del catálogo · #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66). [Alineación v5 · #72](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/72).

---

<p align="center">
<a href="../CONVENCIONES.md"><img src="../recursos/normas.svg" alt="Convenciones" height="32"></a>
<a href="../AI-uso.md"><img src="../recursos/ia.svg" alt="Uso de IA" height="32"></a>
<a href="#casos-de-uso--guía-de-lectura"><img src="../recursos/arriba.svg" alt="Subir" height="32"></a>
</p>

<p align="center"><sub>Ingeniería del Software I · UNEATLANTICO · 2026–2027</sub></p>