# Metodología SCRUM

## 1. Forma de trabajo

CUIDALIA se organizará mediante una metodología ágil basada en SCRUM. El proyecto se dividirá en **seis sprints de dos semanas**, con un objetivo y unos entregables previstos para cada iteración. El equipo revisará el alcance y las prioridades para asegurar que el recorrido principal del MVP se complete antes de añadir mejoras opcionales.

SCRUM se utilizará como marco práctico de organización y revisión. La distribución exacta de responsabilidades y la frecuencia de las reuniones se adaptarán al calendario del módulo y a los acuerdos del equipo.

## 2. Roles

- **Product Owner:** mantiene el Product Backlog ordenado, aclara las necesidades y propone qué tareas deben abordarse primero.
- **Scrum Master:** facilita la organización del trabajo, ayuda a resolver impedimentos y procura que el tablero y la documentación estén actualizados.
- **Equipo de desarrollo:** implementa las funcionalidades, escribe pruebas, revisa el código y documenta los aspectos técnicos.

Los roles de Product Owner y Scrum Master rotarán durante los seis sprints. La distribución propuesta se encuentra en [Roles del equipo](Roles-del-equipo).

## 3. Artefactos de trabajo

### Product Backlog

Lista priorizada de funcionalidades, correcciones, tareas técnicas y documentación pendiente. El Product Owner mantendrá el orden y las dependencias se reflejarán en los issues correspondientes.

### Sprint Backlog

Conjunto de tareas seleccionadas para el sprint en curso. Cada tarea planificada tendrá una descripción, responsable, prioridad, estimación de horas, categoría y sprint asignado.

### Seguimiento del progreso

GitHub Projects será la referencia visual del trabajo. El equipo utilizará los estados `Backlog`, `To Do`, `In Progress`, `In Review` y `Done`.

## 4. Reuniones

- **Sprint Planning:** al comienzo de cada sprint, se acuerdan el objetivo, las tareas, las estimaciones y las personas responsables.
- **Daily Scrum:** breve coordinación para detectar impedimentos y organizar el trabajo inmediato.
- **Sprint Review:** al final de cada sprint, se comprueba qué entregables se han completado y qué queda pendiente.
- **Sprint Retrospective:** el equipo analiza qué funcionó, qué debe mejorar y qué acciones aplicará en el siguiente sprint.

Las actas se documentarán en [Actas de reuniones](Actas-de-reuniones). No se anotarán reuniones ni resultados que no hayan ocurrido.

## 5. Flujo de desarrollo

El flujo de trabajo previsto será:

1. Crear o seleccionar un issue de GitHub.
2. Confirmar su prioridad, dependencias, responsable, estimación y sprint.
3. Crear una rama para el cambio.
4. Iniciar el registro de tiempo en Toggl Track y desarrollar la tarea.
5. Añadir comentarios al issue cuando haya avances relevantes o aparezca un bloqueo.
6. Ejecutar las pruebas adecuadas.
7. Abrir una Pull Request y solicitar revisión.
8. Corregir los comentarios de revisión y fusionar el cambio cuando se acepte.
9. Marcar la tarea como `Done` solo cuando cumpla sus criterios de aceptación.

## 6. Calidad y gestión de cambios

- Se realizarán revisiones de código antes de integrar cambios en la rama principal.
- Las pruebas se desarrollarán de forma continua, no solo al final del proyecto.
- Se realizarán commits pequeños y descriptivos.
- Las solicitudes nuevas se evaluarán según su valor, coste y efecto sobre el objetivo del sprint.
- Si el calendario se ve amenazado, se aplazarán primero las funciones `Should` o `Could` antes de poner en riesgo el flujo principal de sustitución.
- Los bloqueos deben comunicarse cuanto antes para que el equipo pueda resolverlos o redistribuir el trabajo.

## 7. Herramientas

| Herramienta          | Uso                                                              |
| -------------------- | ---------------------------------------------------------------- |
| GitHub Issues        | Descripción de trabajo, criterios de aceptación y dependencias.  |
| GitHub Projects      | Prioridades, estados, estimaciones, responsables y sprints.      |
| GitHub Pull Requests | Revisión e integración del código.                               |
| GitHub Wiki          | Documentación del proceso y acuerdos.                            |
| Toggl Track          | Medición del tiempo real por tarea.                              |
| Visual Studio Code   | Entorno de desarrollo principal, según el inventario del equipo. |

## 8. Cómo mediremos el avance

En cada cierre de sprint se revisará:

- Si se alcanzó el objetivo acordado.
- Qué tareas se completaron y cuáles siguen pendientes.
- Las horas estimadas frente a las horas reales registradas.
- Los bloqueos y desviaciones que afectaron al trabajo.
- Qué capacidad de trabajo demostró el equipo para planificar la siguiente iteración.

La planificación completa se mantiene en [Planificación de Sprints](Planificacion-de-Sprints), y el control de esfuerzo se explica en [Gestión de Recursos y Tiempos](Gestion-de-Recursos-y-Tiempos).
