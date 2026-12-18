# RD Economic & Financial Intelligence Platform
## Registro de decisiones de arquitectura (ADR): almacenamiento y gobierno v2.0

> [English version](01_Storage_and_Governance_ADR.md)

**Estado:** Aceptado e implementado (actualizado en diciembre de 2026; la v1.0 era una propuesta escrita antes de construir nada)
**Arquitectura:** Híbrida (ingesta por fuente; transformaciones por capa)
**Alcance:** Datos dominicanos del BCRD, MICM, Pro Consumidor, MEM y el Ministerio de Agricultura. Las series internacionales solo se admiten como factores externos explícitos (la serie de petróleo de la EIA sigue pendiente).

Cada decisión conserva la propuesta original e indica lo que realmente se construyó. Donde la implementación difiere, la diferencia se dice de forma explícita.

### ADR-001: Estructura lógica de Unity Catalog
**Decisión:** un catálogo, `rd_economic_intelligence`, con cinco esquemas.

| Esquema | Propósito | Estado |
|---|---|---|
| `bronze` | Tablas Delta fieles a la fuente, registros de archivos y Volúmenes de aterrizaje | Implementado |
| `silver` | Tablas Delta tipadas, validadas y estandarizadas | Implementado |
| `gold` | Tablas de KPI de negocio con granularidad explícita, más el Volumen `web_exports` que usa la exportación web | Implementado |
| `metadata` | Registro de fuentes, ejecuciones de ingesta, manifiesto de archivos, marcas de agua | Esquema creado; las tablas previstas **no** se construyeron (ver ADR-004) |
| `quality` | Resultados de reglas, registros rechazados, disponibilidad de fuentes | Implementado con tres tablas |

Creados por [`src/setup/`](../../src/setup/). El workspace es Databricks Free Edition (solo cómputo serverless).

### ADR-002: Aterrizaje de archivos en Volúmenes gobernados
**Decisión:** Volúmenes administrados (creados sin ubicación externa), uno por fuente, como archivo que solo se amplía.

- Volúmenes en `rd_economic_intelligence.bronze`: `bcrd_raw`, `micm_raw`, `proconsumidor_raw`, `agriculture_raw` y `mem_raw` (añadido cuando la electricidad entró al proyecto).
- **Convención de archivos tal como se construyó:** `<conjunto>/<aaaa>/<mm>/<nombre_original>`, una carpeta por mes de llegada, y no el formato `ingest_date=/run_id=` de la v1.0. Cuando una institución reutiliza un nombre de archivo con contenido distinto, el archivo nuevo se conserva como `<nombre>__<aaaa-mm-dd>.<ext>`.
- Se preservan los bytes originales y nada se sobrescribe ni se borra. Una verificación SHA-256 evita aterrizar dos veces el mismo contenido ([`src/shared/acquisition.py`](../../src/shared/acquisition.py)).
- Los puntos de control de Auto Loader viven en `_checkpoints/` dentro de cada Volumen.
- Los avisos semanales en PDF del MICM comparten el Volumen de los archivos de datos abiertos del MICM.
- Los archivos fuente originales y las credenciales nunca se suben al repositorio público.

**Diferencia con la v1.0:** el manifiesto de archivos de la v1.0 (URL, marca de tiempo de descarga, licencia, ID de ejecución) no se construyó como una sola tabla. Los registros `bronze.*_files` guardan ruta, tamaño, fecha de modificación y SHA-256 de cada archivo archivado, y cada fila Bronce lleva su archivo, hoja, fila de origen, ID de lote y marca de tiempo de ingesta. Registrar los términos de licencia de la fuente por archivo sigue pendiente.

### ADR-003: Contratos de Bronce, Plata y Oro
- **Bronce:** columnas de la fuente conservadas como texto, con procedencia e identificadores de lote; los errores de la fuente nunca se sobrescriben en silencio. La captura incremental usa Auto Loader (`binaryFile`, `trigger(availableNow=True)`).
- **Plata:** nombres, fechas, unidades y tipos normalizados con analizadores reutilizables en [`src/shared/`](../../src/shared/); restricciones `CHECK` de Delta; las anomalías sin resolver van a `quality.dq_rejected_records` en lugar de corregirse. Cada carga concilia Bronce = Plata + rechazados + reemplazados.
- **Oro:** solo KPI definidos por el negocio con granularidad explícita (familias FX, INF, COL, FUEL, CON, ENE y AGR), conciliados con los valores que publica cada institución cuando la fuente ofrece una comparación.
- Las series externas de petróleo siguen etiquetadas como factores externos y todavía no se cargan.

