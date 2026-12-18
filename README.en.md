<p align="center">
  <img src="docs/images/banner.svg" alt="RD Economic & Financial Intelligence Platform" width="100%">
</p>

<p align="center">
  <a href="README.md">Español</a> · <b>English</b>
</p>

<p align="center">
  <a href="https://youtu.be/-aDD3cYoCOU">
    <img src="docs/video/walkthrough_thumbnail.jpg" alt="Watch the full project walkthrough on YouTube" width="720">
  </a>
  <br>
  <b>Full video walkthrough (Spanish, 28 min):</b> <a href="https://youtu.be/-aDD3cYoCOU">watch on YouTube</a>
</p>

<p align="center">
  <a href="https://stanly06.github.io/rd-intelligence/"><b>Web platform (ES/EN)</b></a> ·
  <a href="https://youtu.be/-aDD3cYoCOU"><b>Video</b></a> ·
  <a href="docs/README.md"><b>Documentation</b></a> ·
  <a href="docs/05_Technical_Detail.en.md"><b>Technical detail</b></a> ·
  <a href="powerbi/README.md"><b>Power BI</b></a> ·
  <a href="sql/analytics/README.md"><b>SQL analytics</b></a> (Spanish)
</p>

---

An end-to-end **Data Engineering + Business Intelligence** project that centralizes economic, price and cost-of-living indicators for the **Dominican Republic** in a **Databricks Lakehouse** (Medallion architecture), with analytics in **Databricks SQL** and **Power BI**.

**Stack:** Databricks (Free Edition) · Unity Catalog · Delta Lake · PySpark · SQL · Power BI

> **Status: in operation.** All six official sources (BCRD exchange rate, BCRD CPI and family basket, MICM fuel, Pro Consumidor, MEM electricity and Ministry of Agriculture) run end to end with automatic download and incremental ingestion, orchestrated by one weekly Lakeflow Job. The Gold KPIs (FX, INF, COL, FUEL, CON, ENE and AGR) are reconciled with the values each institution publishes and feed the live web platform and a 7-page Power BI report.

## Business problem

Dominican economic data (inflation, exchange rate, fuel, consumer and agricultural prices) is spread across several institutions, each with its own format, frequency and history. That makes it hard to compare indicators over time or monitor the cost of living in one place. This platform centralizes, validates and publishes them.

## The project in numbers

| | |
|---|---|
| **6** official sources | Central Bank (2 datasets), MICM, Pro Consumidor, MEM and Ministry of Agriculture |
| **7** KPI families | FX (exchange rate), INF (inflation), COL (cost of living), FUEL (fuel), CON (consumer), ENE (electricity) and AGR (agriculture) |
| **26** tasks in one Job | 6 parallel chains, every Monday at 7:07 (America/Santo_Domingo) |
| **1991 → 2026** | Longest series: BCRD daily exchange rate (8,989 business days) |
| **288,618** weekly agricultural prices | August 2017 to September 2026 |
| **Full reconciliation** | Exchange-rate KPIs (2,506 of 2,506 days) and inflation KPIs (5,550/5,550 monthly and 808/808 12-month and year-to-date changes) against what the BCRD publishes |
| **7** Power BI pages + ES/EN web | The same Gold KPIs feed both |

## What the platform looks like

<p align="center">
  <a href="https://stanly06.github.io/rd-intelligence/">
    <img src="docs/images/web_platform.jpg" alt="Web platform: economic overview with inflation, exchange rate, family basket, fuel and agricultural prices" width="100%">
  </a>
  <br>
  <i>Economic overview of the <a href="https://stanly06.github.io/rd-intelligence/">web platform</a>: each indicator shows its source and the date of the latest published data.</i>
</p>

## Architecture

<p align="center">
  <img src="docs/images/architecture_flow_en.svg" alt="Architecture: official sources, automatic download, Databricks Lakehouse (Bronze, Silver, Gold) and publishing" width="100%">
</p>

