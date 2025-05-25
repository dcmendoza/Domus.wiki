# 📋 Protocolo de Pruebas de Usabilidad

**Proyecto:** Domus - Sistema de Gestión de Conjuntos Residenciales  
**Versión:** Sprint 2 (Finalizado)  
**Fecha de Planeación:** 23 de Abril de 2025  

---

## 1. Objetivo de las Pruebas

El objetivo de estas pruebas de usabilidad es evaluar la facilidad de uso, eficiencia, efectividad y satisfacción de los usuarios finales al interactuar con las funcionalidades implementadas hasta el Sprint 2 del sistema Domus.  
La prueba permitirá identificar problemas de diseño y experiencia de usuario para priorizar mejoras en el Sprint 3.

---

## 2. Funcionalidades a Evaluar

Se evaluarán las funcionalidades que fueron completadas hasta el cierre del Sprint 2:

- Registrar horarios de trabajo del personal
- Aprobar o rechazar reservas de áreas comunes
- Asignar responsables a tareas de mantenimiento
- Reservar áreas comunes
- Registrar en el sistema con credenciales
- Gestionar roles y permisos de usuarios
- Registrar mantenimientos programados
- Solicitar permisos e incapacidades como empleado
- Aprobar permisos e incapacidades del personal
- Recibir confirmación de reserva por correo
- Recibir notificaciones en tiempo real
- Recuperar contraseña en caso de olvido
- Recibir notificaciones sobre cambios en turnos

---

## 3. Público Objetivo

| **Rol**                    | **Descripción** |
|------------------------------|-----------------|
| Administradores de Conjunto  | Gestionan mantenimientos, personal y reservas. |
| Propietarios de Apartamentos | Reservan áreas comunes y reciben notificaciones. |
| Personal del Conjunto        | Consultan turnos de trabajo, permisos e incapacidades. |

Los usuarios finales participantes reflejarán estos perfiles reales de uso.

---

## 4. Tareas a Realizar en las Pruebas

Cada usuario deberá completar tareas específicas en la aplicación móvil/web:

| **Tarea** | **Descripción** |
|-----------|-----------------|
| T1 | Iniciar sesión en el sistema con credenciales. |
| T2 | Recuperar la contraseña en caso de olvido. |
| T3 | Consultar el horario de trabajo asignado. |
| T4 | Solicitar un permiso o incapacidad como empleado. |
| T5 | Aprobar o rechazar una reserva de área común (administrador). |
| T6 | Reservar un área común (propietario/residente). |
| T7 | Recibir y consultar notificaciones en tiempo real. |
| T8 | Aprobar permisos e incapacidades del personal (administrador). |
| T9 | Consultar confirmación de reserva por correo o notificación. |
| T10 | Asignar un responsable a una tarea de mantenimiento. |

---

## 5. Perfil de los Participantes

- Número de participantes esperados: 6
- Perfil:
  - 2 Administradores del conjunto
  - 2 Propietarios de apartamentos
  - 2 Empleados del conjunto
- Experiencia previa en uso de aplicaciones móviles: Mixta (baja a moderada).

---

## 6. Plataforma de Prueba

- **Dispositivos móviles:** Smartphones Android / iOS
- **Navegador web:** Versión de escritorio accesible vía Chrome/Edge
- **Ambiente de pruebas:** Versión de preproducción de la app Domus (sin datos reales).

---

## 7. Metodología de Prueba

- Modalidad: Presencial y virtual (dependiendo del participante).
- Método de observación:
  - Grabación de pantalla en móvil (opcional).
  - Anotaciones manuales del observador.
- Sesiones individuales de prueba (1 usuario por sesión).
- Tiempo estimado por sesión: 30 a 40 minutos.

---

## 8. Criterios de Éxito y Métricas

Durante las pruebas, se medirán los siguientes indicadores:

| **Indicador** | **Descripción** |
|---------------|-----------------|
| Tasa de éxito | Porcentaje de tareas completadas correctamente. |
| Tiempo de tarea | Tiempo requerido para completar cada tarea. |
| Tasa de error | Número de errores cometidos por tarea. |
| Satisfacción del usuario | Encuesta post-prueba (escala de 1 a 5). |

---

## 9. Herramientas de Registro

- Formato de observación de tareas (checklist de éxito/error, tiempo y comentarios).
- Cuestionario de satisfacción post-prueba.
- Opcional: Grabación de pantalla de interacciones.

---

## 10. Cronograma Tentativo

| **Actividad** | **Fecha Estimada** |
|---------------|--------------------|
| Planeación de pruebas | 23 de Abril de 2025 |
| Ejecución de pruebas | Sprint 3 (24 de Abril - 14 de Mayo de 2025) |



# Prueba de Usabilidad: Consulta de Horario del Personal

## Objetivo de la Prueba

El objetivo principal de esta prueba de usabilidad fue evaluar si los administradores de conjuntos residenciales pueden encontrar de manera rápida y eficiente el horario asignado del personal dentro de la aplicación Domus. Se buscó validar que la interfaz sea intuitiva y que el flujo de navegación permita acceder a esta información en un tiempo razonable sin necesidad de entrenamiento previo.

Para esta prueba, se estableció como criterio de éxito que los usuarios pudieran encontrar el horario del personal en menos de 20 segundos, desde el momento en que se les entrega el dispositivo hasta que acceden al dato correcto.

---

## Participantes

La prueba se realizó con 5 usuarios potenciales, seleccionados por su similitud con el perfil real de usuarios de Domus. A cada uno se le entregó un teléfono con la aplicación en su versión funcional.

---

## Tarea Asignada

> **"Encuentra el horario laboral asignado al personal de vigilancia para hoy."**

---

##  Resultados Obtenidos

| Usuario   | Tiempo de respuesta | ¿Encontró la información? | Comentarios                                           |
|-----------|---------------------|----------------------------|-------------------------------------------------------|
| Usuario 1 | 18 segundos          | Sí                         | Interfaz clara, botones bien ubicados                |
| Usuario 2 | 16 segundos          | Sí                         | Muy fácil de encontrar desde el menú principal       |
| Usuario 3 | 15 segundos          | Sí                         | No tuvo dudas, buena jerarquía visual                |
| Usuario 4 | 17 segundos          | Sí                         | Dijo que no necesitó ayuda ni leer instrucciones     |
| Usuario 5 | 14 segundos         | Sí                         | Sugirió poner menos cosas en la barra de navegacion   |

---

##  Análisis

- Tiempo promedio de acceso a la información: 16 segundos
- Todos los usuarios completaron la tarea sin asistencia
- El tiempo promedio está por debajo del límite de 20 segundos
- Los comentarios fueron positivos respecto a la claridad del diseño

---

## Conclusión

La prueba de usabilidad fue un éxito rotundo. Todos los participantes encontraron el horario del personal en menos de 20 segundos, cumpliendo ampliamente con el objetivo establecido. Esto demuestra que la interfaz actual es efectiva y fácil de usar para los administradores. Se recomienda únicamente considerar pequeñas mejoras visuales sugeridas para aumentar aún más la velocidad de identificación de los botones.
