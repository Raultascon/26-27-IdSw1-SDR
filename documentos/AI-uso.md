# Declaración de uso de IA

[Inicio](../README.md) · [Convenciones](CONVENCIONES.md)

Registro central de la asistencia con IA en el proyecto. Reúne las entradas de documentación y casos de uso de este archivo y las del modelo del dominio antes ubicadas en `modelos/seguimiento/AI-uso.md`. Las referencias del modelo apuntan directamente a este registro.

Cada entrada recoge herramientas y fechas, contexto y evaluación crítica, trazabilidad de la conversación y validación. «No consta» indica información ausente en el registro original; no presupone que se realizara o no una revisión.

## Índice

- [Modelo del dominio v1](#modelo-del-dominio-v1)
- [Modelo del dominio v3](#modelo-del-dominio-v3)
- [Actores y casos de uso v1 y v2](#actores-y-casos-de-uso-v1-y-v2)
- [Refactor de actores y casos de uso v3](#refactor-de-actores-y-casos-de-uso-v3)
- [Estructuración inicial de la documentación](#estructuración-inicial-de-la-documentación)
- [Rediseño de README y unificación del registro](#rediseño-de-readme-y-unificación-del-registro)
- [Detallado del caso de uso 4](#detallado-del-caso-de-uso-4)
- [Detallado de los casos de uso 6 y 7](#detallado-de-los-casos-de-uso-6-y-7)
- [Detallado de los casos de uso 8 y 9](#detallado-de-los-casos-de-uso-8-y-9)
- [Detallado de los casos de uso 10 y 11](#detallado-de-los-casos-de-uso-10-y-11)
- [Detallado de los casos de uso 1 y 2](#detallado-de-los-casos-de-uso-1-y-2)
- [Detallado de los casos de uso 3 y 5](#detallado-de-los-casos-de-uso-3-y-5)
- [Prototipado de los casos de uso 1 y 2](#prototipado-de-los-casos-de-uso-1-y-2)
- [Prototipado de los casos de uso 3 y 4](#prototipado-de-los-casos-de-uso-3-y-4)
- [Prototipado de los casos de uso 5 y 6](#prototipado-de-los-casos-de-uso-5-y-6)
- [Prototipado de los casos de uso 7 y 8](#prototipado-de-los-casos-de-uso-7-y-8)
- [Prototipado de los casos de uso 9 y 10](#prototipado-de-los-casos-de-uso-9-y-10)
- [Prototipado de los casos de uso 11 y 12](#prototipado-de-los-casos-de-uso-11-y-12)
- [Revisión del repositorio y navegación](#revisión-del-repositorio-y-navegación)
- [Revisión del modelo y los casos de uso](#revisión-del-modelo-y-los-casos-de-uso)
- [Preparación del modelo del dominio v5](#preparación-del-modelo-del-dominio-v5)
- [Validación histórica de casos de uso](#validación-histórica-de-casos-de-uso)

## Modelo del dominio v1

### Herramientas y fechas

- **Herramienta:** Google Gemini.
- **Fecha de la conversación:** 2026-11-05 (el registro original indicaba noviembre de 2026 como periodo de uso).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí
- **Propósito:** Asistencia técnica en la sintaxis de PlantUML para representar el diagrama de clases del modelo del dominio a partir de las entidades, atributos y relaciones conceptuales identificadas.
- **Evaluación crítica:** La IA propuso una estructuración básica en PlantUML. Se revisó y adaptó manualmente la jerarquía de herencia, las asociaciones y la nomenclatura para asegurar que se respetara estrictamente el lenguaje del cliente y el formato de clases conceptuales de la asignatura.

### Trazabilidad de la conversación

- **URL:** https://share.gemini.google/6Pxj8vXCknue
- **Fecha:** 2026-11-05
- **Resumen:** Se utilizó la sesión para traducir a código PlantUML las clases conceptuales, atributos lógicos y relaciones previamente acordadas en el glosario. Se realizaron ajustes en la distribución de las conexiones para optimizar la legibilidad del diagrama.
- **Commits asociados:** [`aa93fa7`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/aa93fa78f59a17c95670d932ddb26ebf58cecece)

### Validación

- **Mecanismos de validación:** Se contrastó la estructura del diagrama generado en PlantUML contra los apuntes de la asignatura (verificando la ausencia de tipos de datos técnicos de programación o atributos propios de bases de datos) y contra los requerimientos establecidos en la toma de notas.
- **Errores detectados:** Se corrigieron dependencias y asociaciones innecesarias sugeridas en el borrador inicial, conservando únicamente las clases conceptuales, enumerados y relaciones esenciales del dominio.

## Modelo del dominio v3

### Herramientas y fechas

- **Herramienta:** Codex.
- **Fecha:** 2026-11-20.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Obtener el código PUML, revisar posibles errores y proponer mejoras a la versión del modelo del dominio; ayudar a redactar los archivos Markdown, revisar la documentación y añadir enlaces y vínculos entre documentos y referencias.

## Actores y casos de uso v1 y v2

### Herramientas y fechas

- **Herramienta:** Google Gemini, según la conversación registrada.
- **Fecha:** 2026-11-23.
- **Seguimiento:** [Issue #15](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/15).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí
- **Propósito:** Estructurar la documentación funcional (`documentos/casos-uso/documentacion/actores-casos-uso.md`) trazada al Modelo del dominio v3 y a la minuta de la sesión 01, generar el código fuente PlantUML para las iteraciones `v1` (`actoresCasosUso.puml`) y `v2` (`actoresCasosUso-v2.puml`), y redactar la guía de lectura (`documentos/casos-uso/README.md`).
- **Evaluación crítica:**
  - **Aceptado:** Modelado de los 6 actores externos fuera de la frontera del sistema (`Gestor (ordenación académica)`, `Alumno`, `Tiempo`, `Profesor`, `Director de grado` y `Departamento de calidad`), redacción de los casos de uso a nivel de negocio y refactorización en `v2` mediante herencia (`--|>`) desde `Profesor` hacia `Director de grado` y `Departamento de calidad`.
  - **Rechazado:** Propuestas intermedias con relaciones `<<include>>`, verbos de apertura de pantalla (`abrir...()`), división en múltiples diagramas funcionales por versión y enlaces superiores de navegación (`Índice`) innecesarios.

### Trazabilidad de la conversación

- **URL:** `https://share.gemini.google/WByScE1PAU3p`
- **Fecha:** 2026-11-23
- **Resumen:** Definición del catálogo de casos de uso a nivel de negocio para los 6 actores externos, generación de los diagramas PlantUML (`v1` con asociaciones directas y `v2` con herencia de roles de consulta) y redacción de la documentación y guía de lectura tras depurar errores de abstracción y formato señalados durante la revisión.
- **Commits asociados:**
  - [`4acc0cd`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/4acc0cd) (`feat(cu): añade diagramas v1 y v2 de actores y casos de uso [refs #15]`)
  - [`d6c9a0a`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/d6c9a0a) (`docs(cu): documenta actores y casos de uso a nivel de negocio [refs #15]`)
  - Commits posteriores de corrección (`fix(cu)`) y guía de lectura (`docs(cu)`) vinculados a `[refs #15]` en la rama `feat/issue-15-encontrar-actores-y-casos-de-uso`

### Validación

La revisión y los errores detectados se conservan en la [validación histórica de casos de uso](#validación-histórica-de-casos-de-uso), tal como estaban documentados en el registro general.

## Refactor de actores y casos de uso v3

### Herramientas y fechas

- **Herramienta:** Claude (Anthropic).
- **Fechas:** 2026-11-23 a 2026-11-24.
- **Seguimiento:** [Issue #22](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/22).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí
- **Propósito:** Apoyo para revisar el PR #19 frente a la minuta de la sesión 01, redactar la propuesta de mejoras publicada en Discussions y aplicar en los archivos los cambios acordados por el equipo en el Issue #22, con un commit por cambio.
- **Evaluación crítica:**
  - **Aceptado tras revisión:** actor abstracto `ConsultorResultados` en lugar de la herencia desde `Profesor`; herencia del `Gestor` desde ese rol (comprobada con la sesión 01); Campus Virtual / Panal como actor secundario; casos de uso de gestión de convocatoria y asignaciones (marcados como pendientes de validar con el cliente); diagramas de contexto y glosario propio enlazado al del modelo del dominio.
  - **Rechazado:** mover los diagramas a una carpeta `modelosUML`, porque el resto del repositorio usa `diagramas/` y cambiarlo solo en casos de uso rompía la coherencia. Se deja como decisión de grupo.
  - **Rechazado:** modelar el Servidor de correo como actor secundario. El correo es solo un canal de notificación y no una entidad externa con interacción propia.
  - **Corregido por el equipo:** la propuesta inicial sustituía el contenido de la v2. Se decidió conservar el texto original de la v2 y documentar el refactor en una sección propia con registro de cambios, para mantener la trazabilidad.

### Trazabilidad de la conversación

- **URL:** `https://claude.ai/code/session_01SfiCNLLgbq132FYQ84Y1eY`
- **Fecha:** 2026-11-23 a 2026-11-24
- **Resumen:** Apoyo en la revisión del PR #19 y en la aplicación del refactor acordado en Discussions. La IA propuso alternativas y aplicó los cambios en la rama `refactor/issue-22-refactorizar-actores-y-casos-de-uso`; el equipo decidió qué cambios aceptar, cuáles descartar y cómo documentarlos, y revisó el resultado antes de subirlo.
- **Commits asociados:**
  - `d87b04b` (`refactor(cu): unifica diagrama y añade actor abstracto ConsultorResultados [refs #22]`)
  - `5e3b9d5` (`fix(cu): asocia consulta y exportación de resultados al Gestor [refs #22]`)
  - `653e87e` (`feat(cu): añade Campus Virtual y Servidor de correo como actores secundarios [refs #22]`)
  - `f522d34` (`feat(cu): añade casos de uso de gestión de convocatoria y asignaciones [refs #22]`)
  - `2dac07b` (`feat(cu): añade diagramas de contexto del Gestor y del Alumno [refs #22]`)
  - `e6ecbe0` (`docs(cu): añade glosario de actores y casos de uso [refs #22]`)
  - `f65f73c` (`docs(cu): registra la revisión v3 en la información del artefacto [refs #22]`)
  - `b7fa992` (`refactor(cu): retira Servidor de correo como actor secundario [refs #22]`)
  - `ab412c1` (`feat(cu): exporta diagramas v3 y de contexto a SVG [refs #22]`)
  - `3b4257f` (`fix(cu): corrige enlace roto al modelo del dominio v3 [refs #22]`)
  - `4880ae1` (`docs(cu): conserva la versión v2 y documenta el refactor v3 en sección propia [refs #22]`)

### Validación

El registro original indica que el equipo decidió qué cambios aceptar, cuáles descartar y cómo documentarlos, y revisó el resultado antes de subirlo. Se conserva el detalle en la [validación histórica de casos de uso](#validación-histórica-de-casos-de-uso).

## Estructuración inicial de la documentación

### Herramientas y fechas

- **Herramienta:** OpenAI Codex.
- **Fecha:** 2026-11-24.
- **Seguimiento:** [Issue #21](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/21).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Comparar repositorios de cursos anteriores, reorganizar la navegación, redactar el README y revisar el formato y los enlaces de la documentación.
- **Evaluación crítica:** Se adoptó la navegación por artefactos de [Jorgestor](https://github.com/martinlopez7/25-26-IdSw1-SdR) mediante enlaces Markdown. El estado de los entregables se contrastó con la minuta, la documentación integrada y el seguimiento de los issues. En esa revisión, los artefactos de fases posteriores figuraban como pendientes de elaboración o de integración, según su estado.

### Trazabilidad de la conversación

- **Mensaje declarado originalmente:** `docs(repo): reorganiza la navegación de la documentación [refs #21]`.
- **Commit localizado en el historial:** [`869cabe`](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/869cabe), con el mensaje `docs(repo): reorganiza la portada y la navegación [refs #21]`.

### Validación

- **Comprobaciones registradas:** Revisión de rutas y anclas internas, tablas y bloques de código. Se corrigió un enlace al modelo v3 y se cerró el bloque de plantilla de las convenciones.

## Rediseño de README y unificación del registro

### Herramientas y fechas

- **Herramienta:** OpenAI Codex.
- **Fecha:** 2026-11-24.
- **Seguimiento:** [Issue #21](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/21), rama `feat/issue-21-estructuracion-visual`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Rediseñar los cuatro README con recursos SVG locales y navegación mediante iconos, contrastar su contenido con la minuta y el refactor ya integrado y reunir los registros de IA.
- **Criterios aplicados a la propuesta:** Paleta inspirada en las capturas de Panal y organización inspirada de Jorgestor; marca gráfica propia para el proyecto académico. Se conserva la documentación de requisitos y sus diagramas. Se elimina el archivo de acceso de la ruta antigua y se actualizan sus referencias al registro central.
- **Corrección detectada:** La portada anterior indicaba que los diagramas de contexto estaban pendientes de integración; ya se habían integrado en el repositorio. Se actualizó ese estado.
- **Límite de la consolidación:** Se conservan las declaraciones históricas, sin atribuir herramientas, conversaciones o revisiones humanas no documentadas.

### Trazabilidad de la conversación

- **Referencias consultadas:** README y documentos de los repositorios del profesor de 2026–2027, temario general y sesiones de 2025–2026 y 2024–2025; README del modelo y registro de IA de Jorgestor.
- **Commits asociados:** Identificados por los mensajes `style(readme): unifica la identidad visual con Panal [refs #21]` y `docs(ia-uso): centraliza los registros de asistencia [refs #21]` en la rama del issue.

### Validación

- **Comprobaciones técnicas:** Revisión de enlaces relativos y anclas, validez de los SVG y visualización de los README. Comparación del alcance de archivos con el estado inicial.

## Detallado del caso de uso 4

### Herramientas y fechas

- **Herramienta:** Claude Code (Anthropic).
- **Fecha:** 2026-12-16.
- **Seguimiento:** [Issue #30](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/30), rama `feat/issue-30-detallar-caso-de-uso-4`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Redactar la [ficha de consultar resultados](casos-uso/historico/v3/detalladoCasosDeUso/consultarResultados/README.md), preparar el diagrama de estados en PlantUML, generar el SVG y enlazarlos en el [índice de detallado](casos-uso/historico/v3/detalladoCasosDeUso/README.md).
- **Evaluación crítica:** Se siguió el formato del CU 8 (`exportarResultados()`), que tiene el mismo actor y los mismos estados de entrada y salida (`CONVOCATORIA_CERRADA`). La IA propuso una selección previa de docencia, una salida de error cuando no hay resultados, una cancelación y el tratamiento de las docencias con 0 valoraciones. Se descartaron porque la [minuta](sesiones/sesion01.md) no los recoge y se decidió incluir solo lo que dijo el cliente. Tampoco se concretó qué resultados ven el director de grado y el departamento de calidad: el cliente aceptó mantenerlos en la [sesión 02](sesiones/sesion02.md#2-actores-del-sistema), pero no indicó su alcance, por lo que la ficha lo deja pendiente de confirmar.

### Trazabilidad de la conversación

- **Conversación:** Sesión local de Claude Code sin enlace compartido.
- **Resumen:** Se pidió analizar los pull requests del equipo para mantener la estructura de carpetas, los nombres de rama y commit y el formato de fichas y diagramas. El trabajo se dividió en commits pequeños, revisando cada uno antes de confirmarlo. Cada dato de la ficha y del diagrama se enlazó con su apartado de la minuta.
- **Commits asociados:** `1210283`, `1285397` y `0e256ea` (diagrama PlantUML), `3f8b367` (SVG), `3aa2ce0` y `35bf1a4` (ficha) y `4c18136` (enlace en el índice).

### Validación

- **Comprobaciones:** Se contrastó cada línea del diagrama y cada criterio de aceptación con los apartados 2, 3, 5 y 6 de la [sesión 01](sesiones/sesion01.md) y con la [sesión 02](sesiones/sesion02.md). El SVG se generó con PlantUML 1.2026.10, la misma versión que los del CU 8 y 9, y se revisó su visualización. Se verificaron los enlaces relativos y las anclas añadidas.
- **Corrección:** Se eliminaron del diagrama y de la ficha los flujos alternativos propuestos por la IA que no tenían respaldo en las minutas.

## Detallado de los casos de uso 6 y 7

### Herramientas y fechas

- **Herramienta:** ChatGPT.
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #33](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/33).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Me ayudo a redactar y estrucurar la documentación, mejorar de la presentación visual de los archivos README.md y a generar el código PlantUML de los diagramas de estados de `cerrarConvocatoria()` y `enviarRecordatorios()`.
- **Evaluación crítica:** Se tomaron como referencia los casos de uso detallados por el equipo, los ejemplos del repositorio del profesor, el modelo del dominio v3 y las minutas de las dos reuniones con el cliente.

### Trazabilidad de la conversación

- **Resumen:** Se utilizó la IA como apoyo para analizar la documentación del repositorio, organizar y mejorar visualmente los README.md y obtener el código PlantUML correspondiente a ambos casos de uso, manteniendo el formato establecido por el equipo.
- **Commits asociados:** `b7f618b`, `6c5cd3a` (CU 6), `0a149c9` (CU 7).

### Validación

- **Mecanismos de validación:** Revisión de los diagramas y de la documentación respecto a los requisitos del cliente, el modelo del dominio y los diagramas de contexto.

## Detallado de los casos de uso 8 y 9

### Herramientas y fechas

- **Herramienta:** OpenAI Codex.
- **Fecha:** 2026-12-15.
- **Seguimiento:** [Issue #34](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/34), rama `feat/issue-34-detallar-casos-de-uso-8-y-9`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Preparar los diagramas de estados en PlantUML y generar los SVG.
- **Evaluación crítica:** Se tomó como referencia la conversación entre actor y sistema de [IdSw1](https://github.com/mmasias/IdSw1/blob/main/temario/contenidos/00008-Cdu.dCdU.md) y [pySigHor](https://github.com/mmasias/pySigHor/tree/main/RUP/00-casos-uso/02-detalle/configurarPreferenciasProfesor). Los estados de entrada y salida se tomaron del [diagrama de contexto del gestor](casos-uso/historico/v3/diagramas/diagramaContexto-gestor.svg). La cancelación, el fallo al generar el informe y la respuesta ante una plantilla incompleta se marcaron como propuestas porque la [minuta](sesiones/sesion01.md) no concreta esos casos.

### Trazabilidad de la conversación

- **Resumen:** Se pidió seguir el formato del equipo y los ejemplos del profesor. Se usó el [escenario de Estadística en dos grados](modelos/historico/v3/documentacion/escenarios-v3.md#e-02) para comprobar qué resultados corresponden a cada grado. Para el cuestionario se distinguió entre incluir la pregunta de observaciones y responderla, que es opcional.
- **Commits asociados:** `79b2529` (CU 8), `4f878d8` (CU 9) y `ad4c74f` (enlaces en las guías de lectura).

### Validación

- **Comprobaciones:** Se revisó la distribución de los diagramas, se comprobó que los SVG se regeneran sin diferencias y se verificaron los enlaces relativos y las anclas añadidas.
- **Corrección:** La portada y la guía de casos de uso aún indicaban que la priorización estaba pendiente. Se enlazó la [tabla de priorización](casos-uso/historico/v3/documentacion/priorizacion-casos-uso.md) ya integrada en el repositorio.

## Detallado de los casos de uso 10 y 11

### Herramientas y fechas

- **Herramienta:** Google Gemini.
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #35](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/35), rama `feat/issue-35-detallar-casos-uso-10-11`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Asistencia en el diseño y la sintaxis de los diagramas de estados en PlantUML (`consultarParticipacion.puml` y `modificarConvocatoria.puml`).
- **Evaluación crítica:** Se tomó como referencia el [diagrama de contexto del gestor](casos-uso/historico/v3/diagramas/diagramaContexto-gestor.svg) para fijar los estados de entrada y salida, junto con el vocabulario de requisitos y el código de colores usado en `detalladoCasosDeUso/` (verde para flujo principal, rojo para errores de validación y azul para cancelación o salida sin cambios). En `modificarConvocatoria()` se separó la edición en `CONVOCATORIA_PREPARADA` y en `CONVOCATORIA_ABIERTA`, y en `consultarParticipacion()` se limitó la salida a recuentos agregados para preservar el anonimato.

### Trazabilidad de la conversación

- **Resumen:** Se pidió ayuda con el diseño de los archivos `.puml` de los casos de uso 10 (`consultarParticipacion()`) y 11 (`modificarConvocatoria()`), ajustando nodos de decisión, guardas de validación y notas de transición.
- **Commits asociados:** `be781b1`, `3125df7`, `927b52e` (CU 10), `29bb93b`, `906760e`, `83ad41c` (CU 11) y `c2a2bee` (enlaces en el índice).

### Validación

- **Comprobaciones:** Se revisó visualmente el renderizado de ambos diagramas al exportarlos a SVG, comprobando que las transiciones y notas se lean correctamente, y se contrastaron los estados con el [diagrama de contexto del gestor](casos-uso/historico/v3/diagramas/diagramaContexto-gestor.svg) y el [modelo del dominio v3](modelos/historico/v3/documentacion/dominio-v3.md).
- **Corrección:** Se ajustó el nombre del caso de uso 11 a `modificarConvocatoria()` para coincidir con el catálogo vigente.

## Detallado de los casos de uso 1 y 2

### Herramientas y fechas

- **Herramienta:** Google Antigravity (Gemini).
- **Fecha:** 2026-12-16.
- **Seguimiento:** [Issue #31](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/31), rama `feat/issue-31-detallar-casos-de-uso-1-y-2`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Redactar las fichas (`README.md`), elaborar los diagramas de especificación en PlantUML, generar los archivos SVG de `prepararConvocatoria()` (CU 1) y `consultarAsignaciones()` (CU 2), y enlazarlos en el [índice de detallado](casos-uso/historico/v3/detalladoCasosDeUso/README.md).
- **Evaluación crítica:** Se mantuvo el mismo formato y nivel de abstracción que los casos 8 y 9. Los estados de entrada y salida se tomaron del [diagrama de contexto del gestor](casos-uso/historico/v3/diagramas/diagramaContexto-gestor.svg) para el CU 1 (`SISTEMA_DISPONIBLE` → `CONVOCATORIA_PREPARADA`) y del [diagrama de contexto del alumno](casos-uso/historico/v3/diagramas/diagramaContexto-alumno.svg) para el CU 2 (`SISTEMA_DISPONIBLE` → `ASIGNACIONES_MOSTRADAS`). Se señaló expresamente como propuesta a validar con el cliente el tratamiento de cancelación, fechas inválidas o duplicidad de convocatoria y error de consulta al Campus Virtual / Panal en el CU 1, así como los avisos ante ausencia de convocatoria abierta o condición ERASMUS+ en el CU 2, ya que la [minuta](sesiones/sesion01.md) no detalla esos flujos alternativos.

### Trazabilidad de la conversación

- **Resumen:** Se pidió detallar una primera version de los casos de uso 1 y 2 y añadir los botones de navegación en el índice. Para los criterios de aceptación se contrastaron las [reglas y trazabilidad](modelos/historico/v3/documentacion/trazabilidad-v3.md), el [escenario E-01](modelos/historico/v3/documentacion/escenarios-v3.md#e-01) (dos asignaturas y sustitución) y el [escenario E-02](modelos/historico/v3/documentacion/escenarios-v3.md#e-02) (separación por grado).
- **Commits asociados:** `537920e` (CU 1), `b46ed27` (CU 2) y `4bab9ec` (botones de navegación en el índice de detallado).

### Validación

- **Comprobaciones:** Se comprobó la validez XML de los SVG generados, la ausencia de solapamientos entre notas y la resolución de todos los enlaces relativos y anclas en las fichas de [prepararConvocatoria](casos-uso/historico/v3/detalladoCasosDeUso/prepararConvocatoria/README.md) y [consultarAsignaciones](casos-uso/historico/v3/detalladoCasosDeUso/consultarAsignaciones/README.md).
- **Corrección:** La primera versión de los SVG resultaba demasiado ancha (`1312×973 px` en CU 1 y `1172×696 px` en CU 2) frente a los demas diagramas. Se ajustaron los saltos de línea en los `.puml` y se regeneraron ambos SVG (`995×1033 px` y `792×711 px`) para mejorar su legibilidad en GitHub.

## Detallado de los casos de uso 3 y 5

### Herramientas y fechas

- **Herramienta:** Claude (Anthropic).
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #32](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/32), rama `feat/issue-32-detallar-casos-de-uso-3-y-5`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Apoyo en la redacción de las fichas y los diagramas de estados de `responderEvaluacion()` y `abrirConvocatoria()` siguiendo el formato de las fichas ya integradas, y generación de los SVG.
- **Evaluación crítica:** Los estados de entrada y salida se contrastaron con los diagramas de contexto del [alumno](casos-uso/historico/v3/diagramas/diagramaContexto-alumno.svg) y del [gestor](casos-uso/historico/v3/diagramas/diagramaContexto-gestor.svg), y las salidas alternativas de `responderEvaluacion()` con el [diagrama de actividad del modelo v3](modelos/historico/v3/documentacion/dominio-v3.md#envío-y-conservación). Los casos que la [minuta](sesiones/sesion01.md) no concreta se marcaron como propuestas para revisar con el cliente.

### Trazabilidad de la conversación

- **Commits asociados:** `fe6d965` y `2f84e03` (CU 3), `36fa674` y `6c93a1c` (CU 5) y `2202e0f` (enlaces en el índice de detallado).

### Validación

- **Comprobaciones:** Revisión de los diagramas, de los estados frente a los diagramas de contexto y de los enlaces relativos antes de abrir el PR.

## Prototipado de los casos de uso 1 y 2

### Herramientas y fechas

- **Herramienta:** ChatGPT.
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #46](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/46).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Aprender el funcionamiento y la sintaxis de PlantUML Salt para el prototipado de casos de uso, tomando como referencia los ejemplos del repositorio del profesor.

### Trazabilidad de la conversación

- **Resumen:** Se utilizó la IA para aprender a trasladar el detallado de los casos de uso a prototipos de interfaz, generar el código PlantUML Salt de `prepararConvocatoria()` y `consultarAsignaciones()` y estructurar visualmente el README.md de prototipado.
- **Commits asociados:** `2f9912b`(CU-1), `df82426`(CU-2), `87fb24a`.


### Validación

- **Mecanismos de validación:** Revisión de los prototipos respecto al detallado de los casos de uso y visualización de los resultados mediante PlantUML.

## Prototipado de los casos de uso 3 y 4

### Herramientas y fechas

- **Herramienta:** Claude Code (Anthropic).
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #48](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/48), rama `feat/issue-48-prototipar-casos-de-uso-3-y-4`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Preparar los prototipos de [responder evaluación](casos-uso/historico/v3/prototipadoCasosDeUso/responderEvaluacion/README.md) y [consultar resultados](casos-uso/historico/v3/prototipadoCasosDeUso/consultarResultados/README.md) en PlantUML Salt y generar los SVG.
- **Evaluación crítica:** Se siguió el formato de los prototipos 1, 2, 9 y 10 y se dibujó una pantalla por cada situación del detallado. En el CU 3 se incluyeron los ítems pendientes y el envío rechazado porque figuran en su detallado; el abandono no tiene pantalla propia y enlaza con la [consulta de asignaciones](casos-uso/historico/v3/prototipadoCasosDeUso/consultarAsignaciones/README.md). En el CU 4 no se añadieron errores, cancelación ni selección de docencia, porque su detallado no los recoge. La IA propuso marcar en rojo los ítems pendientes; se descartó porque los demás prototipos no usan colores. Los datos de ejemplo se tomaron de los [escenarios E-01 y E-02](modelos/historico/v3/documentacion/escenarios-v3.md#e-02) para no inventar cifras.

### Trazabilidad de la conversación

- **Conversación:** Sesión local de Claude Code sin enlace compartido.
- **Resumen:** Se pidió analizar los prototipos ya integrados para mantener la estructura de carpetas, los nombres de archivo y el estilo de las pantallas. Cada pantalla se revisó antes de confirmar su commit.
- **Commits asociados:** `393a17d`, `8ebdf82`, `cc98066` y `dd1a084` (pantallas del CU 3), `e4013ff` (página del CU 3), `45b39b5` y `729fad6` (pantallas del CU 4), `9716a27` (página del CU 4) y `5166912` (índice de prototipado).

### Validación

- **Comprobaciones:** Se compararon los enunciados del cuestionario con la [sesión 01](sesiones/sesion01.md#detalle-de-los-ítems-del-cuestionario) y cada pantalla con su detallado. Se comprobaron las medias globales del escenario E-02 (48/11 ≈ 4,36 y 29/11 ≈ 2,64). Los SVG se generaron con PlantUML 1.2026.10, la misma versión que los demás prototipos.
- **Corrección:** Las opciones de puntuación se separaron en celdas distintas porque al principio solo se dibujaba el primer botón de cada ítem.

## Prototipado de los casos de uso 5 y 6

### Herramientas y fechas

- **Herramienta:** Google Antigravity (Gemini).
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #49](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/49), rama `feat/issue-49-prototipar-casos-de-uso-5-y-6`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Preparar los prototipos de [abrir convocatoria](casos-uso/historico/v3/prototipadoCasosDeUso/abrirConvocatoria/README.md) y [cerrar convocatoria](casos-uso/historico/v3/prototipadoCasosDeUso/cerrarConvocatoria/README.md) en PlantUML Salt, generar los archivos SVG y enlazarlos en el [índice de prototipado](casos-uso/historico/v3/prototipadoCasosDeUso/README.md).
- **Evaluación crítica:** Se mantuvo el estilo sencillo y sin colores de los prototipos 1, 2, 9 y 10. Como ambos casos los dispara el actor `Tiempo` al alcanzarse `fechaApertura` y `fechaCierre`, se descartó incluir botones manuales de apertura o cierre para respetar la automatización ([RN-08](modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-08)) y se prototiparon los puntos de contacto del sistema con el exterior: en el CU 5, el aviso en el Campus Virtual / Panal, el correo inicial con las docencias asignadas, el resumen de convocatoria abierta con la plantilla bloqueada y la apertura sin asignaciones (indicando que los alumnos ERASMUS+ no reciben notificación); en el CU 6, el resumen de convocatoria cerrada, el aviso de disponibilidad simultánea de resultados para `ConsultorResultados`, la vista de fin de plazo con evaluaciones pendientes y la consolidación de una docencia con 0 valoraciones (`Sin valor` en lugar de `0,00`, según [C-06](modelos/historico/v3/documentacion/escenarios-v3.md#c-06)). Los datos de ejemplo se tomaron de los [escenarios E-01 y E-02](modelos/historico/v3/documentacion/escenarios-v3.md).

### Trazabilidad de la conversación

- **Conversación:** Sesión local de Google Antigravity sin enlace compartido.
- **Resumen:** Se analizaron las fichas detalladas de `abrirConvocatoria()` y `cerrarConvocatoria()` junto con los prototipos ya integrados en `develop`, se elaboraron cuatro vistas en PlantUML Salt por caso de uso, se exportaron los ocho SVG y se actualizó el índice de prototipado.
- **Commits asociados:** `b6391ee`, `7359a4a`, `c308765` y `fe13121` (pantallas del CU 5), `04e41aa` (página del CU 5), `08a51c8`, `589ab01`, `b7cc76a` y `c8e9f14` (pantallas del CU 6), `b94cc06` (página del CU 6) y `6295fc3` (índice de prototipado).

### Validación

- **Comprobaciones:** Se contrastó cada vista con las fichas de [abrirConvocatoria](casos-uso/historico/v3/detalladoCasosDeUso/abrirConvocatoria/README.md) y [cerrarConvocatoria](casos-uso/historico/v3/detalladoCasosDeUso/cerrarConvocatoria/README.md), la [sesión 01](sesiones/sesion01.md) y las comprobaciones C-01, C-06, C-07 y C-08 del modelo del dominio v3. Se verificó la generación XML de los ocho SVG sin errores de sintaxis, la codificación UTF-8 y la resolución de todos los enlaces relativos.
- **Corrección:** Se emplearon etiquetas `<i>...</i>` por línea individual y se evitaron paréntesis o comillas que PlantUML Salt pudiera interpretar como controles de formulario.

## Prototipado de los casos de uso 7 y 8

### Herramientas y fechas

- **Herramienta:** Claude (Anthropic).
- **Fecha:** 2026-12-18.
- **Seguimiento:** [Issue #50](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/50), rama `feat/issue-50-prototipar-casos-de-uso-7-y-8`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Apoyo en los prototipos de [enviar recordatorios](casos-uso/historico/v3/prototipadoCasosDeUso/enviarRecordatorios/README.md) y [exportar resultados](casos-uso/historico/v3/prototipadoCasosDeUso/exportarResultados/README.md) en PlantUML Salt, siguiendo el formato de los prototipos ya integrados, y generación de los SVG.
- **Evaluación crítica:** Como el CU 7 lo inicia el Tiempo, se prototipa el aviso que ve el alumno en el Panal y no una pantalla de gestión. El CU 8 usa los datos del [escenario E-02](modelos/historico/v3/documentacion/escenarios-v3.md#e-02) y muestra cada grado por separado, sin media conjunta.

### Trazabilidad de la conversación

- **Commits asociados:** `1cae322` (CU 7), `9bea3b8` (CU 8) y `6be530f` (índice de prototipado).

### Validación

- **Comprobaciones:** Revisión de las pantallas frente a las fichas de detallado y comprobación de las medias del CU 8 con el escenario E-02.

## Prototipado de los casos de uso 9 y 10

### Herramientas y fechas

- **Herramienta:** OpenAI Codex.
- **Fecha:** 2026-12-17.
- **Seguimiento:** [Issue #51](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/51).

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Preparar los prototipos de [configurar cuestionario](casos-uso/historico/v3/prototipadoCasosDeUso/configurarCuestionario/README.md) y [consultar participación](casos-uso/historico/v3/prototipadoCasosDeUso/consultarParticipacion/README.md) en PlantUML Salt y generar los SVG.
- **Evaluación crítica:** Se tomaron como referencia la [edición de preguntas del curso anterior](https://github.com/martinlopez7/25-26-IdSw1-SdR/blob/main/documents/casos-de-uso/prototipadoCasosDeUso/editarPregunta/editarPregunta.puml) y la [consulta con y sin datos de pySigHor](https://github.com/mmasias/pySigHor/blob/main/RUP/00-casos-uso/02-detalle/consultarHorario/wireframes.puml). En el CU 9 se distingue entre el enunciado obligatorio de observaciones y la respuesta opcional del alumno. En el CU 10 solo se muestran recuentos y porcentajes de ejemplo, sin nombres ni respuestas individuales.

### Trazabilidad de la conversación

- **Resumen:** Se pidió seguir el detallado de ambos casos y mantener el formato sencillo de los prototipos 1 y 2. Se prepararon tres vistas para el cuestionario y cinco para la participación.
- **Commits asociados:** `0462740` (CU 9), `eb44a8d` (CU 10) y `251df3a` (índice y enlaces).

### Validación

- **Comprobaciones:** Se compararon los enunciados con la [sesión 01](sesiones/sesion01.md#detalle-de-los-ítems-del-cuestionario), se comprobaron las sumas y los porcentajes de participación y se regeneraron los ocho SVG sin diferencias.
- **Corrección:** Se ajustaron los saltos de línea de los enunciados largos para que se leyeran completos en la plantilla.

## Prototipado de los casos de uso 11 y 12

### Herramientas y fechas

- **Herramienta:** Google Gemini.
- **Fecha:** 2026-12-18.
- **Seguimiento:** [Issue #52](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/52), rama `feat/issue-52-prototipar-casos-11-12`.

### Contexto y evaluación crítica

- **¿Se usó?:** Sí.
- **Propósito:** Asistencia para generar los prototipos y los diseños de interfaz en PlantUML Salt de `modificarConvocatoria()` (CU 11) y `modificarAsignaciones()` (CU 12).
- **Evaluación crítica:** Se mantuvo el mismo formato PlantUML Salt usado en el resto de `prototipadoCasosDeUso/` y se contrastaron los prototipos y diseños con el detallado de ambos casos de uso y el modelo del dominio v3.

### Trazabilidad de la conversación

- **Resumen:** Generación de los prototipos y diseños de las vistas de edición en estado preparada/abierta, confirmación y error de rango de fechas para el CU 11, y de listado, edición, confirmación y error por duplicado/inconsistencia para el CU 12.
- **Commits asociados:** `48db41e` (CU 11), `65d8676` (CU 12) y `c4cd8b7` (enlaces en el índice).

### Validación

- **Comprobaciones:** Revisión visual de los prototipos y diseños en PlantUML.

## Revisión del repositorio y navegación

### Herramientas y fechas

- **Herramienta:** OpenAI Codex.
- **Fechas:** 17 y 18 de diciembre de 2026.
- **Seguimiento:** [Issue #57](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/57).

### Contexto y evaluación crítica

- **Propósito:** Resolver errores de navegación, revisar los diagramas PlantUML y comprobar que la documentación estuviera bien organizada.
- **Evaluación crítica:** Se contrastaron los prototipos con sus fichas y los avisos del Panal con la [regla RN-09](modelos/historico/v3/documentacion/trazabilidad-v3.md#rn-09).

### Trazabilidad de la conversación

- **Resumen:** Codex ayudó a corregir enlaces y duplicados, revisar los archivos PUML y completar las vistas que faltaban.
- **Commits asociados:** `fd6eedf`, `b120746`, `c542838`, `b19c9a0`, `7188812`, `6078135`, `4aab192`, `18d4788` y `a25dfdf`.

### Validación

- **Comprobaciones:** Se verificaron los enlaces entre las 13 fichas y sus prototipos y se comparó el texto de los SVG con el de las vistas generadas desde PlantUML.

## Revisión del modelo y los casos de uso

### Herramientas y fechas

Se utilizó OpenAI Codex el 21 de diciembre de 2026 para el [issue #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66).

### Contexto y evaluación crítica

Codex ayudó a preparar la v4, revisar el modelo y el glosario, preparar los diagramas PlantUML, actualizar las fichas y los prototipos y ordenar los enlaces. Se tomó como referencia [pyCelda](https://github.com/mmasias/pyCeldaPublico) para separar el modelo simple del detallado y distinguir las asociaciones de los cambios de estado.

Se mantuvieron los números de los casos de uso para conservar las referencias de los issues y los cuatro nombres que usó el cliente al priorizarlos. El ejemplo de la sustitución sirvió para comprobar que una encuesta puede contener tres cuestionarios con estados de envío independientes.

### Trazabilidad de la conversación

En una conversación local, sin enlace público, se pidió contrastar los apuntes de la [revisión del 18 de diciembre](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/64) con la documentación del equipo y los ejemplos del profesor. Los cambios se recogen en `9dd2c44` (modelo) y `ec04ddf` (casos de uso).

### Validación

Se corrigió el diagrama de contexto que permitía editar asignaciones después de la apertura. La propuesta de la ficha limita esa edición a la convocatoria preparada. Se comprobaron los enlaces internos, el recorrido de las 13 fichas y sus prototipos y la correspondencia entre las fuentes PlantUML y los textos de los SVG. Quedan pendientes la revisión del equipo y las [preguntas para David](casos-uso/documentacion/actores-casos-uso.md#para-confirmar-con-david).

Se corrigió la numeración de la revisión. Los primeros cambios del #66 mantenían la etiqueta v3. Se recuperaron el [modelo v3](modelos/historico/v3/README.md) y el [catálogo v3](casos-uso/historico/v3/README.md) desde `33b251b` para poder compararlos con la v4. Se comprobaron los enlaces entre versiones y la correspondencia de los diagramas archivados con los originales.

Al revisar el modelo se vio que Codex había cambiado el sentido de `AsignacionEvaluacion`. En `46d717b` se recuperó la relación directa con el estudiante y la docencia de la v3. Se usaron asociaciones simples con flechas y se comprobó que las dos vistas y la tabla describen las mismas 18 relaciones.

## Preparación del modelo del dominio v5

### Herramientas y fechas

OpenAI Codex, 23 de diciembre de 2026 · [Issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69).

### Contexto y evaluación crítica

Se siguió la estructura del [histórico de v3](modelos/historico/v3/README.md) para archivar la [v4](modelos/historico/v4/README.md). Los diagramas y las reglas de la v4 sirven de base para el borrador de la v5. La revisión de clases queda a cargo del equipo.

### Trazabilidad de la conversación

En una sesión local se pidió preparar el cambio de versión en un único commit, `docs(mdd): archiva la v4 y prepara la estructura de la v5 [refs #69]`.

### Validación

Se comprobaron los enlaces entre versiones y se compararon las fuentes PlantUML y los SVG archivados con los del [commit de origen](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/7841ee03f8e57ad5512f4cc860f932c4375f3df8).

### Elaboración del modelo del dominio v5

El 23 de diciembre de 2026 se incorporó la [propuesta de ChatGPT](https://chatgpt.com/g/g-p-6aecf66ec6ac8191bce92a4864c23be0-ingeneria-de-software-i/c/6b0d823d-88e0-83ed-82e8-640480b34e81) (acceso restringido) al trabajo del [issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69). La estructura inicial se preparó en el [commit 9938ade](https://github.com/Raultascon/26-27-IdSw1-SDR/commit/9938adef4fd16eb57bb78decfbe1613243fc4d34).

- **ChatGPT** analizó la v4, las observaciones del profesor y las alternativas para representar las campañas, las preguntas y las respuestas anónimas. Propuso el diagrama detallado, los dos escenarios de objetos, la actividad, la secuencia y los textos de la guía, el glosario, el dominio, los escenarios, la trazabilidad y la evolución.
- **OpenAI Codex** incorporó la respuesta seleccionada por el equipo, conservó la estructura de la vista simple editada a mano y ajustó la distribución de los diagramas. Regeneró los seis SVG con PlantUML y revisó la navegación y las referencias entre documentos.

#### Evaluación y comprobaciones de la v5

Se mantuvo Participacion como clase de asociación entre Encuesta y Cuestionario para registrar el estado de envío sin identificar a los autores de las respuestas. La composición de las preguntas y la conservación de respuestas independientes siguen siendo propuestas.

Al generar los primeros diagramas se detectaron etiquetas atravesadas por líneas, multiplicidades poco legibles y un cruce en el escenario por grado. Se ajustó la distribución y se compararon las clases y asociaciones de ambas vistas, los ejemplos y los enlaces relativos. La revisión de la [minuta](sesiones/sesion01.md#6-administración-y-control) reveló que debe precisarse la diferencia entre consultar respuestas anónimas y consultar la participación individual.

La revisión del equipo y la [validación con David](modelos/documentacion/trazabilidad-v5.md#pendiente-de-confirmar-con-david) siguen pendientes.

## Validación histórica de casos de uso

Este bloque conserva la declaración de validación de los issues #15 y #22 del registro original.

- **Mecanismos de validación:** Revisión crítica de cada propuesta generada por la IA contrastándola con los criterios explicados por el profesor en clase, la [minuta de la sesión 01](sesiones/sesion01.md) y el [modelo del dominio v3](modelos/historico/v3/documentacion/dominio-v3.md), además de comprobar visualmente el renderizado de diagramas `.svg` y enlaces en GitHub.
- **Errores detectados:**
  - **Abuso de `<<include>>` y mezcla de niveles de abstracción:** Al mostrarle un repositorio antiguo de ejemplo (`pySigHor`), la IA copió literalmente ese patrón introduciendo flechas `<<include>>` y casos de uso de navegación de interfaz (`abrirCuestionario()`, `abrirConvocatorias()`, `abrirAsignaciones()`). Se rechazó porque en clase se indicó evitar el uso excesivo de `<<include>>`/`<<extend>>` y mantener esta primera iteración estrictamente a nivel de negocio sin detalles técnicos ni de pantalla.
  - **Cruce innecesario de flechas en `v1`:** La propuesta inicial de la IA conectaba por separado a `Profesor`, `Director de grado` y `Departamento de calidad` con los casos de uso de consulta y exportación, generando 6 líneas cruzadas difíciles de leer. Se le indicó aplicar herencia (`--|>`) en una segunda iteración (`v2`) siguiendo las buenas prácticas vistas en clase.
  - **División errónea de diagramas y enlaces rotos:** La IA sugirió dividir una misma iteración en dos diagramas distintos (`001` y `002`) en lugar de mantener un único diagrama por iteración, e incluyó enlaces superiores al índice que no cargaban o sobraban en los archivos Markdown, por lo que se le ordenó eliminarlos.
  - **Actores sin respaldo en la minuta (Issue #22):** Al contrastar el catálogo con la sesión 01 se detectó que `Director de grado` y `Departamento de calidad` no aparecen en ella; la minuta solo menciona al administrador y a los profesores como receptores de resultados. Se mantienen en `v3`, pero se propone confirmarlos con el cliente mediante un Issue `[Duda]`.

---

[Inicio](../README.md) · [Convenciones](CONVENCIONES.md) · [Índice](#índice) · [Volver arriba](#declaración-de-uso-de-ia)
