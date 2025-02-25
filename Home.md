# Documentación de Queries para Oracle EPM

Este documento proporciona las consultas SQL necesarias para extraer datos de las bases de datos en entornos de desarrollo (dev) y calidad (qa) en Google Cloud SQL con PostgreSQL. Estamos utilizando el esquema `epm`.

## Bases de Datos

| Nombre                    | ID                        |
|---------------------------|---------------------------|
| acpe-dev-uc-oracle-epm    | acpe-dev-uc-oracle-epm    |
| acpe-qa-uc-oracle-epm     | acpe-qa-uc-oracle-epm     |

## Esquema

Antes de ejecutar cualquier consulta, asegúrese de establecer el esquema a `epm`:

```sql
SET search_path TO epm;
```