1. **Official sources.** Five Dominican institutions publish the data: the Central Bank (daily exchange rate, monthly CPI and family basket), MICM (weekly fuel prices), Pro Consumidor (basic goods prices), the Ministry of Energy and Mines (monthly distributor report) and the Ministry of Agriculture (weekly wholesale and retail prices). Most files come through the datos.gob.do CKAN API; the rest from each institution's official URL.
2. **Automated ingestion.** One download notebook per source finds the current file, downloads it with three retries, checks its structure before saving anything and skips content already archived (SHA-256). New files are written unchanged to a Unity Catalog Volume by year and month; nothing is ever overwritten or deleted. A source that is down ends as a warning and keeps its last data, while a layout change fails the task.
3. **Databricks Lakehouse.** Auto Loader picks up only new files. **Bronze** keeps the raw rows with file, hash and batch lineage; **Silver** types and validates them and sends failures to an audited rejects table; **Gold** holds the business KPIs in seven families. Every load reconciles Bronze = Silver + rejected + superseded. Code is written in PySpark and SQL, versioned in GitHub and run from a Databricks Git folder.
4. **Publishing and consumption.** The last task exports the Gold KPIs to JSON. A GitHub Actions workflow downloads it, validates it and publishes the bilingual web platform (ES/EN) on GitHub Pages. The same Gold tables feed the Power BI dashboard (Import mode).

<details>
<summary><b>See the detailed diagram</b></summary>
<br>

![Detailed platform architecture](docs/architecture/architecture_en.png)

