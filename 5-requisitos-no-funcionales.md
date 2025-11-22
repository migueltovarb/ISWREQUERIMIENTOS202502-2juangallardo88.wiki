## 5.1 OBJETIVOS DE NEGOCIO
**Objetivo 1: Optimizar la Gestión**

**Descripción del objetivo:** 
Incrementar la eficiencia en la resolución y gestión de reclamos en un 30% mediante la centralización del sistema y la asignación automática de tareas a empleados.

**Tiempo de cumplimiento:** 
9 meses después de la implementación inicial.

**Mejora esperada al negocio:** 
Reducción del tiempo promedio de respuesta al cliente, disminución de costos administrativos y mejora significativa de la imagen pública de la empresa.

**Objetivo 2: Mejorar la Satisfacción del Cliente**

**Descripción del objetivo:** 
Aumentar el índice de satisfacción del cliente con el proceso de reclamos en un 20% en el primer año.

**Tiempo de cumplimiento:**
 1 año, con medición anual.

**Mejora esperada al negocio:** 
Mayor fidelización de clientes y reducción del número de llamadas a la central de atención, ya que los clientes pueden autogestionar el seguimiento (RF7, RF21).

## 5.2 OBJETIVOS DE NEGOCIO
**Objetivo 3: Reducción de la Carga Operativa**

**Descripción del objetivo:** Reducir la cantidad de llamadas telefónicas y correos manuales que el personal de la empresa maneja para el seguimiento de reclamos en un 40%.

**Tiempo de cumplimiento:** 6 meses después de la implementación.

**Mejora esperada al negocio:** Liberación de tiempo del personal administrativo para enfocarlo en tareas de resolución de reclamos y mejora del servicio, ya que los clientes pueden consultar su estado directamente en la aplicación (RF7, RF21).

**Objetivo 4: Auditoría y Cumplimiento**

**Descripción del objetivo:** Asegurar la trazabilidad completa del 100% de los cambios críticos realizados en los reclamos.

**Tiempo de cumplimiento:** Inmediato a la implementación.

**Mejora esperada al negocio:** Garantía de cumplimiento y responsabilidad en el proceso de gestión mediante el registro de historial de cambios y actividades del administrador (RF14, RF23).

## 5.3 RESTRICCIONES DE NEGOCIO
Descripción de la restricción: El sistema debe entrar en operación en su versión Web y Aplicación Móvil (Android e iOS) antes de los 6 meses posteriores al inicio del proyecto (RF25).

Usuario que expresa esta restricción: Gerencia de Operaciones.

Justificación para esta restricción: Urgencia de modernizar los canales de atención para ser competitivos y manejar la creciente demanda de reclamos de manera eficiente.

## 5.4 RESTRICCIONES DE TECNOLOGÍA
Descripción de la restricción: La arquitectura debe diseñarse basándose en una API REST centralizada para garantizar la consistencia de los datos y la uniformidad de la lógica de negocio entre la plataforma web y las aplicaciones móviles.

Usuario que expresa esta restricción: Arquitecto de Software.

Justificación para esta restricción: Es esencial para que los requerimientos de plataforma dual (Web y Móvil) puedan compartir el mismo motor de gestión y base de datos (RF25).

Descripción de la restricción: La base de datos debe ser robusta y escalable para manejar el volumen de reclamos históricos, reportes por zona y los logs de actividad.

Usuario que expresa esta restricción: Gerencia de Tecnología.

Justificación para esta restricción: Es vital para el cumplimiento de los reportes históricos (RF15, RF16) y la auditoría de cambios (RF14).

## 5.5 ASR (REQUERIMIENTOS ARQUITECTÓNICAMENTE SIGNIFICATIVOS)
Rendimiento: El sistema debe poder registrar un reclamo completo, generar el ID de seguimiento y mostrar la confirmación al cliente en menos de 3 segundos (RF20).

Rendimiento: La Consulta de Estado de un Reclamo por ID o número de pedido debe retornar la respuesta en menos de 1 segundo (RF7, RF21).

Disponibilidad: El sistema debe estar altamente disponible y operativo las 24 horas del día, los 7 días de la semana (99.9% de uptime), dado que los reclamos por servicios públicos son críticos en cualquier momento.

Seguridad (Control de Acceso): El acceso al panel de administración (edición, cambio de estado, eliminación) debe ser exclusivo para los usuarios con el rol de Administrador o Empleado, implementando autenticación segura (RF22).

Seguridad (Privacidad de Datos): La integración con el servicio de envío de SMS (para reclamos urgentes) debe garantizar la privacidad de los números de teléfono del cliente (RF10).

Integración: El sistema debe garantizar la entrega confiable de todas las notificaciones por correo electrónico cuando el estado de un reclamo cambie (RF8).

## 5.6 ESCENARIOS DE CALIDAD
**EC001 - Registro de Reclamo Anónimo**

Atributo: Rendimiento.

Fuente/Estímulo: Cliente envía un reclamo sin iniciar sesión.

Respuesta/Medida: El sistema registra el reclamo, genera el ID y muestra la confirmación en menos de 3 segundos.

**EC002 - Notificación de Cambio de Estado**

Atributo: Integración.

Fuente/Estímulo: Administrador cambia el estado de un reclamo de "En Proceso" a "Resuelto".

Respuesta/Medida: El sistema envía la notificación por correo electrónico al cliente en menos de 5 segundos.

**EC003 - Consulta de Estado Público**

Atributo: Rendimiento.

Fuente/Estímulo: Cliente no autenticado consulta el estado del reclamo usando el número de pedido.

Respuesta/Medida: El sistema retorna el estado actual del reclamo en menos de 1 segundo.

**EC004 - Generación de Reporte por Zona**

Atributo: Rendimiento.

Fuente/Estímulo: Administrador solicita la generación de un reporte de reclamos en formato PDF filtrado por una zona específica.

Respuesta/Medida: El archivo del reporte se genera y está listo para descargar en menos de 5 segundos (RF17).

## 5.7 RESUMEN DE ATRIBUTOS DE CALIDAD

**Rendimiento:**

Métrica: Tiempo de Registro ($< 3$ segundos).

Prioridad: Alta.

**Rendimiento:**

Métrica: Tiempo de Consulta Pública ($< 1$ segundo).

Prioridad: Alta.

**Disponibilidad:**

Métrica: Uptime del Servicio (99.9%, 24/7).

Prioridad: Alta.

**Integración:**

Métrica: Tiempo de entrega de Notificación SMS ($< 10$ segundos).

Prioridad: Alta (por la prioridad "Urgente" de los reclamos).

**Seguridad:**

Métrica: Control de Acceso (Autenticación multi-rol y auditoría de acciones).

Prioridad: Alta.