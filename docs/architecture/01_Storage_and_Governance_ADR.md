# RD Economic & Financial Intelligence Platform
## Architecture Decision Record: Storage & Governance v2.0

> [Versión en español](01_ADR_Almacenamiento_y_Gobierno.md)

**Status:** Accepted and implemented (updated December 2026; v1.0 was a proposal written before any build)
**Architecture:** Hybrid (ingestion by source; transformations by layer)
**Scope:** Dominican data from the BCRD, MICM, Pro Consumidor, MEM and the Ministry of Agriculture. International series are allowed only as explicit external drivers (the EIA oil series is still pending).

Each decision below keeps the original proposal and states what was actually built. Where the implementation differs, the difference is explicit.

### ADR-001: Unity Catalog logical layout
**Decision:** one catalog, `rd_economic_intelligence`, with five schemas.

| Schema | Purpose | Status |
|---|---|---|
| `bronze` | Source-preserving Delta tables, file registers and landing Volumes | Implemented |
| `silver` | Typed, validated, standardized Delta tables | Implemented |
| `gold` | Business KPI tables at explicit grains, plus the `web_exports` Volume used by the web export | Implemented |
| `metadata` | Source registry, ingestion runs, file manifest, watermarks | Schema created; the planned tables were **not** built (see ADR-004) |
| `quality` | Rule results, rejected records, source availability | Implemented with three tables |

Created by [`src/setup/`](../../src/setup/). The workspace is Databricks Free Edition (serverless compute only).

### ADR-002: Landing files in governed Volumes
**Decision:** managed Volumes (created without an external location), one per source, as an append-only archive.

- Volumes in `rd_economic_intelligence.bronze`: `bcrd_raw`, `micm_raw`, `proconsumidor_raw`, `agriculture_raw` and `mem_raw` (added when electricity joined the project).
- **File convention as built:** `<dataset>/<yyyy>/<mm>/<original_filename>`, one folder per month of arrival, not the `ingest_date=/run_id=` layout of v1.0. When a publisher reuses a file name for different content, the new file is kept as `<name>__<yyyy-mm-dd>.<ext>`.
- The original bytes are preserved and nothing is overwritten or deleted. A SHA-256 check stops identical content from being landed twice ([`src/shared/acquisition.py`](../../src/shared/acquisition.py)).
- Auto Loader checkpoints live under `_checkpoints/` in each Volume.
- The weekly MICM PDF notices share the Volume of the MICM open-data files.
- Raw source files and credentials are never committed to the public repository.

**Difference from v1.0:** the file manifest of v1.0 (URL, retrieval timestamp, license, run ID) was not built as one table. The registers `bronze.*_files` keep path, size, modification time and SHA-256 for each archived file, and each Bronze row carries its file, sheet, source row, batch ID and ingestion timestamp. Capturing source license terms per file is still open.

### ADR-003: Bronze, Silver and Gold contracts
- **Bronze:** source columns kept as text, with provenance and batch identifiers; source errors are never silently overwritten. Incremental capture uses Auto Loader (`binaryFile`, `trigger(availableNow=True)`).
- **Silver:** names, dates, units and types normalized with reusable parsers in [`src/shared/`](../../src/shared/); Delta `CHECK` constraints; unresolved anomalies go to `quality.dq_rejected_records` instead of being corrected. Each load reconciles Bronze = Silver + rejected + superseded.
- **Gold:** only business-defined KPIs at explicit grains (families FX, INF, COL, FUEL, CON, ENE and AGR), reconciled against the values each institution publishes where the source offers a comparison.
- External oil series are still tagged as external drivers and not loaded yet.

### ADR-004: Metadata and data-quality controls
| Proposed entity (v1.0) | What exists today |
|---|---|
| `quality.rule_results` | `quality.dq_rule_results` |
| `quality.quarantine_records` | `quality.dq_rejected_records` |
| (not proposed) | `quality.source_availability`: outages of a publisher's site, logged as warnings |
| `metadata.file_manifest` | The registers `bronze.*_files` (path, size, modification time, SHA-256) |
| `metadata.watermarks` | Replaced by Auto Loader checkpoints: each file is processed once, and re-runs are idempotent |
| `metadata.ingestion_runs` | Covered by the run history of the Lakeflow Job and by batch IDs in Bronze; no table |
| `metadata.source_registry` | Not built; sources are documented in [`docs/04_Data_Source_Assessment.md`](../04_Data_Source_Assessment.md) |

**Decision:** the `metadata` tables were dropped from the build because Auto Loader and the Job history already cover their purpose. The empty `metadata` schema remains and is reserved for a source registry if one is needed later.

Source outages are warnings and do not fail the Job: a publisher's site that cannot be reached after three attempts ends the task as `SOURCE_UNAVAILABLE`, is logged in `quality.source_availability`, and that chain keeps its last data. Layout changes, HTTP 4xx and failed validations do fail the Job and send an email.

### ADR-005: Naming conventions (as practiced)
- Python modules: `snake_case.py`.
- Notebooks: `NN_Source_Dataset_Layer` (for example `04_MICM_Fuel_Prices_Silver`), one chain per source.
- Tables: Bronze `<source>_<dataset>_raw` or `<source>_<dataset>_<grain>`; Silver `<source>_<dataset>_<grain>` (for example `silver.micm_fuel_prices_weekly`); Gold business aggregates named by family (for example `gold.fuel_price_metrics`). The `dim_`/`fact_` convention proposed in v1.0 was not used, because Gold holds KPI tables and not a star schema.
- KPI IDs are stable per family (`FX-001`, `INF-001`, `FUEL-001`...).
- Jobs: `rd_economic_medallion_pipeline` and `rd_mem_electricity_weekly`.
- Physical names will be formally frozen when the Data Dictionary is approved.

### ADR-006: Security and deployment boundaries
- **One development catalog** for a portfolio project; no separate environments.
- Free Edition authentication is email OTP, Google or Microsoft (no SSO or SCIM), and custom storage locations are not supported, which is why Volumes are managed.
- Job definitions are versioned as JSON in [`resources/jobs/`](../../resources/jobs/); Databricks Asset Bundles were **not** adopted.
- Code runs from a Databricks Git folder synced with this repository.
- No personal tokens in source control.

### Open items
1. Separate environments (development and production catalogs) before any production use.
2. Formal Data Dictionary, source-to-target mapping and field-level data-quality contracts; then freeze the physical names.
3. Decide whether to build `metadata.source_registry` or retire the `metadata` schema.
4. Capture the source license or terms per dataset.
5. Retention policy for the append-only archives, which grow with every new file.
6. Adopt Databricks Asset Bundles if the project moves to repeatable multi-environment deployment.