Editable sources: [English](docs/architecture/architecture_en.drawio) and [Spanish](docs/architecture/architecture_es.drawio) (open them in [diagrams.net](https://app.diagrams.net)). Design decision: [Storage & Governance ADR](docs/architecture/01_Storage_and_Governance_ADR.md).

</details>

**Orchestration.** One Lakeflow Job, `rd_economic_medallion_pipeline`, runs 26 tasks in six parallel chains every Monday at 7:07 a.m. (America/Santo_Domingo), with retries and an email alert on failure. Details in the [technical detail](docs/05_Technical_Detail.en.md).

## Data sources (RD-First strategy)

The platform only includes Dominican data. International data is allowed only as an explicit *external driver* of a Dominican KPI.

| Institution | Domain | Role | Status |
|---|---|---|---|
| Banco Central (BCRD) | USD/DOP exchange rate | Core | Validated; pipelines implemented (Bronze, Silver, Gold) |
| Banco Central (BCRD) | CPI, core CPI, CPI by group and region, family basket | Core | Validated; pipelines implemented (Bronze, Silver, Gold) |
| Banco Central (BCRD) | Monetary policy rate | Core | Pending |
| MEM / SIE | Electricity: distributor prices, losses, collection and regulated tariffs | Phase 2 | Validated (MEM annex); pipelines implemented (Bronze, Silver, Gold) |
| MICM | Fuel prices | Core | Validated (XLSX is authoritative); pipelines implemented. The newest weeks come from the weekly PDF notices |
| Pro Consumidor | Consumer / basic basket prices | Core | Validated for Jul–Sep 2026; pipelines implemented. YoY, YTD, volatility and regional KPIs need more history |
| Ministry of Agriculture | Agricultural prices (wholesale and retail) | Core | Implemented: Bronze → Silver → Gold (AGR-001..005, AGR-007), automatic download from datos.gob.do |
| U.S. EIA | WTI / Brent | External driver | Pending |

## What is in the repository

| Folder | Contents |
|---|---|
| [`docs/`](docs/README.md) | Business requirements, charter, KPI catalog, source assessment, architecture and [technical detail](docs/05_Technical_Detail.en.md) |
| [`profiling/`](profiling/) | Data profiling per source: [MICM](profiling/micm/README.md), [Pro Consumidor](profiling/proconsumidor/README.md), [agriculture](profiling/agriculture/README.md) |
| [`src/setup/`](src/setup/) | Unity Catalog catalog, schemas and Volumes |
| [`src/bronze/`](src/bronze/) · [`src/silver/`](src/silver/) · [`src/gold/`](src/gold/) | Download and ingestion, validation and KPI notebooks, one chain per source |
| [`src/shared/`](src/shared/) | Reusable modules: [acquisition](src/shared/acquisition.py), [Auto Loader ingestion](src/shared/ingestion.py) and per-source parsers |
| [`src/analytics/`](src/analytics/) | SQL and Python (pandas and PySpark) on the Gold tables, pandas exercises and a basic machine-learning model |
| [`sql/analytics/`](sql/analytics/README.md) | Seventeen business questions solved in SQL (Spanish) |
| [`resources/jobs/`](resources/jobs/) | Lakeflow Job definitions |
| [`web/`](web/README.md) | Generator of the bilingual web platform |
| [`powerbi/`](powerbi/README.md) | Model, DAX measures and design of the 7-page report |

## How to explore it

1. Open the **[web platform](https://stanly06.github.io/rd-intelligence/)** and browse the indicators. Each one shows the date of the latest data its source published.
2. Watch the **[video](https://youtu.be/-aDD3cYoCOU)** (Spanish) to see the platform stage by stage. Chapters: [platform](https://youtu.be/-aDD3cYoCOU) · [architecture](https://youtu.be/-aDD3cYoCOU?t=45) · [official sources](https://youtu.be/-aDD3cYoCOU?t=292) · [ingestion](https://youtu.be/-aDD3cYoCOU?t=591) · [Databricks lakehouse](https://youtu.be/-aDD3cYoCOU?t=870) · [web and Power BI](https://youtu.be/-aDD3cYoCOU?t=1099) · [orchestration and failures](https://youtu.be/-aDD3cYoCOU?t=1367) · [lessons learned](https://youtu.be/-aDD3cYoCOU?t=1593).
3. Read the **[technical detail](docs/05_Technical_Detail.en.md)** to see each notebook, its tables and its quality figures.
4. To learn how to read the data, start with the **[SQL analytics](sql/analytics/README.md)** (Spanish) and its [notebook](src/analytics/09_SQL_Analytics.ipynb).

## Color palette

The web platform and charts use the colors of the Dominican flag and the medals of the Medallion layers: bronze for raw data, silver for validated data and gold for KPIs.

<p align="center">
  <img src="docs/images/palette.svg" alt="Palette: flag blue, flag red, teal, gold, bronze and silver" width="100%">
</p>

## Roadmap

| Phase | Status |
|---|---|
| Business discovery (BRD, charter, KPIs) | Complete |
| Data source assessment | Complete |
| Data discovery & profiling | Complete for the six sources |
| Bronze / Silver / Gold pipelines + Jobs | Complete: automatic download, Auto Loader, one weekly Lakeflow Job (26 tasks) |
| Web platform (ES/EN) and Power BI report | Complete: live on GitHub Pages, refreshed weekly by GitHub Actions; Power BI report with 7 pages |
| SQL and Python analytics | Complete: [17 business questions in SQL](sql/analytics/README.md), the same in pandas and PySpark, pandas exercises and a basic machine-learning model |
| Additional fuel source | Complete: the weekly MICM notices (PDF) add the weeks the open-data file does not have yet |
| Data freshness on the web | Complete: each indicator shows the date of the latest data its source published |
| README and documentation in Spanish and English | Complete: README in both languages, banner, architecture diagram and technical detail |
| Solution architecture | Complete: diagram (EN/ES) and [storage & governance ADR](docs/architecture/01_Storage_and_Governance_ADR.md) updated to what was implemented (v2.0) |
| Data dictionary, source-to-target mapping, data model, data-quality contracts | Partial: rules are already enforced in the pipelines and several Silver tables already carry Unity Catalog comments; the formal document is missing |
| Native Databricks (AI/BI) dashboard | Planned |
| Project video | Complete: [full walkthrough on YouTube](https://youtu.be/-aDD3cYoCOU) |

**Principle:** business first, data second, architecture third, implementation fourth. Pipelines are designed around validated data, not assumptions.

---

**Stanly Fernández** · [LinkedIn](https://www.linkedin.com/in/stanly-fernandez-data/) · [Portfolio](https://stanly06.github.io/) · [GitHub](https://github.com/Stanly06)
