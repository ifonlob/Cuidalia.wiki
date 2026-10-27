# Planificación de Sprints

## 1. Objetivo

Organizar el desarrollo de CUIDALIA en seis sprints de dos semanas. Cada sprint tendrá un objetivo verificable, tareas asignadas en GitHub Projects y entregables que se revisarán al cierre.

## 2. Plan general

| Sprint                                             | Fechas                                         | Objetivo                                                                                 | Entregables previstos                                                                                                                                                         |
| -------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sprint 1 — Configuración y arquitectura**        | Inicio: **por asignar** · Fin: **por asignar** | Preparar el repositorio y la base técnica MERN.                                          | Estructura frontend/backend, conexión de prueba con MongoDB, configuración de entorno y modelos iniciales documentados.                                                       |
| **Sprint 2 — Autenticación y roles**               | Inicio: **por asignar** · Fin: **por asignar** | Implementar acceso con roles diferenciados y protección en el servidor.                  | Inicio de sesión funcional, contraseñas almacenadas como hash, middleware de autenticación y pruebas básicas de permisos.                                                     |
| **Sprint 3 — Cuadrantes y servicios afectados**    | Inicio: **por asignar** · Fin: **por asignar** | Permitir que coordinación consulte turnos y localice servicios afectados por una baja.   | Vista de cuadrantes, listado de turnos, filtrado de servicios y API conectada a la base de datos.                                                                             |
| **Sprint 4 — Sustitución y aceptación**            | Inicio: **por asignar** · Fin: **por asignar** | Completar el recorrido principal del MVP de principio a fin.                             | Consulta de candidatos, comprobación de disponibilidad/conflictos, asignación de un candidato, aceptación por el trabajador y actualización visible del estado.               |
| **Sprint 5 — Pruebas, seguridad y revisión legal** | Inicio: **por asignar** · Fin: **por asignar** | Validar el recorrido principal y abordar las tareas de calidad y cumplimiento previstas. | Pruebas unitarias y de integración, comprobación de roles y estados, corrección de errores, revisión de accesibilidad y trabajo legal priorizado según `docs/legislacion.md`. |
| **Sprint 6 — Despliegue y entrega**                | Inicio: **por asignar** · Fin: **por asignar** | Preparar una versión desplegada y completar la documentación final.                      | Despliegue frontend/backend/base de datos según la configuración elegida, CI/CD si es viable, README final, documentación actualizada e informe de horas.                     |

## 3. Alcance que debe respetarse

El MVP acordado en el documento de viabilidad técnica se concentra en el recorrido de sustitución, compuesto por estos requisitos `Must`:

- **RF-01:** inicio de sesión y acceso según el rol.
- **RF-02:** consulta de turnos programados.
- **RF-03:** filtrado de servicios afectados por una baja.
- **RF-04:** visualización de candidatos y exclusión de trabajadores no disponibles o con conflictos horarios registrados.
- **RF-05:** asignación de un candidato válido, aceptación por el trabajador y actualización del estado.

El trabajador solo necesita consultar y aceptar la sustitución en la primera versión. El familiar no tiene un recorrido funcional obligatorio en este MVP. El fichaje, el checklist, el resumen familiar, las notificaciones push, el chat, SOS, la detección de patrones, la compatibilidad ponderada y la generación automática de cuadrantes quedan fuera del núcleo de esta versión.

## 4. Criterios de aceptación del MVP

El recorrido principal se considerará completado cuando se verifiquen los siguientes puntos:

1. Un usuario puede iniciar sesión y acceder solo a las opciones permitidas para su rol.
2. Coordinación puede localizar un servicio afectado por una baja en la vista de cuadrantes.
3. El sistema no permite elegir como candidato válido a un trabajador no disponible o con un conflicto horario registrado.
4. Coordinación puede asignar un candidato válido al servicio afectado.
5. El trabajador puede aceptar la sustitución y el estado actualizado queda visible para coordinación.

La evaluación de usabilidad prevista se hará con cinco escenarios cronometrados. El objetivo establecido en la viabilidad es completar la identificación y asignación de un candidato en un máximo de tres minutos y seis acciones principales en al menos cuatro de cinco escenarios; la aceptación debe completarse en menos de un minuto en al menos cuatro de cinco pruebas. Son objetivos pendientes de evaluación, no resultados ya obtenidos.

## 5. Gestión de cada sprint

Antes del inicio:

- Revisar el objetivo y las dependencias.
- Seleccionar tareas del Product Backlog.
- Acordar estimaciones mediante consenso o Planning Poker.
- Asignar responsables y categorías.
- Dejar un margen para imprevistos.

Durante el sprint:

- Actualizar el estado de los issues.
- Registrar el tiempo real en Toggl Track, asociado al issue correspondiente.
- Comunicar bloqueos y revisar las dependencias.
- Integrar cambios mediante Pull Requests revisadas.

Al finalizar el sprint:

- Comparar objetivo y entregables reales.
- Registrar tareas completadas y pendientes.
- Revisar horas estimadas frente a reales.
- Documentar la Sprint Review y la Retrospective.
- Usar lo aprendido para ajustar la siguiente planificación.

## 6. Sincronización con GitHub Projects

El tablero de GitHub Projects será la fuente operativa de las tareas. Cada issue planificado deberá tener título, descripción, responsable, prioridad, estimación de horas, categoría, sprint y estado. Las fechas de esta tabla deben ser las mismas que las de las iteraciones de GitHub Projects.
