# DevOps y Deploy

## Objetivo

Preparar el proyecto para ejecutarse de forma reproducible en desarrollo y desplegarse con una ruta sencilla cuando el MVP este listo.

## Entornos

| Entorno | Uso |
| --- | --- |
| Local | Desarrollo diario. |
| Staging | Validacion previa a produccion. |
| Produccion | Uso real o demo publica. |

## Variables de entorno

Variables esperadas:

- `DATABASE_URL`
- `APP_ENV`
- `APP_URL`
- `API_URL`
- `JWT_SECRET` o secreto equivalente
- `PAYPAL_CLIENT_ID`
- `PAYPAL_CLIENT_SECRET`
- `PAYPAL_ENV`

## Docker

El objetivo es disponer de:

- Contenedor frontend.
- Contenedor backend.
- Contenedor PostgreSQL para desarrollo local.
- Archivo `docker-compose.yml` para levantar el entorno completo.

## CI/CD

Pipeline minimo recomendado:

1. Instalar dependencias.
2. Ejecutar lint.
3. Ejecutar tests.
4. Construir frontend/backend.
5. Publicar artefacto o desplegar si corresponde.

## Observabilidad inicial

- Logs estructurados en backend.
- Registro de errores de pagos.
- Healthcheck de API.
- Estado de conexion a base de datos.

## Backups

Para produccion o demos persistentes:

- Backup periodico de PostgreSQL.
- Restauracion probada al menos manualmente.
- Separacion de secretos fuera del repositorio.
