# Documentación de Queries para Oracle EPM

Este documento proporciona las consultas SQL necesarias para extraer datos de las bases de datos en entornos de desarrollo (dev) y calidad (qa) en Google Cloud SQL con PostgreSQL, Para las Siguientes Interfaces
- Jerarquia de Gestion
- Precios Indirectos de Fabricación
- Depreciación Industrial
- Gastos Financieros
- Plan de Producción
- Precio de Recurso
- Transferencias

Se debe utilizar el esquema `epm`.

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

## Integración: Jerarquia de Gestion

### Consulta Completa

Para obtener todos los registros de la tabla `jerarquia_gestion`:

```sql
SELECT * FROM jerarquia_gestion;
```

#### Resultado Ejemplo de la Consulta

| nom_vicepresidencia_gestion | des_direccion_gestion | cod_ceco_s4 | cod_cuenta_operativa_s4 | fec_proceso |
|-----------------------------|-----------------------|-------------|-------------------------|-------------|
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0627101010              |             |

### Consulta para la integración

Para obtener los datos solicitados por APPLY para la integración Jerarquia de Gestion:

```sql
SET search_path TO epm;
SELECT 
    nom_vicepresidencia_gestion,
    des_direccion_gestion,
    cod_ceco_s4,
    cod_cuenta_operativa_s4
FROM jerarquia_gestion;
```

#### Resultado Ejemplo de la Consulta

| nom_vicepresidencia_gestion | des_direccion_gestion | cod_ceco_s4 | cod_cuenta_operativa_s4 |
|-----------------------------|-----------------------|-------------|-------------------------|
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0627101010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0631400040              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0621501010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0631120010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0659300040              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0625001010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0629101010              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0659300100              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0631120020              |
| GERENCIA GENERAL            | GERENCIA GENERAL      | PE11100001  | 0627301010              |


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
  num_anio AS "Año",         -- año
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


## Integración: Depreciación Industrial

### Consulta Completa

Para obtener todos los registros de la tabla `depreciacion_industrial`:

```sql
SET search_path TO epm;
SELECT * FROM depreciacion_industrial;
```

#### Resultado Ejemplo de la Consulta

| cod_sociedad | cod_area_valoracion | cod_cuenta_operativa | cod_centro_costo | nom_area_funcional | cod_moneda | num_anio | num_mes | mnt_depreciacion | fec_proceso                    |
|--------------|----------------------|----------------------|------------------|--------------------|------------|----------|---------|------------------|--------------------------------|
| PE11         | 01                   | 681110010            | PE11402024       | AF42               | PEN        | 2025     | 9       | 0.000000000      | 2025-02-11T10:00:26.212464Z   |
| PE11         | 01                   | 681110010            | PE11402024       | AF42               | PEN        | 2025     | 4       | 0.000000000      | 2025-02-11T10:00:26.212464Z   |
| PE11         | 01                   | 681110010            | PE11402024       | AF42               | PEN        | 2025     | 6       | 0.000000000      | 2025-02-11T10:00:26.212464Z   |

### Consulta para la integración

Para obtener los datos solicitados por APPLY para la integración de depreciación industrial:

```sql
SET search_path TO epm;

-- Según especificación de data solicitada por apply

SELECT 
  num_anio AS "Año",                -- año
  num_mes AS mes,
  cod_cuenta_operativa AS "Cuenta Operativa",
  cod_centro_costo AS "Centro de costos",
  cod_moneda AS "Moneda",
  mnt_depreciacion AS "Monto de Depreciacion"
FROM depreciacion_industrial;
```

#### Resultado Ejemplo de la Consulta

| anio | mes | Cuenta Operativa | Centro de costos | Moneda | Monto de Depreciacion |
|------|-----|------------------|------------------|--------|-----------------------|
| 2025 | 12  | 683121010        | PE11400055       | PEN    | 92110.670000000       |
| 2026 | 3   | 683121010        | PE11400055       | PEN    | 92110.670000000       |
| 2025 | 7   | 683121010        | PE11400055       | PEN    | 92110.670000000       |
| 2025 | 3   | 683121010        | PE11400055       | PEN    | 92110.670000000       |
| 2026 | 5   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 5   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 6   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2026 | 2   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 10  | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 11  | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2026 | 4   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 8   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 4   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 2   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 9   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2026 | 6   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2026 | 1   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2025 | 1   | 683121010        | PE11400055       | PEN    | 92110.660000000       |
| 2026 | 5   | 682211010        | PE21420600       | PEN    | 17810.590000000       |
| 2025 | 5   | 682211010        | PE21420600       | PEN    | 17810.590000000       |



