# Auth, Roles y Permisos

## Objetivo

Definir una base de autenticacion y autorizacion que proteja datos personales, operaciones administrativas y cambios de estado sensibles.

## Roles iniciales

| Rol | Descripcion |
| --- | --- |
| `customer` | Usuario que reserva y paga scooters. |
| `operator` | Usuario interno que revisa flota, reservas e incidencias. |
| `admin` | Usuario con control completo sobre configuracion, usuarios y flota. |

## Permisos por area

| Accion | Customer | Operator | Admin |
| --- | --- | --- | --- |
| Ver scooters disponibles | Si | Si | Si |
| Crear reserva propia | Si | No | Si |
| Ver reservas propias | Si | No | Si |
| Ver todas las reservas | No | Si | Si |
| Gestionar scooters | No | Si | Si |
| Gestionar usuarios | No | No | Si |
| Modificar roles | No | No | Si |
| Consultar pagos propios | Si | No | Si |
| Consultar todos los pagos | No | Si | Si |

## Reglas de seguridad

- El backend valida siempre el rol, aunque el frontend oculte acciones.
- Un cliente solo puede acceder a sus propios datos.
- Las operaciones administrativas requieren autenticacion y rol suficiente.
- Las contrasenas se almacenan con hash seguro.
- Los tokens o sesiones deben caducar.

## Flujos principales

### Registro

1. Usuario envia nombre, email y contrasena.
2. Backend valida email unico.
3. Se crea usuario con rol `customer`.
4. Se inicia sesion o se solicita login.

### Login

1. Usuario envia email y contrasena.
2. Backend valida credenciales.
3. Se emite sesion/token.
4. Frontend consulta `/auth/me`.

### Acceso administrativo

1. Usuario autenticado solicita recurso interno.
2. Backend comprueba rol.
3. Si el rol no cumple, devuelve `FORBIDDEN`.
