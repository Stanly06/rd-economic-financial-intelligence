<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

# Power BI: conexión, modelo y diseño del informe

Power BI es el consumidor externo de la capa Oro. Esta guía documenta cómo se conecta el informe a Databricks, el modelo semántico y las páginas del informe.

**Estado:** informe construido en Power BI Desktop (7 páginas: Tipo de cambio, Inflación, Tipo de cambio vs. inflación, Costo de vida, Precios de combustibles, Precios al consumidor y Electricidad) sobre el modelo y las medidas de abajo. El archivo del informe está en esta carpeta: [`RD_Economic_Financial_Intelligence.pbix`](RD_Economic_Financial_Intelligence.pbix).

---

## 1. Conexión

| Parámetro | Valor |
|---|---|
| Conector | **Databricks** (este espacio de trabajo corre en AWS; usa el conector "Databricks", no "Azure Databricks") |
| Nombre del servidor | `dbc-05963ad7-c763.cloud.databricks.com` |
| Ruta HTTP | `/sql/1.0/warehouses/ad32dad2f38d6f6a` (Serverless Starter Warehouse, 2X-Small) |
| Catálogo | `rd_economic_intelligence` |
| Modo de conectividad | **Importar** (tablas pequeñas; evita mantener el warehouse encendido) |
| Autenticación | Token de acceso personal dedicado a Power BI (separado de cualquier otro token) |

Pasos en Power BI Desktop:

1. **Obtener datos → Más… → buscar "Databricks" → seleccionar Databricks (no Azure Databricks) → Conectar.**
2. Escribir el nombre del servidor y la ruta HTTP de arriba. Dejar el catálogo vacío. Elegir **Importar**.
3. Autenticación: **Token de acceso personal**. Crearlo en Databricks: *Settings → Developer → Access tokens → Generate new token* (comentario `powerbi`, vigencia de 90 días).
4. En el Navegador abrir `rd_economic_intelligence → gold`, seleccionar las tablas de abajo y pulsar **Cargar**.

> El SQL warehouse se apaga solo cuando está inactivo. La primera actualización después de una pausa puede tardar cerca de un minuto mientras arranca.

## 2. Modelo semántico

| Tabla de Power BI | Objeto de Databricks | Granularidad | KPI |
|---|---|---|---|
| `FX Daily` | `gold.exchange_rate_metrics` | Fecha × par de monedas × tipo de tasa | FX-001, 002, 003, 006, 007, 008, 009 |
| `FX Monthly` | `gold.exchange_rate_monthly_metrics` | Mes × par de monedas × tipo de tasa | FX-004, FX-005 |
| `Inflation` | `gold.inflation_metrics` | Mes × serie del IPC | INF-001 a INF-006 |
| `Cost of Living` | `gold.cost_of_living_metrics` | Mes × segmento | COL-001 a COL-003 |
| `Fuel Prices` | `gold.fuel_price_metrics` | Semana de precios × combustible | FUEL-001 a FUEL-012 |
| `Consumer Prices` | `gold.consumer_price_metrics` | Mes × producto × presentación | CON-001 a CON-005 |
| `Electricity` | `gold.electricity_metrics` | Mes × distribuidora | ENE-005 a ENE-009 |
| `Electricity Bill` | `gold.electricity_bts1_bill` | Mes × distribuidora × kWh mensuales | ENE-003, ENE-004 |
| `Calendar` | Tabla DAX | Día | — |

Relaciones (uno a muchos, dirección única desde `Calendar`):

```text
Calendar[Date] ──1:*── FX Daily[rate_date]
Calendar[Date] ──1:*── FX Monthly[month_start]
Calendar[Date] ──1:*── Inflation[reference_month]
Calendar[Date] ──1:*── Cost of Living[reference_month]
```

Todas las medidas están en [`measures.dax`](measures.dax). Las medidas porcentuales devuelven fracciones; hay que darles formato **Porcentaje, 2 decimales**.

Reglas de modelado:

