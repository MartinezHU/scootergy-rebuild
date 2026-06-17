# ADR-002: Stack Principal

## Estado

Propuesta

## Contexto

El MVP necesita una aplicacion web con interfaz de cliente, panel administrativo, API backend, persistencia transaccional e integracion con PayPal.

El stack debe ser productivo, demostrable en portfolio y suficientemente comun para que otras personas puedan entenderlo rapidamente.

## Decision

Pendiente de confirmacion.

La opcion recomendada debe cubrir:

- Frontend web.
- Backend API.
- Base de datos relacional.
- Autenticacion y autorizacion.
- Testing.
- Deploy reproducible.

## Opcion candidata A: TypeScript full stack

- Frontend: React/Next.js.
- Backend: NestJS.
- Base de datos: PostgreSQL.
- ORM: Prisma o TypeORM.
- Testing: Vitest/Jest + Playwright.

Ventajas:

- Lenguaje compartido entre frontend y backend.
- Buen encaje con APIs modernas.
- Ecosistema amplio.

Riesgos:

- Requiere disciplina para no mezclar responsabilidades.
- La gestion de autenticacion debe disenarse con cuidado.

## Opcion candidata B: Angular + Spring Boot

- Frontend: Angular.
- Backend: Spring Boot.
- Base de datos: PostgreSQL.
- Testing: JUnit + Playwright/Cypress.

Ventajas:

- Estructura empresarial fuerte.
- Seguridad y backend robustos.
- Buen valor demostrable para entornos corporativos.

Riesgos:

- Mayor coste inicial.
- Mas configuracion para un MVP pequeno.

## Consecuencias

La decision final afectara la estructura de carpetas, scripts, CI, testing y documentacion de ejecucion local.

## Criterio de seleccion

Elegir el stack que permita entregar antes el flujo completo de reserva y pago manteniendo una arquitectura clara y facil de explicar.
