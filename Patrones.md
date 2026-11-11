Los patrones que nuestro sistema de gestión de membresías y reservas de gimnasio va a usar:
# Decorator
Problema: El costo del plan cambia según los beneficios adicionales elegidos

Descripción: Es un patrón de diseño estructural añade nuevas funcionalidades dinámicas a un objeto.

Correspondencia: 
- Component= Plan(interfaz)
- ConcreteComponent = PlanBasico, PlanPro, PlanFamiliar, PlanEstudiante 
- Decorator= BeneficioDecorator(clase abstracta)
- ConcreteDecorator= SpaDecorator, EntrenadorPersonalDecorator, InvitadoDecorator, SaunaDecorator
- Client= PlanFactory/GimnasioFacade.asignarplan()

Alternativa: Se considero una lista de beneficios dentro del plan, se descarto debido a que el patrón de diseño decorator modifica el comportamiento que no solo calcula el total, sino da permisos y cambiar la descripción del plan o beneficio.

Ventajas: 
- Cualquier tipo de combinación de beneficios se logra armar en tiempo de ejecución, sin una clase por combinación .
- Un beneficio nuevo es una clase nueva y no toca las existentes.
- Cada beneficio encapsula su propio costo y descripción.

Desventajas: 
- Muchas clases pequeñas 
- Depurar es mas incomodo por que hay que recorrer la cadena de delegaciones.
- El orden de las capas pueden importar si algún decorador modifica un resultado.

Relación con principios SOLID: 
- Con la O, es el principio central. Se extiende con clases nuevas sin modificar plan ni otros decoradores
- Con la S, cada decorador tiene una sola razón de cambio que de su beneficio.
- Con la L, BeneficioDecorator debe poder usarse donde se espera un plan.
- Con la D, el cliente depende de la interfaz plan no de clases concretas.