### ADR-004: Metadatos y controles de calidad de datos
| Entidad propuesta (v1.0) | Lo que existe hoy |
|---|---|
| `quality.rule_results` | `quality.dq_rule_results` |
| `quality.quarantine_records` | `quality.dq_rejected_records` |
| (no propuesta) | `quality.source_availability`: caídas del sitio de una institución, registradas como avisos |
| `metadata.file_manifest` | Los registros `bronze.*_files` (ruta, tamaño, fecha de modificación, SHA-256) |
| `metadata.watermarks` | Sustituida por los puntos de control de Auto Loader: cada archivo se procesa una vez y las reejecuciones son idempotentes |
| `metadata.ingestion_runs` | Cubierta por el historial de ejecuciones del Job de Lakeflow y los ID de lote en Bronce; sin tabla |
| `metadata.source_registry` | No construida; las fuentes se documentan en [`docs/04_Data_Source_Assessment.md`](../04_Data_Source_Assessment.md) |

**Decisión:** las tablas de `metadata` se retiraron de la construcción porque Auto Loader y el historial del Job ya cubren su propósito. El esquema `metadata` sigue vacío y queda reservado para un registro de fuentes si hace falta más adelante.

Las caídas de una fuente son avisos y no hacen fallar el Job: si el sitio de una institución no responde tras tres intentos, la tarea termina como `SOURCE_UNAVAILABLE`, se registra en `quality.source_availability` y esa cadena conserva sus últimos datos. Los cambios de estructura, los HTTP 4xx y las validaciones fallidas sí hacen fallar el Job y envían un correo.

### ADR-005: Convenciones de nombres (tal como se practican)
- Módulos de Python: `snake_case.py`.
- Notebooks: `NN_Fuente_Conjunto_Capa` (por ejemplo `04_MICM_Fuel_Prices_Silver`), una cadena por fuente.
- Tablas: Bronce `<fuente>_<conjunto>_raw` o `<fuente>_<conjunto>_<granularidad>`; Plata `<fuente>_<conjunto>_<granularidad>` (por ejemplo `silver.micm_fuel_prices_weekly`); Oro, agregados de negocio nombrados por familia (por ejemplo `gold.fuel_price_metrics`). La convención `dim_`/`fact_` propuesta en la v1.0 no se usó, porque Oro contiene tablas de KPI y no un esquema estrella.
- Los ID de KPI son estables por familia (`FX-001`, `INF-001`, `FUEL-001`...).
- Jobs: `rd_economic_medallion_pipeline` y `rd_mem_electricity_weekly`.
- Los nombres físicos se congelarán formalmente cuando se apruebe el diccionario de datos.

### ADR-006: Seguridad y límites de despliegue
- **Un catálogo de desarrollo** para un proyecto de portafolio; sin entornos separados.
- La autenticación de Free Edition es por código al correo, Google o Microsoft (sin SSO ni SCIM), y no admite ubicaciones de almacenamiento personalizadas, por eso los Volúmenes son administrados.
- Las definiciones de los Jobs se versionan como JSON en [`resources/jobs/`](../../resources/jobs/); **no** se adoptaron los Databricks Asset Bundles.
- El código se ejecuta desde una carpeta Git de Databricks sincronizada con este repositorio.
- Sin tokens personales en el control de versiones.

### Puntos abiertos
1. Entornos separados (catálogos de desarrollo y producción) antes de cualquier uso en producción.
2. Diccionario de datos formal, mapeo origen-destino y contratos de calidad por campo; después, congelar los nombres físicos.
3. Decidir si se construye `metadata.source_registry` o se retira el esquema `metadata`.
4. Registrar la licencia o los términos de cada conjunto de datos.
5. Política de retención de los archivos que solo se amplían, que crecen con cada archivo nuevo.
6. Adoptar Databricks Asset Bundles si el proyecto pasa a un despliegue repetible con varios entornos.
