# Vision de Producto

## Resumen

Scootergy es una plataforma para gestionar servicios de movilidad electrica compartida, enfocada en reservas, disponibilidad de vehiculos, pagos y operacion basica del negocio.

El objetivo del MVP es validar un flujo completo: una persona usuaria encuentra un scooter disponible, inicia una reserva, paga el servicio y puede consultar su historial.

## Problema

Los servicios de movilidad electrica necesitan coordinar inventario, usuarios, pagos y estado operativo de cada vehiculo. Sin una plataforma centralizada, la gestion se vuelve manual, poco trazable y dificil de escalar.

## Usuarios principales

- Cliente: busca, reserva y paga el uso de un scooter.
- Operador: revisa vehiculos, reservas, incidencias y disponibilidad.
- Administrador: gestiona usuarios, roles, tarifas y configuracion general.

## Propuesta de valor

- Reserva digital de scooters disponibles.
- Control centralizado del estado de la flota.
- Pagos integrados mediante PayPal.
- Panel operativo para seguimiento de reservas e incidencias.
- Base tecnica preparada para crecer por modulos.

## Alcance del MVP

- Registro, inicio de sesion y perfil de usuario.
- Catalogo/listado de scooters disponibles.
- Creacion y cancelacion de reservas.
- Integracion de pago con PayPal.
- Historial de reservas y pagos.
- Panel administrativo basico.

## Fuera de alcance inicial

- Desbloqueo fisico del vehiculo por IoT.
- Geolocalizacion en tiempo real.
- Tarifas dinamicas avanzadas.
- App movil nativa.
- Analitica predictiva de demanda.

## Indicadores de exito

- Una reserva puede completarse de extremo a extremo.
- El pago queda asociado a la reserva.
- El sistema distingue permisos entre cliente, operador y administrador.
- El panel permite revisar reservas y estado de scooters sin acceso directo a base de datos.
