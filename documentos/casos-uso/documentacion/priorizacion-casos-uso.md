# Priorización de casos de uso

## Criterios de priorización

En la [sesión 02](../../sesiones/sesion02.md#3-priorización-de-los-casos-de-uso) quedamos en que el cliente nos indicaría qué casos de uso consideraba más importantes. En su [respuesta al issue #27](https://github.com/Raultascon/26-27-IdSw1-SDR/issues/27#issuecomment-7589631490) destacó los cuatro que forman el **esqueleto del sistema**.

El equipo les dio prioridad alta y los ordenó según el recorrido de una encuesta, desde que se prepara la convocatoria hasta que se consultan los resultados. El orden de los demás casos es una propuesta del equipo.

## Resumen de la priorización

| Orden | Caso de uso | Actor | Prioridad | Justificación |
| :-: | :--- | :--- | :-: | :--- |
| 1 | `prepararConvocatoria()` | Gestor | **Alta** · Esqueleto | Punto de partida del sistema: crea la convocatoria y genera las asignaciones personalizadas por alumno (excluyendo ERASMUS+). Sin ella no hay nada que responder. |
| 2 | `consultarAsignaciones()` | Alumno | **Alta** · Esqueleto | Materializa la personalización por alumno que el cliente considera prioritaria: cada alumno ve solo sus docencias (una pestaña por profesor). |
| 3 | `responderEvaluacion()` | Alumno | **Alta** · Esqueleto | Objetivo central del sistema: registrar la evaluación anónima de cada docencia, enviada y guardada de una en una. |
| 4 | `consultarResultados()` | ConsultorResultados | **Alta** · Esqueleto | Cierra el ciclo: muestra medias por ítem, media global, número de valoraciones y comentarios, separados por grado. Es el fin último del sistema («sacar datos»). |
| 5 | `abrirConvocatoria()` | Tiempo | **Media** | Automatiza la apertura y la notificación inicial (campus y correo). Necesario para que la encuesta llegue a todos los alumnos. |
| 6 | `cerrarConvocatoria()` | Tiempo | **Media** | Automatiza el cierre del plazo y la entrega simultánea de resultados al administrador y a los profesores. |
| 7 | `enviarRecordatorios()` | Tiempo | **Media** | Aviso recurrente hasta completar la encuesta o finalizar el plazo, pedido expresamente para maximizar la participación. |
| 8 | `exportarResultados()` | ConsultorResultados | **Media** | Requisito explícito (PDF o Excel), pero depende de que `consultarResultados()` ya exista. |
| 9 | `configurarCuestionario()` | Gestor | **Media** | La plantilla es fija y común a todos los grados (11 ítems + observaciones), por lo que en las primeras iteraciones puede cargarse predefinida. |
| 10 | `consultarParticipacion()` | Gestor | **Baja** | Útil para supervisar la campaña, pero no fue pedido expresamente y no bloquea el recorrido principal. |
| 11 | `modificarConvocatoria()` | Gestor | **Baja** · Pendiente de validar | Apoya que el administrador fije la fecha exacta. |
| 12 | `modificarAsignaciones()` | Gestor | **Baja** · Pendiente de validar | Cubre casos excepcionales (matrícula tardía, asignación errónea). Propuesta pendiente de validar. |
| 13 | `cancelarConvocatoria()` | Gestor | **Baja** · Pendiente de validar | Caso excepcional y menos frecuente (una convocatoria por semestre). Propuesta pendiente de validar. |

## Esqueleto del sistema

Los cuatro casos de uso de prioridad alta forman el recorrido mínimo que atraviesa todos los actores principales y todas las entidades clave del [modelo del dominio v3](../../modelos/documentacion/dominio-v3.md) (`Convocatoria`, `AsignacionEvaluacion`, `Evaluacion`, `Puntuacion`, `Docencia` y `Grado`).

```text
prepararConvocatoria()   [Gestor]
          │
          ▼
consultarAsignaciones()  [Alumno]
          │
          ▼
responderEvaluacion()    [Alumno]
          │
          ▼
consultarResultados()    [ConsultorResultados]
```

En esta primera iteración la apertura y el cierre de la convocatoria pueden resolverse directamente con las fechas fijadas en `prepararConvocatoria()`; su automatización completa con notificaciones se aborda en la prioridad media.

## Agrupación por prioridad

| Prioridad | Casos de uso | Objetivo de la iteración |
| :-: | :--- | :--- |
| **Alta** | `prepararConvocatoria()`, `consultarAsignaciones()`, `responderEvaluacion()`, `consultarResultados()` | Recorrido completo de principio a fin. |
| **Media** | `abrirConvocatoria()`, `cerrarConvocatoria()`, `enviarRecordatorios()`, `exportarResultados()`, `configurarCuestionario()` | Automatización, notificaciones y explotación de resultados. |
| **Baja** | `consultarParticipacion()`, `modificarConvocatoria()`, `modificarAsignaciones()`, `cancelarConvocatoria()` | Supervisión y gestión de situaciones excepcionales. |
