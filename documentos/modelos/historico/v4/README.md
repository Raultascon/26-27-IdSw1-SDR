> **Histórico · v4** · [Ver la versión actual](../../README.md) · [Original en GitHub](https://github.com/Raultascon/26-27-IdSw1-SDR/tree/7841ee03f8e57ad5512f4cc860f932c4375f3df8/documentos/modelos)
>
> Esta copia conserva el modelo anterior al [issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69). Las referencias a la versión vigente en este documento corresponden a aquel momento.

<p align="center">
  <img src="../../../recursos/cabecera-modelo.svg" alt="Encuestas de evaluación docente · Modelo del dominio · Guía de lectura · UNEATLANTICO" width="1200">
</p>

<p align="center">
<a href="README.md"><img src="../../../recursos/modelo.svg" alt="Modelo del dominio" height="32"></a>
<a href="../../../casos-uso/README.md"><img src="../../../recursos/casos.svg" alt="Casos de uso" height="32"></a>
<a href="../../../sesiones/README.md"><img src="../../../recursos/sesiones.svg" alt="Sesiones" height="32"></a>
<a href="documentacion/glosario.md"><img src="../../../recursos/glosario.svg" alt="Glosario" height="32"></a>
<a href="../../../../README.md"><img src="../../../recursos/inicio.svg" alt="Inicio" height="32"></a>
</p>

# Modelo del dominio · Guía de lectura

## Vista del modelo

<a href="diagramas/clases/clases-simple.svg"><img src="diagramas/clases/clases-simple.svg" alt="Modelo simple de las encuestas" width="1000"></a>

<a href="diagramas/clases/clases-simple.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar Modelo simple de las encuestas" height="32"></a> <a href="diagramas/clases/clases-simple.puml"><img src="../../../recursos/codigo.svg" alt="Abrir fuente de Modelo simple de las encuestas" height="32"></a> <a href="documentacion/dominio-v4.md#clases-conceptuales"><img src="../../../recursos/leer.svg" alt="Ver el modelo detallado" height="32"></a>

Cada **estudiante** tiene una **asignación** por cada **docencia** que puede evaluar. Recibe **una encuesta** con **un cuestionario por docencia**. Si Ana le dio dos asignaturas y Luis la sustituyó en una, tendrá tres cuestionarios con las mismas preguntas. Podrá enviar cada uno por separado.

[Modelo detallado](documentacion/dominio-v4.md#clases-conceptuales) · [Secuencia de una encuesta](documentacion/dominio-v4.md#secuencia-de-una-encuesta) · [Ejemplo de la sustitución](documentacion/escenarios-v4.md#e-01)

El modelo del dominio **v4** recoge la revisión del [issue #66](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/66) y está pendiente de validación con el cliente. Puedes consultar la [v3 anterior](../v3/README.md) o comparar [las cuatro versiones](seguimiento/evolucion.md#versiones-y-evidencia).

## Orden de lectura

| Paso | Documento | Para qué leerlo | Acceso |
| :--- | :--- | :--- | :-: |
| 1 | Modelo del dominio v4 | Entender las clases, sus relaciones y cómo se envía una evaluación. Es el documento principal. | <a href="documentacion/dominio-v4.md"><img src="../../../recursos/leer.svg" alt="Leer Modelo del dominio v4" height="32"></a> |
| 2 | Glosario | Consultar qué significa cada concepto, especialmente Encuesta, Cuestionario y Evaluacion. | <a href="documentacion/glosario.md"><img src="../../../recursos/glosario.svg" alt="Consultar Glosario" height="32"></a> |
| 3 | Escenarios con objetos | Ver dos ejemplos concretos: una sustitución y respuestas separadas por grado. | <a href="documentacion/escenarios-v4.md"><img src="../../../recursos/leer.svg" alt="Leer Escenarios con objetos" height="32"></a> |
| 4 | Reglas y decisiones | Comprobar de dónde sale cada regla y cómo se representa en el modelo. | <a href="documentacion/trazabilidad-v4.md"><img src="../../../recursos/leer.svg" alt="Leer Reglas y decisiones" height="32"></a> |
| 5 | Evolución y referencias | Entender qué cambia entre las cuatro versiones y qué aportan los trabajos anteriores. | <a href="seguimiento/evolucion.md"><img src="../../../recursos/leer.svg" alt="Leer Evolución y referencias" height="32"></a> |
| 6 | Uso de IA | Consultar el registro de asistencia con IA, incluida la revisión de la v4. | <a href="../../../AI-uso.md#revisión-del-modelo-y-los-casos-de-uso"><img src="../../../recursos/ia.svg" alt="Consultar Uso de IA" height="32"></a> |

Para una primera revisión visual, lee **Modelo → Escenarios** y abre el glosario cuando aparezca un término poco claro. Para revisar la justificación, continúa con **Reglas y decisiones → Evolución**.

## Ir directamente a lo que buscas

| Quiero… | Ir a… |
| --- | --- |
| Ver los atributos y las relaciones de cada clase. | [Diagrama y explicación](documentacion/dominio-v4.md#clases-conceptuales) <a href="diagramas/clases/clases.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar clases en SVG" height="27" align="middle"></a> <a href="diagramas/clases/clases.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de clases" height="27" align="middle"></a> |
| Entender los números de las relaciones. | [Asociaciones y multiplicidades](documentacion/dominio-v4.md#asociaciones-y-multiplicidades). |
| Ver qué pasa al enviar o abandonar. | [Envío y conservación](documentacion/dominio-v4.md#envío-y-conservación) <a href="diagramas/actividad/actividad.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar actividad en SVG" height="27" align="middle"></a> <a href="diagramas/actividad/actividad.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de actividad" height="27" align="middle"></a> |
| Ver el ejemplo de sustitución. | [Escenario E-01](documentacion/escenarios-v4.md#e-01--dos-asignaturas-sustitución-y-abandono) <a href="diagramas/objetos/objetos-01.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar objetos-01 en SVG" height="27" align="middle"></a> <a href="diagramas/objetos/objetos-01.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de objetos-01" height="27" align="middle"></a> |
| Ver el ejemplo de respuestas por grado. | [Escenario E-02](documentacion/escenarios-v4.md#e-02--contenido-anónimo-y-separación-por-grado) <a href="diagramas/objetos/objetos-02.svg"><img src="../../../recursos/imagen.svg" alt="Ampliar objetos-02 en SVG" height="27" align="middle"></a> <a href="diagramas/objetos/objetos-02.puml"><img src="../../../recursos/codigo.svg" alt="Abrir la fuente PlantUML de objetos-02" height="27" align="middle"></a> |
| Consultar una regla RN o una decisión S. | [Reglas del negocio](documentacion/trazabilidad-v4.md#reglas-del-negocio) · [Decisiones propuestas](documentacion/trazabilidad-v4.md#decisiones-propuestas-y-restricciones-de-consistencia). |
| Revisar situaciones que el modelo debe admitir o impedir. | [Comprobaciones de consistencia](documentacion/escenarios-v4.md#comprobaciones-de-consistencia). |
| Comparar con las versiones anteriores. | [Versiones y archivos históricos](seguimiento/evolucion.md#versiones-y-evidencia) · [Cambios de v3 a v4](seguimiento/evolucion.md#revisión-del-21-de-diciembre). |
| Volver a lo que dijo el cliente. | [Minuta de la sesión 01](../../../sesiones/sesion01.md#notas-de-la-sesión-del-26-10-2026). |

## Qué significan las referencias

El número identifica una entrada concreta; no indica importancia ni orden de ejecución. Son referencias de documentación, no símbolos de UML.

| Prefijo | Significado | Dónde se define |
| --- | --- | --- |
| **[RN-01](documentacion/trazabilidad-v4.md#rn-01 "Regla de negocio 01"), [RN-02](documentacion/trazabilidad-v4.md#rn-02 "Regla de negocio 02")…** | Regla de negocio recogida en la minuta. | [Reglas del negocio](documentacion/trazabilidad-v4.md#reglas-del-negocio). |
| **[S-01](documentacion/trazabilidad-v4.md#s-01 "Decisión propuesta 01"), [S-02](documentacion/trazabilidad-v4.md#s-02 "Decisión propuesta 02")…** | Decisión o supuesto propuesto para representar el dominio; no equivale a un requisito confirmado. | [Decisiones propuestas](documentacion/trazabilidad-v4.md#decisiones-propuestas-y-restricciones-de-consistencia). |
| **[E-01](documentacion/escenarios-v4.md#e-01 "Escenario 01"), [E-02](documentacion/escenarios-v4.md#e-02 "Escenario 02")** | Escenario de ejemplo con datos ficticios. | [Escenarios](documentacion/escenarios-v4.md). |
| **[C-01](documentacion/escenarios-v4.md#c-01 "Comprobación 01"), [C-02](documentacion/escenarios-v4.md#c-02 "Comprobación 02")…** | Comprobación de consistencia del modelo. | [Comprobaciones](documentacion/escenarios-v4.md#comprobaciones-de-consistencia). |

El histórico conserva las vistas anteriores con sus fuentes PlantUML, sus SVG y el glosario de cada versión.

<a href="seguimiento/evolucion.md#versiones-y-evidencia"><img src="../../../recursos/historico.svg" alt="Consultar versiones anteriores del modelo" height="32"></a>

---

<p align="center">
<a href="../../../CONVENCIONES.md"><img src="../../../recursos/normas.svg" alt="Convenciones" height="32"></a>
<a href="../../../AI-uso.md"><img src="../../../recursos/ia.svg" alt="Uso de IA" height="32"></a>
<a href="#modelo-del-dominio--guía-de-lectura"><img src="../../../recursos/arriba.svg" alt="Subir" height="32"></a>
</p>

<p align="center"><sub>Ingeniería del Software I · UNEATLANTICO · 2026–2027</sub></p>
