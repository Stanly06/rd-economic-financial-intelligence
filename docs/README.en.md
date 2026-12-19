<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

# Project Documentation

This directory contains the business, functional, data, architecture, and technical documentation for the **RD Economic & Financial Intelligence Platform**.

The documentation follows the complete project lifecycle, from business discovery and data-source assessment to data engineering, analytics, orchestration, and business intelligence implementation.

---

## Project Documentation Roadmap

| # | Document | Status |
|---|---|---|
| 01 | [Business Requirements Document](01_Business_Requirements_Document.md) | Complete |
| 02 | [Project Charter](02_Project_Charter.md) | Complete |
| 03 | [Business Questions & KPI Catalog](03_Business_Questions_KPI_Catalog.md) | Complete |
| 04 | [Data Source Assessment](04_Data_Source_Assessment.md) | Complete |
| 05 | Data Dictionary | Planned — table and column descriptions already stored in Unity Catalog for the Silver and Gold tables |
| 06 | Source-to-Target Mapping | Planned — the mappings are implemented and commented in each Silver notebook |
| 07 | Solution Architecture | In progress — [architecture diagram (EN/ES)](architecture/) and [Storage & Governance ADR](architecture/01_Storage_and_Governance_ADR.md) published |
| 08 | Logical & Physical Data Model | Planned |
| 09 | Data Quality Rules & Data Contracts | In progress — rules enforced in every Silver load (`quality.dq_rule_results`, `quality.dq_rejected_records`, Delta constraints); formal document pending |
| 10 | [Databricks Environment Setup](../src/setup/) | Complete — Unity Catalog, schemas, volumes and landing folders validated |
| 11 | [Bronze Layer](../src/bronze/) | Complete — 6 sources with automatic download and Auto Loader incremental ingestion |
| 12 | [Silver Layer](../src/silver/) | Complete — 6 sources typed, validated and reconciled (Bronze = Silver + rejected + superseded) |
| 13 | [Gold Layer](../src/gold/) | Complete — FX, INF, COL, FUEL, CON, ENE and AGR KPI families |
| 14 | [Databricks Workflows](../resources/jobs/) | Complete — `rd_economic_medallion_pipeline` (26 tasks, 6 parallel chains, every Monday 07:07) and `rd_mem_electricity_weekly` (conditional) |
| 15 | Monitoring & Data Quality | In progress — rule results logged per run, `quality.source_availability` for publisher outages, e-mail alerts on failure |
| 16 | Databricks SQL Analytics | Planned |
| 17 | Databricks Dashboard | Planned |
| 18 | [Power BI Dashboard](../powerbi/) | Complete — 7 pages: FX, Inflation, FX vs Inflation, Cost of Living, Fuel, Consumer Prices, Electricity |
| 19 | Testing & Validation | In progress — every Gold KPI family reconciled with values published by the source institution |
| 20 | Business Insights | In progress — data findings documented per source in this file |
| 21 | Portfolio Publication | Complete — [live web platform (ES/EN)](https://stanly06.github.io/rd-intelligence/), [portfolio](https://stanly06.github.io/) and [full video walkthrough](https://youtu.be/-aDD3cYoCOU) |

---|---|---|
| 01 | [Business Requirements Document](01_Business_Requirements_Document.md) | Complete |
| 02 | [Project Charter](02_Project_Charter.md) | Complete |
| 03 | [Business Questions & KPI Catalog](03_Business_Questions_KPI_Catalog.md) | Complete |
| 04 | [Data Source Assessment](04_Data_Source_Assessment.md) | Complete |
| 05 | Data Dictionary | Planned |
| 06 | Source-to-Target Mapping | Planned |
| 07 | Solution Architecture | Planned |
| 08 | Logical & Physical Data Model | Planned |
| 09 | Data Quality Rules & Data Contracts | Planned |
| 10 | Databricks Environment Setup | In Progress — Initial infrastructure validated |
| 11 | Bronze Layer | In Progress — BCRD, MICM and Pro Consumidor implemented in development |
| 12 | Silver Layer | In Progress — BCRD, MICM and Pro Consumidor implemented in development |
| 13 | Gold Layer | In Progress — FX, INF, COL, FUEL and CON KPIs implemented in development |
| 14 | Databricks Workflows | In Progress — main Lakeflow Job (17 tasks, 5 parallel chains) + scheduled weekly electricity job |
| 15 | Monitoring & Data Quality | Planned |
| 16 | Databricks SQL Analytics | Planned |
| 17 | Databricks Dashboard | Planned |
| 18 | Power BI Dashboard | In Progress — report built (7 pages: FX, Inflation, FX vs Inflation, Cost of Living, Fuel, Consumer, Electricity) |
| 19 | Testing & Validation | Planned |
| 20 | Business Insights | Planned |
| 21 | Portfolio Publication | Planned |

---

# Current Project Phase

## Operation, Documentation & Publication

All six official sources run end to end (automatic download → Bronze → Silver → Gold) in one weekly Lakeflow Job, and the Gold layer feeds the bilingual web platform and the Power BI report. The project is now in operation: the weekly job keeps the data current, and the remaining work is the formal data documentation.

**Last update:** November 2026

**Next milestones:**

- Write `05_Data_Dictionary`, `06_Source-to-Target_Mapping`, `08_Logical_Physical_Data_Model` and `09_Data_Quality_Rules` from the implemented notebooks and Unity Catalog metadata.
- Obtain more Pro Consumidor history (only July–September 2026 is published), needed for YoY, YTD and volatility KPIs.
- Define the methodology for AGR-006 (seasonal index).
- Build the Databricks SQL analytics and dashboard (16–17).

## Data Discovery & Profiling Results

| Dataset / Source | Status | Evidence and next validation |
|---|---|---|
| BCRD — USD/DOP Exchange Rates | Validated; pipelines implemented | Daily series since 1991 downloaded automatically; YTD change reconciles with BCRD on 2,506 of 2,506 comparable days |
| BCRD — CPI, CPI Groups, Core CPI, CPI Regions, Family Basket by Quintile and Region | Validated; pipelines implemented | Six workbooks parsed into five monthly Silver tables with 0 rejects; calculated inflation reconciles with BCRD published values |
| MICM — Fuel Prices | Validated; pipelines implemented | XLSX authoritative (CSV = XLSX rounded to whole pesos, 0 differences on 19,184 values); zero = not published; four December 2023 weeks published twice resolved to the later block |
| Pro Consumidor — Consumer Prices | Validated for Jul–Sep 2026; pipelines implemented | XLSX used (CSV malformed); 30 rows with years outside the report period rejected; only 3 months and no geography, so YoY, YTD, volatility and regional KPIs are not calculable yet |
| MEM — Electricity (distributor annex) | Validated; pipelines implemented | Average selling price reconciles with the MEM monthly report (May 2026) |
| Ministry of Agriculture — Agricultural Prices | Validated; pipelines implemented (AGR-001..005, AGR-007) | Wholesale and retail files (Aug 2017 – Sep 2026); Excel vs CSV: 0 differences on 367,475 cells; AGR-006 pending a methodology |
| EIA — WTI / Brent | Not started | External driver only under RD-First governance |

**Technical documentation:**
- [MICM Fuel Prices — Data Discovery & Profiling](../profiling/micm/README.md)
- [Pro Consumidor — Consumer Prices Data Discovery & Profiling](../profiling/proconsumidor/README.md)
- [Ministry of Agriculture — Agricultural Prices Data Discovery & Profiling](../profiling/agriculture/README.md)
### Databricks Lakehouse Infrastructure Status

**Environment:** Databricks Free Edition  
**Implementation status:** Initial infrastructure implemented and validated.

The following infrastructure components have been successfully verified:

- Unity Catalog: `rd_economic_intelligence`
- Schemas: `bronze`, `silver`, `gold`, `metadata`, `quality`
- Raw Unity Catalog Volumes: `bcrd_raw`, `micm_raw`, `proconsumidor_raw`, `agriculture_raw`
- Raw landing directories for BCRD exchange rates, CPI, monetary policy, MICM fuel prices, Pro Consumidor consumer prices, and Ministry of Agriculture retail and wholesale prices.

**Validation result:** All infrastructure checks passed.

**GitHub implementation:** [Databricks Setup Notebooks](../src/setup/)

**Important:** Infrastructure validation confirms that the catalog, schemas, volumes, and landing directories exist. It does not confirm that source datasets have been ingested or that Bronze, Silver, and Gold pipelines are operational.

### Bronze Layer Status

**Implementation status:** First Bronze pipeline implemented and verified in development.

| Pipeline | Target table | Result |
|---|---|---|
| [01_BCRD_Exchange_Rates_Bronze](../src/bronze/01_BCRD_Exchange_Rates_Bronze.ipynb) | `rd_economic_intelligence.bronze.bcrd_exchange_rates_daily` | Two layouts captured as text: `daily_since_1991` (`TASA_DOLAR_REFERENCIA_MC.xlsx`, sheet `Diaria`, 8,990 rows, automatic download) and `historico_5y` (manual export, 1,253 rows). Observational checks: one source row with buy > sell (1991-01-25) |

Design rules applied:

- Source values are preserved; only column names are converted to Delta-safe snake_case, with the mapping documented in the notebook.
- Every row carries lineage metadata: source file, path, sheet, source row number, file size and modification time, report period, batch ID and ingestion timestamp.
- A structural contract stops the load if the BCRD file layout changes.
- Data-quality checks are observational in Bronze: they report and never filter.
- Incremental with Auto Loader: each workbook archived in `bcrd_raw/exchange_rates/<yyyy>/<mm>/` is registered once (`bronze.bcrd_exchange_rates_files`) and captured as one snapshot. Re-runs capture nothing new. Each BCRD file covers only the last five years, so keeping every snapshot lets the history grow beyond that window.

**Technical finding:** Databricks Free Edition serverless compute does not include `openpyxl`, which pandas requires to read `.xlsx` files. Every Excel-based ingestion notebook installs a pinned version (`openpyxl==3.1.5`) in its first code cell.

**Important:** This is a development implementation, not a production pipeline. Incremental loading with Auto Loader is implemented for all Bronze pipelines (shared helper `src/shared/ingestion.py`).

### Silver Layer Status

**Implementation status:** First Silver transformation implemented and verified in development.

| Pipeline | Target table | Result |
|---|---|---|
| [01_BCRD_Exchange_Rates_Silver](../src/silver/01_BCRD_Exchange_Rates_Silver.ipynb) | `rd_economic_intelligence.silver.bcrd_exchange_rates_daily` | 8,989 rows (1991-01-02 to 2026-10-23), one per business day; 1 rejected (buy > sell on 1991-01-25); 1,253 superseded; reconciliation passed (10,243 = 8,989 + 1 + 1,253). `rates_match_across_snapshots`: 1 of 1,253 overlapping dates differs (2026-03-06 buy 60.3088 vs 60.308) |

Design rules applied:

- Typed business columns: `rate_date` (DATE), `buy_rate` and `sell_rate` (DECIMAL(10,4)), plus derived `spread` and `mid_rate`. Rates are DOP per 1 USD.
- BCRD official appreciation/depreciation values are kept as `bcrd_*_ref_pct` reference columns only. They use the reciprocal method and the opposite sign of a conventional change (KPI decision D1).
- Enforced rules: valid date, positive buy and sell rates, buy rate not above sell rate, one row per date. Failing rows go to `quality.dq_rejected_records`; they are never silently dropped.
- Delta table constraints (`NOT NULL` and `CHECK`) protect the table from future invalid writes.
- Every run logs rule results in `quality.dq_rule_results`. Table and column descriptions are stored in Unity Catalog.
- Load pattern: full refresh from all Bronze snapshots (idempotent). For each date the newest archived file wins; the same date in an older file is `superseded_by_newer_file` (observational). Reconciliation: Bronze = Silver + rejected + superseded (verified with two snapshots: 2,506 = 1,253 + 0 + 1,253).

**Data finding:** six gaps of five calendar days between published rates. All match Dominican public holidays when BCRD does not publish (Holy Week in 2022–2026, and Altagracia/Duarte days in January 2022). No data is missing. This confirms KPI decision D3: moving averages count business-day observations, not calendar days.

### Gold Layer Status

**Implementation status:** First Gold KPI model implemented and verified in development. The USD/DOP pipeline now runs end to end: Raw → Bronze → Silver → Gold.

| Pipeline | Target table | Grain | KPIs | Rows |
|---|---|---|---|---|
| [01_BCRD_Exchange_Rates_Gold](../src/gold/01_BCRD_Exchange_Rates_Gold.ipynb) | `gold.exchange_rate_metrics` | Date × currency pair × rate type | FX-001, FX-002, FX-003, FX-006, FX-007, FX-008, FX-009 | 17,978 |
| [01_BCRD_Exchange_Rates_Gold](../src/gold/01_BCRD_Exchange_Rates_Gold.ipynb) | `gold.exchange_rate_monthly_metrics` | Month × currency pair × rate type | FX-004, FX-005, month-end FX-006 | 860 |

Daily and monthly KPIs live in separate tables so BI tools never aggregate monthly values over daily rows.

Validation results (all passed):

- Row count equals Silver × 2 rate types; one row per date, currency pair and rate type.
- Moving-average and 52-week values are NULL exactly when their window is incomplete (KPI decision D4).
- 52-week low never exceeds the high, and every rate falls inside its 52-week range.
- **Reconciliation with BCRD official values:** our YTD change, restated with the BCRD reciprocal method, matches the published BCRD accumulated appreciation/depreciation on **2,506 of 2,506** comparable days (tolerance 0.15 points for BCRD's one-decimal rounding). This confirms the calculation logic and the sign convention of decision D1.

**Source change (automatic download):** the history now comes from the BCRD daily file since 1991; the five-year export (2021-09-20 to 2026-09-18) remains in Bronze and still supplies the BCRD appreciation/depreciation reference values for the reconciliation.

**Data finding (five-year export):** the extract starts on 2021-09-20 and ends on 2026-09-18, so the first and last months do not cover a full month. They are flagged with `is_partial_month` so dashboards can label them as month-to-date. Full 52-week windows start on 2022-09-19 and full year-over-year values in September 2022.

### CPI and Family Basket Pipelines

**Implementation status:** Implemented and verified in development.

| Layer | Notebook | Output | Result |
|---|---|---|---|
| Bronze | [02_BCRD_CPI_Bronze](../src/bronze/02_BCRD_CPI_Bronze.ipynb) | `bronze.bcrd_cpi_raw_rows` | 6 workbooks captured as published (automatic download from stable BCRD URLs: 2 `.xlsx`, 4 legacy `.xls` read with `xlrd`); Auto Loader register `bronze.bcrd_cpi_files`, one snapshot per workbook, Silver uses the newest per dataset (verified with a second snapshot) |
| Silver | [02_BCRD_CPI_Silver](../src/silver/02_BCRD_CPI_Silver.ipynb) | 5 tables (below) | 6,504 records to September 2026, 0 rejected, all rules passed |
| Gold | [02_BCRD_CPI_Gold](../src/gold/02_BCRD_CPI_Gold.ipynb) | `gold.inflation_metrics` | 5,586 rows, INF-001 to INF-006; MoM, YoY and YTD reconcile with BCRD published values |
| Gold | [03_BCRD_Cost_of_Living_Gold](../src/gold/03_BCRD_Cost_of_Living_Gold.ipynb) | `gold.cost_of_living_metrics` | 918 rows, COL-001 to COL-003 |

Silver tables: `bcrd_cpi_national_monthly` (1984+), `bcrd_cpi_core_monthly` (2000+), `bcrd_cpi_groups_monthly` (12 groups, 1999+), `bcrd_cpi_regions_monthly` (4 regions, 2011+), `bcrd_family_basket_monthly` (quintiles and national 2018+, regions Oct-2020+).

Design decisions:

- **Bronze captures rows, not columns.** The BCRD workbooks are presentation tables (titles, multi-row headers, the year written once per block, Spanish month names, index/variation pairs, methodology notes), each with a different layout. Bronze stores every row as published; layout interpretation happens in Silver, in tested, reusable parsers ([`src/shared/bcrd_cpi_parsers.py`](../src/shared/bcrd_cpi_parsers.py)).
- **Enforced rules:** unique business key, positive values, contiguous months per series, no unparseable values. Silver is not written if any enforced rule fails.
- **Region labels standardized:** BCRD writes "Región Norte" in the CPI file and "Región Norte o Cibao" in the basket file; both map to `Norte o Cibao`, and the source label is kept.
- **Retropolation flagged:** basket quintile values before October 2020 are a BCRD retropolation (`is_retropolated`).

Reconciliation with BCRD published values (all passed): monthly variation 5,550/5,550; 12-month 808/808; year-to-date 808/808.

**Data finding:** the family basket is the ENGIH-2018 basket indexed by CPI, so its national and regional year-over-year change equals CPI inflation. The cost-of-living KPIs add the DOP level and the income-quintile view, not an independent inflation signal.

### MICM Fuel and Pro Consumidor Pipelines

**Implementation status:** Implemented and verified in development.

| Layer | Notebook | Output | Result |
|---|---|---|---|
| Landing | [04_MICM_Fuel_Prices_Download](../src/bronze/04_MICM_Fuel_Prices_Download.ipynb) | `bronze.micm_raw/fuel_prices/` | Current XLSX and CSV URLs read from the datos.gob.do CKAN API; layout validated; new content landed through `src/shared/acquisition.py`. First run: newer MICM release landed as `…-2010-2026__2026-10-24` (877 weeks, data to 2026-10-02); second run skipped |
| Bronze | [04_MICM_Fuel_Prices_Bronze](../src/bronze/04_MICM_Fuel_Prices_Bronze.ipynb) | `bronze.micm_fuel_prices_raw` | Auto Loader (`*.{xlsx,csv}`), one snapshot per archived file: 872 XLSX + 872 CSV rows, all source columns kept as JSON. Verified: a rerun captures nothing; a newer file with another name is captured alone and Silver uses only it (19,096 rows, no duplicated weeks) |
| Silver | [04_MICM_Fuel_Prices_Silver](../src/silver/04_MICM_Fuel_Prices_Silver.ipynb) | `silver.micm_fuel_prices_weekly` | 19,096 rows, 22 fuels, 2010-01-02 to 2026-08-28; 4 superseded weeks rejected |
| Gold | [04_MICM_Fuel_Prices_Gold](../src/gold/04_MICM_Fuel_Prices_Gold.ipynb) | `gold.fuel_price_metrics` | 15,296 rows, FUEL-001 to FUEL-012 |
| Landing | [05_ProConsumidor_Prices_Download](../src/bronze/05_ProConsumidor_Prices_Download.ipynb) | `bronze.proconsumidor_raw/consumer_prices/` | Current report URLs read from the datos.gob.do CKAN API; header validated; identical to the archived July–September 2026 report, so skipped |
| Bronze | [05_ProConsumidor_Prices_Bronze](../src/bronze/05_ProConsumidor_Prices_Bronze.ipynb) | `bronze.proconsumidor_files`, `bronze.proconsumidor_prices_raw` | Auto Loader, one snapshot per archived workbook: 600 rows plus the report-period title. Verified: a rerun captures nothing; a second report with the same file name is captured alone |
| Silver | [05_ProConsumidor_Prices_Silver](../src/silver/05_ProConsumidor_Prices_Silver.ipynb) | `silver.proconsumidor_prices_monthly` | 570 rows, 197 products, 5 retail segments; 30 rejected (year outside report period); 21 label variants canonicalized; with two overlapping reports the newest wins (570 superseded, reconciliation 1,200 = 570 + 60 + 570) |
| Gold | [05_ProConsumidor_Prices_Gold](../src/gold/05_ProConsumidor_Prices_Gold.ipynb) | `gold.consumer_price_metrics` | 461 rows, CON-001 to CON-005 |

Design decisions:

- **MICM: XLSX is authoritative.** Every CSV value equals the XLSX value rounded to whole pesos (0 differences above 0.5 on 19,184 values), so the CSV loses precision. The CSV stays in Bronze for an observational reconciliation check.
- **MICM price weeks** are rebuilt from `DIA DESDE`, `DIA HASTA` and a month label that is sometimes the start month, sometimes the end month, and has typos ([`src/shared/micm_parsers.py`](../src/shared/micm_parsers.py)). Source gaps (3) and overlaps (3) are reported, not altered.
- **MICM zero prices** mean "not published" (NULL, `is_published = false`) and are excluded from KPIs.
- **Pro Consumidor anomalous years** (2027 to 2041 in a July–September 2026 report) are rejected, not corrected.
- **Pro Consumidor incremental ingestion:** every quarterly report is published with the same file name, so the raw archive keeps one folder per arrival month and Auto Loader tracks files by path. Silver rebuilds from all snapshots; overlapping months are taken from the newest report (`superseded_by_newer_file`, observational) and the reconciliation rule becomes Bronze = Silver + rejected + superseded. The CSV is archived but not ingested (`*.xlsx` filter).
- **Pro Consumidor month-over-month** is like-for-like by retail segment: the segments priced change from month to month, so comparing cross-segment averages would mix price changes with sample changes.

**Data finding:** fuel prices were frozen from August to December 2025 (for example Gasolina Premium RD$290 every week), so in the latest week the year-over-year and year-to-date changes are identical.

### MEM Electricity Pipeline

**Implementation status:** Implemented and verified in development (2026-10-24).

| Layer | Notebook | Output | Result |
|---|---|---|---|
| Landing | [06_MEM_Electricity_Download](../src/bronze/06_MEM_Electricity_Download.ipynb) | `bronze.mem_raw/ede_performance/` | Newest annex found through the MEM website media index; skipped when the same content hash is already archived; structure validated; written to an append-only archive `ede_performance/<yyyy>/<mm>/` (corrected republications kept as `<name>__<date>.xlsx`) |
| Bronze | [06_MEM_Electricity_Bronze](../src/bronze/06_MEM_Electricity_Bronze.ipynb) | `bronze.mem_annex_files`, `bronze.mem_electricity_raw_rows` | Auto Loader registers each new archive file once; 182 + 39 sheet rows per annex snapshot (July 2026). Verified: a rerun captures nothing, and a second file is captured alone as a new snapshot |
| Silver | [06_MEM_Electricity_Silver](../src/silver/06_MEM_Electricity_Silver.ipynb) | `silver.mem_ede_monthly`, `silver.mem_tariffs_quarterly` | 35,446 monthly values (2009–Jul 2026); 4,430 tariff values (29 periods, 2020–Sep 2026); all enforced rules passed |
| Gold | [06_MEM_Electricity_Gold](../src/gold/06_MEM_Electricity_Gold.ipynb) | `gold.electricity_metrics`, `gold.electricity_tariff_monthly`, `gold.electricity_bts1_bill` | 316 / 6,822 / 486 rows, ENE-001 to ENE-009, January 2020 to July 2026 |

Design decisions:

- **Source choice:** SIE tariff resolutions are scanned PDFs; the MEM monthly PDF report has text but one month per file. The MEM **annex workbook** has the full monthly history and the tariff table in machine-readable form, so it is the primary source. Each annex carries all history, so Silver and Gold are rebuilt from the newest snapshot; older snapshots stay in Bronze to audit revisions.
- **Incremental ingestion:** Auto Loader (`cloudFiles` with `binaryFile`, because Excel is not a native Auto Loader format) tracks processed files in a checkpoint (`mem_raw/_checkpoints/ede_performance_files/`) and runs with `trigger(availableNow=True)` on serverless, so a Job run processes only files not seen before and stops. The workbook itself is then parsed with openpyxl. Bronze capture compares the file register with Bronze, so a run that fails after registering a file is completed by the next run.
- **Reconciliation:** average selling price matches the MEM PDF report for May 2026 (Edenorte RD$10.13/kWh, Edesur RD$10.51/kWh), enforced in Gold.
- **Tariff periods** are expanded to months; the overlapping periods `abr - may 26` and `abr - jun 26` resolve to the later column. Before October 2021 the applied tariff is one value for all distributors.
- **Reference vs applied tariff** gap is reported as a subsidy proxy, not as an official subsidy figure.

**Data finding:** in July 2026 a 200 kWh BTS-1 bill is about RD$1,321 (Edenorte) with the applied tariff versus about RD$3,412 with the reference tariff; Edeeste's 12-month energy losses (about 56%) are roughly twice those of Edenorte and Edesur.

### Ministry of Agriculture Pipeline

**Implementation status:** Implemented and verified in development (2026-10-24).

| Layer | Notebook | Output | Result |
|---|---|---|---|
| Landing | [07_MA_Agricultural_Prices_Download](../src/bronze/07_MA_Agricultural_Prices_Download.ipynb) | `bronze.agriculture_raw/{retail_prices,wholesale_prices}/` | Current URLs from datos.gob.do (CKAN dataset `info`, organization `ministerio-de-agricultura-ma`); retail `.xls` (labelled XLSX on the portal), wholesale `.xlsx`, and both CSVs |
| Bronze | [07_MA_Agricultural_Prices_Bronze](../src/bronze/07_MA_Agricultural_Prices_Bronze.ipynb) | `bronze.ma_agri_files`, `bronze.ma_agri_prices_raw` | Auto Loader; 4 files, 51,559 retail and 44,533 wholesale rows per format, kept as JSON text arrays |
| Silver | [07_MA_Agricultural_Prices_Silver](../src/silver/07_MA_Agricultural_Prices_Silver.ipynb) | `silver.ma_agri_prices_weekly` | 288,618 weekly prices (retail 248,778 in 7 markets, wholesale 39,840), Aug 2017 – Sep 2026, 10 product groups. Rejected: 7 rows with a broken layout, 3 with an invalid period, 258 Excel-error cells, 2,799 duplicate cells (later row kept). Not quoted (`0`, `N/D`): 113,706 cells. Excel vs CSV: 0 differences on 367,475 cells. Reconciliation of rows and cells enforced before writing |
| Gold | [07_MA_Agricultural_Prices_Gold](../src/gold/07_MA_Agricultural_Prices_Gold.ipynb) | `gold.agri_price_monthly`, `gold.agri_rubro_monthly` | 84,595 / 2,095 rows; AGR-001..005 and AGR-007; manual check: retail milk, all markets, September 2026 = RD$86.10, MoM +0.5499%, identical to Gold |

Design decisions:

- **Excel is authoritative:** the CSV rounds prices (e.g. 8.129999 → 8.13); both are ingested and compared cell by cell.
- **Not quoted vs price:** `0`, `N/D`, blank, `-` and `.` mean the product was not quoted in that market and week (the profiling showed 12–27% zeros per market); they are counted, not stored as prices.
- **Controlled dictionaries** (week labels, months, 10 product groups, unit synonyms) are in the notebook; values outside them are rejected or reported, never guessed. Product labels equal ignoring case and spaces get one canonical label; different words are never merged.
- **Comparability:** a series is channel + market + product + unit. Retail and wholesale are not compared (different units: pound vs sack/quintal).
- **AGR-007** is delivered as a *market* difference (seven markets of Gran Santo Domingo vs their equal-weight average). The source has no province or region, so no regional claim is made. AGR-006 (seasonal index) is not calculated until a methodology is defined.

### Orchestration Status

Lakeflow Job `rd_economic_medallion_pipeline` ([definition](../resources/jobs/bcrd_medallion_pipeline.job.json)) runs six independent chains in parallel from the Git folder (branch `main`): BCRD FX, BCRD CPI (then cost of living), MICM fuel, Pro Consumidor, MEM electricity and Ministry of Agriculture. Each chain starts with an automatic download, then Bronze (Auto Loader) → Silver → Gold; a final task exports the web platform data (26 notebook tasks on serverless compute). Download tasks retry twice; failure e-mail alerts; maximum one concurrent run; schedule every Monday 07:07 (America/Santo_Domingo).

**Source availability.** A publisher outage is not a project defect: when a source cannot be reached after 3 attempts (network or timeout, invalid TLS certificate, HTTP 5xx), the download task ends as `SOURCE_UNAVAILABLE`, appends a row to `quality.source_availability` (`source`, `status`, `detail`, `checked_ts`) and the chain continues with the data already archived, so the job finishes green. TLS verification is never disabled. HTTP 4xx (file moved or access changed), layout changes and failed validations still fail the task and trigger the e-mail alert.

Lakeflow Job `rd_mem_electricity_weekly` ([definition](../resources/jobs/mem_electricity_weekly.job.json)) is **active**: every Monday at 07:23 (America/Santo_Domingo) it checks the MEM website for a new annex; a condition task (`{{tasks.download_mem_annex.values.downloaded}} == true`) runs Bronze, Silver and Gold only when a new file landed, so quiet weeks cost one short task.



---

## Completed Deliverables

The following project artifacts have been completed:

### 01 — Business Requirements Document

Defines:

- Business problem
- Project objectives
- Business scope
- Stakeholders
- Functional requirements
- Non-functional requirements
- Analytical requirements
- Expected business value

Files:

```text
01_Business_Requirements_Document.docx
01_Business_Requirements_Document.md
```

---

### 02 — Project Charter

Defines:

- Project purpose
- Project scope
- MVP boundaries
- Project phases
- Major deliverables
- Assumptions
- Constraints
- Risks
- Success criteria

Files:

```text
02_Project_Charter.docx
02_Project_Charter.md
```

---

### 03 — Business Questions & KPI Catalog

Translates business requirements into measurable analytical questions and KPIs.

Main analytical domains include:

- Inflation & CPI
- Foreign Exchange
- Monetary Policy
- Fuel Prices
- Consumer Prices
- Agricultural Prices
- International Oil Drivers
- Electricity
- Housing / Rentals

Files:

```text
03_Business_Questions_KPI_Catalog.xlsx
03_Business_Questions_KPI_Catalog.md
```

---

### 04 — Data Source Assessment

Evaluates the availability, authority, historical coverage, granularity, format, automation potential, and engineering feasibility of the datasets required to calculate the proposed KPIs.

Files:

```text
04_Data_Source_Assessment.xlsx
04_Data_Source_Assessment.md
```

The assessment also establishes the project's **RD-First Data Strategy**.

---

# RD-First Data Strategy

The primary analytical subject of the platform is the:

> **Dominican Republic**

Core datasets must therefore describe economic, financial, market, price, or cost-of-living conditions in the Dominican Republic.

Examples include:

```text
Dominican CPI
Dominican Inflation
USD/DOP Exchange Rate
Dominican Monetary Policy Rate
Dominican Fuel Prices
Dominican Consumer Prices
Dominican Agricultural Prices
Dominican Electricity Tariffs
Dominican Housing Costs
```

---

## External Data Governance

International datasets are not included simply because they are economically relevant globally.

An international dataset may only be incorporated when it has a defined analytical relationship with a Dominican Republic KPI.

Governance rule:

```text
IF Geographic_Scope != "Dominican Republic"
AND Source_Role != "External Driver"

THEN

Exclude dataset from platform
```

Example:

```text
WTI / Brent
      ↓
International Oil Market
      ↓
Potential External Pressure
      ↓
Dominican Fuel Prices
      ↓
Dominican Inflation / Cost of Living
```

WTI and Brent therefore represent:

```text
Geographic Scope = International
Source Role       = External Driver
```

They must never be interpreted or presented as Dominican price data.

---

# Core Data Sources

The current source assessment identified the following primary sources. BCRD family-basket datasets are also being evaluated as a cost-of-living extension; any resulting new KPI IDs require formal catalog review.

| Institution | Domain | Geographic Scope | Project Role |
|---|---|---|---|
| Banco Central de la República Dominicana — BCRD | Inflation / CPI | Dominican Republic | Core Domestic |
| Banco Central de la República Dominicana — BCRD | USD/DOP Exchange Rate | Dominican Republic | Core Domestic |
| Banco Central de la República Dominicana — BCRD | Monetary Policy | Dominican Republic | Core Domestic |
| Ministerio de Industria, Comercio y Mipymes — MICM | Fuel Prices | Dominican Republic | Core Domestic |
| Pro Consumidor | Consumer / Basic Basket Prices | Dominican Republic | Core Domestic |
| Ministerio de Agricultura | Agricultural Prices | Dominican Republic | Core Domestic |
| Superintendencia de Electricidad — SIE (tariffs) and Ministerio de Energía y Minas — MEM (distributor performance annex) | Electricity Tariffs and Costs | Dominican Republic | Phase 2 — implemented |
| U.S. EIA — WTI / Brent | International Oil | International | External Driver |
| TBD | Housing / Rentals | Dominican Republic | Phase 2 / Pending |

---

# MVP Data Domains

The initial MVP currently includes:

```text
RD ECONOMIC & FINANCIAL INTELLIGENCE PLATFORM
│
├── Inflation & CPI
│      └── BCRD
│
├── Foreign Exchange
│      └── BCRD
│
├── Monetary Policy
│      └── BCRD
│
├── Fuel Prices
│      └── MICM
│
├── Consumer / Basic Basket Prices
│      └── Pro Consumidor
│
├── Agricultural Prices
│      └── Ministry of Agriculture
│
└── External Economic Driver
       └── WTI / Brent
```

Potential Phase 2 domains:

```text
Electricity
Housing / Rentals
Advanced Cross-Domain Analytics
```

---

# Current Activity — Data Profiling

The project is now moving from:

```text
"What data should exist?"
```

to:

```text
"What does the actual data look like?"
```

Actual source files will be downloaded and inspected before physical table designs are finalized.

---

## Data Profiling Objectives

Each dataset will be evaluated across the following dimensions.

### Schema

```text
Column names
Column count
Column order
Data types
Schema consistency
```

### Completeness

```text
Row count
Null values
Missing periods
Missing categories
Incomplete observations
```

### Uniqueness

```text
Duplicate rows
Duplicate observations
Candidate business keys
```

### Temporal Coverage

```text
Minimum date
Maximum date
Expected frequency
Missing dates
Historical gaps
```

### Numerical Quality

```text
Minimum values
Maximum values
Average
Median
Standard deviation
Unexpected zeros
Negative values
Potential outliers
```

### Categorical Quality

```text
Distinct products
Distinct regions
Distinct stores
Distinct fuel types
Distinct CPI categories
Distinct units
```

### Standardization Requirements

```text
Date normalization
Text normalization
Product normalization
Unit standardization
Geographic normalization
Category mapping
```

---

# Data Profiling Order

The source-discovery sequence follows business priority and source readiness:

```text
01. BCRD — USD/DOP Exchange Rates [initial profiling completed]
02. BCRD — CPI and Family Basket datasets [validated; pipelines implemented]
03. BCRD — Monetary Policy Rate [pending source-file profiling]
04. MICM — Dominican Fuel Prices [validated; pipelines implemented]
05. Pro Consumidor — Consumer / Basic Basket Prices [validated for Jul–Sep 2026; pipelines implemented]
06. Ministry of Agriculture — Agricultural Prices [preliminary profiling and reconciliation completed]
07. EIA — WTI / Brent external oil driver [pending]
```

BCRD source files already acquired for initial profiling comprise USD/DOP, national CPI, CPI by expenditure group, core CPI, regional CPI, family basket by quintile/national, and family basket by region. File acquisition and initial inspection do not imply that all detailed data-quality checks or incremental ingestion designs have been approved.

---

# Profiling Workflow

For each source:

```text
Official Source
      ↓
Download Actual Dataset
      ↓
Preserve Raw File
      ↓
Inspect File Structure
      ↓
Profile Dataset
      ↓
Identify Data Quality Issues
      ↓
Identify Candidate Business Key
      ↓
Determine Standardization Requirements
      ↓
Document Findings
      ↓
Feed Data Dictionary
      ↓
Feed Source-to-Target Mapping
```

---

# Project Lifecycle

The complete project workflow is:

```text
01 — Business Requirements
          ✓
          ↓
02 — Project Charter
          ✓
          ↓
03 — Business Questions & KPIs
          ✓
          ↓
04 — Data Source Assessment
          ✓
          ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
      DATA PROFILING
        ← CURRENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
          ↓
05 — Data Dictionary
          ↓
06 — Source-to-Target Mapping
          ↓
07 — Solution Architecture
          ↓
08 — Logical & Physical Data Model
          ↓
09 — Data Quality Rules & Data Contracts
          ↓
10 — Databricks Environment Setup
          ↓
11 — Bronze Layer
          ↓
12 — Silver Layer
          ↓
13 — Gold Layer
          ↓
14 — Databricks Workflows
          ↓
15 — Monitoring & Data Quality
          ↓
16 — Databricks SQL Analytics
          ↓
17 — Databricks Dashboard
          ↓
18 — Power BI Dashboard
          ↓
19 — Testing & Validation
          ↓
20 — Business Insights
          ↓
21 — Portfolio Publication
```

---

# Preliminary Lakehouse Architecture

The target implementation will follow a Medallion Architecture.

```text
OFFICIAL DATA SOURCES
          │
          ▼
     INGESTION
          │
          ▼
┌───────────────────────┐
│        BRONZE         │
│ Raw Source Data       │
│ Ingestion Metadata    │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│        SILVER         │
│ Cleaned               │
│ Standardized          │
│ Validated             │
│ Deduplicated          │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│         GOLD          │
│ Business Metrics      │
│ KPI Models            │
│ Analytical Tables     │
└──────────┬────────────┘
           │
           ▼
    DATABRICKS SQL
           │
           ├──────────────► Databricks Dashboard
           │
           └──────────────► Power BI
```

The physical implementation of this architecture will only be finalized after Data Profiling and Data Modeling are completed.

---

# Preliminary Gold Layer

Candidate analytical datasets currently include:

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

Potential Phase 2 datasets:

```text
gold.energy_price_metrics
gold.housing_price_metrics
```

These names remain conceptual until the Data Model and Source-to-Target Mapping are finalized.

---

# Documentation Governance

Project documentation should evolve together with the implementation.

A document may initially be classified as:

```text
Draft
```

and later move through:

```text
Draft
  ↓
Reviewed
  ↓
Validated
  ↓
Final
```

The documentation should be updated whenever source profiling or implementation reveals information that changes an earlier assumption.

---

# Repository Principle

> **Business first. Data second. Architecture third. Implementation fourth.**

The project intentionally avoids beginning with Databricks notebooks or pipelines before understanding the business requirements and the actual data.

A second engineering principle now applies:

> **Do not design pipelines around assumptions. Design pipelines around validated data.**

Therefore:

```text
Business Requirements
        ↓
Business Questions
        ↓
KPIs
        ↓
Source Assessment
        ↓
Actual Data Profiling
        ↓
Data Dictionary
        ↓
Data Contracts
        ↓
Architecture
        ↓
Engineering
        ↓
Analytics
```

---

# Next Milestone

## Complete Source Discovery and Profiling Evidence

The immediate priorities are:

1. Obtain earlier Pro Consumidor reports to enable CON-006 to CON-008, and geographic detail for CON-009.
2. Apply the same automatic-download pattern to the other sources where the publisher offers a stable URL or API (BCRD, MICM).
3. Assess Ministry of Agriculture agricultural-price datasets.
4. Profile the BCRD monetary policy rate source and verify incremental extraction options for BCRD data.
5. Consolidate source schemas, candidate business keys, quality rules, methodology notes, and KPI traceability as inputs to `05_Data_Dictionary`.

No dataset is **production approved** yet. Production approval requires the data dictionary, source-to-target mapping and solution architecture to be reviewed.

**GitHub policy:** commit source profiling notes, mappings, tests and code; preserve original source files outside the public repository until the data publication and repository policy is reviewed.

**Implementation gate:** pipelines are built source by source. A source enters Bronze development only after its profiling is complete (BCRD USD/DOP is the first). Production approval of any pipeline still requires the data dictionary, source-to-target mapping and solution architecture to be reviewed.

---

## Project Status

```text
Business Discovery       ██████████  COMPLETE
Source Assessment        ██████████  COMPLETE
Data Profiling           ██████░░░░  IN PROGRESS (illustrative)
Data Modeling            ░░░░░░░░░░  PLANNED
Databricks Engineering   ███████░░░  IN PROGRESS (BCRD, MICM, Pro Consumidor end to end + Job)
Analytics & BI           ████░░░░░░  IN PROGRESS (Power BI report, 7 pages)
```

---

**RD Economic & Financial Intelligence Platform**

*End-to-End Data Engineering & Business Intelligence Portfolio Project*
