<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

# Plataforma web (ES / EN)

En vivo: **https://stanly06.github.io/rd-intelligence/** (español: `?lang=es`, inglés: `?lang=en`)

Versión web bilingüe de la plataforma. La página (`index.html`, unos 28 KB comprimida) se muestra de inmediato; `data/core.json` alimenta todas las páginas excepto la de agricultura, y `data/agri.json` solo se descarga cuando se abre la página de agricultura. Cada número proviene de las tablas Oro (y de unas pocas de Plata); nada es simulado.

| Archivo | Función |
|---|---|
| `shell.html` | Esqueleto de la página (encabezado, barra lateral, cambio de idioma, tema) |
| `styles.css` | Estilos (tema claro "Dominicana Institucional" y tema oscuro "Financial Intelligence") |
| `app.js` | Páginas, filtros, tarjetas de KPI, gráficos (Chart.js), tablas de detalle y textos ES/EN |
| `build.py` | Divide la exportación de datos en `data/core.json` y `data/agri.json` (tipo de cambio: diario de los últimos cinco años y cierres de fin de mes desde 1991) y escribe la página |

Páginas: resumen económico, inflación e IPC, tipo de cambio (desde 1991), canasta familiar, combustibles, precios al consumidor, electricidad, precios agrícolas (grupos de productos, productos, comparación entre mercados AGR-007), fuentes y metodología.

## Actualización

**Automática:** cada lunes el Job de Databricks escribe la exportación (tarea `export_web_platform_data`) y el flujo del portafolio [`refresh-rd-platform.yml`](https://github.com/Stanly06/Stanly06.github.io/blob/main/.github/workflows/refresh-rd-platform.yml) reconstruye y publica la página si los datos cambiaron. Pasos manuales:

1. Ejecutar [`src/exports/08_Web_Platform_Export`](../src/exports/08_Web_Platform_Export.ipynb) en Databricks (escribe `gold/web_exports/rd_platform_data.json`).
2. `databricks fs cp dbfs:/Volumes/rd_economic_intelligence/gold/web_exports/rd_platform_data.json data.json`
3. `python web/build.py data.json dist` y publicar el contenido de `dist/` en el sitio del portafolio (`rd-intelligence/`).

Solo se exportan estadísticas agregadas ya publicadas; los archivos de origen nunca se publican.