## Integración: Gastos Financieros

### Consulta Completa

Para obtener todos los registros de la tabla `gasto_financiero`:

```sql
SET search_path TO epm;
SELECT * FROM gasto_financiero;
```

#### Resultado Ejemplo de la Consulta

| id_gasto_financiero               | cod_sociedad | des_instrumento_financiero | num_tipo | mnt_capital  | prc_tasa_interes | fec_inicio             | fec_vencimiento         | cod_moneda | tip_calculo_interes | fec_periodo            | mnt_gasto         | fec_proceso                    |
|-----------------------------------|--------------|----------------------------|----------|--------------|------------------|------------------------|-------------------------|------------|---------------------|------------------------|-------------------|--------------------------------|
| GFI-DE-SAPS4-PE11-2               | PE11         | Aymara Emisión             | 2        | 200000.000000 | 0.071100000      | 2024-08-28T00:00:00Z   | 2029-08-28T00:00:00Z    | USD        | Actual/360          | 2025-01-01T00:00:00Z   | -4628.610000000  | 2025-01-23T14:15:05.020709Z   |
| GFI-DE-SAPS4-PE11-2               | PE11         | Aymara Emisión             | 2        | 200000.000000 | 0.071100000      | 2024-08-28T00:00:00Z   | 2029-08-28T00:00:00Z    | USD        | Actual/360          | 2026-03-01T00:00:00Z   | -4628.610000000  | 2025-01-23T14:15:05.020709Z   |

### Consulta para la integración

Para obtener los datos solicitados por APPLY para la integración de gastos financieros:

```sql
SET search_path TO epm;

-- Consulta de verificación
SELECT * FROM gasto_financiero LIMIT 1;

-- Según especificación de data solicitada por apply

-- Valores Aceptados para Tipo de Gasto Financiero
-- (1) Deuda Histórica
-- (2) Deuda Nueva
-- (3) Otros Conceptos
-- (4) Ingresos Financieros
-- (5) IFD (Instrumentos Financieros Derivados)
-- (6) DIF Tipo de Cambio

SELECT 
  EXTRACT(YEAR FROM fec_periodo) AS "Año",
  EXTRACT(MONTH FROM fec_periodo) AS mes,
  cod_sociedad AS "Sociedad",
  num_tipo AS "Tipo de Gasto Financiero", 
  des_instrumento_financiero AS "Instrumento",
  cod_moneda AS "Moneda",
  mnt_gasto AS "Importe"
FROM gasto_financiero;
```

#### Resultado Ejemplo de la Consulta

| Año  | mes | Sociedad | Tipo de Gasto Financiero | Instrumento                | Moneda | Importe          |
|------|-----|----------|--------------------------|----------------------------|--------|------------------|
| 2025 | 2   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -2836.799200000  |
| 2025 | 12  | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2026 | 4   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2026 | 2   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2026 | 1   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2026 | 5   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2026 | 3   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2026 | 6   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3078.559500000  |
| 2025 | 3   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -3140.742000000  |
| 2025 | 9   | BO13     | 2                        | [Aliconsumo] - Deuda Bancaria | USD    | -2980.881200000  |

# Integración: Plan de Producción

Este documento proporciona las consultas SQL necesarias para extraer datos del plan de producción en la base de datos `epm` en Google Cloud SQL con PostgreSQL.

## Esquema

Antes de ejecutar cualquier consulta, asegúrese de establecer el esquema a `epm`:

```sql
SET search_path TO epm;
```

## Consulta Completa

Para obtener todos los registros de la tabla `plan_produccion`:

```sql
SELECT * FROM plan_produccion;
```

#### Resultado Ejemplo de la Consulta

