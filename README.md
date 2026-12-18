<p align="center">
  <img src="docs/images/banner.svg" alt="RD Economic & Financial Intelligence Platform" width="100%">
</p>

<p align="center">
  <b>Español</b> · <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://youtu.be/-aDD3cYoCOU">
    <img src="docs/video/walkthrough_thumbnail.jpg" alt="Ver el recorrido completo del proyecto en YouTube" width="720">
  </a>
  <br>
  <b>Recorrido completo en video (español, 28 min):</b> <a href="https://youtu.be/-aDD3cYoCOU">ver en YouTube</a>
</p>

<p align="center">
  <a href="https://stanly06.github.io/rd-intelligence/"><b>Plataforma web (ES/EN)</b></a> ·
  <a href="https://youtu.be/-aDD3cYoCOU"><b>Video</b></a> ·
  <a href="docs/README.md"><b>Documentación</b></a> ·
  <a href="docs/05_Detalle_Tecnico.md"><b>Detalle técnico</b></a> ·
  <a href="powerbi/README.md"><b>Power BI</b></a> ·
  <a href="sql/analytics/README.md"><b>Analítica SQL</b></a>
</p>

---

Proyecto de **Ingeniería de Datos + Inteligencia de Negocios** que reúne en un **Lakehouse de Databricks** (arquitectura Medallion) los indicadores económicos, de precios y de costo de vida de la **República Dominicana**, con analítica en **Databricks SQL** y **Power BI**.

**Tecnologías:** Databricks (Free Edition) · Unity Catalog · Delta Lake · PySpark · SQL · Power BI

> **Estado: en operación.** Las seis fuentes oficiales (tipo de cambio del BCRD, IPC y canasta familiar del BCRD, combustibles del MICM, Pro Consumidor, electricidad del MEM y Ministerio de Agricultura) funcionan de punta a punta con descarga automática e ingesta incremental, orquestadas por un solo Job semanal de Lakeflow. Los KPI de la capa Oro (FX, INF, COL, FUEL, CON, ENE y AGR) están conciliados con los valores que publica cada institución y alimentan la plataforma web y un informe de Power BI de 7 páginas.

## El problema de negocio

Los datos económicos dominicanos (inflación, tipo de cambio, combustibles, precios al consumidor y agrícolas) están repartidos entre varias instituciones, cada una con su propio formato, frecuencia e historia. Eso dificulta comparar indicadores en el tiempo o vigilar el costo de la vida en un solo lugar. Esta plataforma los centraliza, los valida y los publica.

## El proyecto en cifras

| | |
|---|---|
| **6** fuentes oficiales | Banco Central (2 conjuntos), MICM, Pro Consumidor, MEM y Ministerio de Agricultura |
| **7** familias de KPI | FX (tipo de cambio), INF (inflación), COL (costo de vida), FUEL (combustibles), CON (consumidor), ENE (electricidad) y AGR (agricultura) |
| **26** tareas en un Job | 6 cadenas en paralelo, cada lunes a las 7:07 (America/Santo_Domingo) |
| **1991 → 2026** | Serie más larga: tasa de cambio diaria del BCRD (8,989 días hábiles) |
| **288,618** precios agrícolas semanales | Agosto de 2017 a septiembre de 2026 |
| **Conciliación completa** | KPI de tipo de cambio (2,506 de 2,506 días) y de inflación (5,550/5,550 variaciones mensuales y 808/808 de 12 meses y acumuladas) frente a lo que publica el BCRD |
| **7** páginas de Power BI + web ES/EN | Los mismos KPI Oro alimentan ambos |

## Así se ve la plataforma

<p align="center">
  <a href="https://stanly06.github.io/rd-intelligence/">
    <img src="docs/images/web_platform.jpg" alt="Plataforma web: resumen económico con inflación, tipo de cambio, canasta familiar, combustibles y precios agrícolas" width="100%">
  </a>
  <br>
  <i>Resumen económico de la <a href="https://stanly06.github.io/rd-intelligence/">plataforma web</a>: cada indicador muestra su fuente y la fecha del último dato publicado.</i>
</p>

## Arquitectura

<p align="center">
  <img src="docs/images/architecture_flow_es.svg" alt="Arquitectura: fuentes oficiales, descarga automática, Lakehouse Databricks (Bronce, Plata, Oro) y publicación" width="100%">
</p>

