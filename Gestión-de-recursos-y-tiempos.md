# Gestión de Recursos y Tiempos

## 1. Objetivo

Esta página describe cómo se asignan las tareas, qué perfiles y herramientas necesita el equipo y cómo se estiman y registran los tiempos de CUIDALIA. La información debe mantenerse sincronizada con GitHub Projects, Toggl Track y `docs/recursos.md`.

## 2. Perfiles y capacidades del equipo

La evaluación inicial del proyecto identifica la siguiente distribución de experiencia. Es una autoevaluación de partida y puede revisarse durante el proyecto.

| Integrante    | Experiencia relativa identificada                                 | Áreas que debe reforzar                                                           |
| ------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Dani**      | Mayor experiencia relativa en la estructura inicial de pantallas. | Integración con backend y MongoDB.                                                |
| **Irene**     | En proceso de aprendizaje del stack completo.                     | Pantallas conectadas a datos, API, lógica de servidor y modelos de base de datos. |
| **Alejandro** | En proceso de aprendizaje del stack completo.                     | Pantallas, conexión con API, Node.js/Express y MongoDB.                           |
| **Pablo**     | En proceso de aprendizaje del stack completo.                     | Pantallas, conexión con API, Node.js/Express y MongoDB.                           |

El nivel práctico de Git se debe completar mediante autoevaluación del equipo; no se ha establecido un nivel individual definitivo.

## 3. Perfiles técnicos por tarea

| Perfil            | Responsabilidades principales                                                                            |
| ----------------- | -------------------------------------------------------------------------------------------------------- |
| **Frontend**      | Componentes React, formularios, navegación, estados de carga y error, diseño responsive y accesibilidad. |
| **Backend**       | Rutas Express, validación de solicitudes, autenticación, autorización y reglas de negocio.               |
| **Base de datos** | Modelos Mongoose, relaciones, consultas, índices y consistencia de datos.                                |
| **Full Stack**    | Tareas que requieren integrar frontend, API y persistencia.                                              |
| **DevOps**        | Configuración de entorno, variables, despliegue y CI/CD si se implementa.                                |
| **QA/Testing**    | Pruebas unitarias, integración, permisos, casos límite y recorrido de aceptación.                        |
| **Documentación** | Wiki, README, documentos de `docs/` y registro de decisiones.                                            |

Cada issue de GitHub Projects deberá indicar una categoría principal y una persona responsable. Cuando una tarea necesite colaboración, se especificará en su descripción o en la Pull Request.

## 4. Herramientas y recursos materiales

| Herramienta o recurso    | Uso                                                                   | Estado/decisión                                                  |
| ------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------- |
| GitHub Issues y Projects | Gestión de tareas, prioridades, sprints, responsables y estimaciones. | Herramienta de planificación del proyecto.                       |
| GitHub Wiki              | Metodología, roles, planificación y actas.                            | Documentación del proceso.                                       |
| Toggl Track              | Registro de tiempo real por issue.                                    | Todos los integrantes deben registrar el tiempo.                 |
| Visual Studio Code       | Desarrollo y edición de código.                                       | Herramienta prevista por el equipo.                              |
| React + Vite             | Frontend.                                                             | Stack previsto.                                                  |
| Node.js + Express        | Backend y API.                                                        | Stack previsto.                                                  |
| MongoDB + Mongoose       | Persistencia de datos.                                                | Stack previsto.                                                  |
| Figma                    | Diseño de interfaz, si se utiliza durante esta fase.                  | Confirmar el uso real.                                           |
| Vercel                   | Despliegue del frontend propuesto.                                    | Verificar condiciones del plan antes del despliegue.             |
| Render                   | Despliegue del backend propuesto.                                     | Verificar límites, arranque y persistencia antes del despliegue. |
| MongoDB Atlas            | Base de datos cloud propuesta.                                        | Verificar condiciones del plan y capacidad antes del despliegue. |
| Postman                  | Pruebas manuales de la API, si se utiliza.                            | Confirmar el uso real.                                           |
| Maestro                  | Pruebas visuales o de interfaz previstas por la guía.                 | Confirmar configuración y alcance.                               |

Los proveedores, planes, límites, costes y servicios realmente seleccionados deben detallarse en `docs/recursos.md`. No se deben publicar claves, contraseñas ni tokens en la Wiki o el repositorio.

## 5. Plan inicial de aprendizaje

La viabilidad técnica identifica unas 30 horas estimadas de aprendizaje para los conceptos principales y 6 horas opcionales para tecnologías posteriores al MVP. Son estimaciones iniciales, no horas ya consumidas ni garantías.

