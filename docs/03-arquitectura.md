# Arquitectura

## Vista general

Scootergy se organiza como una aplicacion web con separacion entre cliente, API backend, base de datos y proveedor de pagos.

```text
Usuario
  |
  v
Frontend web
  |
  v
API backend
  |---- PostgreSQL
  |---- PayPal
```

## Componentes

### Frontend web

Responsable de la experiencia de usuario:

- Registro e inicio de sesion.
- Exploracion de scooters disponibles.
- Reserva y pago.
- Historial de reservas.
- Panel administrativo u operativo.

### API backend

Responsable de reglas de negocio y seguridad:

- Autenticacion y autorizacion.
- Gestion de usuarios y roles.
- Gestion de scooters.
- Reservas y disponibilidad.
- Creacion y confirmacion de pagos.
- Exposicion de endpoints REST.

### Base de datos

Persistencia transaccional de:

- Usuarios.
- Roles.
- Scooters.
- Reservas.
- Pagos.
- Incidencias o estados operativos.

### PayPal

Proveedor externo para:

- Crear ordenes de pago.
- Capturar pagos.
- Consultar estado de transacciones.
- Recibir webhooks si se incorporan en una fase posterior.

## Modulos de dominio

- Identidad y acceso.
- Flota.
- Reservas.
- Pagos.
- Administracion.
- Notificaciones, si se incorporan mas adelante.

## Principios arquitectonicos

- La API backend es la fuente de verdad del dominio.
- El frontend no decide precios, permisos ni disponibilidad final.
- Los pagos se registran internamente aunque dependan de PayPal.
- Las integraciones externas deben quedar encapsuladas en servicios propios.
