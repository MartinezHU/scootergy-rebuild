# ADR-001: Estructura de Repositorio

## Estado

Propuesta

## Contexto

Scootergy necesita coordinar frontend, backend, documentacion, despliegue y pruebas durante el MVP. En una fase inicial, dividir el trabajo en multiples repositorios aumentaria la friccion de coordinacion y documentacion.

## Decision

Usar un monorepo para el MVP.

Estructura prevista:

```text
docs/
frontend/
backend/
infra/
tests/
```

La documentacion de producto, arquitectura y decisiones vive en `docs/`. Las decisiones arquitectonicas relevantes se registran en `docs/adr/`.

## Consecuencias positivas

- Facilita revisar el proyecto completo desde un unico punto.
- Simplifica la documentacion para portfolio.
- Permite coordinar cambios entre frontend, backend y API.
- Reduce coste de configuracion inicial.

## Consecuencias negativas

- Puede crecer demasiado si no se mantienen limites claros.
- Requiere convenciones para scripts, dependencias y CI.
- Si el producto escala, podria ser necesario separar servicios o paquetes.

## Alternativas consideradas

- Repositorios separados para frontend y backend.
- Monorepo con paquetes compartidos desde el primer dia.

## Criterio de revision

Revisar esta decision si aparecen equipos separados, ciclos de despliegue independientes o necesidades claras de versionado por componente.
