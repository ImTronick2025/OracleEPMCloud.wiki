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

## Integración: Precios Indirectos de Fabricación

### Consulta Completa

Para obtener todos los registros de la tabla `costo_indirecto_fabricacion`:

```sql
SET search_path TO epm;
SELECT * FROM costo_indirecto_fabricacion;
```

#### Resultado Ejemplo de la Consulta

| id_costo_indirecto_fabricacion | prc_fijo | nom_territorio_venta | num_anio | num_mes | cod_centro | cod_sku           | des_elemento_costo    | tip_moneda | mnt_tonelada | fec_proceso                    |
|--------------------------------|----------|----------------------|----------|---------|------------|-------------------|-----------------------|------------|-------------|--------------------------------|
| CIF-SAPS4-DE-2025-1-000000000000008602-841.3137403919714-PE-Depreciacion Industrial | 0.950000000 | PE                   | 2025     | 1       | 1012       | 000000000000008602 | Depreciacion Industrial | PEN        | 841.313700   | 2025-02-11T10:41:44.988698Z   |
| CIF-SAPS4-DE-2025-1-000000000000008602-280.96530880314907-PE-Energía / Gas | 0.950000000 | PE                   | 2025     | 1       | 1012       | 000000000000008602 | Energía / Gas            | PEN        | 280.965300   | 2025-02-11T10:41:44.988698Z   |

### Consulta para la integración

Para obtener los datos solicitados por APPLY para la integración de precios indirectos de fabricación:

```sql
SET search_path TO epm;

-- Según especificación de data solicitada por apply

SELECT 
  num_anio AS anio,         -- año
  num_mes AS mes,
  cod_centro AS Planta,     -- Planta (Centro)
  cod_sku AS sku,
  des_elemento_costo AS "Elemento de Costos",
  tip_moneda AS Moneda,
  mnt_tonelada AS Precio    -- Precio x Tonelada
FROM costo_indirecto_fabricacion;
```

#### Resultado Ejemplo de la Consulta

| anio | mes | planta | sku               | Elemento de Costos       | moneda | precio     |
|------|-----|--------|-------------------|--------------------------|--------|------------|
| 2025 | 1   | 1012   | 000000000000008602 | Depreciacion Industrial  | PEN    | 841.313700 |
| 2025 | 1   | 1012   | 000000000000008602 | Energía / Gas            | PEN    | 280.965300 |
| 2025 | 1   | 1012   | 000000000000008602 | Mano de Obra             | PEN    | 619.017000 |
| 2025 | 1   | 1012   | 000000000000008602 | Gastos Indirectos        | PEN    | 841.313700 |
| 2025 | 1   | 1012   | 000000000000008606 | Energía / Gas            | PEN    | 154.273600 |
| 2025 | 1   | 1012   | 000000000000008606 | Gastos Indirectos        | PEN    | 612.321400 |
| 2025 | 1   | 1012   | 000000000000008606 | Mano de Obra             | PEN    | 441.313200 |
| 2025 | 1   | 1012   | 000000000000008606 | Depreciacion Industrial  | PEN    | 612.321400 |
| 2025 | 1   | 1012   | 000000000000008615 | Depreciacion Industrial  | PEN    | 442.921000 |
| 2025 | 1   | 1012   | 000000000000008615 | Energía / Gas            | PEN    | 169.472200 |