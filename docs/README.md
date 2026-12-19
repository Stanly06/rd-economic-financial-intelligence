<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

# Documentación del proyecto

Este directorio contiene la documentación de negocio, funcional, de datos, de arquitectura y técnica de la **Plataforma de Inteligencia Económica y Financiera de la República Dominicana** (*RD Economic & Financial Intelligence Platform*).

La documentación sigue el ciclo de vida completo del proyecto: desde el descubrimiento del negocio y la evaluación de las fuentes de datos hasta la ingeniería de datos, la analítica, la orquestación y la inteligencia de negocios.

> Los documentos 01 a 04 (requisitos, acta, catálogo de KPI y evaluación de fuentes) están redactados en inglés. Esta página, [`powerbi/`](../powerbi/README.md), [`web/`](../web/README.md), el [detalle técnico](05_Detalle_Tecnico.md) y el [ADR de arquitectura](architecture/01_ADR_Almacenamiento_y_Gobierno.md) están disponibles en español; la versión en inglés de cada uno se enlaza arriba.

---

## Hoja de ruta de la documentación

| # | Documento | Estado |
|---|---|---|
| 01 | [Documento de requisitos de negocio](01_Business_Requirements_Document.md) | Completo |
| 02 | [Acta del proyecto](02_Project_Charter.md) | Completo |
| 03 | [Preguntas de negocio y catálogo de KPI](03_Business_Questions_KPI_Catalog.md) | Completo |
| 04 | [Evaluación de fuentes de datos](04_Data_Source_Assessment.md) | Completo |
| 05 | Diccionario de datos | Planificado: las descripciones de tablas y columnas de Plata y Oro ya están guardadas en Unity Catalog |
| 06 | Mapeo origen-destino | Planificado: los mapeos están implementados y comentados en cada notebook de Plata |
| 07 | Arquitectura de la solución | En curso: publicados el [diagrama de arquitectura (ES/EN)](architecture/) y el [ADR de almacenamiento y gobierno](architecture/01_ADR_Almacenamiento_y_Gobierno.md) |
| 08 | Modelo de datos lógico y físico | Planificado |
| 09 | Reglas de calidad de datos y contratos de datos | En curso: las reglas se aplican en cada carga de Plata (`quality.dq_rule_results`, `quality.dq_rejected_records`, restricciones de Delta); falta el documento formal |
| 10 | [Configuración del entorno de Databricks](../src/setup/) | Completo: Unity Catalog, esquemas, Volúmenes y carpetas de aterrizaje validados |
| 11 | [Capa Bronce](../src/bronze/) | Completa: 6 fuentes con descarga automática e ingesta incremental con Auto Loader |
| 12 | [Capa Plata](../src/silver/) | Completa: 6 fuentes tipadas, validadas y conciliadas (Bronce = Plata + rechazados + reemplazados) |
| 13 | [Capa Oro](../src/gold/) | Completa: familias de KPI FX, INF, COL, FUEL, CON, ENE y AGR |
| 14 | [Workflows de Databricks](../resources/jobs/) | Completo: `rd_economic_medallion_pipeline` (26 tareas, 6 cadenas paralelas, cada lunes a las 7:07) y `rd_mem_electricity_weekly` (condicional) |
| 15 | Monitoreo y calidad de datos | En curso: resultados de reglas registrados en cada ejecución, `quality.source_availability` para caídas de las fuentes y alertas por correo ante fallos |
| 16 | Analítica con Databricks SQL | Planificado |
| 17 | Panel de Databricks | Planificado |
| 18 | [Panel de Power BI](../powerbi/) | Completo: 7 páginas (Tipo de cambio, Inflación, Tipo de cambio vs. inflación, Costo de vida, Combustibles, Precios al consumidor y Electricidad) |
| 19 | Pruebas y validación | En curso: cada familia de KPI Oro está conciliada con los valores que publica la institución de origen |
| 20 | Hallazgos de negocio | En curso: los hallazgos sobre los datos se documentan por fuente en este archivo |
| 21 | Publicación del portafolio | Completa: [plataforma web en vivo (ES/EN)](https://stanly06.github.io/rd-intelligence/), [portafolio](https://stanly06.github.io/) y [recorrido completo en video](https://youtu.be/-aDD3cYoCOU) |

---

# Fase actual del proyecto

## Operación, documentación y publicación

Las seis fuentes oficiales funcionan de punta a punta (descarga automática → Bronce → Plata → Oro) en un solo Job semanal de Lakeflow, y la capa Oro alimenta la plataforma web bilingüe y el informe de Power BI. El proyecto ya está en operación: el Job semanal mantiene los datos al día y el trabajo pendiente es la documentación formal de los datos.

**Última actualización:** noviembre de 2026

**Próximos hitos:**

- Redactar `05_Data_Dictionary`, `06_Source-to-Target_Mapping`, `08_Logical_Physical_Data_Model` y `09_Data_Quality_Rules` a partir de los notebooks implementados y los metadatos de Unity Catalog.
- Conseguir más historia de Pro Consumidor (solo está publicado de julio a septiembre de 2026), necesaria para los KPI interanuales, acumulados y de volatilidad.
- Definir la metodología de AGR-006 (índice estacional).
- Construir la analítica y el panel de Databricks SQL (16 y 17).

## Resultados del descubrimiento y perfilado de datos

| Conjunto de datos / Fuente | Estado | Evidencia y próxima validación |
|---|---|---|
| BCRD: tipo de cambio USD/DOP | Validado; pipelines implementados | Serie diaria desde 1991 descargada automáticamente; la variación acumulada del año concilia con el BCRD en 2,506 de 2,506 días comparables |
| BCRD: IPC, grupos del IPC, IPC subyacente, regiones del IPC, canasta familiar por quintil y región | Validado; pipelines implementados | Seis libros de Excel procesados en cinco tablas Plata mensuales con 0 rechazos; la inflación calculada concilia con los valores publicados por el BCRD |
| MICM: precios de combustibles | Validado; pipelines implementados | El XLSX es la fuente de referencia (el CSV es el XLSX redondeado a pesos enteros, 0 diferencias en 19,184 valores); cero significa no publicado; cuatro semanas de diciembre de 2023 publicadas dos veces se resolvieron con el bloque más reciente |
| Pro Consumidor: precios al consumidor | Validado para julio a septiembre de 2026; pipelines implementados | Se usa el XLSX (el CSV viene mal formado); 30 filas con años fuera del período del informe se rechazan; con solo 3 meses y sin geografía, los KPI interanuales, acumulados, de volatilidad y regionales aún no se pueden calcular |
| MEM: electricidad (anexo de las distribuidoras) | Validado; pipelines implementados | El precio medio de venta concilia con el informe mensual del MEM (mayo de 2026) |
| Ministerio de Agricultura: precios agrícolas | Validado; pipelines implementados (AGR-001 a AGR-005 y AGR-007) | Archivos mayoristas y minoristas (ago 2017 – sep 2026); Excel vs. CSV: 0 diferencias en 367,475 celdas; AGR-006 pendiente de una metodología |
| EIA: WTI / Brent | No iniciado | Solo como factor externo bajo la gobernanza "RD primero" |

**Documentación técnica:**
- [MICM, precios de combustibles: descubrimiento y perfilado de datos](../profiling/micm/README.md)
- [Pro Consumidor, precios al consumidor: descubrimiento y perfilado de datos](../profiling/proconsumidor/README.md)
- [Ministerio de Agricultura, precios agrícolas: descubrimiento y perfilado de datos](../profiling/agriculture/README.md)

### Estado de la infraestructura del Lakehouse en Databricks

**Entorno:** Databricks Free Edition  
**Estado de implementación:** infraestructura inicial implementada y validada.

Se verificaron correctamente los siguientes componentes:

- Unity Catalog: `rd_economic_intelligence`
- Esquemas: `bronze`, `silver`, `gold`, `metadata`, `quality`
- Volúmenes de datos crudos de Unity Catalog: `bcrd_raw`, `micm_raw`, `proconsumidor_raw`, `agriculture_raw`
- Carpetas de aterrizaje de datos crudos para tipo de cambio y IPC del BCRD, política monetaria, combustibles del MICM, precios al consumidor de Pro Consumidor y precios minoristas y mayoristas del Ministerio de Agricultura.

**Resultado de la validación:** todas las comprobaciones de infraestructura se superaron.

**Implementación en GitHub:** [notebooks de configuración de Databricks](../src/setup/)

**Importante:** la validación de infraestructura confirma que existen el catálogo, los esquemas, los Volúmenes y las carpetas de aterrizaje. No confirma que los conjuntos de datos de origen se hayan ingerido ni que los pipelines de Bronce, Plata y Oro estén operativos.

### Estado de la capa Bronce

**Estado de implementación:** primer pipeline de Bronce implementado y verificado en desarrollo.

| Pipeline | Tabla destino | Resultado |
|---|---|---|
| [01_BCRD_Exchange_Rates_Bronze](../src/bronze/01_BCRD_Exchange_Rates_Bronze.ipynb) | `rd_economic_intelligence.bronze.bcrd_exchange_rates_daily` | Dos formatos capturados como texto: `daily_since_1991` (`TASA_DOLAR_REFERENCIA_MC.xlsx`, hoja `Diaria`, 8,990 filas, descarga automática) e `historico_5y` (exportación manual, 1,253 filas). Verificaciones observacionales: una fila de origen con compra > venta (1991-01-25) |

Reglas de diseño aplicadas:

- Se conservan los valores de origen; solo los nombres de columna se convierten a snake_case compatible con Delta, con el mapeo documentado en el notebook.
- Cada fila lleva metadatos de linaje: archivo de origen, ruta, hoja, número de fila en el origen, tamaño y fecha de modificación del archivo, período del informe, ID del lote y marca de tiempo de ingesta.
- Un contrato estructural detiene la carga si cambia el formato del archivo del BCRD.
- En Bronce las verificaciones de calidad son observacionales: reportan y nunca filtran.
- Incremental con Auto Loader: cada libro archivado en `bcrd_raw/exchange_rates/<yyyy>/<mm>/` se registra una sola vez (`bronze.bcrd_exchange_rates_files`) y se captura como una instantánea. Al repetir la ejecución no se captura nada nuevo. Cada archivo del BCRD cubre solo los últimos cinco años; conservar todas las instantáneas permite que la historia crezca más allá de esa ventana.

**Hallazgo técnico:** el cómputo serverless de Databricks Free Edition no incluye `openpyxl`, que pandas necesita para leer archivos `.xlsx`. Todos los notebooks de ingesta basados en Excel instalan una versión fija (`openpyxl==3.1.5`) en su primera celda de código.

**Importante:** esto es una implementación de desarrollo, no un pipeline de producción. La carga incremental con Auto Loader está implementada para todos los pipelines de Bronce (módulo compartido `src/shared/ingestion.py`).

### Estado de la capa Plata

**Estado de implementación:** primera transformación de Plata implementada y verificada en desarrollo.

| Pipeline | Tabla destino | Resultado |
|---|---|---|
| [01_BCRD_Exchange_Rates_Silver](../src/silver/01_BCRD_Exchange_Rates_Silver.ipynb) | `rd_economic_intelligence.silver.bcrd_exchange_rates_daily` | 8,989 filas (1991-01-02 a 2026-10-23), una por día hábil; 1 rechazada (compra > venta el 1991-01-25); 1,253 reemplazadas; conciliación superada (10,243 = 8,989 + 1 + 1,253). `rates_match_across_snapshots`: 1 de 1,253 fechas solapadas difiere (2026-03-06, compra 60.3088 vs. 60.308) |

Reglas de diseño aplicadas:

- Columnas de negocio tipadas: `rate_date` (DATE), `buy_rate` y `sell_rate` (DECIMAL(10,4)), más `spread` y `mid_rate` derivadas. Las tasas están en DOP por 1 USD.
- Los valores oficiales de apreciación/depreciación del BCRD se guardan solo como columnas de referencia `bcrd_*_ref_pct`. Usan el método recíproco y el signo opuesto al de una variación convencional (decisión de KPI D1).
- Reglas obligatorias: fecha válida, tasas de compra y venta positivas, tasa de compra no mayor que la de venta y una fila por fecha. Las filas que fallan van a `quality.dq_rejected_records`; nunca se descartan en silencio.
- Las restricciones de la tabla Delta (`NOT NULL` y `CHECK`) protegen la tabla de futuras escrituras inválidas.
- Cada ejecución registra los resultados de las reglas en `quality.dq_rule_results`. Las descripciones de tablas y columnas se guardan en Unity Catalog.
- Patrón de carga: recarga completa desde todas las instantáneas de Bronce (idempotente). Para cada fecha gana el archivo archivado más reciente; la misma fecha en un archivo más antiguo queda como `superseded_by_newer_file` (observacional). Conciliación: Bronce = Plata + rechazados + reemplazados (verificada con dos instantáneas: 2,506 = 1,253 + 0 + 1,253).

**Hallazgo en los datos:** seis vacíos de cinco días naturales entre tasas publicadas. Todos coinciden con feriados dominicanos en los que el BCRD no publica (Semana Santa de 2022 a 2026 y los días de la Altagracia y de Duarte en enero de 2022). No falta ningún dato. Esto confirma la decisión de KPI D3: las medias móviles cuentan observaciones de días hábiles, no días naturales.

### Estado de la capa Oro

**Estado de implementación:** primer modelo de KPI de Oro implementado y verificado en desarrollo. El pipeline USD/DOP ya corre de punta a punta: crudo → Bronce → Plata → Oro.

| Pipeline | Tabla destino | Granularidad | KPI | Filas |
|---|---|---|---|---|
| [01_BCRD_Exchange_Rates_Gold](../src/gold/01_BCRD_Exchange_Rates_Gold.ipynb) | `gold.exchange_rate_metrics` | Fecha × par de monedas × tipo de tasa | FX-001, FX-002, FX-003, FX-006, FX-007, FX-008, FX-009 | 17,978 |
| [01_BCRD_Exchange_Rates_Gold](../src/gold/01_BCRD_Exchange_Rates_Gold.ipynb) | `gold.exchange_rate_monthly_metrics` | Mes × par de monedas × tipo de tasa | FX-004, FX-005, FX-006 de cierre de mes | 860 |

Los KPI diarios y mensuales viven en tablas separadas para que las herramientas de BI nunca agreguen valores mensuales sobre filas diarias.

Resultados de la validación (todos superados):

- El número de filas es igual a Plata × 2 tipos de tasa; una fila por fecha, par de monedas y tipo de tasa.
- Los valores de media móvil y de 52 semanas son NULL exactamente cuando su ventana está incompleta (decisión de KPI D4).
- El mínimo de 52 semanas nunca supera al máximo, y toda tasa cae dentro de su rango de 52 semanas.
- **Conciliación con los valores oficiales del BCRD:** nuestra variación acumulada del año, reexpresada con el método recíproco del BCRD, coincide con la apreciación/depreciación acumulada que publica el BCRD en **2,506 de 2,506** días comparables (tolerancia de 0.15 puntos por el redondeo a un decimal del BCRD). Esto confirma la lógica de cálculo y la convención de signo de la decisión D1.

**Cambio de fuente (descarga automática):** la historia ahora proviene del archivo diario del BCRD desde 1991; la exportación de cinco años (2021-09-20 a 2026-09-18) permanece en Bronce y sigue aportando los valores de referencia de apreciación/depreciación del BCRD para la conciliación.

**Hallazgo en los datos (exportación de cinco años):** el extracto empieza el 2021-09-20 y termina el 2026-09-18, así que el primer y el último mes no cubren un mes completo. Se marcan con `is_partial_month` para que los paneles los rotulen como acumulados del mes. Las ventanas completas de 52 semanas empiezan el 2022-09-19 y los valores interanuales completos, en septiembre de 2022.

### Pipelines de IPC y canasta familiar

**Estado de implementación:** implementados y verificados en desarrollo.

| Capa | Notebook | Salida | Resultado |
|---|---|---|---|
| Bronce | [02_BCRD_CPI_Bronze](../src/bronze/02_BCRD_CPI_Bronze.ipynb) | `bronze.bcrd_cpi_raw_rows` | 6 libros capturados tal como se publican (descarga automática desde URL estables del BCRD: 2 `.xlsx` y 4 `.xls` antiguos leídos con `xlrd`); registro de Auto Loader `bronze.bcrd_cpi_files`, una instantánea por libro; Plata usa la más reciente por conjunto de datos (verificado con una segunda instantánea) |
| Plata | [02_BCRD_CPI_Silver](../src/silver/02_BCRD_CPI_Silver.ipynb) | 5 tablas (abajo) | 6,504 registros hasta septiembre de 2026, 0 rechazados, todas las reglas superadas |
| Oro | [02_BCRD_CPI_Gold](../src/gold/02_BCRD_CPI_Gold.ipynb) | `gold.inflation_metrics` | 5,586 filas, INF-001 a INF-006; la variación mensual, interanual y acumulada del año concilia con los valores publicados por el BCRD |
| Oro | [03_BCRD_Cost_of_Living_Gold](../src/gold/03_BCRD_Cost_of_Living_Gold.ipynb) | `gold.cost_of_living_metrics` | 918 filas, COL-001 a COL-003 |

Tablas de Plata: `bcrd_cpi_national_monthly` (1984 en adelante), `bcrd_cpi_core_monthly` (2000 en adelante), `bcrd_cpi_groups_monthly` (12 grupos, 1999 en adelante), `bcrd_cpi_regions_monthly` (4 regiones, 2011 en adelante), `bcrd_family_basket_monthly` (quintiles y nacional desde 2018, regiones desde oct. 2020).

Decisiones de diseño:

- **Bronce captura filas, no columnas.** Los libros del BCRD son tablas de presentación (títulos, encabezados de varias filas, el año escrito una vez por bloque, nombres de mes en español, pares índice/variación, notas metodológicas), cada una con un formato distinto. Bronce guarda cada fila tal como se publica; la interpretación del formato ocurre en Plata, en analizadores probados y reutilizables ([`src/shared/bcrd_cpi_parsers.py`](../src/shared/bcrd_cpi_parsers.py)).
- **Reglas obligatorias:** clave de negocio única, valores positivos, meses contiguos por serie y ningún valor que no se pueda interpretar. Plata no se escribe si falla alguna regla obligatoria.
- **Etiquetas de región estandarizadas:** el BCRD escribe "Región Norte" en el archivo del IPC y "Región Norte o Cibao" en el de la canasta; ambas se mapean a `Norte o Cibao` y se conserva la etiqueta de origen.
- **Retropolación marcada:** los valores de quintiles de la canasta anteriores a octubre de 2020 son una retropolación del BCRD (`is_retropolated`).

Conciliación con los valores publicados por el BCRD (todas superadas): variación mensual 5,550/5,550; a 12 meses 808/808; acumulada del año 808/808.

**Hallazgo en los datos:** la canasta familiar es la canasta ENGIH-2018 indexada por el IPC, así que su variación interanual nacional y regional es igual a la inflación del IPC. Los KPI de costo de vida añaden el nivel en DOP y la vista por quintil de ingreso, no una señal de inflación independiente.

### Pipelines de combustibles del MICM y de Pro Consumidor

**Estado de implementación:** implementados y verificados en desarrollo.

| Capa | Notebook | Salida | Resultado |
|---|---|---|---|
| Aterrizaje | [04_MICM_Fuel_Prices_Download](../src/bronze/04_MICM_Fuel_Prices_Download.ipynb) | `bronze.micm_raw/fuel_prices/` | URL vigentes del XLSX y del CSV leídas desde la API CKAN de datos.gob.do; formato validado; contenido nuevo aterrizado mediante `src/shared/acquisition.py`. Primera ejecución: una publicación más reciente del MICM aterrizó como `…-2010-2026__2026-10-24` (877 semanas, datos hasta 2026-10-02); la segunda ejecución la omitió |
| Bronce | [04_MICM_Fuel_Prices_Bronze](../src/bronze/04_MICM_Fuel_Prices_Bronze.ipynb) | `bronze.micm_fuel_prices_raw` | Auto Loader (`*.{xlsx,csv}`), una instantánea por archivo archivado: 872 filas de XLSX + 872 de CSV, con todas las columnas de origen guardadas como JSON. Verificado: una repetición no captura nada; un archivo más nuevo con otro nombre se captura solo y Plata usa únicamente ese (19,096 filas, sin semanas duplicadas) |
| Plata | [04_MICM_Fuel_Prices_Silver](../src/silver/04_MICM_Fuel_Prices_Silver.ipynb) | `silver.micm_fuel_prices_weekly` | 19,096 filas, 22 combustibles, de 2010-01-02 a 2026-08-28; 4 semanas reemplazadas rechazadas |
| Oro | [04_MICM_Fuel_Prices_Gold](../src/gold/04_MICM_Fuel_Prices_Gold.ipynb) | `gold.fuel_price_metrics` | 15,296 filas, FUEL-001 a FUEL-012 |
| Aterrizaje | [05_ProConsumidor_Prices_Download](../src/bronze/05_ProConsumidor_Prices_Download.ipynb) | `bronze.proconsumidor_raw/consumer_prices/` | URL vigentes del informe leídas desde la API CKAN de datos.gob.do; encabezado validado; idéntico al informe de julio a septiembre de 2026 ya archivado, así que se omitió |
| Bronce | [05_ProConsumidor_Prices_Bronze](../src/bronze/05_ProConsumidor_Prices_Bronze.ipynb) | `bronze.proconsumidor_files`, `bronze.proconsumidor_prices_raw` | Auto Loader, una instantánea por libro archivado: 600 filas más el título del período del informe. Verificado: una repetición no captura nada; un segundo informe con el mismo nombre de archivo se captura solo |
| Plata | [05_ProConsumidor_Prices_Silver](../src/silver/05_ProConsumidor_Prices_Silver.ipynb) | `silver.proconsumidor_prices_monthly` | 570 filas, 197 productos, 5 segmentos minoristas; 30 rechazadas (año fuera del período del informe); 21 variantes de etiqueta canonizadas; con dos informes solapados gana el más reciente (570 reemplazadas, conciliación 1,200 = 570 + 60 + 570) |
| Oro | [05_ProConsumidor_Prices_Gold](../src/gold/05_ProConsumidor_Prices_Gold.ipynb) | `gold.consumer_price_metrics` | 461 filas, CON-001 a CON-005 |

Decisiones de diseño:

- **MICM: el XLSX es la referencia.** Todo valor del CSV es igual al valor del XLSX redondeado a pesos enteros (0 diferencias mayores de 0.5 en 19,184 valores), así que el CSV pierde precisión. El CSV se conserva en Bronce para una conciliación observacional.
- **Las semanas de precios del MICM** se reconstruyen a partir de `DIA DESDE`, `DIA HASTA` y una etiqueta de mes que a veces es el mes de inicio, a veces el de fin, y trae errores de escritura ([`src/shared/micm_parsers.py`](../src/shared/micm_parsers.py)). Los vacíos (3) y solapamientos (3) del origen se reportan, no se alteran.
- **Los precios en cero del MICM** significan "no publicado" (NULL, `is_published = false`) y se excluyen de los KPI.
- **Años anómalos de Pro Consumidor** (2027 a 2041 en un informe de julio a septiembre de 2026): se rechazan, no se corrigen.
- **Ingesta incremental de Pro Consumidor:** cada informe trimestral se publica con el mismo nombre de archivo, así que el archivo crudo guarda una carpeta por mes de llegada y Auto Loader sigue los archivos por ruta. Plata se reconstruye desde todas las instantáneas; los meses solapados se toman del informe más reciente (`superseded_by_newer_file`, observacional) y la regla de conciliación pasa a ser Bronce = Plata + rechazados + reemplazados. El CSV se archiva pero no se ingiere (filtro `*.xlsx`).
- **La variación mensual de Pro Consumidor** compara lo mismo con lo mismo por segmento minorista: los segmentos con precio cambian de un mes a otro, así que comparar promedios entre segmentos mezclaría cambios de precio con cambios de muestra.

**Hallazgo en los datos:** los precios de los combustibles estuvieron congelados de agosto a diciembre de 2025 (por ejemplo, la gasolina premium a RD$290 todas las semanas), por lo que en la última semana las variaciones interanual y acumulada del año son idénticas.

### Pipeline de electricidad del MEM

**Estado de implementación:** implementado y verificado en desarrollo (2026-10-24).

| Capa | Notebook | Salida | Resultado |
|---|---|---|---|
| Aterrizaje | [06_MEM_Electricity_Download](../src/bronze/06_MEM_Electricity_Download.ipynb) | `bronze.mem_raw/ede_performance/` | Anexo más reciente encontrado mediante el índice de medios del sitio del MEM; se omite si el mismo hash de contenido ya está archivado; estructura validada; escrito en un archivo de solo adición `ede_performance/<yyyy>/<mm>/` (las republicaciones corregidas se conservan como `<nombre>__<fecha>.xlsx`) |
| Bronce | [06_MEM_Electricity_Bronze](../src/bronze/06_MEM_Electricity_Bronze.ipynb) | `bronze.mem_annex_files`, `bronze.mem_electricity_raw_rows` | Auto Loader registra cada archivo nuevo una sola vez; 182 + 39 filas de hoja por instantánea del anexo (julio de 2026). Verificado: una repetición no captura nada y un segundo archivo se captura solo como una instantánea nueva |
| Plata | [06_MEM_Electricity_Silver](../src/silver/06_MEM_Electricity_Silver.ipynb) | `silver.mem_ede_monthly`, `silver.mem_tariffs_quarterly` | 35,446 valores mensuales (2009 a jul. 2026); 4,430 valores de tarifas (29 períodos, 2020 a sep. 2026); todas las reglas obligatorias superadas |
| Oro | [06_MEM_Electricity_Gold](../src/gold/06_MEM_Electricity_Gold.ipynb) | `gold.electricity_metrics`, `gold.electricity_tariff_monthly`, `gold.electricity_bts1_bill` | 316 / 6,822 / 486 filas, ENE-001 a ENE-009, de enero de 2020 a julio de 2026 |

Decisiones de diseño:

- **Elección de la fuente:** las resoluciones tarifarias de la SIE son PDF escaneados; el informe mensual en PDF del MEM tiene texto pero un mes por archivo. El **libro anexo del MEM** trae la historia mensual completa y la tabla de tarifas en formato legible por máquina, así que es la fuente principal. Cada anexo trae toda la historia, por lo que Plata y Oro se reconstruyen desde la instantánea más reciente; las instantáneas anteriores permanecen en Bronce para auditar revisiones.
- **Ingesta incremental:** Auto Loader (`cloudFiles` con `binaryFile`, porque Excel no es un formato nativo de Auto Loader) registra los archivos procesados en un punto de control (`mem_raw/_checkpoints/ede_performance_files/`) y corre con `trigger(availableNow=True)` en serverless, de modo que una ejecución del Job procesa solo los archivos no vistos y se detiene. Luego el libro se interpreta con openpyxl. La captura en Bronce compara el registro de archivos con Bronce, así que una ejecución que falla después de registrar un archivo se completa en la siguiente.
- **Conciliación:** el precio medio de venta coincide con el informe en PDF del MEM de mayo de 2026 (Edenorte RD$10.13/kWh, Edesur RD$10.51/kWh), verificado en Oro.
- **Los períodos tarifarios** se expanden a meses; los períodos solapados `abr - may 26` y `abr - jun 26` se resuelven con la columna posterior. Antes de octubre de 2021 la tarifa aplicada es un solo valor para todas las distribuidoras.
- **La brecha entre tarifa de referencia y tarifa aplicada** se reporta como aproximación del subsidio, no como cifra oficial de subsidio.

**Hallazgo en los datos:** en julio de 2026 una factura BTS-1 de 200 kWh es de unos RD$1,321 (Edenorte) con la tarifa aplicada frente a unos RD$3,412 con la tarifa de referencia; las pérdidas de energía a 12 meses de Edeeste (alrededor de 56 %) son aproximadamente el doble que las de Edenorte y Edesur.

### Pipeline del Ministerio de Agricultura

**Estado de implementación:** implementado y verificado en desarrollo (2026-10-24).

| Capa | Notebook | Salida | Resultado |
|---|---|---|---|
| Aterrizaje | [07_MA_Agricultural_Prices_Download](../src/bronze/07_MA_Agricultural_Prices_Download.ipynb) | `bronze.agriculture_raw/{retail_prices,wholesale_prices}/` | URL vigentes desde datos.gob.do (conjunto CKAN `info`, organización `ministerio-de-agricultura-ma`); minorista `.xls` (rotulado XLSX en el portal), mayorista `.xlsx` y ambos CSV |
| Bronce | [07_MA_Agricultural_Prices_Bronze](../src/bronze/07_MA_Agricultural_Prices_Bronze.ipynb) | `bronze.ma_agri_files`, `bronze.ma_agri_prices_raw` | Auto Loader; 4 archivos, 51,559 filas minoristas y 44,533 mayoristas por formato, guardadas como arreglos de texto JSON |
| Plata | [07_MA_Agricultural_Prices_Silver](../src/silver/07_MA_Agricultural_Prices_Silver.ipynb) | `silver.ma_agri_prices_weekly` | 288,618 precios semanales (minorista 248,778 en 7 mercados, mayorista 39,840), ago. 2017 a sep. 2026, 10 grupos de productos. Rechazados: 7 filas con formato roto, 3 con período inválido, 258 celdas con error de Excel y 2,799 celdas duplicadas (se conserva la fila posterior). Sin cotizar (`0`, `N/D`): 113,706 celdas. Excel vs. CSV: 0 diferencias en 367,475 celdas. La conciliación de filas y celdas se exige antes de escribir |
| Oro | [07_MA_Agricultural_Prices_Gold](../src/gold/07_MA_Agricultural_Prices_Gold.ipynb) | `gold.agri_price_monthly`, `gold.agri_rubro_monthly` | 84,595 / 2,095 filas; AGR-001 a AGR-005 y AGR-007; verificación manual: leche minorista, todos los mercados, septiembre de 2026 = RD$86.10, variación mensual +0.5499 %, idéntica a Oro |

Decisiones de diseño:

- **Excel es la referencia:** el CSV redondea los precios (por ejemplo, 8.129999 → 8.13); ambos se ingieren y se comparan celda por celda.
- **Sin cotizar frente a precio:** `0`, `N/D`, vacío, `-` y `.` significan que el producto no se cotizó en ese mercado y semana (el perfilado mostró entre 12 % y 27 % de ceros por mercado); se cuentan, no se guardan como precios.
- **Diccionarios controlados** (etiquetas de semana, meses, 10 grupos de productos, sinónimos de unidades) en el notebook; los valores fuera de ellos se rechazan o se reportan, nunca se adivinan. Las etiquetas de producto iguales sin distinguir mayúsculas ni espacios reciben una etiqueta canónica; palabras distintas nunca se fusionan.
- **Comparabilidad:** una serie es canal + mercado + producto + unidad. El minorista y el mayorista no se comparan (unidades distintas: libra frente a saco/quintal).
- **AGR-007** se entrega como una diferencia entre *mercados* (siete mercados del Gran Santo Domingo frente a su promedio con igual peso). El origen no trae provincia ni región, por lo que no se hace ninguna afirmación regional. AGR-006 (índice estacional) no se calcula hasta definir una metodología.

### Estado de la orquestación

El Job de Lakeflow `rd_economic_medallion_pipeline` ([definición](../resources/jobs/bcrd_medallion_pipeline.job.json)) ejecuta seis cadenas independientes en paralelo desde la carpeta Git (rama `main`): tipo de cambio del BCRD, IPC del BCRD (y luego costo de vida), combustibles del MICM, Pro Consumidor, electricidad del MEM y Ministerio de Agricultura. Cada cadena empieza con una descarga automática, seguida de Bronce (Auto Loader) → Plata → Oro; una tarea final exporta los datos de la plataforma web (26 tareas de notebook en cómputo serverless). Las tareas de descarga reintentan dos veces; hay alertas por correo ante fallos; máximo una ejecución concurrente; horario cada lunes a las 7:07 (America/Santo_Domingo).

**Disponibilidad de las fuentes.** Una caída de la institución que publica no es un defecto del proyecto: cuando una fuente no responde tras 3 intentos (red o tiempo de espera, certificado TLS inválido, HTTP 5xx), la tarea de descarga termina como `SOURCE_UNAVAILABLE`, agrega una fila a `quality.source_availability` (`source`, `status`, `detail`, `checked_ts`) y la cadena continúa con los datos ya archivados, de modo que el Job termina en verde. Nunca se desactiva la verificación TLS. Los HTTP 4xx (archivo movido o acceso modificado), los cambios de formato y las validaciones fallidas sí hacen fallar la tarea y disparan la alerta por correo.

El Job de Lakeflow `rd_mem_electricity_weekly` ([definición](../resources/jobs/mem_electricity_weekly.job.json)) está **activo**: cada lunes a las 7:23 (America/Santo_Domingo) revisa el sitio del MEM en busca de un anexo nuevo; una tarea condicional (`{{tasks.download_mem_annex.values.downloaded}} == true`) ejecuta Bronce, Plata y Oro solo cuando llegó un archivo nuevo, por lo que las semanas tranquilas cuestan una sola tarea corta.

---

## Entregables completados

Se completaron los siguientes artefactos del proyecto:

### 01 — Documento de requisitos de negocio

Define:

- El problema de negocio
- Los objetivos del proyecto
- El alcance de negocio
- Las partes interesadas
- Los requisitos funcionales
- Los requisitos no funcionales
- Los requisitos analíticos
- El valor de negocio esperado

Archivos:

```text
01_Business_Requirements_Document.docx
01_Business_Requirements_Document.md
```

---

### 02 — Acta del proyecto

Define:

- El propósito del proyecto
- El alcance del proyecto
- Los límites del MVP
- Las fases del proyecto
- Los entregables principales
- Los supuestos
- Las restricciones
- Los riesgos
- Los criterios de éxito

Archivos:

```text
02_Project_Charter.docx
02_Project_Charter.md
```

---

### 03 — Preguntas de negocio y catálogo de KPI

Traduce los requisitos de negocio en preguntas analíticas y KPI medibles.

Los principales dominios analíticos son:

- Inflación e IPC
- Tipo de cambio
- Política monetaria
- Precios de combustibles
- Precios al consumidor
- Precios agrícolas
- Factores internacionales del petróleo
- Electricidad
- Vivienda y alquileres

Archivos:

```text
03_Business_Questions_KPI_Catalog.xlsx
03_Business_Questions_KPI_Catalog.md
```

---

### 04 — Evaluación de fuentes de datos

Evalúa la disponibilidad, la autoridad, la cobertura histórica, la granularidad, el formato, el potencial de automatización y la viabilidad de ingeniería de los conjuntos de datos necesarios para calcular los KPI propuestos.

Archivos:

```text
04_Data_Source_Assessment.xlsx
04_Data_Source_Assessment.md
```

La evaluación también establece la **estrategia de datos "RD primero"** del proyecto.

---

# Estrategia de datos "RD primero"

El sujeto analítico principal de la plataforma es la:

> **República Dominicana**

Por lo tanto, los conjuntos de datos centrales deben describir las condiciones económicas, financieras, de mercado, de precios o de costo de vida de la República Dominicana.

Algunos ejemplos:

```text
IPC dominicano
Inflación dominicana
Tipo de cambio USD/DOP
Tasa de política monetaria dominicana
Precios de combustibles en República Dominicana
Precios al consumidor en República Dominicana
Precios agrícolas en República Dominicana
Tarifas eléctricas dominicanas
Costos de vivienda dominicanos
```

---

## Gobernanza de datos externos

Los conjuntos de datos internacionales no se incluyen solo por ser relevantes para la economía global.

Un conjunto de datos internacional solo puede incorporarse cuando tiene una relación analítica definida con un KPI de la República Dominicana.

Regla de gobernanza:

```text
IF Alcance_Geográfico != "República Dominicana"
AND Rol_de_la_Fuente != "Factor Externo"

THEN

Excluir el conjunto de datos de la plataforma
```

Ejemplo:

```text
WTI / Brent
      ↓
Mercado internacional del petróleo
      ↓
Posible presión externa
      ↓
Precios de combustibles en RD
      ↓
Inflación / costo de vida en RD
```

Por lo tanto, WTI y Brent representan:

```text
Alcance geográfico = Internacional
Rol de la fuente   = Factor externo
```

Nunca deben interpretarse ni presentarse como datos de precios dominicanos.

---

# Fuentes de datos principales

La evaluación actual de fuentes identificó las siguientes fuentes primarias. También se evalúan los conjuntos de la canasta familiar del BCRD como una extensión de costo de vida; cualquier ID de KPI nuevo que resulte requiere una revisión formal del catálogo.

| Institución | Dominio | Alcance geográfico | Rol en el proyecto |
|---|---|---|---|
| Banco Central de la República Dominicana (BCRD) | Inflación / IPC | República Dominicana | Núcleo nacional |
| Banco Central de la República Dominicana (BCRD) | Tipo de cambio USD/DOP | República Dominicana | Núcleo nacional |
| Banco Central de la República Dominicana (BCRD) | Política monetaria | República Dominicana | Núcleo nacional |
| Ministerio de Industria, Comercio y Mipymes (MICM) | Precios de combustibles | República Dominicana | Núcleo nacional |
| Pro Consumidor | Precios al consumidor / canasta básica | República Dominicana | Núcleo nacional |
| Ministerio de Agricultura | Precios agrícolas | República Dominicana | Núcleo nacional |
| Superintendencia de Electricidad (SIE, tarifas) y Ministerio de Energía y Minas (MEM, anexo de desempeño de las distribuidoras) | Tarifas y costos de electricidad | República Dominicana | Fase 2, implementada |
| EIA de EE. UU.: WTI / Brent | Petróleo internacional | Internacional | Factor externo |
| Por definir | Vivienda / alquileres | República Dominicana | Fase 2 / pendiente |

---

# Dominios de datos del MVP

El MVP inicial incluye actualmente:

```text
PLATAFORMA DE INTELIGENCIA ECONÓMICA Y FINANCIERA DE RD
│
├── Inflación e IPC
│      └── BCRD
│
├── Tipo de cambio
│      └── BCRD
│
├── Política monetaria
│      └── BCRD
│
├── Precios de combustibles
│      └── MICM
│
├── Precios al consumidor / canasta básica
│      └── Pro Consumidor
│
├── Precios agrícolas
│      └── Ministerio de Agricultura
│
└── Factor económico externo
       └── WTI / Brent
```

Posibles dominios de la Fase 2:

```text
Electricidad
Vivienda / alquileres
Analítica avanzada entre dominios
```

---

# Actividad actual: perfilado de datos

El proyecto está pasando de:

```text
"¿Qué datos deberían existir?"
```

a:

```text
"¿Cómo se ven realmente los datos?"
```

Los archivos reales de las fuentes se descargarán e inspeccionarán antes de cerrar el diseño de las tablas físicas.

---

## Objetivos del perfilado de datos

Cada conjunto de datos se evaluará en las siguientes dimensiones.

### Esquema

```text
Nombres de columna
Cantidad de columnas
Orden de las columnas
Tipos de datos
Consistencia del esquema
```

### Completitud

```text
Cantidad de filas
Valores nulos
Períodos faltantes
Categorías faltantes
Observaciones incompletas
```

### Unicidad

```text
Filas duplicadas
Observaciones duplicadas
Claves de negocio candidatas
```

### Cobertura temporal

```text
Fecha mínima
Fecha máxima
Frecuencia esperada
Fechas faltantes
Vacíos históricos
```

### Calidad numérica

```text
Valores mínimos
Valores máximos
Promedio
Mediana
Desviación estándar
Ceros inesperados
Valores negativos
Posibles valores atípicos
```

### Calidad categórica

```text
Productos distintos
Regiones distintas
Tiendas distintas
Tipos de combustible distintos
Categorías del IPC distintas
Unidades distintas
```

### Requisitos de estandarización

```text
Normalización de fechas
Normalización de texto
Normalización de productos
Estandarización de unidades
Normalización geográfica
Mapeo de categorías
```

---

# Orden del perfilado de datos

La secuencia de descubrimiento de fuentes sigue la prioridad de negocio y la preparación de cada fuente:

```text
01. BCRD: tipo de cambio USD/DOP [perfilado inicial completado]
02. BCRD: IPC y canasta familiar [validado; pipelines implementados]
03. BCRD: tasa de política monetaria [pendiente de perfilar el archivo de origen]
04. MICM: precios de combustibles dominicanos [validado; pipelines implementados]
05. Pro Consumidor: precios al consumidor / canasta básica [validado para jul–sep 2026; pipelines implementados]
06. Ministerio de Agricultura: precios agrícolas [perfilado preliminar y conciliación completados]
07. EIA: factor externo del petróleo WTI / Brent [pendiente]
```

Los archivos de origen del BCRD ya adquiridos para el perfilado inicial son: USD/DOP, IPC nacional, IPC por grupo de gasto, IPC subyacente, IPC regional, canasta familiar por quintil/nacional y canasta familiar por región. Adquirir los archivos e inspeccionarlos al inicio no implica que todas las verificaciones detalladas de calidad ni los diseños de ingesta incremental estén aprobados.

---

# Flujo de perfilado

Para cada fuente:

```text
Fuente oficial
      ↓
Descargar el conjunto de datos real
      ↓
Conservar el archivo crudo
      ↓
Inspeccionar la estructura del archivo
      ↓
Perfilar el conjunto de datos
      ↓
Identificar problemas de calidad de datos
      ↓
Identificar la clave de negocio candidata
      ↓
Determinar los requisitos de estandarización
      ↓
Documentar los hallazgos
      ↓
Alimentar el diccionario de datos
      ↓
Alimentar el mapeo origen-destino
```

---

# Ciclo de vida del proyecto

El flujo de trabajo completo del proyecto es:

```text
01 — Requisitos de negocio
          ✓
          ↓
02 — Acta del proyecto
          ✓
          ↓
03 — Preguntas de negocio y KPI
          ✓
          ↓
04 — Evaluación de fuentes de datos
          ✓
          ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
     PERFILADO DE DATOS
        ← ACTUAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
          ↓
05 — Diccionario de datos
          ↓
06 — Mapeo origen-destino
          ↓
07 — Arquitectura de la solución
          ↓
08 — Modelo de datos lógico y físico
          ↓
09 — Reglas de calidad y contratos de datos
          ↓
10 — Configuración del entorno de Databricks
          ↓
11 — Capa Bronce
          ↓
12 — Capa Plata
          ↓
13 — Capa Oro
          ↓
14 — Workflows de Databricks
          ↓
15 — Monitoreo y calidad de datos
          ↓
16 — Analítica con Databricks SQL
          ↓
17 — Panel de Databricks
          ↓
18 — Panel de Power BI
          ↓
19 — Pruebas y validación
          ↓
20 — Hallazgos de negocio
          ↓
21 — Publicación del portafolio
```

---

# Arquitectura preliminar del Lakehouse

La implementación objetivo sigue una arquitectura Medallion.

```text
FUENTES OFICIALES DE DATOS
          │
          ▼
       INGESTA
          │
          ▼
┌───────────────────────┐
│        BRONCE         │
│ Datos crudos          │
│ Metadatos de ingesta  │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│         PLATA         │
│ Limpios               │
│ Estandarizados        │
│ Validados             │
│ Sin duplicados        │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│          ORO          │
│ Métricas de negocio   │
│ Modelos de KPI        │
│ Tablas analíticas     │
└──────────┬────────────┘
           │
           ▼
    DATABRICKS SQL
           │
           ├──────────────► Panel de Databricks
           │
           └──────────────► Power BI
```

La implementación física de esta arquitectura solo se cerrará cuando terminen el perfilado y el modelado de datos.

---

# Capa Oro preliminar

Los conjuntos analíticos candidatos son actualmente:

```text
gold.inflation_metrics
gold.exchange_rate_metrics
gold.monetary_policy_metrics
gold.fuel_price_metrics
gold.consumer_price_metrics
gold.agricultural_price_metrics
gold.external_oil_metrics
gold.economic_relationship_metrics
```

Posibles conjuntos de la Fase 2:

```text
gold.energy_price_metrics
gold.housing_price_metrics
```

Estos nombres siguen siendo conceptuales hasta que se cierren el modelo de datos y el mapeo origen-destino.

---

# Gobernanza de la documentación

La documentación del proyecto debe evolucionar junto con la implementación.

Un documento puede clasificarse inicialmente como:

```text
Borrador
```

y luego avanzar por:

```text
Borrador
  ↓
Revisado
  ↓
Validado
  ↓
Final
```

La documentación debe actualizarse cada vez que el perfilado de las fuentes o la implementación revelen información que cambie un supuesto anterior.

---

# Principio del repositorio

> **Primero el negocio. Segundo los datos. Tercero la arquitectura. Cuarto la implementación.**

El proyecto evita a propósito empezar con notebooks o pipelines de Databricks antes de entender los requisitos de negocio y los datos reales.

Ahora aplica un segundo principio de ingeniería:

> **No diseñes pipelines sobre suposiciones. Diséñalos sobre datos validados.**

Por eso:

```text
Requisitos de negocio
        ↓
Preguntas de negocio
        ↓
KPI
        ↓
Evaluación de fuentes
        ↓
Perfilado de datos reales
        ↓
Diccionario de datos
        ↓
Contratos de datos
        ↓
Arquitectura
        ↓
Ingeniería
        ↓
Analítica
```

---

# Próximo hito

## Completar el descubrimiento de fuentes y la evidencia de perfilado

Las prioridades inmediatas son:

1. Obtener informes anteriores de Pro Consumidor para habilitar CON-006 a CON-008, y detalle geográfico para CON-009.
2. Aplicar el mismo patrón de descarga automática a las demás fuentes donde la institución ofrezca una URL estable o una API (BCRD, MICM).
3. Evaluar los conjuntos de precios agrícolas del Ministerio de Agricultura.
4. Perfilar la fuente de la tasa de política monetaria del BCRD y verificar las opciones de extracción incremental de los datos del BCRD.
5. Consolidar esquemas de origen, claves de negocio candidatas, reglas de calidad, notas metodológicas y trazabilidad de KPI como insumos de `05_Data_Dictionary`.

Ningún conjunto de datos está todavía **aprobado para producción**. La aprobación para producción requiere que se revisen el diccionario de datos, el mapeo origen-destino y la arquitectura de la solución.

**Política de GitHub:** se versionan las notas de perfilado, los mapeos, las pruebas y el código; los archivos originales de las fuentes se conservan fuera del repositorio público hasta que se revise la política de publicación de datos y del repositorio.

**Puerta de implementación:** los pipelines se construyen fuente por fuente. Una fuente entra al desarrollo de Bronce solo después de completar su perfilado (el USD/DOP del BCRD fue la primera). La aprobación para producción de cualquier pipeline sigue requiriendo la revisión del diccionario de datos, el mapeo origen-destino y la arquitectura de la solución.

---

## Estado del proyecto

```text
Descubrimiento de negocio ██████████  COMPLETO
Evaluación de fuentes     ██████████  COMPLETO
Perfilado de datos        ██████░░░░  EN CURSO (ilustrativo)
Modelado de datos         ░░░░░░░░░░  PLANIFICADO
Ingeniería en Databricks  ███████░░░  EN CURSO (BCRD, MICM, Pro Consumidor de punta a punta + Job)
Analítica y BI            ████░░░░░░  EN CURSO (informe de Power BI, 7 páginas)
```

---

**Plataforma de Inteligencia Económica y Financiera de la República Dominicana** (*RD Economic & Financial Intelligence Platform*)

*Proyecto de portafolio de ingeniería de datos e inteligencia de negocios de punta a punta*