| id_plan_produccion                                                                                                 | cod_sociedad | cod_centro | nom_planta | des_categoria | des_familia       | nom_pais | cod_negocio | cod_material      | des_material                            | num_anio | num_mes | cnt_produccion | des_origen                     | fec_proceso                    |
|--------------------------------------------------------------------------------------------------------------------|--------------|------------|------------|---------------|-------------------|----------|-------------|-------------------|-----------------------------------------|----------|---------|----------------|-------------------------------|--------------------------------|
| PPR-DE-SAPS4-1011-Pastas-Don Vittorio Clasico-Panama-CMI-000000000000029113-29113-FID.DON VITTORIO SPAGH.EXP.400G 24BOL-2026-1-6.822399-plan_produccion_2-20250812.xlsx | PE11         | 1011       | 1011       | Pastas        | Don Vittorio Clasico | Panama   | CMI         | 000000000000029113 | 29113-FID.DON VITTORIO SPAGH.EXP.400G 24BOL | 2026     | 1       | 6.822400000    | plan_produccion_2-20250812.xlsx | 2025-02-12T17:56:58.001607Z   |
| PPR-DE-SAPS4-1011-Pastas-Don Vittorio Clasico-Panama-CMI-000000000000029113-29113-FID.DON VITTORIO SPAGH.EXP.400G 24BOL-2025-1-8.83-plan_produccion_1-20250812.xlsx   | PE11         | 1011       | 1011       | Pastas        | Don Vittorio Clasico | Panama   | CMI         | 000000000000029113 | 29113-FID.DON VITTORIO SPAGH.EXP.400G 24BOL | 2025     | 1       | 8.830000000    | plan_produccion_1-20250812.xlsx | 2025-02-12T17:56:58.001607Z   |
| PPR-DE-SAPS4-1011-Pastas-Don Vittorio Clasico-Panama-CMI-000000000000029113-29113-FID.DON VITTORIO SPAGH.EXP.400G 24BOL-2025-1-8.83-plan_produccion_0-20250812.xlsx   | PE11         | 1011       | 1011       | Pastas        | Don Vittorio Clasico | Panama   | CMI         | 000000000000029113 | 29113-FID.DON VITTORIO SPAGH.EXP.400G 24BOL | 2025     | 1       | 8.830000000    | plan_produccion_0-20250812.xlsx | 2025-02-12T17:56:58.001607Z   |

## Consulta para la integración

Para obtener los datos solicitados para la integración del plan de producción:

```sql
SET search_path TO epm;

-- Query para extracción de datos
SELECT 
  num_anio AS "Año",
  num_mes AS "Mes",
  CAST(cod_material AS integer) AS SKU,
  cnt_produccion AS "Valor(TONS)"
FROM plan_produccion;
```

#### Resultado Ejemplo de la Consulta

| Año  | Mes | SKU  | Valor(TONS)     |
|------|-----|------|-----------------|
| 2026 | 1   | 29113| 6.822400000     |
| 2025 | 1   | 29113| 8.830000000     |
| 2025 | 1   | 29113| 8.830000000     |
| 2025 | 1   | 29113| 8.830000000     |
| 2026 | 1   | 29113| 6.822400000     |
| 2026 | 1   | 29113| 6.822400000     |
| 2026 | 1   | 29116| 1.794000000     |
| 2026 | 1   | 29116| 1.794000000     |
| 2026 | 1   | 29116| 1.794000000     |
| 2025 | 1   | 29116| 1.500000000     |


# Integración: Precio de Recursos

Este documento proporciona las consultas SQL necesarias para extraer datos del precio de recursos en la base de datos `epm` en Google Cloud SQL con PostgreSQL.

## Esquema

Antes de ejecutar cualquier consulta, asegúrese de establecer el esquema a `epm`:

```sql
SET search_path TO epm;
```

## Consulta Completa

Para obtener todos los registros de la tabla `precio_insumo`:

```sql
SELECT * FROM precio_insumo;
```

#### Resultado Ejemplo de la Consulta

| id_precio_insumo                            | nom_elemento | cod_centro | cod_material | cod_unidad_medida_base | des_moneda | fec_periodo             | mnt_precio_insumo | fec_proceso                    |
|---------------------------------------------|--------------|------------|--------------|------------------------|------------|-------------------------|-------------------|--------------------------------|
| PRI-DE-SAPS4-1502-HR7700037-Subproductos-2025-07-01 | Subproductos | 1502       | HR7700037    | TO                     | PEN        | 2025-07-01T00:00:00Z    | 18.260758000      | 2025-01-31T17:31:51.498715Z   |
| PRI-DE-SAPS4-1502-HR7700037-Subproductos-2025-06-01 | Subproductos | 1502       | HR7700037    | TO                     | PEN        | 2025-06-01T00:00:00Z    | 18.260758000      | 2025-01-31T17:31:51.498715Z   |
| PRI-DE-SAPS4-1502-HR7700037-Subproductos-2025-01-01 | Subproductos | 1502       | HR7700037    | TO                     | PEN        | 2025-01-01T00:00:00Z    | 18.260758000      | 2025-01-31T17:31:51.498715Z   |
| PRI-DE-SAPS4-1502-HR7700037-Subproductos-2024-12-01 | Subproductos | 1502       | HR7700037    | TO                     | PEN        | 2024-12-01T00:00:00Z    | 18.260758000      | 2025-01-31T17:31:51.498715Z   |
| PRI-DE-SAPS4-1502-HR7700037-Subproductos-2025-12-01 | Subproductos | 1502       | HR7700037    | TO                     | PEN        | 2025-12-01T00:00:00Z    | 18.260758000      | 2025-01-31T17:31:51.498715Z   |

