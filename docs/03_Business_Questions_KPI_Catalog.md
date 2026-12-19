<p align="center"><b>Español</b> · <a href="03_Business_Questions_KPI_Catalog.en.md">English</a></p>

# Preguntas de negocio y catálogo de KPI

## Plataforma de Inteligencia Económica y Financiera de la República Dominicana

> **Marco analítico orientado al negocio que conecta preguntas económicas, KPI, requerimientos de datos, futuros conjuntos de datos Oro y resultados de paneles para la República Dominicana.**

---

## Información del documento

| Atributo | Detalle |
|---|---|
| **Nombre del proyecto** | Plataforma de Inteligencia Económica y Financiera de la República Dominicana (*RD Economic & Financial Intelligence Platform*) |
| **Tipo de documento** | Preguntas de negocio y catálogo de KPI |
| **Versión del documento** | 1.0 |
| **Estado** | Borrador / validación de fuentes pendiente |
| **Tipo de proyecto** | Caso de estudio de ingeniería de datos e inteligencia de negocios |
| **Plataforma principal** | Databricks |
| **Enfoque de arquitectura** | Lakehouse / arquitectura Medallion |
| **Alcance geográfico** | República Dominicana |
| **Responsable del proyecto** | Stanly Fernández |
| **Repositorio** | `rd-economic-financial-intelligence` |
| **Archivo de trabajo detallado** | `03_Business_Questions_KPI_Catalog.xlsx` |

---

## Tabla de contenido

