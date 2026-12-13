# Actas de reuniones

Esta página centraliza el seguimiento del equipo CUIDALIA, incluyendo los impedimentos significativos, las revisiones de los sprints, los resultados obtenidos y las acciones de mejora.

- **Equipo:** Irene, Daniel, Pablo y Alejandro.
- **Metodología:** Scrum.
- **Herramientas de seguimiento:** GitHub Issues, Pull Requests y documentación del repositorio.
- **Fecha de corte del seguimiento documental:** 13/12/2026.

Las fechas y la asistencia de las reuniones, así como las acciones propuestas que todavía no hayan sido acordadas, se confirmarán con el equipo. Los resultados técnicos se basan en las evidencias del repositorio.

## 1. Daily Scrums — Impedimentos significativos

Se recogen los principales problemas técnicos y organizativos identificados durante el desarrollo y sus acciones de seguimiento.

| **Fecha o periodo**            | **Integrante/tarea afectada**    | **Impedimento**                                                                                                 | **Acción de seguimiento**                                                                               | **Responsable**            | **Estado**                       |
| ------------------------------ | -------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------- | -------------------------------- |
| Sprint 1 — fecha por confirmar | Todo el equipo — entorno inicial | Necesidad de unificar la estructura del frontend, backend y base de datos para evitar problemas de integración. | Establecer una estructura común con React, Express y MongoDB y documentar el procedimiento de arranque. | Equipo completo            | Resuelto técnicamente            |
| Sprint 2 — fecha por confirmar | Backend y datos — RF-01          | Necesidad de concretar cómo gestionar los tokens, las sesiones y la revocación del acceso.                      | Definir el contrato de autenticación, las sesiones persistentes y la rotación del refresh token.        | Backend y datos            | Implementado                     |
| Sprint 2 — fecha por confirmar | QA — autenticación               | Algunas verificaciones completas de navegador dependen de integrar el login y la navegación principal.          | Diferenciar las pruebas automatizadas realizadas de las pruebas de interfaz que siguen pendientes.      | QA y frontend              | Pendiente parcial                |
| Sprint 3 — fecha por confirmar | Irene y Daniel — RF-02           | El frontend necesita identificar cuidadores sin depender de sus nombres.                                        | Incorporar `caregiver.id` al contrato HTTP y utilizarlo como identificador estable en la interfaz.      | Irene y Daniel             | Resuelto en el contrato          |
| Sprint 3 — fecha por confirmar | Irene — tabla semanal            | Los cuadrantes pueden contener numerosas columnas, dificultando la visualización y la navegación con teclado.   | Comprobar el desplazamiento horizontal, los estados de foco y el comportamiento responsive.             | Irene                      | Verificaciones documentadas      |
| Sprint 3 — fecha por confirmar | Irene — integración con la API   | La página de Cuadrantes utiliza inicialmente datos ficticios y necesita conectarse al endpoint real.            | Implementar el servicio HTTP, la gestión de estados y la integración de los datos.                      | Irene                      | PR #181 pendiente de integración |
| Sprint 3 — fecha por confirmar | Todo el equipo — seguimiento     | Existen issues abiertas con PR ya integradas y documentación que conserva decisiones anteriores.                | Revisar los criterios de aceptación y actualizar el estado de cada tarea.                               | Responsables de cada issue | Pendiente de revisión            |

**Referencias del seguimiento:**

