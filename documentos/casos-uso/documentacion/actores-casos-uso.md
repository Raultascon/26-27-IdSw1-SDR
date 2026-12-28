# Encuestas de Evaluación Docente - Actores y casos de uso

[Casos de uso](../README.md) · [Modelo del dominio v4](../../modelos/historico/v4/documentacion/dominio-v4.md) · [Minuta sesión 01](../../sesiones/sesion01.md) · [Minuta sesión 02](../../sesiones/sesion02.md)

<p align="center">
<a href="priorizacion-casos-uso.md"><img src="../../recursos/priorizacion.svg" alt="Priorización" height="32"></a>
<a href="../detalladoCasosDeUso/README.md"><img src="../../recursos/detallado.svg" alt="Detallado" height="32"></a>
<a href="../prototipadoCasosDeUso/README.md"><img src="../../recursos/prototipado.svg" alt="Prototipado" height="32"></a>
</p>

## Diagrama de actores y casos de uso (v4)

<a href="../diagramas/actoresCasosUso.svg"><img src="../diagramas/actoresCasosUso.svg" alt="Actores y casos de uso" width="700"></a>

<a href="../diagramas/actoresCasosUso.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Actores y casos de uso" height="32"></a> <a href="../diagramas/actoresCasosUso.puml"><img src="../../recursos/codigo.svg" alt="Abrir fuente de Actores y casos de uso" height="32"></a>

