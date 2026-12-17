<p align="center">
  <img src="documentos/recursos/portada.svg" alt="Encuestas de evaluación docente · Ingeniería del Software I · UNEATLANTICO" width="1200">
</p>

<p align="center">
<a href="README.md"><img src="documentos/recursos/inicio.svg" alt="Inicio" height="32"></a>
<a href="documentos/sesiones/README.md"><img src="documentos/recursos/sesiones.svg" alt="Sesiones" height="32"></a>
<a href="documentos/modelos/README.md"><img src="documentos/recursos/modelo.svg" alt="Dominio" height="32"></a>
<a href="documentos/casos-uso/README.md"><img src="documentos/recursos/casos.svg" alt="Casos de uso" height="32"></a>
<a href="documentos/modelos/documentacion/glosario.md"><img src="documentos/recursos/glosario.svg" alt="Glosario" height="32"></a>
<a href="documentos/AI-uso.md"><img src="documentos/recursos/ia.svg" alt="Uso de IA" height="32"></a>
</p>

# Encuestas de evaluación docente

Proyecto de requisitado de **Ingeniería del Software I · Curso 2026–2027**. Documentación elaborada a partir de las reuniones con el cliente del [26/10/2026](documentos/sesiones/sesion01.md) y del [03/12/2026](documentos/sesiones/sesion02.md).

<details>
<summary>En esta página</summary>

- <a href="#el-proyecto"><img src="documentos/recursos/seccion.svg" alt="Ir a El proyecto" width="20"></a> El proyecto
- <a href="#explorar-la-documentación"><img src="documentos/recursos/seccion.svg" alt="Ir a Explorar la documentación" width="20"></a> Explorar la documentación
- <a href="#estado-de-los-entregables"><img src="documentos/recursos/seccion.svg" alt="Ir a Estado de los entregables" width="20"></a> Estado de los entregables
- <a href="#próximos-pasos-y-referencias"><img src="documentos/recursos/seccion.svg" alt="Ir a Próximos pasos y referencias" width="20"></a> Próximos pasos y referencias
- <a href="#equipo"><img src="documentos/recursos/seccion.svg" alt="Ir a Equipo" width="20"></a> Equipo
- <a href="#estructura-del-repositorio"><img src="documentos/recursos/seccion.svg" alt="Ir a Estructura del repositorio" width="20"></a> Estructura del repositorio
- <a href="#flujo-de-trabajo"><img src="documentos/recursos/seccion.svg" alt="Ir a Flujo de trabajo" width="20"></a> Flujo de trabajo

</details>

## El proyecto

El sistema automatiza las encuestas semestrales de satisfacción docente. Cada estudiante elegible recibe las evaluaciones de los profesores que le han impartido cada asignatura. La participación es voluntaria y las respuestas son anónimas. El cuestionario contiene 11 ítems obligatorios, puntuados del 1 al 5, y un campo opcional de observaciones.

