<p align="center"><a href="README.md">Español</a> · <b>English</b></p>

# Web platform (ES / EN)

Live: **https://stanly06.github.io/rd-intelligence/** (Spanish: `?lang=es`, English: `?lang=en`)

A bilingual web version of the platform. The page (`index.html`, ~28 KB compressed) renders immediately; `data/core.json` feeds every page except agriculture, and `data/agri.json` is downloaded only when the agriculture page opens. Every number comes from the Gold (and a few Silver) tables; nothing is simulated.

| File | Role |
|---|---|
| `shell.html` | Page skeleton (header, sidebar, language switch, theme) |
| `styles.css` | Styles (light "Dominicana Institucional" and dark "Financial Intelligence" themes) |
| `app.js` | Pages, filters, KPI cards, charts (Chart.js), detail tables and ES/EN texts |
| `build.py` | Splits the data export into `data/core.json` and `data/agri.json` (exchange rate: daily for the last five years, month-end closes since 1991) and writes the page |

Pages: economic overview, inflation & CPI, exchange rate (since 1991), family basket, fuel, consumer prices, electricity, agricultural prices (product groups, products, market comparison AGR-007), sources & methodology.

## Refresh

**Automatic:** every Monday the Databricks job writes the export (task `export_web_platform_data`) and the portfolio workflow [`refresh-rd-platform.yml`](https://github.com/Stanly06/Stanly06.github.io/blob/main/.github/workflows/refresh-rd-platform.yml) rebuilds and publishes the page if the data changed. Manual steps:

1. Run [`src/exports/08_Web_Platform_Export`](../src/exports/08_Web_Platform_Export.ipynb) in Databricks (writes `gold/web_exports/rd_platform_data.json`).
2. `databricks fs cp dbfs:/Volumes/rd_economic_intelligence/gold/web_exports/rd_platform_data.json data.json`
3. `python web/build.py data.json dist` and publish the contents of `dist/` to the portfolio site (`rd-intelligence/`).

Only aggregated, published statistics are exported; source files are never published.