1. [Propósito](#1-propósito)
2. [Relación con el libro de Excel](#2-relación-con-el-libro-de-excel)
3. [Trazabilidad entre negocio y datos](#3-trazabilidad-entre-negocio-y-datos)
4. [Dominios analíticos](#4-dominios-analíticos)
5. [Registro de preguntas de negocio](#5-registro-de-preguntas-de-negocio)
6. [Catálogo de KPI](#6-catálogo-de-kpi)
7. [KPI de inflación e IPC](#7-kpi-de-inflación-e-ipc)
8. [KPI de tipo de cambio](#8-kpi-de-tipo-de-cambio)
9. [KPI de política monetaria](#9-kpi-de-política-monetaria)
10. [KPI del mercado de combustibles](#10-kpi-del-mercado-de-combustibles)
11. [KPI del petróleo internacional](#11-kpi-del-petróleo-internacional)
12. [KPI de relaciones económicas](#12-kpi-de-relaciones-económicas)
13. [KPI de consumo y canasta básica](#13-kpi-de-consumo-y-canasta-básica)
14. [KPI de precios agrícolas](#14-kpi-de-precios-agrícolas)
15. [KPI de energía y electricidad](#15-kpi-de-energía-y-electricidad)
16. [KPI de vivienda y alquileres](#16-kpi-de-vivienda-y-alquileres)
17. [Marco analítico entre dominios](#17-marco-analítico-entre-dominios)
18. [Capa analítica Oro candidata](#18-capa-analítica-oro-candidata)
19. [Mapeo a paneles](#19-mapeo-a-paneles)
20. [Gobernanza de KPI](#20-gobernanza-de-kpi)
21. [Estado de validación](#21-estado-de-validación)
22. [Principios de cálculo](#22-principios-de-cálculo)
23. [Granularidad y dimensiones de los datos](#23-granularidad-y-dimensiones-de-los-datos)
24. [Requerimientos de validación de fuentes](#24-requerimientos-de-validación-de-fuentes)
25. [Definición de terminado](#25-definición-de-terminado)
26. [Próximos pasos](#26-próximos-pasos)

> En este documento los nombres de KPI y de columnas se dejan en inglés porque coinciden con los nombres de las tablas Oro y de las medidas de Power BI. Los identificadores (`INF-001`, `FX-003`, etc.) son los mismos en ambos idiomas.

---

# 1. Propósito

El propósito del **catálogo de preguntas de negocio y KPI** es traducir los requerimientos de negocio de la **Plataforma de Inteligencia Económica y Financiera de la República Dominicana** en indicadores analíticos medibles.

Este documento establece la conexión entre:

- Problemas de negocio
- Preguntas de negocio
- Indicadores clave de desempeño (KPI)
- Datos requeridos
- Lógica de cálculo
- Dimensiones analíticas
- Fuentes de datos esperadas
- Futuros conjuntos de datos Oro
- Páginas de paneles
- Hallazgos de negocio

El catálogo busca evitar que el proyecto se convierta en una colección de conjuntos de datos y paneles desconectados.

Todo componente técnico importante debe, en última instancia, apoyar un requerimiento analítico o de negocio definido.

Por eso el proyecto sigue un enfoque de **ingeniería de datos orientada al negocio**:

```text
Problema de negocio
       ↓
Requerimiento de negocio
       ↓
Pregunta de negocio
       ↓
KPI
       ↓
Datos requeridos
       ↓
Sistema de origen
       ↓
Bronce
       ↓
Plata
       ↓
Oro
       ↓
Panel
       ↓
Hallazgo de negocio
```

---

# 2. Relación con el libro de Excel

La versión de trabajo detallada del catálogo de KPI se mantiene en:

```text
03_Business_Questions_KPI_Catalog.xlsx
```

El libro contiene cuatro hojas:

```text
03_Business_Questions_KPI_Catalog.xlsx
│
├── KPI_Catalog
├── Business_Questions
├── Domain_Summary
└── Definitions
```

### `KPI_Catalog`

Contiene la especificación detallada a nivel de KPI, que incluye:

- ID del KPI
- Dominio
- Pregunta de negocio
- Nombre del KPI
- Definición de negocio
- Lógica de cálculo
- Unidad
- Granularidad
- Dimensiones
- Datos requeridos
- Fuente esperada
- Conjunto de datos Oro candidato
- Página del panel
- Prioridad
- Estado de validación
- Notas

### `Business_Questions`

Contiene el registro centralizado de las preguntas analíticas que la plataforma debe responder.

### `Domain_Summary`

Ofrece una vista de alto nivel de la cobertura de KPI por dominio analítico.

### `Definitions`

Define la gobernanza y la interpretación de los campos usados en todo el catálogo.

> **Importante:** el libro de Excel es el catálogo de trabajo detallado. Este documento en Markdown ofrece una representación del marco analítico y de las definiciones de KPI más importantes, pensada para el repositorio.

---

# 3. Trazabilidad entre negocio y datos

Un principio de diseño central de este proyecto es la **trazabilidad**.

Un conjunto de datos no debe incorporarse solo porque esté disponible.

Los datos deben apoyar un requerimiento analítico definido.

Por ejemplo:

```text
Pregunta de negocio
"¿Cómo evoluciona la inflación en la República Dominicana?"

                    ↓

KPI
Inflación mensual %
Inflación interanual %
Inflación acumulada del año %
Inflación subyacente %

                    ↓

Datos requeridos
Observaciones históricas del IPC

                    ↓

Fuente
Fuente oficial/pública validada

                    ↓

Ingeniería de datos
Bronce → Plata → Oro

                    ↓

Conjunto de datos analítico
gold.inflation_metrics

                    ↓

Panel
Inflación e IPC

                    ↓

Hallazgo de negocio
Tendencia de la inflación y presión de precios por categoría
```

Este modelo de trazabilidad se mantendrá durante todo el proyecto.

---

# 4. Dominios analíticos

El alcance analítico inicial contiene los siguientes dominios:

| Dominio | Alcance | Prioridad inicial |
|---|---|---|
| **Inflación e IPC** | Análisis del IPC y de la inflación | MVP |
| **Tipo de cambio** | USD/DOP y tendencias cambiarias | MVP |
| **Política monetaria** | Tasa de política y relaciones con la inflación | MVP |
| **Mercado de combustibles** | Precios de combustibles dominicanos | MVP |
| **Petróleo internacional** | WTI y Brent | MVP |
| **Relaciones económicas** | Correlaciones entre dominios y análisis de rezagos | MVP / Fase 2 |
| **Consumo / canasta básica** | Precios de productos de consumo | MVP |
| **Precios agrícolas** | Precios de productos agrícolas | MVP |
| **Energía / electricidad** | Tarifas eléctricas y costos de energía | Fase 2 / según la fuente |
| **Vivienda / alquileres** | Indicadores de alquileres y vivienda | Fase 2 / según la fuente |

El alcance final puede cambiar tras la **evaluación de fuentes de datos**.

---

# 5. Registro de preguntas de negocio

## 5.1 Inflación e IPC

### BQ-001

**¿Cómo evoluciona la inflación en la República Dominicana?**

KPI relacionados:

- Índice IPC (CPI Index)
- Inflación mensual (Monthly Inflation)
- Inflación interanual (YoY Inflation)
- Inflación acumulada del año (YTD Inflation)
- Inflación subyacente (Core Inflation)

### BQ-002

**¿Qué grupos de gasto experimentan los mayores cambios de precios?**

KPI relacionado:

- Inflación por grupo de gasto (Inflation by Expenditure Group)

---

## 5.2 Tipo de cambio

### BQ-003

**¿Cómo se está comportando el peso dominicano frente al dólar estadounidense?**

KPI relacionados:

- Tasa de compra USD/DOP (USD/DOP Buy Rate)
- Tasa de venta USD/DOP (USD/DOP Sell Rate)
- Variación diaria del tipo de cambio (Daily FX Change)
- Variación mensual (MoM FX Change)
- Variación interanual (YoY FX Change)
- Variación acumulada del año (YTD FX Change)
- Media móvil de 30 días (30-Day Moving Average)
- Máximo de 52 semanas (52-Week High)
- Mínimo de 52 semanas (52-Week Low)

---

## 5.3 Política monetaria

### BQ-004

**¿Cómo ha evolucionado la política monetaria en relación con la inflación?**

KPI relacionados:

- Tasa de política monetaria (Monetary Policy Rate)
- Cambio en la tasa de política (Policy Rate Change)
- Cambio acumulado del año de la tasa de política (Policy Rate YTD Change)
- Diferencial entre inflación y tasa de política (Inflation–Policy Rate Spread)
- Aproximación de la tasa de política real (Real Policy Rate Proxy)

---

## 5.4 Mercado de combustibles

### BQ-005

**¿Cómo evolucionan los precios de los combustibles en la República Dominicana?**

KPI relacionados:

- Precio actual del combustible (Current Fuel Price)
- Precio de la semana anterior (Previous Week Price)
- Variación semanal del precio (Weekly Price Change)
- Variación semanal del precio % (Weekly Price Change %)
- Variación mensual del precio % (Monthly Price Change %)
- Variación interanual del precio % (YoY Price Change %)
- Variación acumulada del año del precio % (YTD Price Change %)
- Media móvil de 4 semanas (4-Week Moving Average)
- Media móvil de 12 semanas (12-Week Moving Average)
- Máximo de 52 semanas (52-Week High)
- Mínimo de 52 semanas (52-Week Low)
- Volatilidad del precio del combustible (Fuel Price Volatility)

---

## 5.5 Petróleo internacional

### BQ-006

**¿Cómo evolucionan los precios internacionales del petróleo?**

KPI relacionados:

- Precio del WTI (WTI Price)
- Precio del Brent (Brent Price)
- WTI variación semanal % (WTI WoW %)
- Brent variación semanal % (Brent WoW %)
- WTI variación mensual % (WTI MoM %)
- Brent variación mensual % (Brent MoM %)
- WTI media móvil de 30 días (WTI 30-Day Moving Average)
- Brent media móvil de 30 días (Brent 30-Day Moving Average)

---

## 5.6 Relaciones entre petróleo y combustibles

### BQ-007

**¿Cómo se relacionan los precios internacionales del petróleo con los precios de los combustibles dominicanos?**

Métricas analíticas potenciales:

- Correlación petróleo/combustible (Oil/Fuel Correlation)
- Correlación con rezago T+1 (Oil/Fuel Lag Correlation T+1)
- Correlación con rezago T+2 (Oil/Fuel Lag Correlation T+2)
- Correlación con rezago T+4 (Oil/Fuel Lag Correlation T+4)

Estas métricas son para análisis exploratorio y **no deben interpretarse como evidencia de causalidad**.

---

## 5.7 Consumo y canasta básica

### BQ-008

**¿Qué productos contribuyen más a los cambios en los costos de compra de los hogares?**

KPI relacionados:

- Precio promedio del producto (Average Product Price)
- Precio mediano del producto (Median Product Price)
- Precio mínimo del producto (Minimum Product Price)
- Precio máximo del producto (Maximum Product Price)
- Variación mensual del producto (Product MoM %)
- Variación interanual del producto (Product YoY %)
- Variación acumulada del año del producto (Product YTD %)
- Volatilidad del precio del producto (Product Price Volatility)
- Diferencia regional de precio % (Regional Price Difference %)
- Índice de precios por categoría (Category Price Index)

---

## 5.8 Precios agrícolas

### BQ-009

**¿Qué productos agrícolas han tenido los mayores cambios de precio, volatilidad o estacionalidad?**

KPI relacionados:

- Precio agrícola promedio (Average Agricultural Price)
- Variación mensual del precio % (MoM Price Change %)
- Variación interanual del precio % (YoY Price Change %)
- Variación acumulada del año del precio % (YTD Price Change %)
- Volatilidad del precio (Price Volatility)
- Índice estacional de precios (Seasonal Price Index)
- Diferencia regional de precio % (Regional Price Difference %)

---

## 5.9 Energía y electricidad

### BQ-010

**¿Cómo evolucionan los costos de electricidad y energía?**

KPI relacionados:

- Tarifa eléctrica (aplicada) y brecha entre tarifa de referencia y aplicada
- Factura residencial típica y su variación interanual %
- Costo promedio por kWh (precio de venta) y su variación mensual/interanual %
- Precio de compra, pérdidas, cobranza e índice de recuperación (CRI)

> **Estado:** validado (2026-10-24), anexo del MEM, de enero de 2020 a julio de 2026.

---

## 5.10 Vivienda y alquileres

### BQ-011

**¿Cómo evolucionan los precios de los alquileres y los costos de vivienda?**

KPI inicial:

- Precio mediano de oferta de alquiler (Median Rental Asking Price)

> **Estado:** Fase 2 / pendiente de validación de la fuente.

Solo deben usarse fuentes de datos legal y técnicamente apropiadas.

---

## 5.11 Análisis entre dominios

### BQ-012

**¿Cómo se comparan los movimientos del tipo de cambio con la inflación interna y con precios locales seleccionados?**

Análisis potencial:

- Tipo de cambio vs. inflación
- Tipo de cambio vs. combustibles
- Tipo de cambio vs. precios al consumidor
- Tipo de cambio vs. precios agrícolas

### BQ-013

**¿Cómo está cambiando el entorno general del costo de vida?**

Los insumos potenciales incluyen:

- Inflación
- Precios de alimentos
- Precios de combustibles
- Electricidad
- Tipos de cambio
- Vivienda
- Precios agrícolas

Esta pregunta representa un objetivo analítico más amplio y puede desarrollarse de forma progresiva a medida que estén disponibles los conjuntos de datos necesarios.

---

# 6. Catálogo de KPI

El catálogo de KPI usa identificadores únicos basados en el dominio analítico.

| Prefijo | Dominio |
|---|---|
| `INF` | Inflación e IPC |
| `FX` | Tipo de cambio |
| `MON` | Política monetaria |
| `FUEL` | Mercado de combustibles |
| `OIL` | Petróleo internacional |
| `REL` | Relaciones económicas |
| `CON` | Consumo / canasta básica |
| `AGR` | Precios agrícolas |
| `ENE` | Energía / electricidad |
| `HOU` | Vivienda / alquileres |

Ejemplo:

```text
INF-001
│   │
│   └── Número secuencial del KPI
│
└────── Dominio de inflación
```

Esta convención de nombres ofrece identificadores estables que pueden referenciarse en la documentación, el código, las pruebas, los paneles y las reglas de calidad de datos.

---

# 7. KPI de inflación e IPC

**Estado de validación:** validado (2026-10-23) contra los libros oficiales del IPC del BCRD (base octubre 2019 – septiembre 2020 = 100). Los valores calculados se guardan en `gold.inflation_metrics` y concilian con las variaciones que publica el BCRD: mensual 5,550/5,550, a 12 meses 808/808, acumulada del año 808/808.

| ID del KPI | Nombre del KPI | Unidad | Granularidad | Prioridad | Estado |
|---|---|---|---|---|---|
| **INF-001** | CPI Index (Índice IPC) | Índice | Mensual | MVP | Validado |
| **INF-002** | Monthly Inflation (Inflación mensual) | % | Mensual | MVP | Validado |
| **INF-003** | YoY Inflation (Inflación interanual) | % | Mensual | MVP | Validado |
| **INF-004** | YTD Inflation (Inflación acumulada del año) | % | Mensual | MVP | Validado |
| **INF-005** | Core Inflation (Inflación subyacente) | % | Mensual | MVP | Validado |
| **INF-006** | Inflation by Expenditure Group (Inflación por grupo de gasto) | % | Mensual | MVP | Validado |

Cobertura validada: IPC general desde 1984, grupos de gasto (12) desde 1999, IPC subyacente desde 2000 e IPC regional (Ozama, Norte o Cibao, Este, Sur) desde 2011. El IPC regional está disponible en el mismo modelo como `series_type = region`. Las ventanas sin historia suficiente devuelven NULL con una bandera `is_full_window_*`, la misma regla de la decisión D4 del tipo de cambio.

---

## INF-001 — Índice IPC

**Definición de negocio**

Nivel oficial del Índice de Precios al Consumidor en el período de referencia.

**Datos requeridos**

- Fecha de observación
- Índice IPC
- Grupo de gasto, donde aplique

**Fuente esperada**

Fuente económica oficial dominicana, por validar durante la evaluación de fuentes de datos.

**Conjunto de datos Oro candidato**

```text
gold.inflation_metrics
```

---

## INF-002 — Inflación mensual

Mide la variación porcentual del IPC frente al mes anterior.

### Cálculo

```text
Inflación mensual % =
(IPC_t / IPC_t-1 - 1) × 100
```

---

## INF-003 — Inflación interanual

Mide la variación porcentual del IPC frente al mismo mes del año anterior.

### Cálculo

```text
Inflación interanual % =
(IPC_t / IPC_t-12 - 1) × 100
```

---

## INF-004 — Inflación acumulada del año

Mide la inflación acumulada desde el cierre del año calendario anterior.

### Cálculo

```text
Inflación acumulada del año % =
(IPC_t / IPC_diciembre_año_anterior - 1) × 100
```

---

## INF-005 — Inflación subyacente

Representa la medida oficial de inflación subyacente según la metodología de la fuente validada.

El proyecto **no debe redefinir por su cuenta la inflación subyacente**.

Donde esté disponible, debe conservarse la metodología y el valor oficiales publicados.

---

## INF-006 — Inflación por grupo de gasto

Mide los cambios de precios entre los grupos o categorías de gasto del IPC.

Dimensiones potenciales:

```text
Fecha
Grupo de gasto
Categoría
```

Este KPI ayudará a identificar qué categorías experimentan la mayor presión de precios.

---

# 7b. KPI de costo de vida (canasta familiar del BCRD)

Agregados el 2026-10-23 para responder la **BQ-013: ¿Cómo está cambiando el entorno general del costo de vida?** a nivel macro. Los precios a nivel de producto siguen siendo el alcance de los KPI de consumo y canasta básica (CON-001 a CON-010, Pro Consumidor).

**Estado de validación:** validado contra los libros "Costo de la Canasta Familiar" del BCRD (por quintil de ingreso y nacional desde 2018; por región desde octubre de 2020). Se guardan en `gold.cost_of_living_metrics` (granularidad: mes × segmento).

| ID del KPI | Nombre del KPI | Unidad | Granularidad | Prioridad | Estado |
|---|---|---|---|---|---|
| **COL-001** | Family Basket Cost (Costo de la canasta familiar) | DOP/mes | Mensual | MVP | Validado |
| **COL-002** | Basket Cost YoY % (Costo de la canasta, variación interanual) | % | Mensual | MVP | Validado |
| **COL-003** | Quintile 5 vs Quintile 1 Gap (Brecha entre el quintil 5 y el quintil 1) | DOP; razón | Mensual | MVP | Validado |

```text
COL-001  Costo de la canasta (valor publicado por el BCRD, DOP)
COL-002  (Costo_t / Costo_t-12 - 1) × 100
COL-003  Q5 - Q1 (DOP)   y   Q5 / Q1 (razón), mismo mes
```

Notas metodológicas:

- La canasta es la canasta de hogares ENGIH-2018 **indexada por el IPC**. Por eso su variación interanual nacional y regional es igual a la inflación del IPC general y regional. Los KPI COL añaden lo que el IPC no puede mostrar: el **nivel de costo en DOP** y la vista por **quintil de ingreso**.
- Los valores de quintiles y nacionales anteriores a octubre de 2020 son una **retropolación** del BCRD. Se marcan con `is_retropolated`, y las variaciones interanuales que los usan se marcan con `uses_retropolated_value`.
- COL-003 es un valor a nivel de mes guardado en la fila nacional de cada mes.

---

# 8. KPI de tipo de cambio

**Estado de validación:** validado (2026-10-23) contra el archivo diario oficial de tipos de cambio del BCRD (1,253 observaciones de días hábiles, de 2021-09-20 a 2026-09-18). Las tasas se expresan en DOP por 1 USD.

| ID del KPI | Nombre del KPI | Unidad | Granularidad | Prioridad | Estado |
|---|---|---|---|---|---|
| **FX-001** | USD/DOP Buy Rate (Tasa de compra) | DOP/USD | Diaria (días hábiles) | MVP | Validado |
| **FX-002** | USD/DOP Sell Rate (Tasa de venta) | DOP/USD | Diaria (días hábiles) | MVP | Validado |
| **FX-003** | Daily FX Change (Variación diaria) | % | Diaria (días hábiles) | MVP | Validado |
| **FX-004** | MoM FX Change (Variación mensual) | % | Mensual | MVP | Validado |
| **FX-005** | YoY FX Change (Variación interanual) | % | Mensual | MVP | Validado |
| **FX-006** | YTD FX Change (Variación acumulada del año) | % | Diaria / mensual | MVP | Validado |
| **FX-007** | 30-Day Moving Average (Media móvil de 30 días) | DOP/USD | Diaria (días hábiles) | MVP | Validado |
| **FX-008** | 52-Week High (Máximo de 52 semanas) | DOP/USD | Diaria (días hábiles) | MVP | Validado |
| **FX-009** | 52-Week Low (Mínimo de 52 semanas) | DOP/USD | Diaria (días hábiles) | MVP | Validado |

## Decisiones de cálculo del tipo de cambio

El catálogo original dejó abiertas cuatro definiciones. Se resolvieron antes de construir la capa Plata porque cada una cambia los valores de los paneles.

| ID | Decisión | Aplica a | Justificación |
|---|---|---|---|
| **D1** | Usar la variación porcentual **convencional** `(Tasa_t / Tasa_ref - 1) × 100` como KPI principal. Conservar los valores oficiales de apreciación/depreciación del BCRD como columnas de referencia separadas. | FX-003 a FX-006 | El BCRD calcula la apreciación/depreciación con el recíproco (1/tasa), así que su signo es el opuesto al de una variación convencional. Mezclar ambos confundiría a los usuarios. Los paneles deben indicar: **"Tasa al alza = depreciación del peso."** |
| **D2** | El valor de referencia mensual es la tasa del **último día hábil disponible del mes**. | FX-004, FX-005 | Estándar de los mercados financieros. Más adelante se puede agregar un promedio mensual para comparar con el IPC mensual. |
| **D3** | "30 días" significa las últimas **30 observaciones de días hábiles**, incluyendo el día actual (unas seis semanas naturales). | FX-007 | La fuente publica solo días hábiles; no hay filas de fines de semana ni feriados. |
| **D4** | Las ventanas sin historia suficiente devuelven **NULL** y llevan una bandera `is_full_window`, en lugar de mostrar valores parciales. | FX-005 a FX-009 | La historia de la fuente empieza el 2021-09-20, así que los valores de 12 meses y de 52 semanas no están completos hasta septiembre de 2022. |

---

## FX-003 — Variación diaria del tipo de cambio

```text
Variación diaria del tipo de cambio % =
(Tasa_t / Tasa_día_hábil_anterior - 1) × 100
```

---

## FX-004 — Variación mensual del tipo de cambio

```text
Variación mensual del tipo de cambio % =
(Tasa_cierre_de_mes / Tasa_cierre_del_mes_anterior - 1) × 100

Tasa_cierre_de_mes = tasa del último día hábil disponible del mes (D2)
```

---

## FX-005 — Variación interanual del tipo de cambio

```text
Variación interanual del tipo de cambio % =
(Tasa_cierre_de_mes / Tasa_cierre_de_mes_12_meses_antes - 1) × 100
```

NULL hasta que existan 12 meses de historia (D4).

---

## FX-006 — Variación acumulada del año del tipo de cambio

```text
Variación acumulada del año del tipo de cambio % =
(Tasa_t / Tasa_último_día_hábil_del_año_anterior - 1) × 100
```

NULL para 2021, porque la fuente no tiene una observación de cierre del año anterior (D4). La apreciación/depreciación acumulada oficial del BCRD (método recíproco) se conserva como columna de referencia (D1).

---

## FX-007 — Media móvil de 30 días

```text
MA30 =
PROMEDIO(tasa) de las últimas 30 observaciones de días hábiles, incluyendo el día actual
```

NULL hasta que existan 30 observaciones (D3, D4).

---

## FX-008 / FX-009 — Rango de 52 semanas

```text
Máximo de 52 semanas =
MAX(tasa) de las últimas 52 semanas (364 días naturales), incluyendo el día actual

Mínimo de 52 semanas =
MIN(tasa) de las últimas 52 semanas (364 días naturales), incluyendo el día actual
```

NULL hasta que existan 52 semanas de historia (D4).

Conjunto de datos analítico:

```text
silver.bcrd_exchange_rates_daily   → una fila por día hábil (tasa de compra y de venta)
gold.exchange_rate_metrics         → Fecha × Moneda × Tipo de tasa (formato largo para BI)
```

---

# 9. KPI de política monetaria

| ID del KPI | Nombre del KPI | Unidad | Prioridad |
|---|---|---|---|
| **MON-001** | Monetary Policy Rate (Tasa de política monetaria) | % | MVP |
| **MON-002** | Policy Rate Change (Cambio en la tasa de política) | Puntos básicos | MVP |
| **MON-003** | Policy Rate YTD Change (Cambio acumulado del año de la tasa de política) | Puntos básicos | MVP |
| **MON-004** | Inflation–Policy Rate Spread (Diferencial entre inflación y tasa de política) | Puntos porcentuales | MVP |
| **MON-005** | Real Policy Rate Proxy (Aproximación de la tasa de política real) | % / puntos porcentuales | MVP |

---

## MON-002 — Cambio en la tasa de política

```text
Cambio en la tasa de política (pb) =
(Tasa actual - Tasa anterior) × 100
```

Ejemplo:

```text
7.00% → 6.75%

Cambio =
(6.75 - 7.00) × 100
= -25 pb
```

---

## MON-004 — Diferencial entre inflación y tasa de política

```text
Diferencial =
Tasa de política monetaria - Inflación interanual
```

---

## MON-005 — Aproximación de la tasa de política real

Con fines exploratorios:

```text
Aproximación de la tasa de política real =
Tasa de política monetaria - Inflación interanual
```

> Este indicador debe rotularse explícitamente como una **aproximación** (*proxy*). No pretende representar una metodología completa de tasa de interés real esperada.

Conjunto de datos analítico candidato:

```text
gold.monetary_policy_metrics
```

---

# 10. KPI del mercado de combustibles

**Estado de validación:** validado (2026-10-23) contra el archivo oficial semanal de precios de combustibles del MICM (`precios-de-combustibles-2010-2026`, 872 semanas publicadas, de 2010-01-02 a 2026-08-28). Se guardan en `gold.fuel_price_metrics` (granularidad: semana de precios × combustible, 15,296 filas).

| ID del KPI | Nombre del KPI | Unidad | Granularidad | Estado |
|---|---|---|---|---|
| **FUEL-001** | Current Fuel Price (Precio actual del combustible) | DOP/galón | Semanal | Validado |
| **FUEL-002** | Previous Week Price (Precio de la semana anterior) | DOP/galón | Semanal | Validado |
| **FUEL-003** | Weekly Price Change (Variación semanal del precio) | DOP/galón | Semanal | Validado |
| **FUEL-004** | Weekly Price Change % (Variación semanal del precio %) | % | Semanal | Validado |
| **FUEL-005** | Monthly Price Change % (Variación mensual del precio %) | % | Semanal (frente a la última semana del mes anterior) | Validado |
| **FUEL-006** | YoY Price Change % (Variación interanual del precio %) | % | Semanal (frente a la semana de 364 a 371 días antes) | Validado |
| **FUEL-007** | YTD Price Change % (Variación acumulada del año del precio %) | % | Semanal (frente a la última semana del año anterior) | Validado |
| **FUEL-008** | 4-Week Moving Average (Media móvil de 4 semanas) | DOP/galón | Semanal | Validado |
| **FUEL-009** | 12-Week Moving Average (Media móvil de 12 semanas) | DOP/galón | Semanal | Validado |
| **FUEL-010** | 52-Week High (Máximo de 52 semanas) | DOP/galón | Semanal (últimos 364 días) | Validado |
| **FUEL-011** | 52-Week Low (Mínimo de 52 semanas) | DOP/galón | Semanal (últimos 364 días) | Validado |
| **FUEL-012** | Fuel Price Volatility (Volatilidad del precio del combustible) | % | Semanal (desviación estándar de las variaciones semanales %, 12 semanas) | Validado |

Decisiones sobre la fuente (a partir del perfilado):

- **El XLSX es el formato de referencia.** Todo valor del CSV es igual al valor del XLSX redondeado a pesos enteros (0 diferencias mayores de 0.5 en 19,184 valores comparables), así que el CSV pierde los centavos. Ambos archivos se conservan en Bronce; el CSV se usa solo como verificación de conciliación.
- **Cero significa no publicado.** Un precio de 0 (por ejemplo, Gasoil Óptimo antes de noviembre de 2012) se guarda como NULL con `is_published = false` y se excluye de los KPI.
- **Semanas repetidas:** cuatro semanas (del 9 de diciembre de 2023 al 5 de enero de 2024) se publican dos veces con algunos valores distintos. Se conserva el bloque posterior del archivo; las copias anteriores van a `quality.dq_rejected_records`.
- Las semanas de precios se construyen a partir de `DIA DESDE` / `DIA HASTA` y de la etiqueta de mes, que a veces es el mes de inicio y a veces el de fin, y trae errores de escritura; los vacíos (3) y solapamientos (3) del origen se reportan, no se alteran.
- Las ventanas sin historia suficiente devuelven NULL con una bandera `is_full_window_*` (decisión D4 del tipo de cambio).

Valores de la dimensión de combustible en la fuente validada (22 series, DOP por galón): Gasolina Premium, Gasolina Regular, Gasoil Óptimo, Gasoil Regular, Gasoil Premium (hasta 2015), GLP, Kerosene, Avtur, Fuel Oil, Fuel Oil 1% azufre y las variantes de generación eléctrica (EGP-C / EGP-T, interconectado y no interconectado) del gasoil y el fuel oil.

---

## Variación semanal del precio

```text
Variación semanal =
Precio_t - Precio_t-1
```

## Variación semanal del precio %

```text
Variación semanal % =
(Precio_t / Precio_t-1 - 1) × 100
```

## Media móvil de 4 semanas

```text
MA4 =
PROMEDIO(Precio de las últimas 4 observaciones)
```

## Media móvil de 12 semanas

```text
MA12 =
PROMEDIO(Precio de las últimas 12 observaciones)
```

## Volatilidad del precio del combustible

Inicialmente se propone una desviación estándar móvil de los retornos periódicos del precio.

La metodología y la ventana finales se definirán después de evaluar los datos históricos disponibles.

Conjunto de datos analítico candidato:

```text
gold.fuel_price_metrics
```

---

# 11. KPI del petróleo internacional

| ID del KPI | Nombre del KPI | Unidad | Granularidad |
|---|---|---|---|
| **OIL-001** | WTI Price (Precio del WTI) | USD/barril | Diaria |
| **OIL-002** | Brent Price (Precio del Brent) | USD/barril | Diaria |
| **OIL-003** | WTI WoW % (WTI, variación semanal) | % | Semanal |
| **OIL-004** | Brent WoW % (Brent, variación semanal) | % | Semanal |
| **OIL-005** | WTI MoM % (WTI, variación mensual) | % | Mensual |
| **OIL-006** | Brent MoM % (Brent, variación mensual) | % | Mensual |
| **OIL-007** | WTI 30-Day Moving Average (WTI, media móvil de 30 días) | USD/barril | Diaria |
| **OIL-008** | Brent 30-Day Moving Average (Brent, media móvil de 30 días) | USD/barril | Diaria |

Fuente potencial:

```text
EIA de EE. UU. u otra fuente de mercado de buena reputación
```

La fuente final se determinará durante la evaluación de fuentes de datos.

Conjunto de datos candidato:

```text
gold.oil_market_metrics
```

---

# 12. KPI de relaciones económicas

Estos KPI son para el **análisis exploratorio entre dominios**.

| ID del KPI | Nombre del KPI | Prioridad inicial |
|---|---|---|
| **REL-001** | Oil/Fuel Correlation (Correlación petróleo/combustible) | MVP |
| **REL-002** | Oil/Fuel Lag Correlation T+1 (Correlación con rezago T+1) | Fase 2 |
| **REL-003** | Oil/Fuel Lag Correlation T+2 (Correlación con rezago T+2) | Fase 2 |
| **REL-004** | Oil/Fuel Lag Correlation T+4 (Correlación con rezago T+4) | Fase 2 |

Concepto analítico de ejemplo:

```text
Precio internacional del petróleo
        │
        ▼
Posible rezago
        │
        ▼
Precio del combustible dominicano
```

El análisis puede comparar:

```text
Petróleo_t      ↔ Combustible_t
Petróleo_t      ↔ Combustible_t+1
Petróleo_t      ↔ Combustible_t+2
Petróleo_t      ↔ Combustible_t+4
```

El significado exacto de `T+1`, `T+2` y `T+4` dependerá de la frecuencia analítica alineada.

Por ejemplo, si las observaciones de combustibles son semanales:

```text
T+1 = 1 semana
T+2 = 2 semanas
T+4 = 4 semanas
```

### Limitación analítica importante

```text
Correlación ≠ Causalidad
```

Una relación observada estadísticamente no debe interpretarse automáticamente como evidencia de que una variable causó la otra.

Posible conjunto de datos candidato:

```text
gold.economic_relationship_metrics
```

---

# 13. KPI de consumo y canasta básica

**Estado de validación:** parcialmente validado (2026-10-23) contra el archivo de Pro Consumidor "Precios Productos de Primera Necesidad, por segmento de comercialización", de julio a septiembre de 2026 (197 productos, 5 segmentos minoristas: almacenes, colmados, mercados, supermercados grandes y supermercados pequeños). Se guardan en `gold.consumer_price_metrics` (granularidad: mes × producto × presentación, 461 filas).

| ID del KPI | Nombre del KPI | Unidad | Estado |
|---|---|---|---|
| **CON-001** | Average Product Price (Precio promedio del producto) | DOP / unidad | Validado |
| **CON-002** | Median Product Price (Precio mediano del producto) | DOP / unidad | Validado |
| **CON-003** | Minimum Product Price (Precio mínimo del producto) | DOP / unidad | Validado (con el segmento más barato) |
| **CON-004** | Maximum Product Price (Precio máximo del producto) | DOP / unidad | Validado (con el segmento más caro) |
| **CON-005** | Product MoM % (Variación mensual del producto) | % | Validado, comparando lo mismo con lo mismo: promedio de la variación por segmento para los segmentos con precio en ambos meses consecutivos (189 de 461 filas) |
| **CON-006** | Product YoY % (Variación interanual del producto) | % | No calculable: la fuente cubre 3 meses |
| **CON-007** | Product YTD % (Variación acumulada del año del producto) | % | No calculable: la fuente cubre 3 meses |
| **CON-008** | Product Price Volatility (Volatilidad del precio del producto) | % | No calculable: muy pocas observaciones por producto |
| **CON-009** | Regional Price Difference % (Diferencia regional de precio) | % | No calculable: la fuente no tiene geografía. En su lugar se ofrece `price_spread_pct` (máximo frente a mínimo entre segmentos minoristas), que no es una medida regional |
| **CON-010** | Category Price Index (Índice de precios por categoría) | Índice | Propuesto: requiere un mapeo de categorías y una metodología de ponderación |

Decisiones sobre la fuente (a partir del perfilado):

- **Se usa el XLSX**; el CSV tiene delimitadores inconsistentes.
- El título del archivo indica el período del informe. **30 filas cuyo año está fuera de ese período** (2027, 2035, 2041 y otros, claros errores de captura) se rechazan a `quality.dq_rejected_records`, no se corrigen.
- Las etiquetas de producto y presentación escritas con distintas mayúsculas o espacios (21 filas, por ejemplo "Aceite de Soya Crisol" / "Aceite de soya Crisol") se mapean a una etiqueta canónica; se conserva la etiqueta de origen. Las etiquetas con palabras distintas nunca se fusionan.
- Los precios se comparan solo dentro del mismo producto **y** presentación. Como los segmentos con precio cambian de un mes a otro, la variación mensual nunca se calcula sobre el promedio entre segmentos (eso mezclaría cambios de precio con cambios de muestra).

Dimensiones analíticas potenciales:

```text
Fecha
Producto
Categoría
Subcategoría
Marca
Presentación
Cantidad
Unidad
Tienda
Municipio
Provincia
Región
```

---

## Comparabilidad de los precios de productos

Las comparaciones de precios de productos requieren una estandarización cuidadosa.

Por ejemplo:

```text
Arroz — Marca A — 1 lb
```

no debe tratarse automáticamente como equivalente a:

```text
Arroz — Marca B — 5 lb
```

Por eso la capa Plata deberá evaluar:

- Identidad del producto
- Marca
- Presentación
- Cantidad
- Unidad de medida
- Tienda
- Geografía
- Fecha de observación

Eventualmente, las métricas estandarizadas potenciales pueden incluir:

```text
Precio por unidad
Precio por libra
Precio por kilogramo
Precio por litro
```

donde corresponda.

Conjunto de datos candidato:

```text
gold.consumer_price_metrics
```

---

# 14. KPI de precios agrícolas

> **Estado:** AGR-001 a AGR-005 validados (2026-10-24), informes semanales de mercado del Ministerio de Agricultura, de agosto de 2017 a septiembre de 2026, en `gold.agri_price_monthly` (canal × mercado × producto × unidad × mes) y `gold.agri_rubro_monthly` (grupo de productos × mes). AGR-007 validado a nivel de **mercado** (siete mercados minoristas del Gran Santo Domingo frente a su promedio; la fuente no tiene regiones). AGR-006 propuesto: la metodología estacional no está definida.

| ID del KPI | Nombre del KPI | Unidad |
|---|---|---|
| **AGR-001** | Average Agricultural Price (Precio agrícola promedio) | DOP / unidad |
| **AGR-002** | MoM Price Change % (Variación mensual del precio) | % |
| **AGR-003** | YoY Price Change % (Variación interanual del precio) | % |
| **AGR-004** | YTD Price Change % (Variación acumulada del año del precio) | % |
| **AGR-005** | Price Volatility (Volatilidad del precio) | % |
| **AGR-006** | Seasonal Price Index (Índice estacional de precios) | Índice |
| **AGR-007** | Regional Price Difference % (Diferencia regional de precio) | % |

Los productos potenciales incluyen:

```text
Arroz
Plátano
Guineo
Pollo
Huevos
Habichuelas
Papas
Tomates
Cebollas
Ajo
```

La lista final de productos dependerá de la disponibilidad en las fuentes.

Dimensiones potenciales:

```text
Fecha
Producto
Unidad
Mercado
Municipio
Provincia
Región
```

Conjunto de datos candidato:

```text
gold.agricultural_price_metrics
```

---

# 15. KPI de energía y electricidad

**Estado de validación:** validado (2026-10-24) contra el *Informe de Desempeño de las Empresas Eléctricas Estatales* del Ministerio de Energía y Minas (MEM), libro anexo de julio de 2026 (hojas `EDE's` y `Nuevo Regimen tarifario`). El anexo trae la historia mensual completa de las tres distribuidoras estatales (Edenorte, Edesur, Edeeste) desde 2009 y las tarifas reguladas fijadas por resoluciones de la SIE desde 2020. Oro cubre de enero de 2020 a julio de 2026 (tarifas hasta septiembre de 2026). El precio medio de venta concilia con el informe en PDF del MEM de mayo de 2026 (Edenorte RD$10.13/kWh, Edesur RD$10.51/kWh).

| ID del KPI | Nombre del KPI | Unidad | Granularidad | Conjunto de datos Oro | Estado |
|---|---|---|---|---|---|
| **ENE-001** | Electricity Tariff, applied (Tarifa eléctrica aplicada) | RD$ por kWh, RD$/mes, RD$/kW-mes | Mes (resoluciones trimestrales) × tarifa × concepto × distribuidora | `gold.electricity_tariff_monthly` | Validado |
| **ENE-002** | Reference vs Applied Tariff Gap % (Brecha entre tarifa de referencia y aplicada) | % | Igual que ENE-001 | `gold.electricity_tariff_monthly` | Validado |
| **ENE-003** | Typical Residential Bill, BTS-1, 200 and 300 kWh (Factura residencial típica) | RD$/mes | Mes × distribuidora × consumo | `gold.electricity_bts1_bill` | Validado |
| **ENE-004** | Typical Bill YoY % (Factura típica, variación interanual) | % | Igual que ENE-003 | `gold.electricity_bts1_bill` | Validado |
| **ENE-005** | Average Cost per kWh, distributor average selling price (Costo promedio por kWh, precio medio de venta de la distribuidora) | RD$/kWh | Mes × distribuidora | `gold.electricity_metrics` | Validado |
| **ENE-006** | Average Selling Price MoM % and YoY % (Precio medio de venta, variación mensual e interanual) | % | Mes × distribuidora | `gold.electricity_metrics` | Validado |
| **ENE-007** | Average Purchase Price and Sell–Buy Margin (Precio medio de compra y margen venta-compra) | US¢/kWh | Mes × distribuidora | `gold.electricity_metrics` | Validado |
| **ENE-008** | Energy Losses, month and 12-month rolling (Pérdidas de energía, del mes y acumuladas a 12 meses) | % de la energía comprada | Mes × distribuidora | `gold.electricity_metrics` | Validado |
| **ENE-009** | Collection and CRI, 12-month rolling (Cobranza e índice de recuperación, acumulados a 12 meses) | % | Mes × distribuidora | `gold.electricity_metrics` | Validado |

Definiciones y decisiones sobre la fuente:

- Los borradores originales de ENE-002 (tarifa, variación mensual) y ENE-004 (tarifa, variación acumulada del año) se refinaron: las tarifas reguladas cambian por resolución (trimestral), así que la variación mensual de la tarifa es casi siempre cero. En su lugar se usan la variación interanual de la factura típica (ENE-004) y del precio medio de venta (ENE-006).
- Tarifa **aplicada** = lo que paga el cliente. Tarifa de **referencia** = tarifa basada en costos ("tarifa indexada" antes de octubre de 2021). ENE-002 = (referencia / aplicada − 1) × 100 es una aproximación del subsidio tarifario, no una cifra oficial de subsidio.
- Antes de octubre de 2021 la tarifa aplicada se publica una sola vez para las tres distribuidoras; en Oro se asigna a cada distribuidora.
- Dos períodos tarifarios publicados se solapan (`abr - may 26` y `abr - jun 26`); para abril y mayo de 2026 se usa la columna posterior del archivo.
- ENE-003 = cargo fijo BTS-1 para 101+ kWh + 200 kWh × primer bloque (+ 100 kWh × segundo bloque para 300 kWh). No incluye impuestos ni otros cargos.
- Los indicadores porcentuales se publican como fracciones y se guardan como 0–100.
- Las resoluciones de la SIE (por ejemplo, SIE-079-2026-TF) son la fuente legal de las tarifas pero se publican como PDF escaneados; se usa el anexo del MEM porque es legible por máquina.

Dimensiones: mes, distribuidora (Edenorte, Edesur, Edeeste, Total EDE), tarifa (BTS1, BTS2, BTD, BTH, MTD1, MTD2, MTH), concepto, consumo mensual.

---

# 16. KPI de vivienda y alquileres

Vivienda se clasifica inicialmente como **Fase 2**.

KPI inicial:

| ID del KPI | Nombre del KPI | Unidad | Estado |
|---|---|---|---|
| **HOU-001** | Median Rental Asking Price (Precio mediano de oferta de alquiler) | DOP/mes | Pendiente de validación de la fuente |

Dimensiones potenciales:

```text
Fecha
Tipo de propiedad
Habitaciones
Baños
Municipio
Sector
Región
```

Cálculo potencial:

```text
Precio mediano de oferta de alquiler =
MEDIANA(Anuncios de alquiler comparables)
```

Sin embargo, este KPI solo se implementará si se identifica una fuente de datos confiable, legalmente apropiada y técnicamente sostenible.

El scraping no autorizado queda fuera del alcance del proyecto.

Conjunto de datos candidato:

```text
gold.housing_price_metrics
```

---

# 17. Marco analítico entre dominios

Uno de los objetivos de largo plazo de la plataforma es ir más allá del monitoreo aislado de KPI.

Eventualmente la plataforma debería permitir análisis como:

```text
Petróleo internacional
       ↓
Tipo de cambio
       ↓
Precios internos de combustibles
       ↓
Costos de transporte
       ↓
Precios al consumidor
       ↓
Inflación
```

Otras relaciones analíticas potenciales incluyen:

```text
USD/DOP ↔ Inflación
USD/DOP ↔ Precios de combustibles
USD/DOP ↔ Precios al consumidor

WTI ↔ Precios de combustibles
Brent ↔ Precios de combustibles

Precios de combustibles ↔ Inflación

Precios de alimentos ↔ Inflación

Tasa de política monetaria ↔ Inflación
```

Estas relaciones deben tratarse como hipótesis analíticas por investigar y no como conclusiones predeterminadas.

El proyecto debe distinguir entre:

- Correlación
- Asociación temporal
- Relación con rezago
- Significancia estadística
- Interpretación económica
- Causalidad

No deben hacerse afirmaciones causales basadas solo en un análisis de correlación.

---

# 18. Capa analítica Oro candidata

El catálogo de KPI da la primera indicación de lo que la futura capa Oro podría requerir.

Los conjuntos de datos candidatos iniciales incluyen:

```text
gold/
│
├── inflation_metrics
├── exchange_rate_metrics
├── monetary_policy_metrics
├── fuel_price_metrics
├── oil_market_metrics
├── consumer_price_metrics
├── agricultural_price_metrics
├── energy_price_metrics
├── housing_price_metrics
└── economic_relationship_metrics
```

Estos nombres son **candidatos conceptuales**, no definiciones finales de tablas físicas.

La arquitectura final de Oro se determinará después de:

1. Evaluación de fuentes de datos
2. Perfilado de datos
3. Diccionario de datos
4. Mapeo de origen a destino
5. Arquitectura de la solución
6. Modelado lógico de datos
7. Modelado físico de datos

El proyecto evita deliberadamente crear tablas Oro antes de entender los datos de origen y la granularidad requerida.

---

# 19. Mapeo a paneles

El catálogo de KPI apoyará con el tiempo varias páginas analíticas de paneles.

| Página del panel | Dominios principales |
|---|---|
| **Resumen económico ejecutivo** | Entre dominios |
| **Inflación e IPC** | Inflación |
| **Política monetaria** | Monetario |
| **Mercado cambiario** | Tipo de cambio |
| **Mercado de combustibles y petróleo** | Combustibles + petróleo internacional |
| **Canasta básica y precios al consumidor** | Productos de consumo |
| **Precios agrícolas** | Agricultura |
| **Energía y electricidad** | Energía |
| **Vivienda y costo de vida** | Vivienda |
| **Análisis regional** | Consumo + agricultura + vivienda |
| **Relaciones económicas** | Entre dominios |

La estructura exacta de los paneles puede evolucionar tras la validación de las fuentes y de la granularidad de los datos.

---

# 20. Gobernanza de KPI

Cada KPI del catálogo detallado en Excel contiene los siguientes atributos de gobernanza:

| Campo | Propósito |
|---|---|
| **KPI_ID** | Identificador único y estable |
| **Domain** | Área temática analítica |
| **Business_Question** | Pregunta de negocio que apoya |
| **KPI_Name** | Nombre de la métrica en lenguaje de negocio |
| **Business_Definition** | Significado en lenguaje sencillo |
| **Calculation_Logic** | Cálculo propuesto |
| **Unit** | Unidad de medida |
| **Granularity** | Frecuencia / granularidad analítica |
| **Dimensions** | Dimensiones analíticas requeridas |
| **Required_Data** | Datos mínimos requeridos |
| **Expected_Source** | Fuente candidata |
| **Gold_Dataset** | Conjunto de datos analítico candidato |
| **Dashboard_Page** | Capa de presentación prevista |
| **Priority** | MVP / Fase 2 / Futuro |
| **Validation_Status** | Estado de validación actual |
| **Notes** | Salvedades metodológicas o de implementación |

---

# 21. Estado de validación

Los KPI pueden tener los siguientes estados de validación:

| Estado | Significado |
|---|---|
| **Propuesto** | El KPI se definió, pero la viabilidad de la fuente o de los datos no se ha validado por completo |
| **Pendiente de validación de la fuente** | El KPI depende de identificar o validar una fuente apropiada |
| **Validado** | Se validaron los datos requeridos, la metodología y la fuente |
| **Diferido** | El KPI se pospuso de manera intencional |

En esta etapa inicial, muchos KPI permanecían como **Propuestos**.

Eso es intencional.

El proyecto no debe marcar un KPI como validado hasta que se confirmen sus datos requeridos y su metodología de cálculo.

---

# 22. Principios de cálculo

Los cálculos de KPI deben seguir varios principios comunes.

## 22.1 Variación porcentual

Variación genérica entre períodos:

```text
Variación porcentual =
(Valor actual / Valor anterior - 1) × 100
```

---

## 22.2 Variación interanual

```text
Interanual % =
(Valor actual / Valor del mismo período del año anterior - 1) × 100
```

---

## 22.3 Variación acumulada del año

```text
Acumulada del año % =
(Valor actual / Último valor comparable del año anterior - 1) × 100
```

La observación de referencia exacta debe definirse para cada dominio.

---

## 22.4 Media móvil

```text
Media móvil =
PROMEDIO(Valor en la ventana móvil definida)
```

Ejemplos:

```text
Media móvil de 30 días
Media móvil de 4 semanas
Media móvil de 12 semanas
```

---

## 22.5 Volatilidad

Un enfoque candidato es:

```text
Volatilidad =
DESVEST(Retornos periódicos en la ventana móvil definida)
```

La metodología específica se determinará según:

- La frecuencia de los datos
- El número de observaciones
- La interpretación de negocio
- La cobertura histórica

---

## 22.6 Puntos básicos

Para los cambios en tasas de interés:

```text
1 punto porcentual = 100 puntos básicos
```

Ejemplo:

```text
7.00% → 6.75%

Cambio = -0.25 puntos porcentuales
       = -25 puntos básicos
```

---

# 23. Granularidad y dimensiones de los datos

Cada dominio opera con una granularidad natural distinta.

Ejemplos:

| Dominio | Granularidad esperada |
|---|---|
| Inflación | Mes × categoría del IPC |
| Tipo de cambio | Fecha × moneda × tipo de tasa |
| Política monetaria | Fecha de vigencia × tasa |
| Combustibles | Semana × tipo de combustible |
| Petróleo | Fecha × referencia (*benchmark*) |
| Productos de consumo | Fecha × producto × tienda × ubicación |
| Agricultura | Fecha × producto × mercado/ubicación |
| Electricidad | Período × categoría tarifaria |
| Vivienda | Fecha × segmento de propiedad × ubicación |

Estas granularidades son preliminares.

La granularidad final de cada tabla de hechos se definirá durante el modelado de datos.

---

## Dimensiones analíticas compartidas

Las dimensiones compartidas potenciales incluyen:

```text
dim_date
dim_product
dim_location
dim_fuel
dim_source
dim_currency
dim_category
dim_unit
```

Son candidatas conceptuales y todavía no deben interpretarse como tablas físicas finales.

---

# 24. Requerimientos de validación de fuentes

La siguiente fase importante del proyecto validará las fuentes necesarias para calcular estos KPI.

Para cada fuente candidata, el proyecto debe evaluar:

### Identidad de la fuente

- Institución
- Conjunto de datos
- URL / endpoint
- Responsable de los datos

### Método de acceso

- API
- CSV
- Excel
- JSON
- PDF
- Tabla HTML
- Otro mecanismo aprobado

### Características de los datos

- Campos disponibles
- Cobertura histórica
- Frecuencia de actualización
- Granularidad
- Cobertura geográfica
- Unidades
- Tipos de datos

### Viabilidad técnica

- Capacidad de ingesta automatizada
- Requisitos de autenticación
- Límites de frecuencia de consultas
- Estabilidad de la descarga
- Consistencia del esquema
- Viabilidad de ingesta incremental

### Calidad de los datos

- Completitud
- Observaciones faltantes
- Duplicados
- Consistencia histórica
- Consistencia de nombres
- Consistencia de unidades

### Gobernanza

- Disponibilidad pública
- Términos de uso
- Restricciones de uso
- Requisitos de atribución

Luego, la fuente debe recibir una evaluación de viabilidad.

Ejemplo:

| Calificación | Significado |
|---|---|
| **Alta** | Confiable y adecuada para una ingesta automatizada del MVP |
| **Media** | Utilizable, pero requiere transformación adicional o manejo operativo |
| **Baja** | Limitaciones importantes |
| **Diferida** | No es apropiada para el MVP actual |

---

# 25. Definición de terminado

El **catálogo de preguntas de negocio y KPI** se considerará completo para la fase de descubrimiento de negocio cuando:

- Las preguntas de negocio estén documentadas.
- Cada KPI del MVP tenga un identificador único.
- Cada KPI tenga una definición de negocio.
- Se proponga la lógica de cálculo.
- Se documenten las unidades.
- Se documente la granularidad esperada.
- Se identifiquen las dimensiones requeridas.
- Se identifiquen los datos de origen requeridos.
- Se identifiquen las fuentes candidatas.
- Se defina la prioridad del KPI.
- Se documente el estado de validación.
- Se mapeen los conjuntos de datos Oro candidatos.
- Se mapeen las páginas de panel candidatas.
- Se documenten las principales limitaciones metodológicas.
- El catálogo detallado en Excel esté almacenado en el repositorio.
- La documentación en Markdown esté almacenada en el repositorio.

El catálogo puede seguir evolucionando después de la evaluación de fuentes de datos.

---

# 26. Próximos pasos

La secuencia actual de documentación del proyecto es:

```text
01 — Documento de requerimientos de negocio
              COMPLETO
                  ↓
02 — Acta del proyecto
              COMPLETO
                  ↓
03 — Preguntas de negocio y catálogo de KPI
              ACTUAL
                  ↓
04 — Evaluación de fuentes de datos
              SIGUIENTE
                  ↓
05 — Diccionario de datos
                  ↓
06 — Mapeo de origen a destino
                  ↓
07 — Arquitectura de la solución
                  ↓
08 — Modelo de datos lógico y físico
                  ↓
09 — Reglas de calidad de datos y contratos de datos
                  ↓
10 — Configuración del entorno Databricks
                  ↓
11 — Capa Bronce
                  ↓
12 — Capa Plata
                  ↓
13 — Capa Oro
                  ↓
14 — Flujos de trabajo de Databricks
                  ↓
15 — Monitoreo y calidad de datos
                  ↓
16 — Databricks SQL
                  ↓
17 — Panel de Databricks
                  ↓
18 — Power BI
                  ↓
19 — Pruebas y validación
                  ↓
20 — Hallazgos de negocio
                  ↓
21 — Publicación del portafolio
```

El siguiente entregable inmediato es:

```text
04_Data_Source_Assessment
```

La evaluación de fuentes de datos determinará si los datos que exige el catálogo de KPI están realmente disponibles, son confiables, tienen historia suficiente y son técnicamente adecuados para la ingesta.

Solo después de entender la viabilidad de las fuentes debe el proyecto cerrar su arquitectura física y comenzar la implementación en Databricks.

> **Nota:** esta secuencia refleja el plan original de la fase de descubrimiento. El estado actual del proyecto se resume en [`README.md`](README.md).

---

## Historial del documento

| Versión | Fecha | Descripción | Autor |
|---|---|---|---|
| **1.0** | Septiembre de 2026 | Versión inicial de las preguntas de negocio y el catálogo de KPI | Stanly Fernandez |

---

## Documentación relacionada del proyecto

| Documento | Formato | Estado |
|---|---|---|
| `01_Business_Requirements_Document` | DOCX / Markdown | Borrador |
| `02_Project_Charter` | DOCX / Markdown | Borrador |
| `03_Business_Questions_KPI_Catalog` | XLSX / Markdown | Borrador |
| `04_Data_Source_Assessment` | Por definir | Siguiente |
| `05_Data_Dictionary` | Por definir | Planificado |
| `06_Source_to_Target_Mapping` | Por definir | Planificado |
| `07_Solution_Architecture` | Por definir | Planificado |
| `08_Data_Model` | Por definir | Planificado |
| `09_Data_Quality_Rules` | Por definir | Planificado |

---

## Principio de documentación del repositorio

El repositorio sigue el principio:

> **Primero el negocio. Segundo los datos. Tercero la arquitectura. Cuarto la implementación.**

El objetivo no es solo demostrar que se puede construir un pipeline.

El objetivo es demostrar por qué existe el pipeline, qué preguntas de negocio apoya, cómo se gobiernan sus datos, cómo se calculan sus métricas y cómo se puede confiar en los resultados analíticos finales.

---

**RD Economic & Financial Intelligence Platform**  
*Proyecto de portafolio de ingeniería de datos e inteligencia de negocios de extremo a extremo*
