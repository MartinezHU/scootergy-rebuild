# Testing y Calidad

## Objetivo

Garantizar que los flujos principales de Scootergy funcionan de forma confiable y que los cambios no rompen reservas, pagos ni permisos.

## Niveles de testing

### Unitario

Validar funciones y servicios aislados:

- Calculo de precios.
- Reglas de disponibilidad.
- Transiciones de estado de reservas.
- Validacion de permisos.

### Integracion

Validar colaboracion entre API, base de datos y servicios:

- Creacion de usuario.
- Login.
- Creacion de reserva.
- Confirmacion de pago.
- Actualizacion de scooter.

### End to end

Validar flujos completos:

- Registro, login, reserva y pago simulado.
- Usuario sin permisos intenta acceder a panel admin.
- Operador actualiza estado de scooter.

## Casos criticos

- No permitir doble reserva del mismo scooter.
- No confirmar reserva si falla el pago.
- No exponer reservas de otros usuarios a un cliente.
- No permitir cambios administrativos a usuarios sin rol.
- Manejar expiracion o cancelacion de reservas pendientes.

## Calidad de codigo

- Lint y formato automatico.
- Tipado estricto si el stack lo permite.
- Tests en CI.
- Revisiones de PR.
- ADRs para decisiones estructurales.

## Datos de prueba

Datos semilla recomendados:

- Un administrador.
- Un operador.
- Un cliente.
- Varios scooters con estados distintos.
- Reservas en estados principales.