- [RF-01 — Autenticación #102](https://github.com/ifonlob/Cuidalia/issues/102).
- [RF-02 — Cuadrantes #103](https://github.com/ifonlob/Cuidalia/issues/103).
- [Contrato HTTP de Cuadrantes — PR #173](https://github.com/ifonlob/Cuidalia/pull/173).
- [Integración de Cuadrantes — PR #181](https://github.com/ifonlob/Cuidalia/pull/181).

---

## 2. Sprint Reviews

### Sprint 1 — Review: estructura inicial del proyecto

- **Fecha:** Pendiente de confirmar.
- **Participantes:** Pendiente de confirmar.
- **Objetivo del sprint:** Establecer una base técnica funcional que permita desarrollar el proyecto de forma colaborativa.

#### Funcionalidades y entregables desarrollados

- Estructura inicial del frontend utilizando React.
- Configuración del servidor con Express.
- Conexión con MongoDB.
- Comprobación inicial de comunicación entre frontend, API y base de datos.
- Organización del repositorio y documentación básica.
- Definición de convenciones de ramas, issues y Pull Requests.
- Preparación de herramientas de calidad y pruebas.

#### Pruebas y resultados documentados

La estructura inicial permite desarrollar funcionalidades separadas entre frontend, backend y persistencia. Durante el desarrollo inicial se documentó la comprobación de comunicación entre los componentes principales.

#### Tareas pendientes, incidencias y limitaciones

- Todavía no existe un recorrido funcional completo para los usuarios finales.
- La autenticación y las funcionalidades del MVP dependen de los siguientes sprints.
- Es necesario seguir coordinando los contratos de comunicación entre frontend y backend.

#### Acciones para el siguiente sprint

- Priorizar RF-01, correspondiente a la autenticación y los roles.
- Establecer los contratos de la API antes de integrar las pantallas.
- Mantener la documentación alineada con los cambios técnicos.

#### Evidencias

- [Repositorio CUIDALIA](https://github.com/ifonlob/Cuidalia).
- [Planificación de sprints](https://github.com/ifonlob/Cuidalia/blob/develop/docs/PLANIFICACION_SPRINTS.md).

---

### Sprint 2 — Review: autenticación y gestión de sesiones

- **Fecha:** Pendiente de confirmar.
- **Participantes:** Pendiente de confirmar.
- **Objetivo del sprint:** Implementar las bases del sistema de autenticación y autorización de CUIDALIA.

#### Funcionalidades y entregables desarrollados

- Inicio de sesión basado en JWT.
- Gestión de sesiones persistentes.
- Separación entre access token y refresh token.
- Rotación y revocación de sesiones.
- Control de acceso según roles.
- Validación de credenciales y tratamiento de errores.
- Implementación y documentación de pruebas de autenticación.

#### Pruebas y resultados documentados

La API dispone de mecanismos para validar la identidad del usuario y controlar el acceso a los recursos protegidos. La documentación establece la duración de los tokens, la gestión de errores y el comportamiento esperado de las sesiones.

El informe de QA recoge comprobaciones automatizadas y distingue las verificaciones que dependen de la integración de la interfaz y del entorno HTTPS.

#### Tareas pendientes, incidencias y limitaciones

- El recorrido completo de login y navegación todavía necesita integrarse en la entrada principal de React.
- Algunas comprobaciones de navegador y del entorno HTTPS permanecen pendientes.
- Es necesario mantener sincronizado el estado de las issues con los criterios realmente verificados.

#### Acciones para el siguiente sprint

- Utilizar la autenticación implementada para proteger las consultas de Cuadrantes.
- Continuar con RF-02.
- Mantener identificadas las pruebas pendientes de integración.
- Documentar las dependencias entre los endpoints y las pantallas.

#### Evidencias

- [RF-01 — Issue #102](https://github.com/ifonlob/Cuidalia/issues/102).
- [QA de autenticación — Issue #146](https://github.com/ifonlob/Cuidalia/issues/146).
- [QA de autenticación — PR #147](https://github.com/ifonlob/Cuidalia/pull/147).
- [Informe de QA de RF-01](https://github.com/ifonlob/Cuidalia/blob/develop/docs/RF-01-QA-1.md).
- [Registro de decisiones técnicas](https://github.com/ifonlob/Cuidalia/blob/develop/docs/DECISIONES.md).

---

### Sprint 3 — Review: desarrollo e integración de Cuadrantes

- **Fecha de la reunión:** Pendiente de confirmar.
- **Fecha del seguimiento documental:** 13/12/2026.
- **Participantes:** Pendiente de confirmar.
- **Objetivo del sprint:** Permitir consultar los servicios programados de una empresa por periodo, utilizando datos reales procedentes del backend.
- **Estado:** Seguimiento previo al cierre del sprint.

#### Funcionalidades y entregables desarrollados

- Persistencia de visitas y preparación de datos de ejemplo.
- Consulta de visitas por empresa y periodo.
- Definición del contrato HTTP de Cuadrantes.
- Validaciones del endpoint y control de permisos.
- Tabla semanal de Cuadrantes y selector de semana.
- Filtros y comportamiento responsive.
- Servicio HTTP de consulta.
- Integración de los resultados de la API en la pantalla de Cuadrantes, presentada en la PR #181.
- Gestión de estados de carga, error, ausencia de resultados y reintento.

#### Estado de los entregables

| **Entregable**                        | **Estado al 13/12/2026**            | **Evidencia**                                           |
| ------------------------------------- | ----------------------------------- | ------------------------------------------------------- |
| Persistencia de visitas               | Integrado en `develop`              | [PR #170](https://github.com/ifonlob/Cuidalia/pull/170) |
| Contrato HTTP                         | Integrado en `develop`              | [PR #173](https://github.com/ifonlob/Cuidalia/pull/173) |
| Validación de filtros                 | Integrado en `develop`              | [PR #174](https://github.com/ifonlob/Cuidalia/pull/174) |
| Endpoint protegido                    | Integrado en `develop`              | [PR #175](https://github.com/ifonlob/Cuidalia/pull/175) |
| Pruebas del backend                   | Integrado en `develop`              | [PR #176](https://github.com/ifonlob/Cuidalia/pull/176) |
| Componentes de Cuadrantes             | Integrado en `develop`              | [PR #177](https://github.com/ifonlob/Cuidalia/pull/177) |
| Filtros de la interfaz                | Integrado en `develop`              | [PR #179](https://github.com/ifonlob/Cuidalia/pull/179) |
| Integración de la interfaz con la API | Pendiente de revisión e integración | [PR #181](https://github.com/ifonlob/Cuidalia/pull/181) |
| Navegación global hacia Cuadrantes    | Pendiente                           | Limitación documentada en PR #181                       |

#### Pruebas y resultados documentados

| **Comprobación**                              | **Resultado publicado**                  | **Alcance**                                  |
| --------------------------------------------- | ---------------------------------------- | -------------------------------------------- |
| Pruebas del servidor                          | 526 pruebas aprobadas                    | Rama de la PR #176                           |
| Pruebas del cliente                           | 137 pruebas aprobadas                    | Rama de la PR #181                           |
| Integración de Cuadrantes con la API          | Verificaciones de navegador documentadas | Montaje aislado de la pantalla en la PR #181 |
| Recorrido completo desde la entrada principal | Pendiente                                | Depende de la navegación global              |

Los resultados corresponden a las versiones documentadas en las PR citadas y no constituyen una nueva ejecución de las pruebas sobre la versión actual de `develop`.

#### Tareas pendientes, incidencias y limitaciones

- Integrar la PR #181 después de su revisión y aceptación.
- Incorporar la pantalla al recorrido principal de navegación.
- Reconciliar el estado de las subtareas con las PR integradas, especialmente #152, #158, #159 y #160.
- Completar las verificaciones que dependan del recorrido integrado.
- Mantener registradas las limitaciones de las pruebas realizadas.

#### Acciones propuestas para el siguiente sprint

- Revisar y aceptar la integración HTTP de Cuadrantes.
- Comprobar que los filtros devuelven únicamente los registros del periodo solicitado.
- Registrar los problemas encontrados durante las pruebas.
- Preparar las dependencias necesarias para RF-03, identificación de bajas.

#### Evidencias adicionales

- [RF-02 — Issue #103](https://github.com/ifonlob/Cuidalia/issues/103).
- [Integración de Cuadrantes — Issue #164](https://github.com/ifonlob/Cuidalia/issues/164).
- [Registro de decisiones](https://github.com/ifonlob/Cuidalia/blob/develop/docs/DECISIONES.md).

---

## 3. Sprint Retrospectives

### Sprint 1 — Retrospective: organización y colaboración

- **Fecha:** Pendiente de confirmar.
- **Participantes:** Pendiente de confirmar.

#### Qué ha funcionado bien

- La distribución de responsabilidades permite trabajar en distintas áreas del proyecto.
- GitHub facilita identificar los cambios realizados y sus responsables.
- La estructura inicial separa frontend, backend y persistencia.
- La documentación aporta una base común para el equipo.

#### Qué no ha funcionado o ha dificultado el trabajo

- La preparación del entorno inicial requiere coordinación entre varias tecnologías.
- Las dependencias entre integrantes pueden dificultar la integración.
- Es necesario concretar suficientemente los contratos técnicos antes de implementar componentes dependientes.

#### Qué vamos a mejorar

| **Acción de mejora propuesta**                                   | **Responsable propuesto** | **Fecha o sprint de revisión** | **Estado**                       |
| ---------------------------------------------------------------- | ------------------------- | ------------------------------ | -------------------------------- |
| Documentar los procedimientos de instalación y ejecución.        | Equipo completo           | Sprint 2                       | Documentación inicial disponible |
| Definir contratos antes de implementar componentes dependientes. | Backend y frontend        | Sprint 2                       | Aplicado en autenticación        |
| Mantener las PR pequeñas y relacionadas con una tarea concreta.  | Equipo completo           | Sprint 2                       | Seguimiento continuo             |
| Registrar decisiones técnicas importantes en la documentación.   | Equipo completo           | Sprint 2                       | Registro disponible              |

#### Seguimiento

Revisar si la organización del repositorio y las convenciones utilizadas han reducido los problemas de integración.

---

### Sprint 2 — Retrospective: coordinación técnica y pruebas

- **Fecha:** Pendiente de confirmar.
- **Participantes:** Pendiente de confirmar.

#### Qué ha funcionado bien

- La documentación de autenticación permite conocer el comportamiento esperado de los endpoints.
- La separación de responsabilidades facilita implementar sesiones, seguridad y persistencia.
- Las pruebas automatizadas permiten comprobar distintos escenarios.
- Las decisiones relevantes quedan registradas y pueden consultarse durante el desarrollo.

#### Qué no ha funcionado o ha dificultado el trabajo

- La autenticación comprende varios componentes que deben funcionar conjuntamente.
- Algunas verificaciones no pueden completarse sin integrar la interfaz y la navegación.
- El cierre de tareas puede generar confusión cuando existen criterios pendientes.
- Los cambios en contratos compartidos requieren comunicación entre frontend y backend.

#### Qué vamos a mejorar

| **Acción de mejora propuesta**                                     | **Responsable propuesto**           | **Fecha o sprint de revisión** | **Estado**                |
| ------------------------------------------------------------------ | ----------------------------------- | ------------------------------ | ------------------------- |
| Distinguir las pruebas unitarias, de integración y de navegador.   | QA                                  | Sprint 3                       | En seguimiento            |
| Indicar las limitaciones conocidas en las descripciones de las PR. | Equipo completo                     | Sprint 3                       | En seguimiento            |
| Revisar los criterios de aceptación antes de cerrar las issues.    | Responsable de cada issue y revisor | Sprint 3                       | Pendiente de conciliación |
| Comunicar los cambios de contrato entre frontend y backend.        | Irene y Daniel                      | Sprint 3                       | Evidenciado en RF-02      |
| Mantener identificadas las dependencias pendientes.                | Equipo completo                     | Sprint 3                       | En seguimiento            |

#### Seguimiento

Revisar la coordinación entre frontend y backend mediante la funcionalidad de Cuadrantes. Comprobar si las decisiones documentadas han facilitado la integración y si el seguimiento refleja correctamente los avances.

---

### Sprint 3 — Retrospective: desarrollo e integración de Cuadrantes

- **Fecha:** Pendiente de confirmar.
- **Participantes:** Pendiente de confirmar.
- **Estado:** Preparación de la retrospectiva a partir del seguimiento del 13/12/2026.

#### Qué ha funcionado bien

- La rotación de roles prevista permite que los integrantes trabajen en diferentes áreas del desarrollo.
- La división de RF-02 en subtareas facilita el trabajo paralelo y la identificación de dependencias.
- La definición previa del contrato HTTP permite desarrollar el frontend y el backend de forma relativamente independiente.
- La comunicación entre Irene y Daniel ha permitido detectar necesidades del frontend y adaptar el contrato, como la incorporación del identificador `caregiver.id`.
- La utilización de datos ficticios ha permitido avanzar en la interfaz mientras se desarrollaba el endpoint.
- Se han incorporado pruebas automatizadas para comprobar componentes, validaciones, permisos y consultas.
- Las descripciones de las Pull Requests incluyen los cambios realizados, las pruebas ejecutadas y las limitaciones conocidas.
- La integración presentada en la PR #181 contempla estados de carga, ausencia de resultados, error y reintento.

#### Qué no ha funcionado o ha dificultado el trabajo

- Algunas issues permanecen abiertas pese a que sus Pull Requests ya se han integrado en `develop`.
- La ausencia de una navegación global impide comprobar determinados recorridos completos desde la entrada principal de la aplicación.
- Algunas tareas han dependido de la finalización de contratos o funcionalidades desarrolladas por otros integrantes.
- La planificación y determinados documentos conservan información de versiones anteriores del proyecto.
- Todavía no existe un sistema de integración continua que ejecute automáticamente las pruebas de cada Pull Request.
- Los casos límite y escenarios de error requieren un esfuerzo específico de implementación y verificación.
- El estado de GitHub no siempre refleja de manera inmediata el progreso real del desarrollo.

#### Qué vamos a mejorar

| **Acción de mejora propuesta**                                                            | **Responsable propuesto**          | **Fecha o sprint de revisión** | **Estado**            |
| ----------------------------------------------------------------------------------------- | ---------------------------------- | ------------------------------ | --------------------- |
| Actualizar las issues después de integrar sus PR y verificar sus criterios de aceptación. | Equipo completo                    | Sprint 4                       | Pendiente             |
| Definir los contratos HTTP antes de comenzar las funcionalidades dependientes.            | Frontend y backend                 | Sprint 4                       | En aplicación         |
| Avanzar en la integración de la navegación principal de React.                            | Frontend                           | Próximo sprint                 | Pendiente             |
| Registrar los bloqueos relevantes y sus consecuencias sobre la planificación.             | Equipo completo                    | Sprint 4                       | En seguimiento        |
| Actualizar los documentos cuando se modifique una decisión técnica u organizativa.        | Equipo completo                    | Sprint 4                       | Pendiente de revisión |
| Incorporar progresivamente la ejecución automática de pruebas mediante GitHub Actions.    | Responsable de CI/CD por confirmar | Próximos sprints               | Pendiente             |
| Realizar comprobaciones de integración utilizando datos reales procedentes de la API.     | QA y frontend                      | Cierre de Sprint 3             | En progreso           |
| Revisar las dependencias de RF-03 antes de comenzar su implementación.                    | Equipo completo                    | Inicio de Sprint 4             | Propuesto             |
| Mantener la revisión cruzada de código entre los integrantes.                             | Equipo completo                    | Sprint 4                       | En seguimiento        |
| Diferenciar las funcionalidades implementadas, integradas y verificadas.                  | Equipo completo                    | Sprint 4                       | Pendiente de revisión |

#### Indicadores de mejora

Los siguientes objetivos se proponen para comprobar la eficacia de las acciones de mejora. No representan resultados ya alcanzados.

| **Indicador**                                                         | **Objetivo** | **Método de comprobación**                                                                     |
| --------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------- |
| Issues desactualizadas tras aceptar sus PR                            | 0            | Comparar el estado de las issues con sus PR y criterios de aceptación.                         |
| PR vinculadas a una issue                                             | 100 %        | Revisar las descripciones y enlaces de las PR del sprint.                                      |
| Contratos definidos antes de implementar funcionalidades dependientes | 100 %        | Comparar la definición del contrato con el inicio de las tareas dependientes.                  |
| Impedimentos significativos sin responsable asignado                  | 0            | Revisar el registro de impedimentos.                                                           |
| PR con evidencias de las pruebas realizadas                           | 100 %        | Revisar las evidencias de las PR que requieran pruebas, o la justificación cuando no procedan. |
| Cambios relevantes de planificación sin documentar                    | 0            | Contrastar el plan vigente con el registro de cambios y decisiones.                            |

#### Seguimiento

Durante el Sprint 4 se propone revisar si las acciones de mejora han reducido los bloqueos entre integrantes, facilitado la integración de funcionalidades y mejorado la correspondencia entre el estado de GitHub y el avance real del proyecto.

Se prestará especial atención a la coordinación entre las diferentes áreas durante el desarrollo de RF-03, aprovechando los conocimientos adquiridos durante la implementación de Cuadrantes.

Las acciones pendientes permanecerán registradas para su seguimiento en las próximas retrospectivas.

#### Evidencias relacionadas

- [RF-02 — Cuadrantes #103](https://github.com/ifonlob/Cuidalia/issues/103).
- [Contrato HTTP — PR #173](https://github.com/ifonlob/Cuidalia/pull/173).
- [Endpoint de visitas — PR #175](https://github.com/ifonlob/Cuidalia/pull/175).
- [Pruebas del backend — PR #176](https://github.com/ifonlob/Cuidalia/pull/176).
- [Componentes de Cuadrantes — PR #177](https://github.com/ifonlob/Cuidalia/pull/177).
- [Integración de Cuadrantes con la API — PR #181](https://github.com/ifonlob/Cuidalia/pull/181).
- [Registro de decisiones](https://github.com/ifonlob/Cuidalia/blob/develop/docs/DECISIONES.md).

---

## 4. Seguimiento de acciones y acuerdos pendientes de validación

| **Acción**                                             | **Responsable propuesto**  | **Prioridad** | **Fecha de revisión prevista** | **Estado al 13/12/2026** |
| ------------------------------------------------------ | -------------------------- | ------------- | ------------------------------ | ------------------------ |
| Actualizar el README con el alcance vigente del MVP.   | Equipo completo            | Alta          | 16/12/2026                     | Pendiente                |
| Revisar las issues de Sprint 3 con PR integradas.      | Responsables de cada tarea | Alta          | 16/12/2026                     | Pendiente                |
| Completar la revisión de la PR #181.                   | Revisor asignado           | Alta          | Según planificación del sprint | Pendiente                |
| Aclarar las comprobaciones pendientes de RF-01.        | QA y frontend              | Alta          | Próximo seguimiento            | Pendiente                |
| Unificar las versiones de planificación y presupuesto. | Equipo completo            | Media         | 16/12/2026                     | Pendiente                |
| Registrar los resultados de pruebas de RF-02.          | QA                         | Alta          | Cierre de Sprint 3             | En seguimiento           |
| Preparar RF-03 a partir de los datos de Cuadrantes.    | Equipo completo            | Media         | Siguiente sprint               | Propuesto                |

---

## 5. Criterios de seguimiento de las reuniones

1. Cada impedimento relevante tendrá una persona responsable y una acción concreta.
2. Los cambios que afecten al alcance, los plazos o el comportamiento de la aplicación quedarán documentados.
3. En las revisiones se distinguirá entre funcionalidades integradas, trabajo pendiente de revisión y funcionalidades todavía planificadas.
4. Los resultados de las pruebas se acompañarán de referencias a las evidencias disponibles.
5. Cada retrospectiva establecerá acciones de mejora verificables.
6. Las acciones pendientes se revisarán en el siguiente seguimiento del equipo.
7. Se confirmarán las fechas, los participantes y los acuerdos antes de considerar definitivas las actas.

La documentación del proyecto y las issues de GitHub se utilizarán como referencias para comprobar la evolución de las tareas.