1. **Fuentes oficiales.** Cinco instituciones dominicanas publican los datos: el Banco Central (tipo de cambio diario, IPC mensual y canasta familiar), el MICM (combustibles semanales), Pro Consumidor (precios de productos básicos), el Ministerio de Energía y Minas (informe mensual de las distribuidoras) y el Ministerio de Agricultura (precios semanales mayoristas y minoristas). La mayoría de los archivos llega por la API CKAN de datos.gob.do; el resto, desde la URL oficial de cada institución.
2. **Ingesta automática.** Un notebook de descarga por fuente encuentra el archivo vigente, lo descarga con tres reintentos, comprueba su estructura antes de guardar nada y omite el contenido ya archivado (SHA-256). Los archivos nuevos se escriben sin modificar en un Volumen de Unity Catalog por año y mes; nada se sobrescribe ni se borra. Una fuente caída termina como aviso y conserva sus últimos datos; un cambio de estructura hace fallar la tarea.
3. **Lakehouse de Databricks.** Auto Loader toma solo los archivos nuevos. **Bronce** guarda las filas crudas con linaje de archivo, hash y lote; **Plata** las tipa y valida, y envía los fallos a una tabla de rechazos auditada; **Oro** contiene los KPI de negocio en siete familias. Cada carga concilia Bronce = Plata + rechazados + reemplazados. El código está en PySpark y SQL, versionado en GitHub y ejecutado desde una carpeta Git de Databricks.
4. **Publicación y consumo.** La última tarea exporta los KPI Oro a JSON. Un flujo de GitHub Actions lo descarga, lo valida y publica la plataforma web bilingüe (ES/EN) en GitHub Pages. Las mismas tablas Oro alimentan el panel de Power BI (modo Importar).

<details>
<summary><b>Ver el diagrama detallado</b></summary>
<br>

![Arquitectura detallada de la plataforma](docs/architecture/architecture_es.png)

