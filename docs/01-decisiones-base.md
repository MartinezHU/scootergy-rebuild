# Decisiones base del proyecto Scootergy

## Objetivo

Reconstruir Scootergy desde cero manteniendo la idea original del proyecto anterior, pero con mejor diseño, arquitectura, seguridad, mantenibilidad y experiencia de usuario.

Este repositorio no busca ser una copia directa de los repos originales. La intención es crear una versión nueva, más limpia y defendible como proyecto de portfolio, reutilizando únicamente las ideas, aprendizajes y decisiones que sigan teniendo sentido.

## Contexto de reconstrucción

Scootergy viene de una versión previa distribuida en repositorios existentes. Esa base sirve como referencia funcional y como punto de aprendizaje, pero esta reconstrucción se plantea como una oportunidad para:

- Reordenar la arquitectura.
- Reducir deuda técnica.
- Mejorar la separación entre frontend, backend, datos, pagos y documentación.
- Actualizar dependencias y prácticas de desarrollo.
- Documentar decisiones que antes podían estar implícitas.
- Preparar una demo más clara para revisión técnica.

## Criterios para reutilizar trabajo previo

Se puede reutilizar una idea, flujo o pieza técnica del proyecto anterior si cumple al menos una de estas condiciones:

- Representa una regla de negocio válida.
- Acelera el MVP sin arrastrar deuda innecesaria.
- Encaja con la nueva arquitectura.
- Es fácil de probar y mantener.
- Ayuda a explicar mejor la evolución del proyecto.

Se debe rehacer o descartar cuando:

- Acopla demasiado frontend y backend.
- Dificulta la seguridad o los permisos.
- Depende de configuraciones frágiles.
- No está alineado con el stack elegido.
- Añade complejidad antes de tener el MVP estable.

## Principios

- Mantener tecnologías familiares cuando sigan siendo válidas.
- Modernizar sin sobreingeniería.
- Priorizar claridad sobre complejidad.
- Elegir la solución más simple que resuelva bien el problema.
- Separar responsabilidades.
- Documentar decisiones importantes.
- Construir primero un MVP sólido.
- Evitar features avanzadas hasta tener una base estable.
- Favorecer decisiones explicables en entrevista o revisión de portfolio.
- Mantener el código y la arquitectura fácilmente auditables.

## Criterio de toma de decisiones

Las decisiones técnicas de implementación se delegan en el desarrollo del proyecto. La prioridad no es elegir siempre la tecnología más avanzada, sino construir una base clara, mantenible y fácil de revisar.

Cuando existan varias opciones válidas, se elegirá por este orden:

1. La opción más simple de entender y auditar.
2. La opción más coherente con el stack ya elegido.
3. La opción con menor acoplamiento y menor deuda futura.
4. La opción que permita avanzar el MVP sin bloquear documentación, pruebas o despliegue.

Si una decisión técnica tiene impacto estructural, deberá quedar documentada en `docs/` o en un ADR.

## Stack base candidato

- Frontend: Angular moderno
- Backend: Django + Django REST Framework
- Base de datos: PostgreSQL
- Contenedores: Docker / Docker Compose
- Autenticación: JWT
- Pagos: PayPal
- Deploy: por decidir

## Decisión: repositorio

### Opción A: Monorepo

Un único repositorio con frontend, backend, docs, Docker y configuración común.

Ventajas:

- Más fácil de gestionar para un proyecto personal.
- Documentación centralizada.
- Issues y roadmap en un único sitio.
- Docker Compose más cómodo.
- Mejor para trabajar con agentes IA.

Desventajas:

- Menos separación entre frontend y backend.
- Puede crecer demasiado si el proyecto escala mucho.

### Opción B: Repos separados

Un repo para frontend y otro para backend.

Ventajas:

- Separación clara.
- Más parecido a algunos entornos profesionales.
- Deploy independiente más limpio.

Desventajas:

- Más gestión.
- Más difícil mantener documentación sincronizada.
- Más fricción para desarrollo local.
- Más trabajo para CI/CD.

## Decisión tomada

Usar monorepo.

Motivo: Scootergy es un proyecto personal/portfolio en fase de reconstrucción. Un monorepo reduce fricción, facilita Docker, documentación, planificación y trabajo asistido por IA.

Estructura candidata:

```text
scootergy/
  apps/
    frontend/
    backend/
  docs/
  docker/
  scripts/
  .github/
  docker-compose.yml
  README.md
```

Esta decisión queda desarrollada en `docs/adr/ADR-001-estructura-repositorio.md`.

## Decisiones iniciales aceptadas