- Ocultar las columnas técnicas (`_gold_run_id`, `_gold_processed_ts`, `is_full_window_*`, `published_*`) en la vista del informe.
- Marcar `Calendar` como tabla de fechas.
- Nunca sumar tasas ni porcentajes; todas las medidas usan `MAX`/`AVERAGE` sobre una sola fecha o mes.
- Las medidas principales (*headline*), subyacentes (*core*) y nacionales eliminan los filtros de serie/segmento (`REMOVEFILTERS`), de modo que al hacer clic en una barra de grupo, región o quintil las tarjetas de KPI nunca quedan en blanco; sí responden a las fechas.
- Interacciones editadas: las barras de grupo y región (página de Inflación) y las de quintil y región (página de Costo de vida) no se filtran entre sí.
- Los valores de 52 semanas del tipo de cambio empiezan en septiembre de 2022 y los acumulados del año en 2022, por diseño (decisión de KPI D4); al seleccionar un mes anterior se muestran en blanco.

## Tema del informe

[`rd_intelligence_theme.json`](rd_intelligence_theme.json) (Vista → Temas → Buscar temas): azul marino `#0B3C7D` y rojo `#CE1126` de la bandera dominicana, acentos verde azulado y ámbar, fondo de página claro, visuales blancos con esquinas redondeadas y sombra suave, encabezados de tabla en azul marino. Cada página tiene un encabezado azul marino de ancho completo (título + fuente) y títulos descriptivos en los visuales.

## 3. Páginas del informe

### Página 1: Tipo de cambio (USD/DOP)

Pregunta de negocio BQ-003: *¿Cómo se está comportando el peso dominicano frente al dólar estadounidense?*

| Visual | Campos |
|---|---|
| Tarjetas de KPI | `FX Buy Rate`, `FX Sell Rate`, `FX Daily Change %`, `FX YTD Change %`, `FX 52W High`, `FX 52W Low` |
| Gráfico de líneas | Eje `Calendar[Date]`; valores `FX Rate`, `FX Rate MA30`; segmentación `FX Daily[rate_type]` |
| Gráfico de columnas | Eje `Calendar[Month]`; valor `FX MoM %` (venta); información sobre herramientas `FX Month Is Partial` |
| Cuadro de texto | "Tasa al alza = depreciación del peso. Fuente: BCRD." |
| Segmentación | `Calendar[Year]` |

### Página 2: Inflación

| Visual | Campos |
|---|---|
| Tarjetas de KPI | `Headline Inflation YoY %`, `Core Inflation YoY %`, `Headline Inflation YTD %`, `Headline Inflation MoM %` |
| Gráfico de líneas | Eje `Calendar[Month]`; valor `Inflation YoY %`; leyenda `Inflation[series_name]`, filtrado a series_type = headline, core |
| Gráfico de barras | Eje `Inflation[series_name]` (filtro series_type = expenditure_group, último mes); valor `Inflation YoY %` |
| Gráfico de barras | Eje `Inflation[series_name]` (filtro series_type = region, último mes); valor `Inflation YoY %` |

### Página 3: Tipo de cambio vs. inflación

| Visual | Campos |
|---|---|
| Gráfico de líneas | Eje `Calendar[Month]` (de 2022 en adelante); valores `Headline YoY % (monthly axis)`, `FX Sell YoY % (monthly axis)` |

### Página 4: Costo de vida

| Visual | Campos |
|---|---|
| Tarjetas de KPI | `Basket Cost National`, `Basket Cost YoY %`, `Q5 vs Q1 Gap DOP`, `Q5 vs Q1 Ratio` |
| Gráfico de columnas | Eje `Cost of Living[segment]` (filtro segment_type = income_quintile, último mes); valor `Basket Cost` |
| Gráfico de barras | Eje `Cost of Living[segment]` (filtro segment_type = region, último mes); valor `Basket Cost` |
| Gráfico de líneas | Eje `Calendar[Month]`; valor `Basket Cost`; leyenda `Cost of Living[segment]` (quintiles) |

### Página 5: Precios de combustibles

