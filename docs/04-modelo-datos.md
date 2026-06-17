# Modelo de Datos

## Entidades principales

### User

Representa a una persona registrada.

- `id`
- `name`
- `email`
- `password_hash`
- `role`
- `created_at`
- `updated_at`

### Role

Define capacidades de acceso.

- `id`
- `name`
- `description`

Roles iniciales:

- `customer`
- `operator`
- `admin`

### Scooter

Representa un vehiculo disponible en la flota.

- `id`
- `code`
- `model`
- `status`
- `battery_level`
- `location_label`
- `created_at`
- `updated_at`

Estados iniciales:

- `available`
- `reserved`
- `in_use`
- `maintenance`
- `disabled`

### Reservation

Representa una reserva realizada por un usuario.

- `id`
- `user_id`
- `scooter_id`
- `status`
- `starts_at`
- `ends_at`
- `total_amount`
- `currency`
- `created_at`
- `updated_at`

Estados iniciales:

- `pending_payment`
- `confirmed`
- `cancelled`
- `completed`
- `expired`

### Payment

Representa un pago asociado a una reserva.

- `id`
- `reservation_id`
- `provider`
- `provider_order_id`
- `provider_capture_id`
- `status`
- `amount`
- `currency`
- `created_at`
- `updated_at`

Estados iniciales:

- `created`
- `approved`
- `captured`
- `failed`
- `refunded`

## Relaciones

- Un usuario puede tener muchas reservas.
- Un scooter puede tener muchas reservas a lo largo del tiempo.
- Una reserva pertenece a un usuario y a un scooter.
- Una reserva puede tener uno o varios intentos de pago.

## Restricciones importantes

- No debe existir mas de una reserva confirmada para el mismo scooter en el mismo intervalo.
- Una reserva solo puede confirmarse si el pago esta capturado o si existe una regla explicita que lo permita.
- Los cambios de estado deben ser auditables en fases posteriores.
