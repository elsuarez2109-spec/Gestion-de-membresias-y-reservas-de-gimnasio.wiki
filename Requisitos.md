Requisitos Funcionales 

RF01 - El sistema debe permitir el registro e inicio de sesión de usuarios, diferenciando estrictamente entre roles de administrador, instructor y cliente.

RF02 - El sistema debe permitir al Administrador crear y editar tipos de planes base y beneficios adicionales , estableciendo el costo y los permisos asociados.

RF03 - El sistema debe permitir asignar un plan activo a un cliente y calcular el costo total dinámicamente sumando los beneficios adicionales seleccionados.

RF04 - El Administrador debe poder programar clases grupales especificando: nombre, instructor, fecha, hora de inicio/fin y aforo máximo.

RF05 - El sistema debe permitir a un cliente con membresía válida reservar un cupo en una clase hasta llenar el aforo máximo.

RF06 - Si el aforo de una clase está lleno el sistema debe permitir al cliente unirse a una lista de espera, registrando un orden estricto de llegada.

RF07 - Cuando un cliente cancele su reserva, el sistema debe asignar automáticamente el cupo al primer usuario de la lista de espera y registrar una alerta/notificación automatica de la asignación.

RF08 - El sistema debe registrar automáticamente una infracción al cliente si cancela la reserva con menos de X horas de anticipación (configurable por el admin) o si no registra asistencia.

RF09 - El sistema debe bloquear automáticamente la capacidad de reserva de un cliente si acumula un límite predefinido de infracciones activas.
Requisitos no funciones.

Requisitos no funcionales

RNF01 -El sistema se diseñará bajo un enfoque de monolito modular, separando lógicamente los dominios de Usuarios, Facturación y Reservas dentro del mismo código base para facilitar el mantenimiento y despliegue.

RNF02 - Las operaciones críticas, específicamente la reserva de clases y el cálculo del siguiente en la lista de espera, deben ejecutarse en un tiempo máximo de 2 segundos.

RNF03 - Las contraseñas de los usuarios deben almacenarse de forma encriptada utilizando algoritmos de hashing robustos, los endpoints de la API deben estar protegidos por tokens de sesión.

RNF04 - El diseño debe permitir incorporar nuevos tios de membresias, adicionales o politicas de cobro agregando nuevas clases sin modificar las existentes.

RNF05 - La aplicacion debe estar desarrollada en java y ser completamente ejecutables en entorno local sin requerir un servidor web.