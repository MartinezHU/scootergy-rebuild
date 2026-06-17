# API Backend

## Estilo

La API se plantea como REST JSON. Todas las respuestas deben ser consistentes, paginables cuando haya listados y con errores claros para validacion y permisos.

## Convenciones

- Prefijo sugerido: `/api/v1`.
- Formato de fechas: ISO 8601.
- Autenticacion mediante token o sesion segura.
- Respuestas de error con `code`, `message` y detalles opcionales.

## Endpoints iniciales

### Auth

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/me`

### Users

- `GET /api/v1/users`
- `GET /api/v1/users/:id`
- `PATCH /api/v1/users/:id`

Uso restringido segun rol.

### Scooters

- `GET /api/v1/scooters`
- `GET /api/v1/scooters/:id`
- `POST /api/v1/scooters`
- `PATCH /api/v1/scooters/:id`
- `DELETE /api/v1/scooters/:id`

Creacion, actualizacion y borrado reservados a roles internos.

### Reservations

- `GET /api/v1/reservations`
- `GET /api/v1/reservations/:id`
- `POST /api/v1/reservations`
- `POST /api/v1/reservations/:id/cancel`
- `POST /api/v1/reservations/:id/complete`

### Payments

- `POST /api/v1/payments/paypal/orders`
- `POST /api/v1/payments/paypal/orders/:orderId/capture`
- `GET /api/v1/payments/:id`

## Errores comunes

| Codigo | Uso |
| --- | --- |
| `AUTH_REQUIRED` | El usuario no esta autenticado. |
| `FORBIDDEN` | El usuario no tiene permisos. |
| `VALIDATION_ERROR` | La peticion no cumple el contrato. |
| `SCOOTER_UNAVAILABLE` | El scooter no puede reservarse. |
| `PAYMENT_FAILED` | El proveedor no ha confirmado el pago. |

## Pendiente

- Definir OpenAPI/Swagger.
- Definir formato exacto de paginacion.
- Definir estrategia para webhooks de PayPal.
