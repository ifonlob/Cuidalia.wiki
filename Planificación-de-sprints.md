# Planificación de Sprints

**Última revisión documental:** 13/12/2026  
**Equipo:** Irene, Daniel, Pablo y Alejandro.  
**Referencia detallada:** [PLANIFICACION_SPRINTS.md](https://github.com/ifonlob/Cuidalia/blob/develop/docs/PLANIFICACION_SPRINTS.md) · [GitHub Projects](https://github.com/ifonlob/Cuidalia/projects)

## 1. Objetivo

Organizar el desarrollo de CUIDALIA en nueve sprints, siguiendo una metodología Scrum adaptada a la disponibilidad del equipo y a las dependencias técnicas del proyecto. Cada sprint tiene un objetivo verificable, tareas asignadas, estimaciones, entregables y criterios de aceptación que se revisarán al cierre.

La planificación amplía la propuesta inicial de seis sprints para separar los requisitos del MVP en incrementos más pequeños, reducir las dependencias simultáneas y reservar tiempo para la integración, la validación y la entrega final.

La referencia operativa es la planificación detallada de la rama `develop`, junto con las iteraciones de GitHub Projects. Las modificaciones de alcance, fechas o responsables deberán acordarse y registrarse. La aprobación de los cambios que todavía estén pendientes deberá quedar reflejada en el seguimiento del equipo.

## 2. Plan general

| Sprint                                               | Objetivo                                                                                | Entregables previstos                                                                                                                                              | Dependencias principales                               |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| **Sprint 1 — Configuración y arquitectura**          | Establecer la base técnica MERN y el flujo de trabajo colaborativo.                     | Estructura React/Express/MongoDB, configuración de entorno, comunicación frontend-API-BD, documentación y convenciones del repositorio.                            | Ninguna.                                               |
| **Sprint 2 — Autenticación y roles (RF-01)**         | Implementar el acceso seguro y el control de permisos según el rol.                     | Autenticación, hash de contraseñas, sesiones y tokens, middleware de autorización, interfaz de acceso y pruebas de seguridad.                                      | Sprint 1.                                              |
| **Sprint 3 — Cuadrantes (RF-02)**                    | Permitir que coordinación consulte los servicios programados de su empresa por periodo. | Persistencia de visitas, endpoint protegido, tabla semanal, selector de semana, filtros, integración con API y pruebas.                                            | RF-01 y contrato HTTP de visitas.                      |
| **Sprint 4 — Servicios afectados por bajas (RF-03)** | Identificar los servicios que necesitan sustitución a partir de una baja.               | Representación de las bajas, consulta y filtrado de servicios afectados, visualización del resultado y pruebas.                                                    | RF-02 y definición de las reglas de afectación.        |
| **Sprint 5 — Candidatos disponibles (RF-04)**        | Mostrar candidatos válidos para sustituir un servicio afectado.                         | Consulta de candidatos, comprobación de disponibilidad y conflictos horarios registrados, presentación de resultados y pruebas.                                    | RF-03, datos de trabajadores y reglas de elegibilidad. |
| **Sprint 6 — Asignación de sustituciones (RF-05a)**  | Permitir a coordinación asignar un candidato válido.                                    | Operación de asignación, validación de permisos y conflictos, persistencia de la sustitución, actualización del estado y pruebas.                                  | RF-04 y reglas de transición de estado.                |
| **Sprint 7 — Aceptación de sustituciones (RF-05b)**  | Permitir al trabajador consultar y aceptar su sustitución.                              | Consulta de asignaciones propias, aceptación, actualización visible para coordinación y comprobación de permisos y estados.                                        | RF-05a y autenticación por rol.                        |
| **Sprint 8 — Integración y validación del MVP**      | Verificar el recorrido de sustitución de principio a fin.                               | Pruebas unitarias, de integración y de navegador; validación de roles, seguridad, accesibilidad y usabilidad; corrección de defectos y registro de resultados.     | RF-01 a RF-05 integrados.                              |
| **Sprint 9 — Cierre, despliegue y entrega**          | Preparar la versión final del proyecto y sus evidencias.                                | Despliegue según la configuración acordada, documentación actualizada, revisión de calidad y legislación, informe de horas y preparación de la presentación final. | Sprint 8 y resolución de incidencias críticas.         |

### 2.1. Calendario

Las fechas exactas de inicio y fin se mantienen en el [calendario detallado de sprints](https://github.com/ifonlob/Cuidalia/blob/develop/docs/PLANIFICACION_SPRINTS.md) y en las iteraciones de GitHub Projects. Esta página resume los objetivos y no sustituye dicho calendario.

Se tendrá en cuenta la disponibilidad real del equipo, especialmente durante las vacaciones de Navidad. Cualquier ajuste de fechas deberá quedar registrado tanto en la planificación detallada como en el tablero.

El **16 de diciembre de 2026** corresponde al corte de evaluación del trabajo colaborativo. En ese momento se revisarán la definición, planificación, backlog, seguimiento, decisiones, revisión de resultados, viabilidad y participación del equipo. No constituye una fecha de finalización ni de despliegue obligatorio del MVP.

### 2.2. Dependencias funcionales

```mermaid
flowchart TD
    S1["S1: Base técnica"] --> S2["S2: RF-01 Autenticación"]
    S2 --> S3["S3: RF-02 Cuadrantes"]
    S3 --> S4["S4: RF-03 Servicios afectados"]
    S4 --> S5["S5: RF-04 Candidatos"]
    S5 --> S6["S6: RF-05a Asignación"]
    S6 --> S7["S7: RF-05b Aceptación"]
    S7 --> S8["S8: Integración y validación"]
    S8 --> S9["S9: Cierre y entrega"]
```

El diagrama representa las dependencias principales del recorrido funcional. Dentro de cada sprint podrán desarrollarse tareas en paralelo siempre que los contratos y prerrequisitos necesarios estén disponibles. La integración, las pruebas y la documentación se trabajarán durante todo el proyecto, no únicamente en los dos últimos sprints.

## 3. Organización del equipo y rotación de roles

La distribución de responsabilidades cambia a lo largo del proyecto para que todos los integrantes trabajen en frontend, backend, base de datos y aseguramiento de calidad (QA).

| Sprint   | Irene         | Daniel        | Pablo         | Alejandro     |
| -------- | ------------- | ------------- | ------------- | ------------- |
| Sprint 1 | Backend       | Frontend      | Base de datos | QA            |
| Sprint 2 | Backend       | Frontend      | Base de datos | QA            |
| Sprint 3 | Frontend      | Backend       | QA            | Base de datos |
| Sprint 4 | Base de datos | QA            | Frontend      | Backend       |
| Sprint 5 | QA            | Base de datos | Backend       | Frontend      |
| Sprint 6 | Frontend      | Backend       | QA            | Base de datos |
| Sprint 7 | Base de datos | QA            | Frontend      | Backend       |
| Sprint 8 | QA            | Base de datos | Backend       | Frontend      |
| Sprint 9 | Backend       | Frontend      | Base de datos | QA            |

### Responsabilidades por área

- **Frontend:** implementar componentes, vistas, interacción, consumo de API, accesibilidad y estados de interfaz.
- **Backend:** definir e implementar contratos HTTP, lógica de negocio, validaciones, autenticación, autorización y tratamiento de errores.
- **Base de datos:** mantener modelos, relaciones, restricciones, consultas, índices y datos ficticios de prueba.
- **QA:** diseñar escenarios de prueba, verificar los criterios de aceptación, documentar resultados y registrar incidencias.

La rotación no impide que los integrantes colaboren en otras áreas o revisen cambios de sus compañeros. El responsable concreto de cada subtarea será el asignado a su issue.

## 4. Estimación del esfuerzo

La planificación detallada contempla **127 subtareas y 367 horas-persona estimadas**, distribuidas de la siguiente forma:

| Integrante | Horas estimadas |
| ---------- | ---------------:|
| Irene      | 93 h            |
| Daniel     | 91 h            |
| Pablo      | 91 h            |
| Alejandro  | 92 h            |
| **Total**  | **367 h**       |

Estas cifras representan estimaciones de planificación, no horas reales ya trabajadas. Las horas efectivas se registrarán en Toggl Track y se compararán con las estimaciones al finalizar cada sprint.

El presupuesto deberá revisarse para que utilice el mismo calendario, reparto de esfuerzo y supuestos que esta planificación de nueve sprints. Cualquier desviación se documentará sin alterar retrospectivamente las horas registradas.

## 5. Alcance del MVP

El MVP se concentra en el recorrido de sustitución de servicios de ayuda a domicilio y comprende los siguientes requisitos de prioridad `Must`:

| Requisito                                               | Descripción                                                                                                   | Sprint principal |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ---------------- |
| [RF-01](https://github.com/ifonlob/Cuidalia/issues/102) | Inicio de sesión y acceso según el rol.                                                                       | 2                |
| [RF-02](https://github.com/ifonlob/Cuidalia/issues/103) | Consulta de turnos programados.                                                                               | 3                |
| RF-03                                                   | Filtrado de servicios afectados por una baja.                                                                 | 4                |
| RF-04                                                   | Visualización de candidatos y exclusión de trabajadores no disponibles o con conflictos horarios registrados. | 5                |
| RF-05                                                   | Asignación de un candidato válido, aceptación por el trabajador y actualización del estado.                   | 6 y 7            |

El trabajador solo necesita consultar y aceptar la sustitución en la primera versión. El familiar no tiene un recorrido funcional obligatorio en este MVP.

### Fuera del alcance del MVP

- Fichaje y checklist de tareas.
- Portal y resumen familiar.
- Notificaciones push, chat y SOS.
- Geolocalización y mapas.
- Detección de patrones y compatibilidad ponderada.
- Generación automática de cuadrantes.

Estas funcionalidades podrán valorarse como ampliaciones futuras una vez validado el núcleo del producto.

## 6. Criterios de aceptación del MVP

El recorrido principal se considerará completado cuando se verifiquen los siguientes puntos:

1. Un usuario puede iniciar sesión y acceder únicamente a las opciones permitidas para su rol.
2. Coordinación puede consultar sus cuadrantes y localizar un servicio afectado por una baja.
3. El sistema excluye a trabajadores no disponibles o con conflictos horarios registrados.
4. Coordinación puede asignar un candidato válido al servicio afectado.
5. El trabajador puede consultar y aceptar su sustitución.
6. El estado actualizado queda visible para coordinación y los datos permanecen correctamente persistidos.
7. Los accesos y modificaciones no autorizados se rechazan en el servidor.

### 6.1. Validación de usabilidad

| Indicador                               | Objetivo previsto                                                                                                    | Método de evaluación                                                                                                               |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Tiempo de identificación y asignación   | Máximo de 3 minutos en al menos 4 de 5 escenarios.                                                                   | Cinco escenarios cronometrados con datos ficticios.                                                                                |
| Número de interacciones de coordinación | Conciliar el objetivo de 6 acciones principales de la wiki con el de 7 clics recogido en los objetivos del proyecto. | Definir qué cuenta como acción o clic, fijar el inicio y fin de la medición y registrar ambas medidas hasta confirmar el criterio. |
| Tiempo de aceptación por el trabajador  | Menos de 1 minuto en al menos 4 de 5 pruebas.                                                                        | Cinco escenarios cronometrados con datos ficticios.                                                                                |

Los objetivos son criterios pendientes de validación, no resultados obtenidos. La definición de las métricas se confirmará antes de la evaluación final. Los incumplimientos se convertirán en issues de mejora y se repetirán las pruebas afectadas tras corregirlos.

Referencia: [Objetivos y alcance](https://github.com/ifonlob/Cuidalia/blob/develop/docs/propuesta/03-objetivos-y-alcance.md).

## 7. Gestión de cada sprint

### Antes del inicio — Sprint Planning

- Revisar el objetivo y las dependencias del sprint.
- Seleccionar historias y subtareas del Product Backlog según su prioridad y la capacidad del equipo.
- Revisar los criterios de aceptación y los contratos técnicos.
- Acordar estimaciones mediante consenso o Planning Poker.
- Asignar responsables, revisores y categorías.
- Dejar margen para imprevistos y registrar los cambios respecto al plan anterior.

### Durante el sprint — Seguimiento

- Actualizar el estado de las issues en GitHub Projects.
- Registrar el tiempo real en Toggl Track, asociado a la issue correspondiente.
- Comunicar los bloqueos y dependencias a los integrantes afectados.
- Documentar decisiones relevantes y cambios de alcance o planificación.
- Desarrollar cada tarea en su rama e integrar mediante Pull Requests revisadas hacia `develop`.
- Ejecutar las comprobaciones pertinentes y registrar las evidencias y limitaciones en las PR.

### Al finalizar — Sprint Review

- Comparar el objetivo previsto con los entregables obtenidos.
- Revisar los criterios de aceptación y demostrar lo que esté disponible.
- Distinguir lo implementado, lo integrado y lo verificado.
- Registrar las tareas pendientes, incidencias y pruebas que falten.
- Revisar las horas estimadas frente a las reales.
- Actualizar el backlog y preparar el siguiente sprint.

### Al finalizar — Sprint Retrospective

- Identificar qué ha funcionado y qué ha dificultado el trabajo.
- Definir acciones de mejora concretas, responsables y momento de revisión.
- Comprobar el resultado de las acciones acordadas anteriormente.
- Registrar las conclusiones de las reuniones efectivamente celebradas en las [actas de reuniones](https://github.com/ifonlob/Cuidalia/wiki/Actas-de-reuniones).

## 8. Criterios de preparación y finalización de tareas

### Definition of Ready (DoR)

Una tarea estará preparada para comenzar cuando disponga de:

- Descripción clara, objetivo y criterios de aceptación verificables.
- Responsable, prioridad, estimación y sprint asignado.
- Dependencias identificadas y contratos disponibles cuando sean necesarios.
- Alcance suficientemente delimitado.

### Definition of Done (DoD)

Una tarea podrá considerarse finalizada cuando:

- Se hayan satisfecho sus criterios de aceptación.
- Se hayan ejecutado las comprobaciones pertinentes con resultado registrado.
- La Pull Request esté vinculada a la issue, revisada e integrada en la rama correspondiente cuando proceda.
- Se haya actualizado la documentación afectada.
- Las limitaciones o trabajos excluidos estén identificados y, si corresponde, vinculados a otras issues.
- El estado del tablero refleje la aceptación real del trabajo.

La ejecución automática de pruebas mediante CI/CD sigue siendo una mejora pendiente en el estado revisado el 13/12/2026. Mientras no esté disponible, deben registrarse las comprobaciones locales realizadas y no presentarlas como ejecuciones de CI. Cualquier excepción al criterio de finalización debe quedar explicitada.

## 9. Sincronización con GitHub Projects

El tablero de GitHub Projects será la fuente operativa de las tareas. Cada issue planificada deberá disponer de título, descripción, responsable, prioridad, estimación de horas, categoría, sprint, estado y criterios de aceptación. Las dependencias relevantes se enlazarán a las issues correspondientes.

Las fechas del calendario detallado deberán coincidir con las iteraciones de GitHub Projects. Cuando se integre una PR, se comprobará si la issue satisface todos sus criterios antes de cerrar o actualizar su estado.

Las funcionalidades implementadas en una rama o PR todavía abierta no se contabilizarán como integradas en `develop`.

## 10. Seguimiento del estado del proyecto

**Referencia del seguimiento: 13/12/2026.** Esta síntesis recoge el estado documentado y no sustituye al tablero ni constituye una nueva ejecución de pruebas.

| Sprint   | Situación documentada                                                                                                                                                          | Próximo paso                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| Sprint 1 | Base técnica y organización inicial disponibles.                                                                                                                               | Mantener el entorno y la documentación actualizados.                                                          |
| Sprint 2 | RF-01 figura cerrada; autenticación y sesiones implementadas, con comprobaciones de interfaz y navegación todavía pendientes.                                                  | Aclarar los criterios pendientes y su seguimiento en las issues correspondientes.                             |
| Sprint 3 | RF-02 en desarrollo e integración. Backend, persistencia y componentes integrados; la conexión de la interfaz con la API está en la PR #181 abierta en la fecha de referencia. | Revisar la PR, conciliar estados, comprobar el recorrido integrado y completar las verificaciones pendientes. |
| Sprint 4 | Planificado.                                                                                                                                                                   | Confirmar dependencias y reglas de RF-03.                                                                     |
| Sprint 5 | Planificado.                                                                                                                                                                   | Preparar reglas de elegibilidad y casos de prueba de RF-04.                                                   |
| Sprint 6 | Planificado.                                                                                                                                                                   | Definir y verificar las transiciones de asignación.                                                           |
| Sprint 7 | Planificado.                                                                                                                                                                   | Preparar el recorrido de aceptación del trabajador.                                                           |
| Sprint 8 | Planificado.                                                                                                                                                                   | Consolidar pruebas y escenarios de validación del MVP.                                                        |
| Sprint 9 | Planificado.                                                                                                                                                                   | Preparar despliegue, documentación y cierre.                                                                  |

### Prioridades para el corte de evaluación del 16 de diciembre

- Actualizar el seguimiento de las issues con PR integradas y aclarar las verificaciones pendientes de RF-01 y RF-02.
- Distinguir los avances incorporados a `develop` de los pendientes de integración, como la [PR #181](https://github.com/ifonlob/Cuidalia/pull/181).
- Confirmar la versión del calendario y conciliar la planificación con el presupuesto.
- Mantener el registro de decisiones, impedimentos, resultados y aportaciones individuales.

## 11. Gestión de riesgos y cambios

| Riesgo                                          | Medida prevista                                                                                       |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Bloqueo entre frontend, backend y datos.        | Definir contratos, enlazar dependencias y trabajar con datos ficticios cuando sea posible.            |
| Disponibilidad reducida durante las vacaciones. | Ajustar la capacidad de los sprints y priorizar los requisitos `Must`.                                |
| Desviaciones de las estimaciones.               | Comparar esfuerzo previsto y real y revisar el trabajo pendiente.                                     |
| Errores de permisos o aislamiento de datos.     | Aplicar validaciones en servidor y pruebas de acceso no autorizado.                                   |
| Retrasos en la integración.                     | Mantener PR acotadas, revisión cruzada y evidencias de las pruebas.                                   |
| Problemas de calidad o accesibilidad.           | Verificar los criterios de aceptación desde cada sprint y reservar una validación global en Sprint 8. |

Ante un cambio significativo se registrará la fecha, motivo, impacto, responsable y decisión del equipo. Se actualizarán el backlog, las dependencias y las fechas afectadas sin perder el historial anterior.

## 12. Documentación relacionada

- [Planificación detallada de sprints](https://github.com/ifonlob/Cuidalia/blob/develop/docs/PLANIFICACION_SPRINTS.md).
- [Repositorio de desarrollo](https://github.com/ifonlob/Cuidalia/tree/develop).
- [Product Backlog e issues](https://github.com/ifonlob/Cuidalia/issues).
- [Pull Requests](https://github.com/ifonlob/Cuidalia/pulls).
- [Actas de reuniones](https://github.com/ifonlob/Cuidalia/wiki/Actas-de-reuniones).
- [Registro de decisiones](https://github.com/ifonlob/Cuidalia/blob/develop/docs/DECISIONES.md).
- [Viabilidad técnica](https://github.com/ifonlob/Cuidalia/blob/develop/docs/propuesta/02-viabilidad-tecnica.md).
- [Objetivos y alcance](https://github.com/ifonlob/Cuidalia/blob/develop/docs/propuesta/03-objetivos-y-alcance.md).
- [Presupuesto](https://github.com/ifonlob/Cuidalia/blob/develop/docs/presupuesto.md).
- [Revisión legislativa](https://github.com/ifonlob/Cuidalia/blob/develop/docs/legislacion.md).
