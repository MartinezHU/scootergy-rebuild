# Roadmap MVP

## Fase 0: Preparacion

- Definir stack final.
- Crear estructura de repositorio.
- Configurar entorno local.
- Definir modelo de datos inicial.
- Crear ADRs base.

## Fase 1: Base de aplicacion

- Inicializar frontend.
- Inicializar backend.
- Configurar base de datos.
- Crear autenticacion.
- Crear roles iniciales.

## Fase 2: Flota

- CRUD de scooters.
- Estados de scooter.
- Listado publico de disponibilidad.
- Panel operativo basico.

## Fase 3: Reservas

- Crear reserva.
- Cancelar reserva.
- Consultar historial.
- Validar solapamientos.
- Gestionar estados de reserva.

## Fase 4: Pagos

- Integrar PayPal sandbox.
- Crear orden de pago.
- Capturar pago.
- Confirmar reserva tras pago.
- Registrar errores.

## Fase 5: Calidad y demo

- Tests unitarios de dominio.
- Tests de integracion de API.
- Flujo e2e principal.
- Documentacion de ejecucion local.
- Deploy de demo.

## Criterio de MVP completo

El MVP se considera completo cuando un usuario puede registrarse, iniciar sesion, seleccionar un scooter disponible, crear una reserva, pagar con PayPal sandbox y consultar el resultado desde su historial, mientras un administrador puede revisar scooters, reservas y usuarios.
