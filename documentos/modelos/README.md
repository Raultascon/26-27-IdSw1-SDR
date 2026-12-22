<p align="center">
  <img src="../recursos/cabecera-modelo.svg" alt="Modelo del dominio" width="1200">
</p>

<p align="center">
<a href="README.md"><img src="../recursos/modelo.svg" alt="Modelo del dominio" height="32"></a>
<a href="../casos-uso/README.md"><img src="../recursos/casos.svg" alt="Casos de uso" height="32"></a>
<a href="../sesiones/README.md"><img src="../recursos/sesiones.svg" alt="Sesiones" height="32"></a>
<a href="documentacion/glosario.md"><img src="../recursos/glosario.svg" alt="Glosario" height="32"></a>
<a href="../../README.md"><img src="../recursos/inicio.svg" alt="Inicio" height="32"></a>
</p>

# Modelo del dominio · Guía de lectura

El modelo del dominio v5 recoge las modificaciones realizadas a partir de las observaciones de Manuel Masías en la reunión del 21 de diciembre, recogidas en la [Discussion #68](https://github.com/Raultascon/26-27-IdSw1-SDR/discussions/68).

La propuesta se desarrolla en el [issue #69](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/69) y está pendiente de revisión y [validación con David](documentacion/trazabilidad-v5.md#pendiente-de-confirmar-con-david).

## Vista del modelo

<a href="diagramas/clases/clases-simple.svg"><img src="diagramas/clases/clases-simple.svg" alt="Modelo del dominio v5" width="1000"></a>

<a href="diagramas/clases/clases-simple.svg"><img src="../recursos/imagen.svg" alt="Ampliar diagrama" height="32"></a>
<a href="diagramas/clases/clases-simple.puml"><img src="../recursos/codigo.svg" alt="PlantUML" height="32"></a>
<a href="documentacion/dominio-v5.md"><img src="../recursos/leer.svg" alt="Modelo detallado" height="32"></a>

Cada estudiante elegible recibe una encuesta con los cuestionarios correspondientes a las docencias que puede evaluar.

La participación permite conocer qué cuestionarios ha enviado cada estudiante sin relacionar su identidad con el contenido de las respuestas.

## Orden de lectura

| Documento | Contenido | Acceso |
| --- | --- | :-: |
| Modelo del dominio | Clases, relaciones y atributos. | <a href="documentacion/dominio-v5.md"><img src="../recursos/leer.svg" alt="Consultar · Modelo del dominio" height="32"></a> |
| Glosario | Definición de los conceptos del dominio. | <a href="documentacion/glosario.md"><img src="../recursos/leer.svg" alt="Consultar · Glosario" height="32"></a> |
| Escenarios | Ejemplos y comprobaciones del modelo. | <a href="documentacion/escenarios-v5.md"><img src="../recursos/leer.svg" alt="Consultar · Escenarios" height="32"></a> |
| Reglas y decisiones | Requisitos del cliente y decisiones de modelado. | <a href="documentacion/trazabilidad-v5.md"><img src="../recursos/leer.svg" alt="Consultar · Reglas y decisiones" height="32"></a> |
| Evolución | Comparación entre las distintas versiones. | <a href="seguimiento/evolucion.md"><img src="../recursos/leer.svg" alt="Consultar · Evolución" height="32"></a> |
| Uso de IA | Registro de asistencia durante el desarrollo. | <a href="../AI-uso.md#preparación-del-modelo-del-dominio-v5"><img src="../recursos/leer.svg" alt="Consultar · Uso de IA" height="32"></a> |

## Ir directamente a lo que buscas

| Diagrama | SVG | PlantUML |
| --- | :-: | :-: |
| Clases simple | <a href="diagramas/clases/clases-simple.svg"><img src="../recursos/imagen.svg" alt="Ver · Clases simple" height="32"></a> | <a href="diagramas/clases/clases-simple.puml"><img src="../recursos/codigo.svg" alt="Código · Clases simple" height="32"></a> |
| Clases detallado | <a href="diagramas/clases/clases.svg"><img src="../recursos/imagen.svg" alt="Ver · Clases detallado" height="32"></a> | <a href="diagramas/clases/clases.puml"><img src="../recursos/codigo.svg" alt="Código · Clases detallado" height="32"></a> |
| Objetos · Participación | <a href="diagramas/objetos/objetos-01.svg"><img src="../recursos/imagen.svg" alt="Ver · Objetos · Participación" height="32"></a> | <a href="diagramas/objetos/objetos-01.puml"><img src="../recursos/codigo.svg" alt="Código · Objetos · Participación" height="32"></a> |
| Objetos · Respuestas anónimas | <a href="diagramas/objetos/objetos-02.svg"><img src="../recursos/imagen.svg" alt="Ver · Objetos · Respuestas anónimas" height="32"></a> | <a href="diagramas/objetos/objetos-02.puml"><img src="../recursos/codigo.svg" alt="Código · Objetos · Respuestas anónimas" height="32"></a> |
| Actividad | <a href="diagramas/actividad/actividad.svg"><img src="../recursos/imagen.svg" alt="Ver · Actividad" height="32"></a> | <a href="diagramas/actividad/actividad.puml"><img src="../recursos/codigo.svg" alt="Código · Actividad" height="32"></a> |
| Secuencia | <a href="diagramas/secuencia/encuesta.svg"><img src="../recursos/imagen.svg" alt="Ver · Secuencia" height="32"></a> | <a href="diagramas/secuencia/encuesta.puml"><img src="../recursos/codigo.svg" alt="Código · Secuencia" height="32"></a> |

## Qué significan las referencias

| Prefijo | Significado |
| --- | --- |
| RN | Regla del negocio. |
| S | Decisión propuesta por el equipo. |
| E | Escenario de ejemplo. |
| C | Comprobación de consistencia. |

Las referencias se desarrollan en los documentos de [trazabilidad](documentacion/trazabilidad-v5.md) y [escenarios](documentacion/escenarios-v5.md).

## Versiones anteriores

- [Versión 1](historico/v1/)
- [Versión 2](historico/v2/)
- [Versión 3](historico/v3/README.md)
- [Versión 4](historico/v4/README.md)

Las versiones anteriores se conservan para consultar las decisiones y modificaciones realizadas durante el desarrollo del proyecto.

---

<p align="center">
<a href="../CONVENCIONES.md"><img src="../recursos/normas.svg" alt="Convenciones" height="32"></a>
<a href="../AI-uso.md"><img src="../recursos/ia.svg" alt="Uso de IA" height="32"></a>
<a href="#modelo-del-dominio--guía-de-lectura"><img src="../recursos/arriba.svg" alt="Subir" height="32"></a>
</p>

<p align="center"><sub>Ingeniería del Software I · UNEATLANTICO · 2026–2027</sub></p>