| Visual | Campos |
|---|---|
| Tarjeta de varios valores | `Premium Price`, `Regular Price`, `Gasoil Regular Price`, `GLP Price` (última semana, RD$/galón) |
| Gráfico de líneas | Eje `Fuel Prices[period_start_date]`; valor `Fuel Price Series`; leyenda `Fuel Prices[fuel_name]` |
| Tabla | `fuel_name`, `Fuel Price`, `Fuel Weekly Change %`, `Fuel Monthly Change %`, `Fuel YoY %`, `Fuel YTD %`, `Fuel 52W High`, `Fuel 52W Low`, `Fuel Volatility 12W` |
| Gráfico de barras | Eje `fuel_name`; valores `Fuel YoY %`, `Fuel YTD %` |

### Página 6: Precios al consumidor

| Visual | Campos |
|---|---|
| Tarjeta de varios valores | `CON Products Tracked`, `CON Products Up`, `CON Products Down`, `CON MoM %` |
| Tabla | `product`, `presentation`, `CON Avg Price`, `CON Median Price`, `CON Min Price`, `CON Max Price`, `CON Cheapest Segment`, `CON Most Expensive Segment`, `CON Spread %`, `CON MoM %` |
| Gráfico de barras | Eje `product`; valor `CON MoM % Top 15` |

### Página 7: Electricidad

| Visual | Campos |
|---|---|
| Tarjeta de varios valores | `ELEC Selling Price`, `ELEC Selling Price YoY %`, `ELEC Purchase Price cUSD`, `ELEC Losses Rolling %`, `ELEC CRI Rolling %`, `BTS1 Bill 200 kWh Applied`, `BTS1 Bill 200 kWh Reference` |
| Gráfico de líneas | Eje `Electricity[reference_month]`; valor `ELEC Selling Price Series`; leyenda `Electricity[distributor]` |
| Gráfico de líneas | Eje `Electricity Bill[reference_month]`; valores `Bill 200 kWh Applied (Edesur)`, `Bill 200 kWh Reference (Edesur)` |
| Gráfico de líneas | Eje `Electricity[reference_month]`; valor `ELEC Losses Rolling Series`; leyenda `Electricity[distributor]` |

Las consultas de las dos tablas de electricidad usan el mismo origen `DatabricksMultiCloud.Catalogs` que las demás tablas. El lienzo de la página de electricidad es de 1920 × 1080, igual que el de las otras.

## 4. Notas sobre los datos para los usuarios del informe

- El extracto de tipo de cambio cubre de 2021-09-20 a 2026-09-18. Septiembre de 2021 y septiembre de 2026 son meses parciales.
- Los valores de 52 semanas y los interanuales del tipo de cambio empiezan en septiembre de 2022.
- Período base del IPC: octubre de 2019 a septiembre de 2020 = 100. Toda la inflación calculada concilia con las variaciones publicadas por el BCRD.
- La canasta familiar del BCRD es la canasta ENGIH-2018 indexada por el IPC. Por eso su variación interanual nacional y regional es igual a la inflación del IPC general y regional; la canasta añade el **nivel en DOP** y la vista por **quintil de ingreso**. Los valores de quintiles anteriores a octubre de 2020 son una retropolación del BCRD.
- Los precios de combustibles son los precios semanales oficiales del MICM en RD$ por galón, tomados del archivo XLSX (el CSV redondea a pesos enteros). Los precios estuvieron congelados de agosto a diciembre de 2025, así que en la última semana las variaciones interanual y acumulada del año son iguales. El GLP muestra un valor de una sola semana de RD$163.55 (semana del 2024-08-31) entre semanas de unos RD$132; se conserva tal como se publicó y se marca como probable error de la fuente.
- Los precios al consumidor cubren solo julio a septiembre de 2026. La variación mensual compara el mismo producto, presentación y segmento minorista en ambos meses; las comparaciones interanuales y regionales no están disponibles con esta fuente.
- Electricidad: indicadores de las distribuidoras del MEM y tarifas reguladas de la SIE tomados del anexo del MEM, de enero de 2020 a julio de 2026. La brecha entre tarifa de referencia y tarifa aplicada es una aproximación del subsidio, no una cifra oficial; la factura BTS-1 excluye impuestos y otros cargos.
