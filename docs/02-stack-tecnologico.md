# Stack Tecnologico

## Objetivo

Definir una base tecnica consistente para desarrollar Scootergy como aplicacion web con backend API, frontend moderno, persistencia relacional e integracion de pagos.

## Stack propuesto

| Capa | Tecnologia | Uso |
| --- | --- | --- |
| Frontend | React, Next.js o Angular | Interfaz web para clientes y administracion. |
| Backend | Node.js/NestJS, Spring Boot o Django REST | API, dominio, autenticacion, reservas y pagos. |
| Base de datos | PostgreSQL | Persistencia transaccional de usuarios, scooters, reservas y pagos. |
| Pagos | PayPal Checkout API | Captura y confirmacion de pagos. |
| Testing | Unit + integration + e2e | Validacion de dominio, API y flujos principales. |
| Deploy | Docker + plataforma cloud | Entornos reproducibles. |

## Criterios de seleccion

- Buen soporte para APIs REST.
- Ecosistema maduro de autenticacion y testing.
- Facilidad para desplegar con Docker.
- Stack reconocible y defendible en portfolio.
- Documentacion y comunidad amplias.

## Alternativas

### Frontend

- React/Next.js: buena opcion si se busca SSR, rutas integradas y ecosistema amplio.
- Angular: buena opcion si se prioriza estructura empresarial y opinionated framework.

### Backend

- NestJS: encaja bien con TypeScript full stack.
- Spring Boot: robusto para arquitectura empresarial y seguridad.
- Django REST: productivo para MVP con admin y ORM maduro.

## Pendiente de cerrar

La eleccion final debe quedar registrada en `docs/adr/ADR-002-stack-principal.md` cuando se confirme el stack definitivo.
