# Criterios de priorización

## 1. Objetivo

Las prioridades se reflejarán en GitHub Projects y las dependencias técnicas se documentarán en los issues.

## 2. Niveles de prioridad

| Prioridad   | Criterio                                                                                | Ejemplo orientativo en CUIDALIA                                                                                        |
| ----------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **1** | Sin la tarea, el recorrido principal o una condición esencial de seguridad no funciona. | Autenticación/autorización, comprobar disponibilidad al asignar, actualizar correctamente el estado de la sustitución. |
| **2**    | La tarea es necesaria para completar una parte fundamental del MVP.                     | Consultar cuadrantes, filtrar servicios afectados por una baja, aceptar una sustitución.                               |
| **3**   | Mejora la calidad o el mantenimiento, pero no bloquea por sí sola el flujo principal.   | Mejoras de filtros, refactorización no bloqueante o mejoras visuales secundarias.                                      |
| **4**    | Puede posponerse sin impedir la entrega del MVP.                                        | Funcionalidades de evolución como chat, notificaciones push o detección avanzada de patrones.                          |

Las tareas de seguridad y protección de datos se priorizarán conforme a los riesgos reales y a las obligaciones aplicables. Esta tabla es una guía de trabajo; el equipo debe asignar las prioridades concretas a los issues.

## 3. Reglas para ordenar el Product Backlog

1. El Product Owner mantiene el backlog ordenado.
2. Los requisitos `Must` del MVP se anteponen a las mejoras opcionales.
3. Se respetan las dependencias: una tarea no debe iniciarse si necesita un componente que todavía no existe, salvo que haya un trabajo independiente claramente definido.
4. Se tienen en cuenta la seguridad, los permisos, la integridad de los datos y los riesgos de entrega.
5. Las estimaciones se acuerdan antes de iniciar el trabajo.
6. Las tareas bloqueadas se comunican y se revisan para decidir si se resuelven, se dividen o se replanifican.
7. Los cambios de prioridad deben reflejarse en GitHub Projects y, si afectan al sprint, registrarse en la reunión pertinente.

## 4. Dependencias principales del MVP

| Tarea                                    | Dependencia previa                                                                        |
| ---------------------------------------- | ----------------------------------------------------------------------------------------- |
| Conectar frontend con la API             | Estructura inicial de frontend y backend, configuración de entorno y API accesible.       |
| Proteger rutas según el rol              | Autenticación y mecanismo de autorización en el backend.                                  |
| Consultar turnos                         | Modelo de datos y endpoint para recuperar los turnos.                                     |
| Filtrar servicios afectados por una baja | Consulta/listado de turnos y dato o estado que identifique el servicio afectado.          |
| Mostrar candidatos válidos               | Datos de trabajadores y reglas básicas de disponibilidad y conflictos horarios.           |
| Asignar sustitución                      | Servicio afectado identificado, candidato validado y endpoint para guardar la asignación. |
| Aceptar sustitución                      | Solicitud asignada y mecanismo para que el trabajador autorizado responda.                |
| Verificar el flujo completo              | Frontend, backend, base de datos y autenticación integrados.                              |

Las dependencias concretas se añadirán también a los issues relacionados.

## 6. Alcance y cambios

El MVP se considera terminado cuando se completa el recorrido de sustitución definido en `Planificación de Sprints`. Funciones como fichaje, checklist, resumen familiar, chat, SOS, notificaciones push, generación automática de cuadrantes y detección avanzada de patrones no deben desplazar el trabajo imprescindible. Si el equipo decide incorporar una mejora, deberá estimar su esfuerzo y revisar su efecto sobre el calendario.
