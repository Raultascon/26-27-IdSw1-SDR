> **Histórico · v3** · [Ver la versión actual](../../README.md) · [Original en GitHub](https://github.com/Raultascon/26-27-IdSw1-SDR/tree/33b251b0331fbf48185dc4e1fb14b3b0c1795d1c/documentos/casos-uso)
>
> Esta copia conserva el contenido anterior al [issue #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66). Las referencias a la versión vigente en este documento corresponden a aquel momento.

<p align="center">
  <img src="../../../recursos/cabecera-casos.svg" alt="Encuestas de evaluación docente · Casos de uso · Guía de lectura · UNEATLANTICO" width="1200">
</p>

<p align="center">
<a href="../../../modelos/historico/v3/README.md"><img src="../../../recursos/modelo.svg" alt="Modelo del dominio" height="32"></a>
<a href="README.md"><img src="../../../recursos/casos.svg" alt="Casos de uso" height="32"></a>
<a href="../../../sesiones/README.md"><img src="../../../recursos/sesiones.svg" alt="Sesiones" height="32"></a>
<a href="../../../modelos/historico/v3/documentacion/glosario.md"><img src="../../../recursos/glosario.svg" alt="Glosario" height="32"></a>
<a href="../../../../README.md"><img src="../../../recursos/inicio.svg" alt="Inicio" height="32"></a>
</p>

# Casos de uso · Guía de lectura

<p align="center">
<a href="documentacion/priorizacion-casos-uso.md"><img src="../../../recursos/priorizacion.svg" alt="Priorización" height="32"></a>
<a href="detalladoCasosDeUso/README.md"><img src="../../../recursos/detallado.svg" alt="Detallado" height="32"></a>
<a href="prototipadoCasosDeUso/README.md"><img src="../../../recursos/prototipado.svg" alt="Prototipado" height="32"></a>
</p>

El [catálogo vigente (v3)](documentacion/actores-casos-uso.md#refactor-v3-issue-22) conserva la v2 y explica los cambios del issue #22. Las fichas y los prototipos siguen la numeración de la tabla de priorización.

![](../../../recursos/seccion.svg) [Orden de lectura](#orden-de-lectura) · [Actores](#actores-y-casos-de-uso-v3) · [Contexto](#diagramas-de-contexto) · [Versiones](#versiones-y-seguimiento)

## Orden de lectura

| Paso | Contenido | Acceso |
| :--- | :--- | :-: |
| 1 | Refactor v3 y cambios respecto a v2 | <a href="documentacion/actores-casos-uso.md#refactor-v3-issue-22"><img src="../../../recursos/leer.svg" alt="Leer Refactor v3 y cambios respecto a v2" height="32"></a> |
| 2 | Actores y catálogo de casos de uso v3 | <a href="documentacion/actores-casos-uso.md#catálogo-de-casos-de-uso-v3"><img src="../../../recursos/leer.svg" alt="Leer Actores y catálogo de casos de uso v3" height="32"></a> |
| 3 | Glosario de actores y casos de uso | <a href="documentacion/actores-casos-uso.md#glosario-de-actores-y-casos-de-uso"><img src="../../../recursos/glosario.svg" alt="Consultar Glosario de actores y casos de uso" height="32"></a> |
| 4 | Trazabilidad y exclusiones del dominio | <a href="documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v3"><img src="../../../recursos/leer.svg" alt="Leer Trazabilidad y exclusiones del dominio" height="32"></a> |
| 5 | Priorización de los 13 casos de uso | <a href="documentacion/priorizacion-casos-uso.md"><img src="../../../recursos/leer.svg" alt="Leer Priorización de los 13 casos de uso" height="32"></a> |
| 6 | Detallado y criterios de aceptación | <a href="detalladoCasosDeUso/README.md"><img src="../../../recursos/leer.svg" alt="Leer Detallado y criterios de aceptación" height="32"></a> |
| 7 | Prototipos de los casos de uso | <a href="prototipadoCasosDeUso/README.md"><img src="../../../recursos/prototipo.svg" alt="Abrir el índice de prototipos" height="32"></a> |
| 8 | Asistencia con IA en las versiones v1, v2 y v3 | <a href="../../../AI-uso.md#índice"><img src="../../../recursos/ia.svg" alt="Consultar Asistencia con IA en las versiones v1, v2 y v3" height="32"></a> |

## Actores y casos de uso v3

<a href="diagramas/actoresCasosUso.svg"><img src="diagramas/actoresCasosUso.svg" alt="Diagrama de actores y casos de uso v3; abrir para ampliar" width="1000"></a>

<a href="diagramas/actoresCasosUso.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar actores y casos de uso v3" height="32"></a> <a href="diagramas/actoresCasosUso.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente PlantUML de actores y casos de uso" height="32"></a>

El rol abstracto `ConsultorResultados` agrupa los roles de consulta. Campus Virtual / Panal figura como actor secundario.

En la [sesión 02](../../../sesiones/sesion02.md#2-actores-del-sistema) el cliente nos dijo que podíamos mantener los actores identificados. Queda por concretar qué resultados pueden consultar el director de grado y el departamento de calidad, además de las operaciones de gestión propuestas en el [catálogo v3](documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v3).

## Diagramas de contexto

| Gestor | Alumno |
| :---: | :---: |
| <a href="diagramas/diagramaContexto-gestor.svg"><img src="diagramas/diagramaContexto-gestor.svg" alt="Contexto del Gestor; abrir para ampliar" width="420"></a> | <a href="diagramas/diagramaContexto-alumno.svg"><img src="diagramas/diagramaContexto-alumno.svg" alt="Contexto del Alumno; abrir para ampliar" width="420"></a> |
| <a href="diagramas/diagramaContexto-gestor.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar contexto del Gestor" height="32"></a> <a href="diagramas/diagramaContexto-gestor.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente PlantUML del contexto del Gestor" height="32"></a> | <a href="diagramas/diagramaContexto-alumno.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar contexto del Alumno" height="32"></a> <a href="diagramas/diagramaContexto-alumno.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente PlantUML del contexto del Alumno" height="32"></a> |

## Versiones y seguimiento

| Versión | Contenido | Diagrama | Fuente |
| :--- | :--- | :--- | :--- |
| v1 · Issue #15 | Asociaciones directas | <a href="../v1/actoresCasosUso-v1.svg"><img src="../../../recursos/imagen.svg" alt="Ver diagrama histórico v1" height="32"></a> | <a href="../v1/actoresCasosUso-v1.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente histórica v1" height="32"></a> |
| v2 · Issue #15 | Generalización desde Profesor, conservada como referencia | <a href="../v2/actoresCasosUso-v2.svg"><img src="../../../recursos/imagen.svg" alt="Ver diagrama histórico v2" height="32"></a> | <a href="../v2/actoresCasosUso-v2.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente histórica v2" height="32"></a> |
| v3 · Issue #22 | ConsultorResultados, Panal y gestión de campaña | <a href="diagramas/actoresCasosUso.svg"><img src="../../../recursos/imagen.svg" alt="Ver diagrama vigente v3" height="32"></a> | <a href="diagramas/actoresCasosUso.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente vigente v3" height="32"></a> |

Seguimiento: [identificación inicial · #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15), [refactor · #22](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/22) e [integración · PR #24](https://github.com/Raultascon/26-27-IdSw1-SDR/pull/24).

---

<p align="center">
<a href="../../../CONVENCIONES.md"><img src="../../../recursos/normas.svg" alt="Convenciones" height="32"></a>
<a href="../../../AI-uso.md"><img src="../../../recursos/ia.svg" alt="Uso de IA" height="32"></a>
<a href="#casos-de-uso--guía-de-lectura"><img src="../../../recursos/arriba.svg" alt="Subir" height="32"></a>
</p>

<p align="center"><sub>Ingeniería del Software I · UNEATLANTICO · 2026–2027</sub></p>