## Consulta para la integración

Para obtener los datos solicitados por APPLY para la integración del precio de recursos:

```sql
SET search_path TO epm;

-- Query para extracción de datos
SELECT
  EXTRACT(YEAR FROM fec_periodo) AS "AÑO",
  EXTRACT(MONTH FROM fec_periodo) AS "Mes",
  cod_centro AS "Planta(Centro)",
  nom_elemento AS "Elemento",
  cod_material AS "Recurso",
  mnt_precio_insumo AS "Precio", -- ML de la planta
  cod_unidad_medida_base AS "Unidad de Medida"
FROM precio_insumo;
```

#### Resultado Ejemplo de la Consulta

| AÑO  | Mes | Planta(Centro) | Elemento     | Recurso   | Precio       | Unidad de Medida |
|------|-----|----------------|--------------|-----------|--------------|------------------|
| 2025 | 7   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 6   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 1   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2024 | 12  | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 12  | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 5   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2024 | 11  | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 9   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 8   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
| 2025 | 2   | 1502           | Subproductos | HR7700037 | 18.260758000 | TO               |
# Integración: Transferencias

Este documento proporciona las consultas SQL necesarias para extraer datos de transferencias en la base de datos `epm` en Google Cloud SQL con PostgreSQL.

## Esquema

Antes de ejecutar cualquier consulta, asegúrese de establecer el esquema a `epm`:

```sql
SET search_path TO epm;
```

## Consulta Completa

Para obtener todos los registros de la tabla `transferencia`:

```sql
SELECT * FROM transferencia;
```

#### Resultado Ejemplo de la Consulta

| id_transferencia             | cod_material_venta | cod_pais_venta | cod_material_fabricacion | cod_centro_fabricacion | fec_proceso                    |
|------------------------------|--------------------|----------------|--------------------------|-------------------------|--------------------------------|
| TRA-DE-SAPS4-4380915-BO-4302165-1011 | 4380915            | BO             | 4302165                  | 1011                    | 2025-02-12T11:10:37.240203Z   |
| TRA-DE-SAPS4-4380911-BO-4302163-1011 | 4380911            | BO             | 4302163                  | 1011                    | 2025-02-12T11:10:37.240203Z   |
| TRA-DE-SAPS4-4380971-BO-4302169-1011 | 4380971            | BO             | 4302169                  | 1011                    | 2025-02-12T11:10:37.240203Z   |

## Consulta para la integración

Para obtener los datos solicitados por APPLY para la integración de transferencias:

```sql
SET search_path TO epm;

-- Query para extracción de datos
SELECT
  cod_material_venta AS "SKU_Venta",
  cod_pais_venta as "Pais_venta",
  cod_material_fabricacion as "SKU_Fabricacion",
  cod_centro_fabricacion as "cod_centro_fabricacion"
FROM transferencia;
```

#### Resultado Ejemplo de la Consulta

| SKU_Venta | Pais_venta | SKU_Fabricacion | cod_centro_fabricacion |
|-----------|------------|-----------------|------------------------|
| 4380915   | BO         | 4302165         | 1011                   |
| 4380911   | BO         | 4302163         | 1011                   |
| 4380971   | BO         | 4302169         | 1011                   |
| 4380917   | BO         | 4302171         | 1011                   |
| 4380910   | BO         | 4302162         | 1011                   |
| 4380105   | BO         | 4302160         | 1011                   |
| 4380919   | BO         | 4302164         | 1011                   |
| 4380999   | BO         | 4302161         | 1011                   |
| 4380912   | BO         | 4302166         | 1011                   |
| 4380913   | BO         | 4302167         | 1011                   |