El administrador fija las fechas de la convocatoria. El sistema avisa por el campus virtual y por correo, conserva cada evaluación enviada y publica los resultados al cierre. Los resultados se separan por grado y se pueden exportar a PDF o Excel. La integración con el entorno universitario se plantea como una simulación. [Minuta de la sesión 01](documentos/sesiones/sesion01.md#notas-de-la-sesión-del-26-10-2026)

## Explorar la documentación

| Sesiones con el cliente | Modelo del dominio | Actores y casos de uso |
| :--- | :--- | :--- |
| Preguntas y notas de las dos reuniones, cuestionario y respuesta del cliente sobre las prioridades. | Conceptos, glosario, escenarios y reglas de la sesión 01. | Actores, diagramas de contexto, priorización, fichas y prototipos. |
| <a href="documentos/sesiones/README.md"><img src="documentos/recursos/sesiones.svg" alt="Sesiones" height="32"></a> | <a href="documentos/modelos/README.md"><img src="documentos/recursos/modelo.svg" alt="Dominio" height="32"></a> | <a href="documentos/casos-uso/README.md"><img src="documentos/recursos/casos.svg" alt="Casos de uso" height="32"></a> |

**Ruta de lectura:** minutas → modelo del dominio y reglas → actores y casos de uso. Las decisiones propuestas se distinguen de lo confirmado por el cliente.

## Estado de los entregables

En la [segunda reunión](documentos/sesiones/sesion02.md#notas-de-la-sesión-del-03-12-2026) el cliente revisó el trabajo en general. Los detalles que quedan por confirmar se indican en cada documento.

| Entregable | Estado | Consultar |
| :--- | :--- | :--- |
| Minuta de la sesión 01 | Documentada | <a href="documentos/sesiones/sesion01.md"><img src="documentos/recursos/leer.svg" alt="Consultar Minuta de la sesión 01" height="32"></a> |
| Minuta de la sesión 02 | Documentada | <a href="documentos/sesiones/sesion02.md"><img src="documentos/recursos/leer.svg" alt="Consultar la minuta de la sesión 02" height="32"></a> |
| Modelo del dominio v3 | Documentado; pendiente de validación con el cliente | <a href="documentos/modelos/documentacion/dominio-v3.md"><img src="documentos/recursos/leer.svg" alt="Consultar Modelo del dominio v3" height="32"></a> |
| Glosario y escenarios | Documentados como parte del modelo v3 | <a href="documentos/modelos/README.md#orden-de-lectura"><img src="documentos/recursos/leer.svg" alt="Consultar Glosario y escenarios" height="32"></a> |
| Reglas y decisiones | Reglas vinculadas a la sesión 01 y supuestos del equipo | <a href="documentos/modelos/documentacion/trazabilidad-v3.md"><img src="documentos/recursos/leer.svg" alt="Consultar Reglas y decisiones" height="32"></a> |
| Actores y casos de uso v3 | Se mantienen los actores tras la revisión de la sesión 02 | <a href="documentos/casos-uso/documentacion/actores-casos-uso.md#refactor-v3-issue-22"><img src="documentos/recursos/leer.svg" alt="Consultar Actores y casos de uso v3" height="32"></a> |
| Diagramas de contexto | Gestor y Alumno integrados | <a href="documentos/casos-uso/README.md#diagramas-de-contexto"><img src="documentos/recursos/leer.svg" alt="Consultar Diagramas de contexto" height="32"></a> |
| Priorización de casos de uso | 13 casos ordenados por prioridad | <a href="documentos/casos-uso/documentacion/priorizacion-casos-uso.md"><img src="documentos/recursos/leer.svg" alt="Consultar priorización" height="32"></a> |
| Detallado y criterios de aceptación | 13 casos detallados con sus criterios de aceptación | <a href="documentos/casos-uso/detalladoCasosDeUso/README.md"><img src="documentos/recursos/leer.svg" alt="Consultar casos de uso detallados" height="32"></a> |
| Prototipado de casos de uso | En curso | <a href="documentos/casos-uso/prototipadoCasosDeUso/README.md"><img src="documentos/recursos/leer.svg" alt="Consultar el índice de prototipado" height="32"></a> |

## Próximos pasos y referencias

- Completar los [prototipos](documentos/casos-uso/prototipadoCasosDeUso/README.md) y revisar los flujos con el cliente.
- Contrastar las [decisiones del modelo](documentos/modelos/documentacion/trazabilidad-v3.md#decisiones-propuestas-y-restricciones-de-consistencia) y las [propuestas pendientes del catálogo](documentos/casos-uso/documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v3) con las [minutas](documentos/sesiones/README.md).

## Equipo

| Integrante                | GitHub                                                         |
| :------------------------ | :------------------------------------------------------------- |
| Raúl Tascón (coordinador) | [@Raultascon](https://github.com/Raultascon)                   |
| Adrián Solar              | [@adriansolar](https://github.com/adriansolar)                 |
| Carlos Valdés Barquín     | [@carlosvaldesbarquin](https://github.com/carlosvaldesbarquin) |
| Diego Alonso Díaz         | [@Diego-alonsodiaz](https://github.com/Diego-alonsodiaz)       |
| Diego Arellano            | [@DiegoArellano30](https://github.com/DiegoArellano30)         |
| Héctor Ares Ibáñez        | [@hectorares3](https://github.com/hectorares3)                 |
| Marcos González Hidalgo   | [@mglezz](https://github.com/mglezz)                           |

## Estructura del repositorio

| Ruta | Contenido |
| :--- | :--- |
| [`documentos/sesiones/`](documentos/sesiones/README.md) | Preguntas, notas y seguimiento de las reuniones con el cliente. |
| [`documentos/modelos/`](documentos/modelos/README.md) | Modelo del dominio, glosario, diagramas, reglas y versiones anteriores. |
| [`documentos/casos-uso/`](documentos/casos-uso/README.md) | Catálogo, priorización, [detallado](documentos/casos-uso/detalladoCasosDeUso/README.md) y [prototipado](documentos/casos-uso/prototipadoCasosDeUso/README.md). |
| [`documentos/recursos/`](documentos/recursos/) | Cabeceras e iconos de navegación. |
| [`documentos/CONVENCIONES.md`](documentos/CONVENCIONES.md) | Acuerdos de trabajo en GitHub. |
| [`documentos/AI-uso.md`](documentos/AI-uso.md) | Registro del uso de IA por artefacto. |

## Flujo de trabajo

1. Registrar cada tarea en un issue y enlazar las decisiones debatidas en Discussions.
2. Trabajar en una rama por issue desde `develop`: `tipo/issue-N-descripcion`. Referenciar el issue en los commits con `[refs #N]`.
3. Revisar mediante pull request hacia `develop`, con al menos una aprobación de otro integrante. Integrar en `main` mediante pull request desde `develop`.
4. Vincular los artefactos a las minutas que correspondan y registrar la asistencia con IA y su revisión humana.

<p>
<a href="https://github.com/Raultascon/26-27-IdSw1-SDR/issues"><img src="documentos/recursos/issues.svg" alt="Issues" height="32"></a>
<a href="https://github.com/Raultascon/26-27-IdSw1-SDR/discussions"><img src="documentos/recursos/debate.svg" alt="Discussions" height="32"></a>
<a href="documentos/CONVENCIONES.md"><img src="documentos/recursos/normas.svg" alt="Convenciones" height="32"></a>
</p>

<details>
<summary>Identidad visual y procedencia</summary>

Paleta inspirada en las capturas de Panal aportadas por el equipo: azul `#0086C9`, pizarra `#2C3540`, gris claro `#F3F5F6` y blanco. Los SVG de `documentos/recursos/` son recursos propios de este proyecto académico; la [marca de encuesta](documentos/recursos/marca.svg) no es un logotipo oficial de la universidad. La navegación visual y las vistas de diagramas toman como referencia la organización de Jorgestor.

</details>

---

<p align="center">
<a href="README.md"><img src="documentos/recursos/inicio.svg" alt="Inicio" height="32"></a>
<a href="documentos/CONVENCIONES.md"><img src="documentos/recursos/normas.svg" alt="Convenciones" height="32"></a>
<a href="documentos/AI-uso.md"><img src="documentos/recursos/ia.svg" alt="Uso de IA" height="32"></a>
<a href="#"><img src="documentos/recursos/arriba.svg" alt="Subir" height="32"></a>
</p>

<p align="center"><sub>Ingeniería del Software I · UNEATLANTICO · 2026–2027</sub></p>