Fuentes editables: [español](docs/architecture/architecture_es.drawio) e [inglés](docs/architecture/architecture_en.drawio) (se abren en [diagrams.net](https://app.diagrams.net)). Decisión de diseño: [ADR de almacenamiento y gobierno](docs/architecture/01_ADR_Almacenamiento_y_Gobierno.md).

</details>

**Orquestación.** Un solo Job de Lakeflow, `rd_economic_medallion_pipeline`, ejecuta 26 tareas en seis cadenas paralelas cada lunes a las 7:07 a. m. (America/Santo_Domingo), con reintentos y alerta por correo si algo falla. Detalles en el [detalle técnico](docs/05_Detalle_Tecnico.md).

## Fuentes de datos (estrategia "RD primero")

La plataforma solo incluye datos dominicanos. Los datos internacionales se admiten únicamente como un *factor externo* explícito de un KPI dominicano.

| Institución | Dominio | Rol | Estado |
|---|---|---|---|
| Banco Central (BCRD) | Tipo de cambio USD/DOP | Núcleo | Validado; ingesta implementada (Bronce, Plata, Oro) |
| Banco Central (BCRD) | IPC, IPC subyacente, IPC por grupo y región, canasta familiar | Núcleo | Validado; ingesta implementada (Bronce, Plata, Oro) |
| Banco Central (BCRD) | Tasa de política monetaria | Núcleo | Pendiente |
| MEM / SIE | Electricidad: precios de las distribuidoras, pérdidas, cobranza y tarifas reguladas | Fase 2 | Validado (anexo del MEM); ingesta implementada (Bronce, Plata, Oro) |
| MICM | Precios de combustibles | Núcleo | Validado (el XLSX es la fuente de referencia); ingesta implementada. Las semanas más recientes llegan de los avisos semanales en PDF |
| Pro Consumidor | Precios de consumo y canasta básica | Núcleo | Validado para julio a septiembre de 2026; ingesta implementada. Los KPI interanuales, acumulados, de volatilidad y regionales necesitan más historia |
| Ministerio de Agricultura | Precios agrícolas (mayoristas y minoristas) | Núcleo | Implementado: Bronce → Plata → Oro (AGR-001 a 005 y AGR-007), descarga automática desde datos.gob.do |
| EIA de EE. UU. | WTI / Brent | Factor externo | Pendiente |

## Qué encontrarás en el repositorio

| Carpeta | Contenido |
|---|---|
| [`docs/`](docs/README.md) | Requisitos de negocio, acta del proyecto, catálogo de KPI, evaluación de fuentes, arquitectura y [detalle técnico](docs/05_Detalle_Tecnico.md) |
| [`profiling/`](profiling/) | Perfilado de datos por fuente: [MICM](profiling/micm/README.md), [Pro Consumidor](profiling/proconsumidor/README.md), [agricultura](profiling/agriculture/README.md) |
| [`src/setup/`](src/setup/) | Catálogo, esquemas y Volúmenes de Unity Catalog |
| [`src/bronze/`](src/bronze/) · [`src/silver/`](src/silver/) · [`src/gold/`](src/gold/) | Notebooks de descarga e ingesta, validación y KPI, una cadena por fuente |
| [`src/shared/`](src/shared/) | Módulos reutilizables: [adquisición](src/shared/acquisition.py), [ingesta con Auto Loader](src/shared/ingestion.py) y analizadores por fuente |
| [`src/analytics/`](src/analytics/) | SQL y Python (pandas y PySpark) sobre las tablas Oro, ejercicios de pandas y un modelo básico de aprendizaje automático |
| [`sql/analytics/`](sql/analytics/README.md) | Diecisiete preguntas de negocio resueltas en SQL |
| [`resources/jobs/`](resources/jobs/) | Definición de los Jobs de Lakeflow |
| [`web/`](web/README.md) | Generador de la plataforma web bilingüe |
| [`powerbi/`](powerbi/README.md) | Modelo, medidas DAX y diseño del informe de 7 páginas |

## Cómo recorrerlo

1. Abre la **[plataforma web](https://stanly06.github.io/rd-intelligence/)** y mira los indicadores. Cada uno muestra la fecha del último dato publicado por su fuente.
2. Mira el **[video](https://youtu.be/-aDD3cYoCOU)** para ver la plataforma etapa por etapa. Capítulos: [plataforma](https://youtu.be/-aDD3cYoCOU) · [arquitectura](https://youtu.be/-aDD3cYoCOU?t=45) · [fuentes oficiales](https://youtu.be/-aDD3cYoCOU?t=292) · [ingesta](https://youtu.be/-aDD3cYoCOU?t=591) · [lakehouse en Databricks](https://youtu.be/-aDD3cYoCOU?t=870) · [web y Power BI](https://youtu.be/-aDD3cYoCOU?t=1099) · [orquestación y fallos](https://youtu.be/-aDD3cYoCOU?t=1367) · [lecciones aprendidas](https://youtu.be/-aDD3cYoCOU?t=1593).
3. Lee el **[detalle técnico](docs/05_Detalle_Tecnico.md)** para ver cada notebook, sus tablas y sus cifras de calidad.
4. Para aprender a leer los datos, empieza por la **[analítica en SQL](sql/analytics/README.md)** y su [notebook](src/analytics/09_SQL_Analytics.ipynb).

## Paleta de colores

La web y los gráficos usan los colores de la bandera dominicana y las medallas de las capas Medallion: bronce para los datos crudos, plata para los validados y oro para los KPI.

<p align="center">
  <img src="docs/images/palette.svg" alt="Paleta: azul bandera, rojo bandera, verde azulado, dorado, bronce y plata" width="100%">
</p>

## Hoja de ruta

| Fase | Estado |
|---|---|
| Descubrimiento de negocio (BRD, acta, KPI) | Completa |
| Evaluación de las fuentes de datos | Completa |
| Descubrimiento y perfilado de datos | Completo para las seis fuentes |
| Ingesta Bronce / Plata / Oro y Jobs | Completa: descarga automática, Auto Loader, un Job semanal de Lakeflow (26 tareas) |
| Plataforma web (ES/EN) e informe de Power BI | Completos: en vivo en GitHub Pages, actualizada cada semana por GitHub Actions; informe de Power BI con 7 páginas |
| Analítica en SQL y Python | Completa: [17 preguntas de negocio en SQL](sql/analytics/README.md), las mismas en pandas y PySpark, ejercicios de pandas y un modelo básico de aprendizaje automático |
| Fuente adicional de combustibles | Completa: los avisos semanales del MICM (PDF) añaden las semanas que el archivo de datos abiertos aún no tiene |
| Frescura de los datos en la web | Completa: cada indicador muestra la fecha del último dato publicado por su fuente |
| README y documentación en español e inglés | Completos: README en ambos idiomas, banner, diagrama de arquitectura y detalle técnico |
| Arquitectura de la solución | Completa: diagrama (ES/EN) y [ADR de almacenamiento y gobierno](docs/architecture/01_ADR_Almacenamiento_y_Gobierno.md) actualizado a lo implementado (v2.0) |
| Diccionario de datos, mapeo origen-destino, modelo de datos y contratos de calidad | Parcial: las reglas de calidad ya se aplican en los pipelines y varias tablas Plata ya llevan comentarios en Unity Catalog; falta el documento formal |
| Panel nativo en Databricks (AI/BI) | Planificado |
| Video del proyecto | Completo: [recorrido completo en YouTube](https://youtu.be/-aDD3cYoCOU) |

**Principio:** primero el negocio, luego los datos, después la arquitectura y por último la implementación. Los pipelines se diseñan sobre datos validados, no sobre suposiciones.

---

**Stanly Fernández** · [LinkedIn](https://www.linkedin.com/in/stanly-fernandez-data/) · [Portafolio](https://stanly06.github.io/) · [GitHub](https://github.com/Stanly06)
