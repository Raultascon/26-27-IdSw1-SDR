<p align="center">
  <img src="documentos/recursos/portada.svg" alt="Encuestas de evaluación docente · Ingeniería del Software I · UNEATLANTICO" width="1200">
</p>

<p align="center">
<a href="documentos/modelos/README.md"><img src="documentos/recursos/modelo.svg" alt="Modelo del dominio" height="32"></a>
<a href="documentos/casos-uso/README.md"><img src="documentos/recursos/casos.svg" alt="Casos de uso" height="32"></a>
<a href="documentos/sesiones/README.md"><img src="documentos/recursos/sesiones.svg" alt="Sesiones" height="32"></a>
<a href="documentos/modelos/documentacion/glosario.md"><img src="documentos/recursos/glosario.svg" alt="Glosario" height="32"></a>
<a href="README.md"><img src="documentos/recursos/inicio.svg" alt="Inicio" height="32"></a>
</p>

# Encuestas de evaluación docente

Proyecto de requisitado de **Ingeniería del Software I · Curso 2026–2027**. Documentación elaborada a partir de las reuniones con el cliente del [26/10/2026](documentos/sesiones/sesion01.md) y del [03/12/2026](documentos/sesiones/sesion02.md).

![](documentos/recursos/seccion.svg) [Proyecto](#el-proyecto) · [Documentación](#explorar-la-documentación) · [Entregables](#estado-de-los-entregables) · [Próximos pasos](#próximos-pasos-y-referencias) · [Equipo](#equipo) · [Flujo de trabajo](#flujo-de-trabajo)

## El proyecto

El sistema automatiza las encuestas semestrales de satisfacción docente. Cada estudiante elegible recibe una encuesta con un cuestionario por docencia. Si dos profesores le han dado la misma asignatura, los evalúa por separado. La participación es voluntaria y las respuestas son anónimas. Cada cuestionario contiene 11 ítems obligatorios, puntuados del 1 al 5, y un campo opcional de observaciones.

El administrador fija las fechas de la convocatoria. El sistema avisa por el campus virtual y por correo, conserva cada evaluación enviada y publica los resultados al cierre. Los resultados se separan por grado y se pueden exportar a PDF o Excel. La integración con el entorno universitario se plantea como una simulación. [Minuta de la sesión 01](documentos/sesiones/sesion01.md#notas-de-la-sesión-del-26-10-2026)

## Explorar la documentación

1. [Modelo del dominio](documentos/modelos/README.md) · Modelo simple y detallado, secuencia de una encuesta, glosario y reglas.
2. [Casos de uso](documentos/casos-uso/README.md) · Actores, diagramas de contexto, [priorización](documentos/casos-uso/README.md#orden-de-lectura), [fichas](documentos/casos-uso/detalladoCasosDeUso/README.md) y [prototipos](documentos/casos-uso/prototipadoCasosDeUso/README.md).
3. [Sesiones con el cliente](documentos/sesiones/README.md) · Preguntas y acuerdos de las dos reuniones, cuestionario y prioridades del cliente.

Las decisiones propuestas se distinguen de lo confirmado por el cliente.

## Estado de los entregables

En la [segunda reunión](documentos/sesiones/sesion02.md#notas-de-la-sesión-del-03-12-2026) el cliente revisó el trabajo en general. Los detalles que quedan por confirmar se indican en cada documento.

| Entregable | Estado | Acceso |
| :--- | :--- | :-: |
| Modelo del dominio v5 | Propuesta pendiente de validación con David · [v4 archivada](documentos/modelos/historico/v4/README.md) | <a href="documentos/modelos/README.md"><img src="documentos/recursos/leer.svg" alt="Abrir la guía del modelo del dominio" height="32"></a> |
| Glosario y escenarios | Conceptos, ejemplos y comprobaciones de la v5 | <a href="documentos/modelos/README.md#orden-de-lectura"><img src="documentos/recursos/leer.svg" alt="Consultar el glosario y los escenarios en la guía del modelo" height="32"></a> |
| Reglas y decisiones | Reglas vinculadas a la sesión 01 y supuestos del equipo | <a href="documentos/modelos/README.md#orden-de-lectura"><img src="documentos/recursos/leer.svg" alt="Consultar las reglas y decisiones en la guía del modelo" height="32"></a> |
| Actores y casos de uso v4 | Actores y recorrido de la encuesta, desde la preparación hasta los resultados | <a href="documentos/casos-uso/README.md"><img src="documentos/recursos/leer.svg" alt="Abrir la guía de actores y casos de uso" height="32"></a> |
| Diagramas de contexto | Gestor y Alumno | <a href="documentos/casos-uso/README.md#diagramas-de-contexto"><img src="documentos/recursos/leer.svg" alt="Leer Diagramas de contexto" height="32"></a> |
| Priorización de casos de uso | 13 casos ordenados por prioridad | <a href="documentos/casos-uso/README.md#orden-de-lectura"><img src="documentos/recursos/leer.svg" alt="Consultar la priorización en la guía de casos de uso" height="32"></a> |
| Detallado y criterios de aceptación | 13 casos detallados | <a href="documentos/casos-uso/detalladoCasosDeUso/README.md"><img src="documentos/recursos/leer.svg" alt="Leer Detallado y criterios de aceptación" height="32"></a> |
| Prototipado de casos de uso | 13 casos con 50 vistas | <a href="documentos/casos-uso/prototipadoCasosDeUso/README.md"><img src="documentos/recursos/prototipo.svg" alt="Abrir el índice de prototipos" height="32"></a> |
| Minuta de la sesión 01 | Documentada | <a href="documentos/sesiones/README.md#consultar-la-sesión-01"><img src="documentos/recursos/leer.svg" alt="Abrir el índice de la sesión 01" height="32"></a> |
| Minuta de la sesión 02 | Documentada | <a href="documentos/sesiones/README.md#consultar-la-sesión-02"><img src="documentos/recursos/leer.svg" alt="Abrir el índice de la sesión 02" height="32"></a> |

## Próximos pasos y referencias

- Revisar con el cliente los flujos y los [prototipos de los 13 casos de uso](documentos/casos-uso/prototipadoCasosDeUso/README.md).
- Contrastar las [decisiones del modelo](documentos/modelos/documentacion/trazabilidad-v5.md#decisiones-propuestas-y-restricciones-de-consistencia) y las [propuestas pendientes del catálogo](documentos/casos-uso/documentacion/actores-casos-uso.md#trazabilidad-y-exclusiones-del-dominio-v4) con las [minutas](documentos/sesiones/README.md).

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

## Flujo de trabajo

1. Registrar cada tarea en un issue según las [convenciones del equipo](documentos/CONVENCIONES.md) y enlazar las decisiones debatidas en Discussions.
2. Crear una rama por issue desde `develop` con el formato `tipo/issue-N-descripcion`. Referenciar el issue en los commits con `[refs #N]`.
3. Revisar mediante pull request hacia `develop`, con al menos una aprobación de otro integrante. Integrar en `main` mediante pull request desde `develop`.
4. Vincular los artefactos a las minutas que correspondan y registrar la [asistencia con IA](documentos/AI-uso.md) y su revisión humana.

<p>
<a href="https://github.com/Raultascon/26-27-IdSw1-SDR/issues"><img src="documentos/recursos/issues.svg" alt="Issues" height="32"></a>
<a href="https://github.com/Raultascon/26-27-IdSw1-SDR/discussions"><img src="documentos/recursos/debate.svg" alt="Discussions" height="32"></a>
</p>

## Identidad visual y procedencia

Paleta inspirada en las capturas de Panal aportadas por el equipo: azul `#0086C9`, pizarra `#2C3540`, gris claro `#F3F5F6` y blanco. Los [recursos gráficos](documentos/recursos/) son propios del proyecto, incluidas las cabeceras originales de [modelo del dominio](documentos/recursos/cabecera-modelo.svg) y [casos de uso](documentos/recursos/cabecera-casos.svg). La [marca de encuesta](documentos/recursos/marca.svg) no es un logotipo oficial de la universidad. La navegación visual y las vistas de diagramas toman como referencia la organización de Jorgestor.

---

<p align="center">
<a href="documentos/CONVENCIONES.md"><img src="documentos/recursos/normas.svg" alt="Convenciones" height="32"></a>
<a href="documentos/AI-uso.md"><img src="documentos/recursos/ia.svg" alt="Uso de IA" height="32"></a>
<a href="#encuestas-de-evaluación-docente"><img src="documentos/recursos/arriba.svg" alt="Subir" height="32"></a>
</p>

<p align="center"><sub>Ingeniería del Software I · UNEATLANTICO · 2026–2027</sub></p>