| Tema                                                        | Personas que deben reforzarlo                              | Aprendizaje previsto                                                     | Estimación inicial |
| ----------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------:|
| Formularios seguros con React Hook Form y Zod               | Todo el equipo                                             | Crear un formulario de prueba y validar entradas.                        | 5 h                |
| Autenticación y permisos con JWT                            | Todo el equipo                                             | Implementar inicio de sesión y comprobar los roles.                      | 6 h                |
| React y construcción de pantallas                           | Irene, Alejandro y Pablo; Dani apoya la estructura inicial | Construir vistas y conectarlas con la API.                               | 8 h                |
| Node.js y Express                                           | Todo el equipo                                             | Crear endpoints y tratar solicitudes y errores.                          | 6 h                |
| MongoDB                                                     | Todo el equipo                                             | Crear modelos y consultar/actualizar los datos del flujo de sustitución. | 5 h                |
| PWA y notificaciones push *(posterior al MVP)*              | Todo el equipo                                             | Prueba opcional si el flujo principal está terminado.                    | 4 h opcionales     |
| Cálculo de distancias/OpenRouteService *(posterior al MVP)* | Todo el equipo                                             | Prueba opcional para estimar distancias.                                 | 2 h opcionales     |

**Total estimado inicial:** 30 horas de aprendizaje principal y 6 opcionales. Estas horas deben planificarse de manera realista y registrarse en Toggl cuando se realicen.

## 6. Estimación del esfuerzo

Antes de empezar una tarea, el equipo acordará su estimación. Puede utilizarse **Planning Poker** con una secuencia de valores como 1, 2, 3, 5, 8 y 13 para facilitar la conversación. Después se traducirá el acuerdo a una estimación de horas en GitHub Projects, porque ese es el campo solicitado por la asignatura.

Cada issue planificado deberá disponer de:

- Título y descripción claros.
- Criterios de aceptación.
- Responsable asignado.
- Categoría técnica.
- Prioridad y orden de prioridad.
- Estimación en horas.
- Sprint previsto.
- Dependencias, cuando existan.

Se dividirán las tareas que sean demasiado grandes o difíciles de estimar. Las estimaciones se harán antes de comenzar el trabajo, no retrospectivamente.

## 7. Registro de tiempo en Toggl Track

Todos los integrantes registrarán el tiempo real asociado a cada issue. El flujo acordado es:

1. Abrir el issue de GitHub relacionado con la tarea.
2. Iniciar el temporizador en Toggl Track.
3. Trabajar en la tarea.
4. Añadir un comentario en el issue cuando haya progreso o un bloqueo significativo.
5. Parar el temporizador cuando se termine o se haga una pausa.
6. Etiquetar la entrada de Toggl con el nombre o identificador del issue de GitHub.

## 8. Seguimiento de capacidad, velocidad y riesgos

Al terminar cada sprint, el equipo sumará las horas estimadas de las tareas completadas para observar la capacidad de trabajo conseguida. Esta información servirá como referencia para el siguiente sprint.

Se reservará un margen aproximado del **10–20 % del sprint** para imprevistos, en la medida en que el calendario lo permita. Se vigilarán especialmente:

- La curva de aprendizaje de React, Express, JWT y MongoDB.
- La integración entre el frontend, el backend y la base de datos.
- Los problemas de autenticación, permisos y consistencia de asignación.
- Los límites del alojamiento gratuito y los posibles retrasos de arranque.
- La incorporación de funcionalidades opcionales antes de terminar el flujo principal.

Si aparece un riesgo que amenaza la entrega, se comunicará y se revisará el alcance, priorizando el recorrido completo de sustitución.

## 9. Seguimiento del coste

Al final de cada sprint se compararán estimación y horas reales. Las horas se utilizarán para actualizar `docs/presupuesto.md` y calcular los costes según las tarifas por perfil que acuerde el equipo. También se anotarán las desviaciones y sus causas.

La documentación económica final debe incluir el coste total de desarrollo, infraestructura y servicios, los costes adicionales, una valoración del producto y los escenarios de retorno de inversión que pide la guía.

## 10. Actualización del tablero

El Scrum Master comprobará que GitHub Projects está actualizado y que cada tarea planificada tiene estado, prioridad, responsable, estimación, categoría y sprint. Las fechas de los sprints deberán coincidir con la página [Planificación de Sprints](Planificacion-de-Sprints).