| Área | Decisión | Motivo |
| --- | --- | --- |
| Tipo de proyecto | Reconstrucción desde cero | Permite conservar aprendizajes sin arrastrar estructura antigua. |
| Decisiones técnicas | Delegadas al desarrollo | Se prioriza avanzar con criterio técnico consistente y documentado. |
| Enfoque de implementación | Simple y auditable | Facilita revisar, explicar y mantener el proyecto. |
| Repositorio | Monorepo | Reduce fricción y centraliza documentación, Docker y roadmap. |
| Frontend candidato | Angular moderno | Encaja con una estructura robusta y conocida para aplicaciones web. |
| Backend candidato | Django + Django REST Framework | Buen encaje para API, autenticación, panel administrativo y rapidez de desarrollo. |
| Base de datos | PostgreSQL | Persistencia relacional sólida para usuarios, reservas, pagos y flota. |
| Autenticación | JWT | Apropiado para separar frontend y backend mediante API. |
| Pagos | PayPal | Mantiene continuidad con la idea del proyecto y permite sandbox para MVP. |

## Decisiones pendientes

- Confirmar versión y tooling exacto de Angular.
- Confirmar si Django usará apps separadas por dominio desde el inicio.
- Elegir librería concreta para JWT.
- Definir si se usará el admin de Django como apoyo interno o si todo irá por UI propia.
- Definir proveedor de deploy.
- Definir estrategia de CI/CD.
- Definir estructura final de carpetas dentro de `apps/frontend` y `apps/backend`.

## Flujo de trabajo con Git

El proyecto se trabajará por ramas cortas y enfocadas. Cada rama debe representar una feature, corrección o tarea concreta, evitando mezclar cambios sin relación.

### Rama principal

- `main`: rama estable del proyecto.

La rama `main` debe contener únicamente cambios revisados, coherentes y funcionales. No se usará como rama de trabajo diario.

### Nombres de ramas

Formato general:

```text
tipo/descripcion-corta
```

Tipos permitidos:

- `feature`: nueva funcionalidad.
- `fix`: corrección de error.
- `docs`: documentación.
- `refactor`: mejora interna sin cambio funcional esperado.
- `test`: cambios centrados en pruebas.
- `chore`: configuración, mantenimiento o tareas auxiliares.

Ejemplos:

```text
feature/auth-login
feature/scooter-reservations
fix/paypal-capture-error
docs/update-roadmap
refactor/reservation-service
test/backend-auth
chore/docker-compose
```

### Reglas de ramas

- Crear una rama por tarea o bloque funcional.
- Mantener ramas pequeñas y fáciles de revisar.
- Evitar ramas largas con demasiados cambios acumulados.
- No mezclar documentación, frontend, backend e infraestructura en la misma rama salvo que formen parte del mismo vertical slice.
- Borrar ramas ya integradas cuando no sean necesarias.

### Commits

Los commits deben ser pequeños, descriptivos y auditables.

Formato recomendado:

```text
tipo: resumen breve del cambio
```

Ejemplos:

```text
docs: define base project decisions
feature: add reservation model
fix: validate unavailable scooters
test: cover reservation status transitions
chore: add docker compose skeleton
```

Reglas:

- Cada commit debe explicar una intención clara.
- Evitar commits genéricos como `changes`, `update` o `fix stuff`.
- No incluir archivos generados, secretos ni dependencias instaladas si no corresponde.
- Si una decisión cambia arquitectura o flujo de trabajo, actualizar documentación en el mismo bloque de trabajo.

### Integración de cambios

El flujo recomendado es:

1. Crear rama desde `main`.
2. Implementar cambios pequeños.
3. Verificar localmente lo que aplique.
4. Actualizar documentación si cambia el comportamiento o la arquitectura.
5. Integrar en `main` cuando el cambio esté completo.

Cuando haya pull requests, deben tener una descripción breve con:

- Qué cambia.
- Por qué cambia.
- Cómo se ha verificado.

## Reglas de trabajo para esta reconstrucción

- Primero documentar la decisión, luego implementarla.
- Preferir implementaciones directas antes que abstracciones prematuras.
- Crear vertical slices pequeños: modelo, API, UI y test cuando aplique.
- Evitar migrar código antiguo sin revisarlo.
- Mantener el README como entrada principal del proyecto.
- Mantener `docs/` como fuente de contexto para arquitectura, roadmap y decisiones.
- Registrar cambios estructurales importantes como ADR.
- Dejar cada módulo lo bastante claro como para que pueda auditarse sin conocer detalles internos ocultos.