**Versión vigente** · [Actores](#actores-identificados-v4) · [Diagrama general](#diagrama-de-actores-y-casos-de-uso-v4) · [Contexto](#diagramas-de-contexto) · [Catálogo](#catálogo-de-casos-de-uso-v4) · [Glosario](#glosario-de-actores-y-casos-de-uso) · [Histórico](#histórico-de-actores-y-casos-de-uso)

## Revisión del catálogo vigente · v4

### Criterio de modelado actualizado

Tratamos el sistema como una **caja negra**. En cada caso de uso contamos qué pide el actor y qué respuesta obtiene. Por ejemplo, al preparar la convocatoria el gestor indica el semestre y las fechas y recibe un resumen de las asignaciones. Los pasos internos para obtener esos datos quedan fuera de la conversación.

Las líneas unen a cada actor con sus casos de uso. Los triángulos entre actores indican qué roles comparten la consulta y exportación de resultados. El orden de ejecución se ve en los [diagramas de contexto](#diagramas-de-contexto).

Usamos **consultar** para ver información y **editar** para corregir datos. Conservamos los cuatro nombres que usó el cliente en el [issue #27](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/27). Los demás verbos indican un resultado concreto, como abrir el plazo, enviar un aviso o exportar un informe. Cancelar deja la convocatoria como cancelada y conserva su motivo.

### Actores identificados (v4)

En la [sesión 02 del 03/12/2026](../../sesiones/sesion02.md#2-actores-del-sistema) el cliente comentó que no veía necesario distinguir tantos actores, aunque podíamos mantener los que habíamos identificado. Conservamos los roles humanos y el Tiempo. Queda pendiente confirmar el alcance de la consulta de resultados para el director de grado y el departamento de calidad.

| Actor | Qué hace |
| --- | --- |
| **Gestor de ordenación académica** | Edita la plantilla, prepara la convocatoria y revisa las fechas y asignaciones. Puede cancelar la convocatoria, consultar la participación y, tras el cierre, consultar y exportar todos los resultados. |
| **Alumno** | Consulta su encuesta y responde por separado los cuestionarios pendientes. Cada envío es voluntario, anónimo y definitivo. |
| **Tiempo** | Al llegar las fechas fijadas por el gestor se abre o se cierra el plazo. Mientras está abierto, los avisos se repiten para quienes tienen cuestionarios pendientes. |
| **Profesor** | Consulta y exporta los resultados de sus docencias por asignatura y grado. |
| **Director de grado** | Se propone que consulte y exporte los resultados de su titulación. |
| **Departamento de calidad** | Se propone que consulte y exporte los resultados del conjunto de la institución. |

#### Decisiones sobre el alcance de actores

Los alumnos Erasmus forman parte del alumnado, aunque quedan fuera del reparto de encuestas. El primer aviso llega por el campus y por correo. Solo se repite el aviso del campus, mientras queden cuestionarios pendientes y el plazo siga abierto. Los canales de aviso se describen en las fichas.

#### Generalización de roles de consulta

En la propuesta, el **profesor**, el **director de grado**, el **departamento de calidad** y el **gestor** pueden consultar y exportar resultados. Por eso comparten el rol abstracto **ConsultadorResultados**. Cada uno ve los datos de su ámbito. Por ejemplo, el profesor solo ve sus docencias y el gestor ve todas las de la convocatoria.

### Diagramas de contexto

Las flechas muestran los cambios de estado. Las que vuelven al mismo estado representan operaciones que se pueden repetir. Las etiquetas `[Tiempo]` indican cuándo interviene el calendario. Cada semestre comienza su propio recorrido.

#### Gestor

<a href="../diagramas/diagramaContexto-gestor.svg"><img src="../diagramas/diagramaContexto-gestor.svg" alt="Contexto del gestor" width="710"></a>

<a href="../diagramas/diagramaContexto-gestor.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Contexto del gestor" height="32"></a> <a href="../diagramas/diagramaContexto-gestor.puml"><img src="../../recursos/codigo.svg" alt="Abrir fuente de Contexto del gestor" height="32"></a>

#### Alumno

<a href="../diagramas/diagramaContexto-alumno.svg"><img src="../diagramas/diagramaContexto-alumno.svg" alt="Contexto del alumno" width="790"></a>

<a href="../diagramas/diagramaContexto-alumno.svg"><img src="../../recursos/imagen.svg" alt="Ampliar Contexto del alumno" height="32"></a> <a href="../diagramas/diagramaContexto-alumno.puml"><img src="../../recursos/codigo.svg" alt="Abrir fuente de Contexto del alumno" height="32"></a>

### Catálogo de casos de uso (v4)

#### Descripción funcional a nivel de negocio

Las fichas siguen un recorrido posible de la encuesta. Cada número conserva la referencia de la [priorización](priorizacion-casos-uso.md). Las correcciones y la cancelación son alternativas.

| CU | Caso de uso | Resultado visible |
| --- | --- | --- |
| 9 | [`editarCuestionario()`](../detalladoCasosDeUso/editarCuestionario/README.md) | El gestor edita los enunciados de la plantilla común. Se mantienen los once ítems, la escala del 1 al 5 y la pregunta abierta de respuesta opcional. |
| 1 | [`prepararConvocatoria()`](../detalladoCasosDeUso/prepararConvocatoria/README.md) | El gestor elige el semestre y las fechas. Recibe el resumen de la convocatoria preparada con la plantilla y las asignaciones de los alumnos elegibles. |
| 11 | [`editarFechasConvocatoria()`](../detalladoCasosDeUso/editarFechasConvocatoria/README.md) | Antes de abrir, el gestor puede cambiar ambas fechas. Una vez abierta, solo puede editar el cierre. |
| 12 | [`editarAsignacion()`](../detalladoCasosDeUso/editarAsignacion/README.md) | El gestor corrige una asignación de alumno, asignatura y profesor antes de la apertura. |
| 13 | [`cancelarConvocatoria()`](../detalladoCasosDeUso/cancelarConvocatoria/README.md) | El gestor indica el motivo y anula una convocatoria preparada o abierta. Ese recorrido termina aquí. |
| 5 | [`abrirConvocatoria()`](../detalladoCasosDeUso/abrirConvocatoria/README.md) | Al llegar la apertura, los alumnos con asignaciones reciben el aviso inicial por campus y correo y pueden responder. |
| 2 | [`consultarAsignaciones()`](../detalladoCasosDeUso/consultarAsignaciones/README.md) | Cada alumno ve los cuestionarios de su encuesta por profesor, asignatura y grado, con el estado pendiente o enviado. |
| 3 | [`responderEvaluacion()`](../detalladoCasosDeUso/responderEvaluacion/README.md) | El alumno envía las once puntuaciones y, si quiere, un comentario. Puede dejar otros cuestionarios pendientes. No se guardan borradores ni se admite un segundo envío. |
| 7 | [`enviarRecordatorios()`](../detalladoCasosDeUso/enviarRecordatorios/README.md) | Mientras el plazo siga abierto, el campus recuerda al alumno qué le queda por responder. |
| 10 | [`consultarParticipacion()`](../detalladoCasosDeUso/consultarParticipacion/README.md) | El gestor consulta el número de asignaciones, los envíos, los pendientes y el porcentaje de participación, sin acceder a las respuestas individuales. |
| 6 | [`cerrarConvocatoria()`](../detalladoCasosDeUso/cerrarConvocatoria/README.md) | Al llegar el cierre dejan de admitirse envíos y cesan los avisos. El gestor y los profesores tienen los resultados disponibles a la vez. |
| 4 | [`consultarResultados()`](../detalladoCasosDeUso/consultarResultados/README.md) | Cada rol consulta los resultados de su ámbito, separados por asignatura y grado. Ve el número de valoraciones, las once medias, la media global y los comentarios. |
| 8 | [`exportarResultados()`](../detalladoCasosDeUso/exportarResultados/README.md) | El actor descarga los resultados que puede consultar en PDF o Excel. |

#### Resumen por actor

| Actor | Casos de uso asociados |
| :--- | :--- |
| **Gestor (ordenación académica)** *(hereda de ConsultadorResultados)* | `editarCuestionario()`, `prepararConvocatoria()`, `editarFechasConvocatoria()`, `editarAsignacion()`, `cancelarConvocatoria()`, `consultarParticipacion()`, `consultarResultados()`, `exportarResultados()` *(ámbito: toda la convocatoria)* |
| **Alumno** | `consultarAsignaciones()`, `responderEvaluacion()` |
| **Tiempo** | `abrirConvocatoria()`, `enviarRecordatorios()`, `cerrarConvocatoria()` |
| **ConsultadorResultados** *(abstracto, rol base de consulta)* | `consultarResultados()`, `exportarResultados()` |
| **Profesor** *(hereda de ConsultadorResultados)* | `consultarResultados()`, `exportarResultados()` *(ámbito: sus docencias)* |
| **Director de grado** *(hereda de ConsultadorResultados)* | `consultarResultados()`, `exportarResultados()` *(ámbito: titulación)* |
| **Departamento de calidad** *(hereda de ConsultadorResultados)* | `consultarResultados()`, `exportarResultados()` *(ámbito: institución)* |

### Glosario de actores y casos de uso

Los conceptos del dominio (Convocatoria, Docencia, AsignacionEvaluacion, Evaluacion, etc.) se definen en el [glosario del modelo del dominio v4](../../modelos/historico/v4/documentacion/glosario.md). Aquí solo se recogen los términos propios de este artefacto.

| Término | Significado |
| :--- | :--- |
| **Actor** | Papel que desempeña quien utiliza el sistema o evento del calendario que inicia un caso de uso. |
| **Gestor (ordenación académica)** | Rol que la [sesión 01](../../sesiones/sesion01.md) denomina **administrador**: fija las fechas, gestiona la campaña y puede ver todas las respuestas. |
| **ConsultadorResultados** | Actor abstracto que agrupa a quienes consultan y exportan resultados tras el cierre. No existe por sí mismo; solo se concreta en Profesor, Director de grado, Departamento de calidad o Gestor. |
| **Ámbito de visibilidad** | Subconjunto de resultados al que accede cada ConsultadorResultados: sus docencias, su grado, la institución o la convocatoria completa. |
| **Tiempo** | Actor que dispara los casos de uso asociados a las fechas de la convocatoria (apertura, recordatorios y cierre) sin intervención humana. |
| **Diagrama de contexto** | Diagrama de estados que muestra qué casos de uso están disponibles en cada situación del sistema y cómo se pasa de una a otra. |

### Trazabilidad y exclusiones del dominio (v4)

La [minuta de la sesión 01](../../sesiones/sesion01.md) recoge las reglas del cuestionario, el envío, los avisos y los resultados. La [sesión 02](../../sesiones/sesion02.md) recoge la revisión de actores y las prioridades. En el [modelo](../../modelos/README.md) se distingue la plantilla que edita el gestor de los cuestionarios que recibe cada alumno en su encuesta.

- **Comportamientos excluidos explícitamente**: Por requisito expreso del cliente en la [sesión 01](../../sesiones/sesion01.md), no existen casos de uso para eliminar evaluaciones recibidas, censurar observaciones opcionales ni modificar respuestas una vez enviadas.

#### Para confirmar con David

- ¿El término «convocatoria» identifica bien la campaña de encuestas de un semestre o resulta más claro «periodo de encuestas»?
- ¿Es más claro «preparar» o «crear» para el paso en el que se fijan las fechas y quedan listas las asignaciones? Mantenemos `prepararConvocatoria()` porque el cliente usó ese nombre al [priorizar los casos de uso](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/27). La apertura se produce después.
- ¿Cuándo se pueden editar las fechas, corregir una asignación o cancelar la convocatoria? Los CU 11, 12 y 13 muestran la propuesta del equipo.
- ¿Qué resultados pueden ver el director de grado y el departamento de calidad?

## Histórico de actores y casos de uso

#### Evolución

| Versión | Cambio | Diagrama |
| :---: | :--- | :--- |
| `v1` | Identificación plana: cada actor se asocia directamente con sus casos de uso. | [SVG](../historico/v1/actoresCasosUso-v1.svg) · [PUML](../historico/v1/actoresCasosUso-v1.puml) |
| `v2` | Director de grado y Departamento de calidad heredan de Profesor. Descartada: la herencia implicaba que ambos eran profesores. | [SVG](../historico/v2/actoresCasosUso-v2.svg) · [PUML](../historico/v2/actoresCasosUso-v2.puml) |
| `v3` | Rol de consulta compartido, campus como actor secundario y dos diagramas de contexto ([#22](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/22)). | [Catálogo v3](../historico/v3/documentacion/actores-casos-uso.md#refactor-v3-issue-22) · [SVG](../historico/v3/diagramas/actoresCasosUso.svg) · [PUML](../historico/v3/diagramas/actoresCasosUso.puml) |
| `v4` | Revisión de actores, nombres y orden de ejecución ([#66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66)). | [Diagrama vigente](#diagrama-de-actores-y-casos-de-uso-v4) |

### Cambios de v3 a v4

La [v3 anterior al #66](../historico/v3/README.md) corresponde al [commit `33b251b`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/33b251b0331fbf48185dc4e1fb14b3b0c1795d1c). Las 13 fichas conservan su número y su prioridad. El orden de lectura sigue ahora el recorrido de la encuesta.

| CU | Ficha v3 | Ficha v4 | Qué cambia |
| --- | --- | --- | --- |
| 9 | [`configurarCuestionario()`](../historico/v3/detalladoCasosDeUso/configurarCuestionario/README.md) | [`editarCuestionario()`](../detalladoCasosDeUso/editarCuestionario/README.md) | El gestor edita los enunciados de la plantilla común. |
| 11 | [`modificarConvocatoria()`](../historico/v3/detalladoCasosDeUso/modificarConvocatoria/README.md) | [`editarFechasConvocatoria()`](../detalladoCasosDeUso/editarFechasConvocatoria/README.md) | Se concreta qué fechas se pueden editar en cada estado. |
| 12 | [`modificarAsignaciones()`](../historico/v3/detalladoCasosDeUso/modificarAsignaciones/README.md) | [`editarAsignacion()`](../detalladoCasosDeUso/editarAsignacion/README.md) | Se corrige una sola asignación antes de la apertura. |

El rol `ConsultorResultados` pasa a llamarse `ConsultadorResultados`. El campus figura como canal de avisos y el Tiempo sigue marcando la apertura, los recordatorios y el cierre. El contexto del gestor muestra el ciclo de la convocatoria de arriba abajo y deja la cancelación a un lado. El diagrama general usa líneas sin flechas entre actores y casos de uso.

[Contextos v3](../historico/v3/README.md#diagramas-de-contexto) · [Contextos v4](#diagramas-de-contexto) · [Prototipos v3](../historico/v3/prototipadoCasosDeUso/README.md) · [Prototipos v4](../prototipadoCasosDeUso/README.md)

## Refactor v3 (Issue #22)

- **Autor de la revisión**: Adrián Solar ([Issue #22](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/22))
- **Fecha**: 2026-11-24
- **Origen**: mejoras acordadas por el equipo en la [Discussion #18](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/18) tras revisar el [PR #19](https://github.com/Raultascon/26-27-IdSw1-SDR/pull/19).

### Registro de cambios respecto a v2

| # | Cambio | Motivo | Commit |
| :-: | :--- | :--- | :--- |
| 1 | Diagrama único vigente; v1 y v2 pasan a `historico/`. Actor abstracto `ConsultorResultados` en lugar de heredar de `Profesor`. | El Departamento de calidad no es un profesor ni es evaluado, por lo que la herencia desde Profesor no era correcta. | `d87b04b` |
| 2 | El **Gestor** hereda de `ConsultorResultados` (consulta y exportación de resultados). | `cerrarConvocatoria()` ya ponía los resultados a disposición de gestión y la sesión 01 indica que el administrador ve todas las respuestas. | `5e3b9d5` |
| 3 | **Campus Virtual / Panal** pasa a ser actor secundario. | El sistema obtiene de él los datos académicos y publica en él las notificaciones: interactúa a través de la frontera. | `653e87e`, `b7fa992` |
| 4 | Nuevos casos de uso `modificarConvocatoria()`, `cancelarConvocatoria()` y `modificarAsignaciones()`. | La convocatoria y las asignaciones solo podían crearse, no corregirse. Pendientes de validar con el cliente. | `f522d34` |
| 5 | Diagramas de contexto del Gestor y del Alumno. | Faltaba relacionar los casos de uso entre sí. | `2dac07b` |
| 6 | Glosario de actores y casos de uso. | Definir los términos propios del artefacto sin duplicar el glosario del dominio. | `e6ecbe0` |
| 7 | Corrección del enlace al modelo del dominio v3. | El enlace apuntaba a `modelo-v3.md`, que no existe. | `3b4257f` |

**Descartado por el equipo:** modelar el Servidor de correo como actor (el correo es solo un canal de notificación) y mover los diagramas a `modelosUML` (el resto del repositorio usa `diagramas/`; queda como decisión de grupo).

Este registro recoge los cambios de noviembre. La [revisión de diciembre](#cambios-de-v3-a-v4) corresponde a la v4.

## Versión anterior · v2

Se conserva la propuesta del [issue #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15) para comparar su evolución con el [catálogo vigente](#catálogo-de-casos-de-uso-v4).

## Información del artefacto

- **Proyecto**: Sistema de Encuestas de Satisfacción del Profesorado (`26-27-IdSw1-SDR`)
- **Disciplina**: Requisitos · Identificación de actores y casos de uso (`v1` y `v2`)
- **Fecha**: 2026-11-23
- **Autor**: Diego Alonso Díaz ([Issue #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15))

## Introducción y criterios de modelado

Este documento define los actores externos y el catálogo inicial de casos de uso del sistema a partir de los requisitos recogidos en la [sesión 01 (26/10/2026)](../../sesiones/sesion01.md) y las entidades del [Modelo del dominio v3](../../modelos/historico/v3/documentacion/dominio-v3.md).

Para garantizar la rigorosidad metodológica de esta fase se aplican tres reglas:
1. **Actores fuera de la frontera del sistema**: Todos los actores (humanos, organizativos o temporales) se sitúan fuera del límite del sistema, representando únicamente entidades externas que inician o participan en una interacción.
2. **Nivel de abstracción de negocio**: Los casos de uso expresan objetivos funcionales del dominio sin mezclar acciones de navegación o interfaz (como apertura de pantallas o listados CRUD técnicos), que corresponden a iteraciones posteriores de refinamiento.
3. **Sin relaciones `<<include>>` ni `<<extend>>`**: Cada caso de uso representa una interacción directa y autónoma entre actor y sistema.

## Actores identificados

| Actor | Tipo | Descripción | Responsabilidades principales |
| :--- | :---: | :--- | :--- |
| **Gestor (ordenación académica)** | Humano / Organizativo | Responsable operativo de la gestión administrativa de las campañas de evaluación docente. | Configurar la plantilla fija del cuestionario |
| | | | Planificar la convocatoria semestral y generar las asignaciones |
| | | | Supervisar el nivel global de participación sin comprometer el anonimato |
| **Alumno** | Humano | Estudiante matriculado en docencias del semestre (excluyendo alumnos ERASMUS+ de la asignación). | Consultar sus docencias asignadas (pendientes y enviadas) |
| | | | Cumplimentar y enviar de forma individual y anónima cada evaluación |
| **Tiempo** | Temporal | Disparador automático del sistema regido por el calendario de la convocatoria. | Activar la convocatoria en su fecha de apertura y notificar a los alumnos |
| | | | Enviar recordatorios recurrentes mientras el plazo sigue abierto |
| | | | Cerrar la convocatoria en la fecha límite y publicar los resultados |
| **Profesor** | Humano | Docente impartidor evaluado en cada asignatura y grado en el que participa. | Consultar las medias por ítem, media global, número de valoraciones y comentarios de sus docencias tras el cierre |
| | | | Exportar los resultados consolidados de sus docencias |
| **Director de grado** | Humano / Organizativo | Responsable académico de una titulación concreta. | Consultar los resultados consolidados segmentados por su grado |
| | | | Exportar los informes de resultados de su titulación |
| **Departamento de calidad** | Organizativo | Unidad institucional encargada del aseguramiento de la calidad docente. | Consultar los resultados consolidados globales de toda la convocatoria |
| | | | Exportar los informes institucionales para evaluación de calidad |

### Decisiones sobre el alcance de actores

- **Alumnos ERASMUS+**: No se modelan como un actor separado; son instancias de **Alumno** (`Estudiante` con `esErasmus = true` en el modelo del dominio) a las que no se les generan asignaciones de evaluación.
- **Campus Virtual / Panal**: Actúa como entorno universitario de integración y autenticación, sin constituir un actor con objetivos de negocio propios en esta fase.

## Diagramas de actores y casos de uso

### Iteración 1 (`v1`) · Asociaciones directas

Primera identificación plana donde cada actor se conecta directamente con los casos de uso en los que interviene.

<div align="center">

| Actores y casos de uso · v1 |
| :-: |
| [![Diagrama de actores y casos de uso v1](../historico/v1/actoresCasosUso-v1.svg)](../historico/v1/actoresCasosUso-v1.svg) |
| Código fuente: [actoresCasosUso-v1.puml](../historico/v1/actoresCasosUso-v1.puml) |

</div>

### Iteración 2 (`v2`) · Generalización de roles de consulta

Refinamiento estructural aplicando **herencia entre actores (`--|>`)**: dado que **Profesor**, **Director de grado** y **Departamento de calidad** ejecutan las mismas operaciones funcionales de consulta y exportación tras el cierre, **Director de grado** y **Departamento de calidad** heredan las asociaciones de **Profesor**, eliminando el cruce de líneas y diferenciándose únicamente por el ámbito de visibilidad de los datos (docencia, grado o institución).

<div align="center">

| Actores y casos de uso · v2 |
| :-: |
| [![Diagrama de actores y casos de uso v2](../historico/v2/actoresCasosUso-v2.svg)](../historico/v2/actoresCasosUso-v2.svg) |
| Código fuente: [actoresCasosUso-v2.puml](../historico/v2/actoresCasosUso-v2.puml) |

</div>

## Catálogo de casos de uso

### Resumen por actor

| Actor | Casos de uso asociados |
| :--- | :--- |
| **Gestor (ordenación académica)** | `configurarCuestionario()`, `prepararConvocatoria()`, `consultarParticipacion()` |
| **Alumno** | `consultarAsignaciones()`, `responderEvaluacion()` |
| **Tiempo** | `abrirConvocatoria()`, `enviarRecordatorios()`, `cerrarConvocatoria()` |
| **Profesor** *(rol base de consulta)* | `consultarResultados()`, `exportarResultados()` |
| **Director de grado** *(hereda de Profesor)* | `consultarResultados()`, `exportarResultados()` *(ámbito: titulación)* |
| **Departamento de calidad** *(hereda de Profesor)* | `consultarResultados()`, `exportarResultados()` *(ámbito: institución)* |

### Descripción funcional a nivel de negocio

#### Gestión de campaña (Gestor)
- **`configurarCuestionario()`**: Define o revisa la plantilla común de 11 ítems numéricos obligatorios (escala 1–5) y el enunciado de observaciones opcionales antes de activar la convocatoria.
- **`prepararConvocatoria()`**: Crea la convocatoria semestral fijando `fechaApertura` y `fechaCierre`, vincula el cuestionario común y genera las `AsignacionEvaluacion` para los alumnos elegibles (excluyendo alumnos ERASMUS+).
- **`consultarParticipacion()`**: Consulta el recuento y porcentaje de evaluaciones enviadas frente a asignadas para supervisar el desarrollo de la campaña sin vincular identidad con respuestas.

#### Participación estudiantil (Alumno)
- **`consultarAsignaciones()`**: Muestra al alumno sus docencias asignadas en la convocatoria activa (diferenciando cada combinación de profesor y asignatura), distinguiendo las pendientes de las ya enviadas.
- **`responderEvaluacion()`**: Permite cumplimentar los 11 ítems obligatorios (escala 1–5) y las observaciones opcionales de una docencia pendiente, registrando su envío individual anónimo sin posibilidad de edición posterior ni guardado parcial.

#### Automatización temporal (Tiempo)
- **`abrirConvocatoria()`**: Habilita la recepción de evaluaciones al alcanzarse `fechaApertura` y emite la notificación inicial en el Campus Virtual/Panal y por correo electrónico.
- **`enviarRecordatorios()`**: Emite avisos periódicos en el Campus Virtual/Panal y por correo electrónico a los alumnos que mantienen asignaciones pendientes mientras el plazo sigue abierto.
- **`cerrarConvocatoria()`**: Finaliza el periodo de respuesta al alcanzarse `fechaCierre`, bloquea nuevos envíos y pone los resultados consolidados a disposición simultánea del profesorado, dirección de grado, departamento de calidad y gestión.

#### Consulta y explotación de resultados (Profesor, Director de grado, Departamento de calidad)
- **`consultarResultados()`**: Muestra el número de valoraciones (`N`), las 11 medias por ítem, la media global calculada y los comentarios abiertos tras el cierre, filtrados según el rol: sus docencias para el **Profesor**, su titulación (`Grado`) para el **Director de grado** y la vista global del centro para el **Departamento de calidad**.
- **`exportarResultados()`**: Genera y descarga un informe en formato PDF o Excel con los resultados consolidados y observaciones correspondientes al ámbito del actor solicitante.

## Trazabilidad y exclusiones del dominio

- **Correspondencia con el Modelo del Dominio v3**: Los casos de uso operan directamente sobre `Cuestionario` e `Item` (configuración), `Convocatoria` y `AsignacionEvaluacion` (planificación, participación y notificaciones), y `Evaluacion` y `Puntuacion` agrupadas por `Docencia` y `Grado` (envío anónimo y cálculo de resultados).
- **Comportamientos excluidos explícitamente**: Por requisito expreso del cliente en la [sesión 01](../../sesiones/sesion01.md), no existen casos de uso para eliminar evaluaciones recibidas, censurar observaciones opcionales ni modificar respuestas una vez enviadas.

---

[Casos de uso](../README.md) · [Priorización →](priorizacion-casos-uso.md) · [Volver arriba](#encuestas-de-evaluación-docente---actores-y-casos-de-uso)
