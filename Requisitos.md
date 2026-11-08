Requisitos Funcionales 

RF01 - El sistema debe permitir el registro e inicio de sesión de usuarios, diferenciando estrictamente entre roles de Administrador, Instructor y Cliente.

RF02 - El sistema debe permitir al Administrador crear y editar tipos de planes base y beneficios adicionales , estableciendo el costo y los permisos asociados.

RF03 - El sistema debe permitir asignar un plan activo a un Cliente y calcular el costo total dinámicamente sumando los beneficios adicionales seleccionados.

RF04 - El Administrador debe poder programar clases grupales especificando: nombre, instructor, fecha, hora de inicio/fin y aforo máximo.

RF05 - El sistema debe permitir a un Cliente con membresía válida reservar un cupo en una clase hasta llenar el aforo máximo.

RF06 - Si el aforo de una clase está lleno el sistema debe permitir al Cliente unirse a una lista de espera, registrando un orden estricto de llegada.

RF07 - Cuando un cliente cancele su reserva, el sistema debe asignar automáticamente el cupo al primer usuario de la lista de espera y registrar una alerta/notificación de la asignación.

RF08 - El sistema debe registrar automáticamente una infracción al cliente si cancela la reserva con menos de X horas de anticipación (configurable por el admin) o si no registra asistencia.

RF09 - El sistema debe bloquear automáticamente la capacidad de reserva de uncliente si acumula un límite predefinido de infracciones activas.