# Frontend UI/UX

## Objetivo

Crear una interfaz clara para reservar scooters y una experiencia administrativa eficiente para revisar el estado de la operacion.

## Principios de experiencia

- Priorizar acciones frecuentes: buscar scooter, reservar, pagar y consultar historial.
- Reducir friccion en el flujo de pago.
- Mostrar estados de disponibilidad de forma explicita.
- Evitar que el usuario avance si la reserva ya no es valida.
- Separar claramente vistas de cliente y administracion.

## Vistas del MVP

### Publicas

- Inicio o listado de scooters.
- Registro.
- Inicio de sesion.

### Cliente

- Dashboard de usuario.
- Detalle de scooter.
- Confirmacion de reserva.
- Pago.
- Historial de reservas.
- Perfil.

### Operacion y administracion

- Resumen de reservas.
- Gestion de scooters.
- Detalle de reserva.
- Gestion de usuarios.
- Configuracion basica de tarifas.

## Estados UI importantes

- Cargando.
- Lista vacia.
- Error de red.
- Error de permisos.
- Scooter no disponible.
- Pago pendiente.
- Pago confirmado.
- Reserva cancelada.

## Accesibilidad

- Contraste suficiente.
- Navegacion por teclado.
- Etiquetas claras en formularios.
- Mensajes de error asociados a campos.
- Botones con estados deshabilitados y texto comprensible.

## Componentes sugeridos

- Layout principal.
- Navbar.
- Tabla de administracion.
- Tarjeta de scooter.
- Formulario de login/registro.
- Selector de fechas o duracion.
- Resumen de reserva.
- Estado de pago.
- Dialogo de confirmacion.
