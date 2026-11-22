Los patrones que nuestro sistema de gestión de membresías y reservas de gimnasio va a usar:
# Decorator
Problema: El costo del plan cambia según los beneficios adicionales elegidos

Descripción: Es un patrón de diseño estructural añade nuevas funcionalidades dinámicas a un objeto.

Correspondencia: 
- Component= Plan(interface)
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

# Strategy

Problema: Políticas de cobro y penalización que deben cambiar sin tocar el código existente

Descripción: Es un patrón de diseño de comportamiento que define una familia de algoritmos y los encapsula cada uno en una clase, sirve para evitar el código espagueti, es decir, cadenas de if else.

Correspondencia: 
- Strategy= PoliticaCobro(interface)
- ConcrerteStrategy= CancelacionTardiaPolitica, NoAsistenciaPolitica, PlanVencidoPolitica, TarifaEstudiantePolitica
- Context= GestorPoliticas
- Datos del contexto= ContextoCobro, ResultadoCobro

Alternativa: Se considero usar if/else, pero se descarto usando tipo de política, ya que cada política nueva edita el método central, viola Open/Close y vuelve el método difícil de depurar.

Ventajas: 
- Cada regla es una clase pequeña que se prueba por separado con pruebas unitarias.
- Se evita los condicionales extensos.
- Una política nueva es una clase nueva y no toca GestorPoliticas

Desventajas:
- Hay mas clases que con un if/else simple
- Alguien debe decidir que políticas se aplican y en cual orden, y esa decisión puede volver a ser un condicional.
- Si dos políticas aplican al mismo evento, hay que definir como se combinan los resultados.

Relación con principios SOLID:
- Con la O, una política nueva no modifica el código existente
- Con la S, cada política tiene una sola regla.
- Con la D, GestorPoliticas depende de la abstracción PoliticaCobro
- Con la I, se cumple si la interfaz es mínima, si se llena de métodos se pierde.

# Observer

Problema: Cuando se libera un cupo hay que avisar y asignar al primer cliente en la lista de espera

Descripcion: Es un patron de comportamiento que cuando un objeto principal cambia de estado, notifica automaticamente a todos los objetos dependientes

Correspondencia: 
- Subjects: SujetoCupo(Interface)
- ConcreteSubject: ClaseGrupal
- Observer: ObservadorCupo(Interface)
- ConcreteObserver: AsignadorListaEspera
- ConcreteObserver: NotificadorConsola, NotificadorGUI
- Evento: EventoCupo

Alternativa: Se considero hacer una llamada directa a ClaseGrupal invocando asignador y notificador, pero se descarto ya que ClaseGrupal acopla a cada reacción y tocaría editarla cada vez que se añade un canal de notificación nuevo

Ventajas: 
- ClaseGrupal no sabe quien reacciona ni cuantos son
- Un canal de aviso de notificación nuevo es una nueva clase
- Cada observador se prueba por separado

Desventajas:
- El orden no esta garantizado, hay que resolverlo con un diseño explicito
- Un observador que falla puede afectar a los demas
- La notificacion es sincrona, un observador lento retrasa la cancelación

Relación con principios SOLID: 
- Con la O, se agrega NotificadorCorreo sin modificar ClaseGrupal
- Con la D, ClaseGrupal depende de la interfaz Observador
- Con la S, ClaseGrupal gestiona el cupo
- Con la I, ObservadorCupo tiene un solo método
- Con la L, cualquier observador debe poder sustituir a otro

# Factory Method

Problema: Crear planes base (básico, pro, familiar, estudiante) y usuarios por rol

Descripción: Es un patrón de diseño que delega la creación de objetos a una clase o método "fabrica" en lugar de instanciarlos directamente con un new, lo cual permite decidir en que momento de la ejecución crear el objeto 

Correspondencia: 
- Product: Usuario/Plan
- ConcreteProduct: Administrador, Instructor, Cliente
- Creator: UsuarioFactory, PlanFactory
- Client: AutenticacionService, GimnasioFacade

Alternativa: Se considero usar constructores públicos usando Switch en cada pantalla, pero se descarto ya que el Switch aparece en varios sitios y un plan nuevo obliga a cambiarlos todos 

Ventajas: 
- La lógica del producto esta en un solo lugar
- La consola y la GUI no dependen de clases concretas
- Se pueden validar los datos al crear

Desventajas: 
- Si la fabrica crece, puede acumular responsabilidades
- Con un Switch interno, la misma fabrica viola el Open/Close ya que cada tipo nuevo obliga la edición
- A veces agrega capas extra para cosas que se pueden hacer con un new

Relación con principios SOLID: 
- Con la D, los clientes piden un Plan o un Usuario y no conocen las clases concretas
- Con la O, solo se cumple con el registro
- Con la S, ya que separa como se crea de como se usa un objeto

# Facade

Problema: La consola y la GUI deben usar el mismo núcleo usando una sola entrada

Descripción: Es un patrón de diseño estructural que proporciona una interfaz única para interactuar con un componente compuesto por clases o librerías

Correspondencia: 
- Facade: GimnasioFacade
- Componentes: AutenticacionServivce, ReservaService, FacturacionService, SesionManager
- Clientes: ConsolaApp, VentanaPrincipal

Alternativa: Se considero usar un controlador por pantalla, pero se descarto ya que no resuelve que dos interfaces compartan la misma base de funcionamiento

Ventajas: 
- La consola y la GUI comparten exactamente la misma base de funcionamiento
- La validación del token vive en un solo lugar
- Los módulos pueden cambiar internamente sin romper las interfaces
- Se puede probar el sistema completo sin interfaz

Desventajas:
- Si crece sin control, se vuelve un God Object con decenas de métodos
- Si le entra lógica de negocio, deja de ser fachada y viola responsabilidad única
- No impide que alguien se salte la fachada y llame directo a un servicio 
- Puede ocultar demasiado y dificultar la depuración

Relación con principios SOLID: 
- Con la S, la fachada solo controla, y al lógica vive en los módulos. Si se le agrega lógica, esto se pierde
- Con la D, las interfaces dependen de la fachada y no de los servicios internos
- Con la I, cada UI vive en una fachada pequeña y coherente, no los métodos internos de todos los modulo 