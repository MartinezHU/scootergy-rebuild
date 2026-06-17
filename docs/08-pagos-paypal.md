# Pagos con PayPal

## Objetivo

Integrar PayPal como proveedor de pagos para confirmar reservas de scooters dentro del MVP.

## Flujo propuesto

1. El usuario crea una reserva en estado `pending_payment`.
2. El backend calcula importe y moneda.
3. El backend crea una orden en PayPal.
4. El frontend redirige o muestra el checkout de PayPal.
5. El usuario aprueba el pago.
6. El backend captura la orden.
7. Si la captura es correcta, la reserva pasa a `confirmed`.
8. Se registra el pago asociado a la reserva.

## Responsabilidades

### Frontend

- Mostrar resumen de reserva.
- Lanzar flujo PayPal.
- Enviar al backend el identificador de orden aprobado.
- Mostrar resultado final.

### Backend

- Crear ordenes PayPal.
- Capturar ordenes.
- Verificar importes.
- Persistir pagos.
- Cambiar estado de reserva de forma transaccional.

## Datos a guardar

- Proveedor: `paypal`.
- ID de orden PayPal.
- ID de captura PayPal.
- Estado del pago.
- Importe.
- Moneda.
- Fecha de creacion.
- Fecha de confirmacion.

## Riesgos y controles

- El frontend no debe decidir el precio final.
- Una captura duplicada no debe confirmar dos veces la reserva.
- La reserva debe expirar si el pago no se completa.
- Los errores de PayPal deben quedar registrados para soporte.

## Pendiente

- Definir si se usaran webhooks en el MVP.
- Definir estrategia de reintento ante errores temporales.
- Definir manejo de reembolsos.
