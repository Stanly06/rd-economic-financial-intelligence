<p align="center"><b>Español</b> · <a href="04_Data_Source_Assessment.en.md">English</a></p>

# Evaluación de fuentes de datos

## Plataforma de Inteligencia Económica y Financiera de la República Dominicana

> **Evaluación de las fuentes de datos oficiales, públicas, confiables y técnicamente viables necesarias para construir la Plataforma de Inteligencia Económica y Financiera de la República Dominicana.**

---

## Información del documento

| Atributo | Detalle |
|---|---|
| **Nombre del proyecto** | Plataforma de Inteligencia Económica y Financiera de la República Dominicana (*RD Economic & Financial Intelligence Platform*) |
| **Tipo de documento** | Evaluación de fuentes de datos |
| **Versión del documento** | 1.0 |
| **Estado** | Borrador / perfilado de datos pendiente |
| **Tipo de proyecto** | Caso de estudio de ingeniería de datos e inteligencia de negocios |
| **Plataforma principal** | Databricks |
| **Enfoque de arquitectura** | Lakehouse / arquitectura Medallion |
| **Alcance geográfico** | República Dominicana |
| **Responsable del proyecto** | Stanly Fernandez |
| **Repositorio** | `rd-economic-financial-intelligence` |
| **Archivo de trabajo detallado** | `04_Data_Source_Assessment.xlsx` |

> Este es el documento de evaluación de la fase de descubrimiento de datos, conservado tal como se redactó. Las decisiones posteriores, ya validadas con los archivos reales, están en [`05_Detalle_Tecnico.md`](05_Detalle_Tecnico.md) y en el [README del proyecto](README.md).

---

# Tabla de contenido

1. [Propósito](#1-propósito)
2. [Objetivos de la evaluación](#2-objetivos-de-la-evaluación)
3. [Principio de gobernanza RD primero](#3-principio-de-gobernanza-rd-primero)
4. [Criterios de selección de fuentes](#4-criterios-de-selección-de-fuentes)
5. [Resumen de la evaluación de fuentes](#5-resumen-de-la-evaluación-de-fuentes)
6. [Banco Central de la República Dominicana](#6-banco-central-de-la-república-dominicana)
7. [MICM: precios de combustibles dominicanos](#7-micm-precios-de-combustibles-dominicanos)
8. [Pro Consumidor: precios al consumidor](#8-pro-consumidor-precios-al-consumidor)
9. [Ministerio de Agricultura: precios agrícolas](#9-ministerio-de-agricultura-precios-agrícolas)
10. [SIE: tarifas eléctricas](#10-sie-tarifas-eléctricas)
11. [Variable externa: petróleo internacional](#11-variable-externa-petróleo-internacional)
12. [Datos de vivienda y alquileres](#12-datos-de-vivienda-y-alquileres)
13. [Trazabilidad entre KPI y fuentes](#13-trazabilidad-entre-kpi-y-fuentes)
14. [Evaluación de la ingesta de datos](#14-evaluación-de-la-ingesta-de-datos)
15. [Decisión de fuentes del MVP](#15-decisión-de-fuentes-del-mvp)
16. [Riesgos de calidad de datos e ingeniería](#16-riesgos-de-calidad-de-datos-e-ingeniería)
17. [Estrategia preliminar de ingesta](#17-estrategia-preliminar-de-ingesta)
18. [Gobernanza de las fuentes](#18-gobernanza-de-las-fuentes)
19. [Requerimientos de perfilado de datos](#19-requerimientos-de-perfilado-de-datos)
20. [Definición de terminado](#20-definición-de-terminado)
21. [Próximos pasos](#21-próximos-pasos)

---

# 1. Propósito

El propósito de la **evaluación de fuentes de datos** es determinar si los datos que exigen las preguntas de negocio y el catálogo de KPI se pueden obtener de fuentes confiables y técnicamente sostenibles.

La evaluación conecta:

```text
Pregunta de negocio
        ↓
KPI
        ↓
Datos requeridos
        ↓
Fuente candidata
        ↓
Evaluación de la fuente
        ↓
Perfilado de datos
        ↓
Estrategia de ingesta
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

El objetivo es evitar que la implementación técnica comience antes de evaluar los datos requeridos.

Por eso este documento es el puente entre:

```text
DESCUBRIMIENTO DE NEGOCIO
        ↓
DESCUBRIMIENTO DE DATOS
        ↓
DISEÑO TÉCNICO
```

---

# 2. Objetivos de la evaluación

La evaluación de fuentes de datos analiza si cada fuente candidata puede apoyar los requerimientos analíticos de la plataforma.

Cada fuente se evalúa según:

- Institución
- Conjunto de datos
- Alcance geográfico
- Rol de la fuente
- Cobertura histórica
- Frecuencia de actualización
- Granularidad de los datos
- Mecanismo de acceso
- Formato del archivo
- Potencial de automatización
- Calidad esperada de los datos
- Estabilidad del esquema
- Viabilidad de la ingesta incremental
- Cobertura de KPI
- Complejidad de ingeniería
- Sostenibilidad legal y operativa
- Relevancia para el MVP

La evaluación también identifica:

- Fuentes adecuadas para el MVP
- Fuentes que requieren investigación adicional
- Fuentes más adecuadas para la Fase 2
- Fuentes que deben excluirse
- Variables externas que pueden apoyar el análisis económico dominicano

---

# 3. Principio de gobernanza RD primero

La plataforma sigue una regla explícita:

## Regla RD primero

> **La Plataforma de Inteligencia Económica y Financiera de la República Dominicana da prioridad a los datos que representan precios, indicadores económicos, mercados, condiciones financieras y condiciones de costo de vida en la República Dominicana.**

El sujeto analítico principal de la plataforma es:

```text
REPÚBLICA DOMINICANA
```

Por lo tanto, los conjuntos de datos centrales deben describir condiciones dominicanas.

Algunos ejemplos:

```text
IPC dominicano
Inflación dominicana
Tipo de cambio USD/DOP
Tasa de política monetaria dominicana
Precios de combustibles dominicanos
Precios al consumidor dominicanos
Precios agrícolas dominicanos
Tarifas eléctricas dominicanas
Costos de vivienda dominicanos
```

---

## 3.1 Regla sobre datos internacionales

Los conjuntos de datos internacionales no se incluyen solo porque sean económicamente interesantes.

Los datos internacionales solo pueden incorporarse cuando tengan una relación analítica clara con un KPI dominicano.

La regla de gobernanza es:

```text
SI Alcance_geográfico != "República Dominicana"
Y Rol_de_la_fuente != "Variable externa"

ENTONCES

Excluir el conjunto de datos de la plataforma
```

Ejemplo de una variable internacional aceptada:

```text
WTI / Brent
      ↓
Mercado internacional del petróleo
      ↓
Posible presión externa
      ↓
Precios de combustibles dominicanos
      ↓
Inflación / costo de vida dominicano
```

Por eso WTI y Brent se clasifican como:

```text
Alcance geográfico = Internacional
Rol de la fuente   = Variable externa
```

Nunca deben presentarse como datos de precios dominicanos.

---

# 4. Criterios de selección de fuentes

Las fuentes candidatas se evalúan en cinco dimensiones principales.

## 4.1 Relevancia para el negocio

El conjunto de datos debe apoyar al menos una pregunta de negocio o un KPI definido.

```text
Fuente
   ↓
KPI
   ↓
Pregunta de negocio
```

No deben incorporarse conjuntos de datos sin un propósito analítico claro.

---

## 4.2 Relevancia geográfica

Se da prioridad a:

```text
Datos de la República Dominicana
```

Las fuentes internacionales requieren una justificación explícita como variables externas.

---

## 4.3 Autoridad de la fuente

Las fuentes preferidas incluyen:

- Instituciones del gobierno dominicano
- Organismos reguladores dominicanos
- Instituciones estadísticas dominicanas
- Conjuntos de datos públicos oficiales
- Instituciones gubernamentales internacionales cuando se requieran para variables externas

Se prefieren las fuentes oficiales primarias sobre los agregadores secundarios.

---

## 4.4 Viabilidad técnica

Los formatos preferidos incluyen:

```text
API
JSON
CSV
XLSX
ODS
```

Los formatos menos deseables incluyen:

```text
HTML
PDF
Publicaciones manuales
```

Las fuentes en PDF no se rechazan automáticamente, pero añaden complejidad de extracción y validación.

---

## 4.5 Cobertura histórica

La profundidad histórica es importante para calcular:

```text
Variación mensual
Variación interanual
Variación acumulada del año
Medias móviles
Volatilidad
Estacionalidad
Correlación
Análisis de rezagos
Máximo / mínimo de 52 semanas
```

Un conjunto de datos con solo observaciones actuales puede apoyar el monitoreo, pero no todos los KPI históricos.

---

# 5. Resumen de la evaluación de fuentes

La evaluación actual identificó las siguientes fuentes principales.

| ID de la fuente | Institución | Dominio | Geografía | Rol | MVP |
|---|---|---|---|---|---|
| SRC-001 | BCRD | IPC | República Dominicana | Doméstica central | Sí |
| SRC-002 | BCRD | Grupos del IPC | República Dominicana | Doméstica central | Sí |
| SRC-003 | BCRD | Inflación subyacente | República Dominicana | Doméstica central | Sí |
| SRC-004 | BCRD | USD/DOP | República Dominicana | Doméstica central | Sí |
| SRC-005 | BCRD | Política monetaria | República Dominicana | Doméstica central | Sí |
| SRC-006 | MICM | Precios de combustibles | República Dominicana | Doméstica central | Sí |
| SRC-007 | Pro Consumidor | Precios al consumidor | República Dominicana | Doméstica central | Sí |
| SRC-008 | Pro Consumidor | Encuestas de precios | República Dominicana | Apoyo / respaldo | Apoyo |
| SRC-009 | Ministerio de Agricultura | Precios al productor | República Dominicana | Doméstica central | Sí |
| SRC-010 | Ministerio de Agricultura | Precios al por mayor | República Dominicana | Doméstica central | Sí |
| SRC-011 | Ministerio de Agricultura | Precios al detalle | República Dominicana | Doméstica central | Sí |
| SRC-012 | Ministerio de Agricultura | Precios interdiarios | República Dominicana | Doméstica central | Sí |
| SRC-013 | Ministerio de Agricultura | Precios en supermercados | República Dominicana | Doméstica central | Sí |
| SRC-014 | SIE | Tarifas eléctricas | República Dominicana | Doméstica central | Fase 2 |
| SRC-015 | EIA de EE. UU. | WTI / Brent | Internacional | Variable externa | Sí (externa) |
| SRC-016 | Por definir | Vivienda / alquileres | República Dominicana | Doméstica central | Diferida |

---

# 6. Banco Central de la República Dominicana

Se espera que el **Banco Central de la República Dominicana (BCRD)** sea la fuente principal del componente macroeconómico y financiero de la plataforma.

Los conjuntos de datos iniciales del BCRD incluyen:

```text
BCRD
│
├── Índice de Precios al Consumidor
├── IPC por grupo de gasto
├── Inflación subyacente
├── Tipo de cambio USD/DOP
└── Tasa de política monetaria
```

---

## 6.1 Índice de Precios al Consumidor

### ID de la fuente

```text
SRC-001
```

### Dominio

```text
Inflación e IPC
```

### Alcance geográfico

```text
República Dominicana
```

### Rol de la fuente

```text
Doméstica central
```

### Frecuencia esperada

```text
Mensual
```

### KPI que apoya

```text
INF-001 Índice IPC
INF-002 Inflación mensual
INF-003 Inflación interanual
INF-004 Inflación acumulada del año
```

### Evaluación preliminar

```text
Valor de negocio:             ALTO
Valor histórico:              ALTO
Potencial de automatización:  ALTO
Riesgo de calidad de datos:   BAJO
Decisión para el MVP:         INCLUIR
```

Antes de la implementación, se debe perfilar el conjunto de datos realmente descargado.

---

# 6.2 IPC por grupo de gasto

### ID de la fuente

```text
SRC-002
```

Apoya:

```text
INF-006 Inflación por grupo de gasto
```

Granularidad analítica esperada:

```text
Mes
×
Grupo de gasto
```

Consideración de ingeniería potencial:

Las clasificaciones históricas o los períodos base del IPC pueden introducir cambios en la taxonomía de categorías.

Esto debe evaluarse durante el perfilado de datos.

---

# 6.3 Inflación subyacente

### ID de la fuente

```text
SRC-003
```

Apoya:

```text
INF-005 Inflación subyacente
```

La plataforma debe conservar la metodología oficial de la fuente.

El proyecto no debe redefinir por su cuenta la inflación subyacente.

---

# 6.4 Tipo de cambio USD/DOP

### ID de la fuente

```text
SRC-004
```

### Dominio

```text
Tipo de cambio
```

### Alcance geográfico

```text
República Dominicana
```

El tipo de cambio USD/DOP representa el valor del peso dominicano frente al dólar estadounidense y por eso sigue siendo un indicador analítico doméstico.

Las observaciones potenciales incluyen:

```text
Fecha
Tasa de compra
Tasa de venta
Apreciación / depreciación
```

KPI que apoya:

```text
FX-001 Tasa de compra USD/DOP
FX-002 Tasa de venta USD/DOP
FX-003 Variación diaria del tipo de cambio
FX-004 Variación mensual del tipo de cambio
FX-005 Variación interanual del tipo de cambio
FX-006 Variación acumulada del año del tipo de cambio
FX-007 Media móvil de 30 días
FX-008 Máximo de 52 semanas
FX-009 Mínimo de 52 semanas
```

### Evaluación

```text
Preparación de la fuente:        ALTA
Potencial de automatización:     ALTO
Complejidad de ingeniería:       BAJA
MVP:                             SÍ
```

Este conjunto de datos es un candidato sólido para uno de los primeros pipelines de ingesta implementados en Databricks.

---

# 6.5 Tasa de política monetaria

### ID de la fuente

```text
SRC-005
```

### Dominio

```text
Política monetaria
```

KPI que apoya:

```text
MON-001 Tasa de política monetaria
MON-002 Cambio en la tasa de política
MON-003 Cambio acumulado del año de la tasa de política
MON-004 Diferencial entre inflación y tasa de política
MON-005 Aproximación de la tasa de política real
```

La estructura natural debe conservar las fechas de vigencia de la tasa de política, en lugar de generar artificialmente nuevas observaciones cuando no hubo un cambio de política.

Estructura potencial:

```text
Fecha de vigencia
Tasa de política
```

Más adelante se puede derivar una vista analítica mensual en Plata u Oro.

---

# 7. MICM: precios de combustibles dominicanos

El **Ministerio de Industria, Comercio y Mipymes (MICM)** es la fuente candidata principal de los precios oficiales de combustibles dominicanos.

### ID de la fuente

```text
SRC-006
```

### Alcance geográfico

```text
República Dominicana
```

### Dominio

```text
Mercado de combustibles
```

### Frecuencia esperada

```text
Semanal
```

Las categorías de combustible potenciales incluyen:

```text
Gasolina Premium
Gasolina Regular
Gasoil Premium
Gasoil Regular
GLP
Gas natural
Otros combustibles publicados
```

La taxonomía real se derivará de la fuente.

KPI que apoya:

```text
FUEL-001 Precio actual del combustible
FUEL-002 Precio de la semana anterior
FUEL-003 Variación semanal del precio
FUEL-004 Variación semanal del precio %
FUEL-005 Variación mensual del precio %
FUEL-006 Variación interanual del precio %
FUEL-007 Variación acumulada del año del precio %
FUEL-008 Media móvil de 4 semanas
FUEL-009 Media móvil de 12 semanas
FUEL-010 Máximo de 52 semanas
FUEL-011 Mínimo de 52 semanas
FUEL-012 Volatilidad del precio del combustible
```

### Evaluación

```text
Valor de negocio:                ALTO
Relevancia para RD:              ALTA
Valor histórico:                 ALTO
Potencial de automatización:     MEDIO
Complejidad de ingeniería:       MEDIA
Decisión para el MVP:            INCLUIR
```

### Riesgo principal

La mayor incertidumbre no es la relevancia económica de los datos.

El problema principal es:

```text
Consistencia del formato de publicación histórico
```

Antes de diseñar la ingesta, se deben recopilar y comparar archivos históricos representativos.

---

# 8. Pro Consumidor: precios al consumidor

Pro Consumidor es una fuente candidata principal para el análisis de precios al consumidor y de la canasta básica.

### Fuente principal

```text
SRC-007
```

### Fuente de apoyo

```text
SRC-008
```

### Alcance geográfico

```text
República Dominicana
```

Los formatos estructurados potenciales incluyen:

```text
XLSX
CSV
ODS
JSON
```

Se deben preferir los formatos estructurados sobre los informes en PDF.

---

## 8.1 KPI que apoya

Potencialmente apoyados:

```text
CON-001 Precio promedio del producto
CON-002 Precio mediano del producto
CON-003 Precio mínimo del producto
CON-004 Precio máximo del producto
CON-005 Variación mensual del producto
CON-006 Variación interanual del producto
CON-007 Variación acumulada del año del producto
CON-008 Volatilidad del precio del producto
CON-009 Diferencia regional de precio %
CON-010 Índice de precios por categoría
```

Sin embargo, no todos los KPI deben considerarse validados automáticamente.

---

## 8.2 Dependencia histórica

Métricas como:

```text
Variación interanual
Variación acumulada del año
Estacionalidad
Volatilidad de largo plazo
```

requieren observaciones históricas comparables.

Por lo tanto:

```text
KPI de precios actuales → Alta viabilidad

KPI de cambio histórico → Dependen de la comparabilidad histórica
```

Esto se probará durante el perfilado de datos.

---

## 8.3 Comparabilidad de productos

Los productos de consumo pueden diferir en:

```text
Producto
Marca
Presentación
Cantidad
Unidad
Tienda
Ubicación
Fecha
```

Por lo tanto:

```text
Arroz Marca A — 1 lb
```

no debe tratarse automáticamente como equivalente a:

```text
Arroz Marca B — 5 lb
```

La estandarización puede requerir eventualmente métricas normalizadas como:

```text
DOP por libra
DOP por kilogramo
DOP por litro
DOP por unidad
```

donde sea económicamente apropiado.

---

# 9. Ministerio de Agricultura: precios agrícolas

Los datos agrícolas representan uno de los dominios potenciales más ricos identificados durante la evaluación.

Las capas potenciales incluyen:

```text
Sistema de precios agrícolas
│
├── Precios al productor
├── Precios al por mayor
├── Precios al detalle
├── Precios de mercados interdiarios
└── Precios en supermercados
```

Esto abre la posibilidad de analizar distintas etapas de la cadena de precios agrícolas dominicana.

---

# 9.1 Precios al productor

### ID de la fuente

```text
SRC-009
```

Granularidad analítica potencial:

```text
Período
×
Producto
×
Región
```

Esta capa representa los precios más cercanos a la producción agrícola.

---

# 9.2 Precios al por mayor

### ID de la fuente

```text
SRC-010
```

Granularidad potencial:

```text
Período
×
Producto
×
Mercado mayorista
×
Región
```

---

# 9.3 Precios al detalle

### ID de la fuente

```text
SRC-011
```

Granularidad potencial:

```text
Período
×
Producto
×
Mercado minorista
×
Región
```

---

# 9.4 Precios interdiarios

### ID de la fuente

```text
SRC-012
```

Este conjunto de datos puede ofrecer observaciones de mayor frecuencia que los conjuntos históricos mensuales.

Los casos de uso potenciales incluyen:

```text
Monitoreo de precios de corto plazo
Volatilidad de precios
Diferencias entre mercados
Diferencias regionales
Movimientos rápidos de precios
```

---

# 9.5 Precios en supermercados

### ID de la fuente

```text
SRC-013
```

Granularidad potencial:

```text
Período
×
Producto
×
Cadena de supermercados
```

Esta fuente puede ofrecer un puente analítico útil entre:

```text
Precios agrícolas
        ↓
Distribución minorista
        ↓
Precios al consumidor
```

---

# 9.6 KPI agrícolas

Estas fuentes apoyan potencialmente:

```text
AGR-001 Precio agrícola promedio
AGR-002 Variación mensual del precio %
AGR-003 Variación interanual del precio %
AGR-004 Variación acumulada del año del precio %
AGR-005 Volatilidad del precio
AGR-006 Índice estacional de precios
AGR-007 Diferencia regional de precio %
```

### Evaluación

```text
Relevancia para RD:                  ALTA
Cobertura histórica:                 ALTA
Valor de negocio:                    ALTO
Potencial de automatización:         ALTO / MEDIO
Complejidad de ingeniería:           MEDIA
Decisión para el MVP:                INCLUIR
```

Se espera que el principal desafío de ingeniería sea la estandarización.

Los problemas potenciales incluyen:

```text
Nombres de productos
Diferencias de unidades
Clasificaciones de mercados
Nombres de regiones
Diferencias en la estructura de los archivos
Períodos faltantes
```

---

# 10. SIE: tarifas eléctricas

La **Superintendencia de Electricidad (SIE)** es la fuente candidata principal de las tarifas eléctricas reguladas.

### ID de la fuente

```text
SRC-014
```

### Alcance geográfico

```text
República Dominicana
```

Las dimensiones potenciales incluyen:

```text
Período
Distribuidora
Categoría tarifaria
Bloque de consumo
Precio por kWh
```

Las distribuidoras potenciales incluyen:

```text
EDENORTE
EDESUR
EDEESTE
```

KPI que apoya:

```text
ENE-001 Tarifa eléctrica
ENE-002 Variación mensual de la tarifa %
ENE-003 Variación interanual de la tarifa %
ENE-004 Variación acumulada del año de la tarifa %
ENE-005 Costo promedio por kWh
```

### Evaluación

```text
Relevancia para RD:                  ALTA
Autoridad de la fuente:              ALTA
Complejidad de ingeniería:           MAYOR
Potencial de automatización:         MEDIO / BAJO
Decisión para el MVP:                FASE 2
```

El desafío principal es que la información tarifaria puede requerir procesar documentos regulatorios y entender las categorías tarifarias y los bloques de consumo.

Por eso la electricidad sigue siendo valiosa, pero no es necesaria para el MVP inicial.

> **Actualización posterior:** esta fuente se validó finalmente con el anexo del MEM (ver el [catálogo de KPI, sección 15](03_Business_Questions_KPI_Catalog.md#15-kpi-de-energía-y-electricidad)) y quedó incluida en la plataforma.

---

# 11. Variable externa: petróleo internacional

### ID de la fuente

```text
SRC-015
```

### Rol de la fuente

```text
Variable externa
```

### Alcance geográfico

```text
Internacional
```

Referencias (*benchmarks*) potenciales:

```text
WTI
Brent
```

Estos precios no se consideran datos dominicanos.

Su inclusión se justifica solo porque pueden dar contexto útil para analizar los precios de combustibles dominicanos.

---

## 11.1 KPI que apoya

```text
OIL-001 Precio del WTI
OIL-002 Precio del Brent
OIL-003 WTI, variación semanal %
OIL-004 Brent, variación semanal %
OIL-005 WTI, variación mensual %
OIL-006 Brent, variación mensual %
OIL-007 WTI, media móvil de 30 días
OIL-008 Brent, media móvil de 30 días
```

Estos indicadores deben presentarse como:

```text
Indicadores del mercado externo
```

y no como indicadores económicos dominicanos.

---

## 11.2 Análisis de relaciones

Relaciones potenciales:

```text
WTI_t   ↔ Combustible dominicano_t
WTI_t   ↔ Combustible dominicano_t+1
WTI_t   ↔ Combustible dominicano_t+2
WTI_t   ↔ Combustible dominicano_t+4

Brent_t ↔ Combustible dominicano_t
Brent_t ↔ Combustible dominicano_t+1
Brent_t ↔ Combustible dominicano_t+2
Brent_t ↔ Combustible dominicano_t+4
```

KPI de relaciones que apoya:

```text
REL-001 Correlación petróleo/combustible
REL-002 Correlación petróleo/combustible con rezago T+1
REL-003 Correlación petróleo/combustible con rezago T+2
REL-004 Correlación petróleo/combustible con rezago T+4
```

La frecuencia debe alinearse antes de calcular estas relaciones.

Por ejemplo:

```text
Petróleo diario
    ↓
Agregación semanal
    ↓
Combustible dominicano semanal
```

---

## Limitación analítica

```text
Correlación ≠ Causalidad
```

Estas métricas deben interpretarse como relaciones exploratorias.

No deben presentarse automáticamente como evidencia de que los movimientos del precio internacional del petróleo causaron un movimiento específico en el precio de los combustibles dominicanos.

---

# 12. Datos de vivienda y alquileres

### ID de la fuente

```text
SRC-016
```

### Alcance geográfico

```text
República Dominicana
```

### KPI inicial

```text
HOU-001 Precio mediano de oferta de alquiler
```

### Estado actual

```text
Pendiente de validación de la fuente
```

### Decisión para el MVP

```text
DIFERIR
```

En esta etapa todavía no se ha aprobado una fuente suficientemente sostenible que combine:

```text
Cobertura histórica
Ubicación
Características de la propiedad
Observaciones consistentes
Acceso automatizado legal
```

El proyecto no usará scraping no autorizado como solución alternativa.

Este dominio puede reconsiderarse durante la Fase 2.

---

# 13. Trazabilidad entre KPI y fuentes

El mapeo actual es:

| Dominio | Rango de KPI | Fuente principal | Estado |
|---|---|---|---|
| Inflación | INF-001–INF-004 | SRC-001 | MVP |
| Grupos de inflación | INF-006 | SRC-002 | MVP |
| Inflación subyacente | INF-005 | SRC-003 | MVP |
| Tipo de cambio | FX-001–FX-009 | SRC-004 | MVP |
| Política monetaria | MON-001–MON-005 | SRC-005 + SRC-001 | MVP |
| Combustibles | FUEL-001–FUEL-012 | SRC-006 | MVP |
| Petróleo internacional | OIL-001–OIL-008 | SRC-015 | Variable externa |
| Relaciones petróleo/combustible | REL-001–REL-004 | SRC-015 + SRC-006 | MVP / Fase 2 |
| Precios al consumidor | CON-001–CON-010 | SRC-007 + SRC-013 | Condicional |
| Precios agrícolas | AGR-001–AGR-007 | SRC-009–SRC-013 | MVP |
| Electricidad | ENE-001–ENE-005 | SRC-014 | Fase 2 |
| Vivienda | HOU-001 | SRC-016 | Diferida |

---

# 14. Evaluación de la ingesta de datos

Cada fuente requerirá una estrategia de ingesta distinta.

La plataforma no debe forzar todos los conjuntos de datos a un mismo mecanismo de ingesta.

Los patrones potenciales incluyen:

```text
Archivo estructurado
     ↓
Descarga programada
     ↓
Bronce

API / endpoint estructurado
     ↓
Solicitud incremental
     ↓
Bronce

Publicación periódica
     ↓
Detección de archivo nuevo
     ↓
Bronce

PDF
     ↓
Obtención del documento
     ↓
Extracción
     ↓
Validación
     ↓
Bronce / preparación (staging)
```

---

## Patrones preliminares por fuente

| Fuente | Entrada preferida | Patrón esperado |
|---|---|---|
| BCRD, IPC | Exportación estructurada | Ingesta programada |
| BCRD, tipo de cambio | Excel / estructurado | Ingesta diaria |
| BCRD, TPM | Serie estructurada | Ingesta sensible a eventos |
| MICM, combustibles | Publicación / archivo | Ingesta semanal |
| Pro Consumidor | CSV / JSON | Ingesta de archivo estructurado |
| Agricultura | XLSX / CSV | Ingesta de archivo |
| Petróleo internacional | Datos estructurados | Ingesta diaria de variable externa |
| SIE | PDF | Extracción de documentos, Fase 2 |
| Vivienda | Por definir | Diferida |

Estas estrategias siguen siendo preliminares hasta que se perfilen los archivos reales.

---

# 15. Decisión de fuentes del MVP

Con base en el valor de negocio, la relevancia para RD, la disponibilidad de datos, la profundidad histórica y el esfuerzo de ingeniería, el MVP recomendado es:

```text
PLATAFORMA DE INTELIGENCIA ECONÓMICA Y FINANCIERA DE RD

MVP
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
├── Consumo / canasta básica
│      └── Pro Consumidor
│
├── Precios agrícolas
│      └── Ministerio de Agricultura
│
└── Variable externa
       └── WTI / Brent
```

---

## Fase 2

```text
Electricidad
    └── SIE

Vivienda
    └── Fuente por definir

Análisis avanzado entre dominios
```

Esto ofrece un alcance suficiente para una plataforma sustancial de ingeniería de datos e inteligencia de negocios de extremo a extremo, sin aumentar innecesariamente la primera fase de implementación.

---

# 16. Riesgos de calidad de datos e ingeniería

La evaluación de fuentes identificó varios riesgos que deben probarse durante el perfilado de datos.

---

## 16.1 Cambios de esquema

Es posible que los archivos históricos no contengan siempre los mismos:

```text
Nombres de columnas
Orden de columnas
Tipos de datos
Categorías
Unidades
Estructuras de archivo
```

---

## 16.2 Nombres de productos

Un mismo producto puede aparecer como:

```text
Platano
Plátano
Platano Barahonero
Plátano Barahonero
```

Será necesaria una posible estandarización.

---

## 16.3 Estandarización de unidades

Ejemplos:

```text
lb
libra
kg
unidad
docena
galón
litro
```

Estas unidades no pueden compararse a ciegas.

Eventualmente se necesitará una estrategia de unidad canónica.

---

## 16.4 Observaciones faltantes

Las publicaciones gubernamentales pueden no contener observaciones para todos los períodos esperados.

Controles potenciales:

```text
Detección de fechas faltantes
Alerta de publicación faltante
Observación de producto faltante
Cobertura regional incompleta
```

---

## 16.5 Duplicados

Deben evaluarse las posibles claves de negocio.

Ejemplo:

```text
Fecha
+
Producto
+
Tienda
+
Ubicación
+
Presentación
```

puede formar una clave lógica en algunos conjuntos de datos de consumo.

La clave real debe derivarse de los datos.

---

## 16.6 Cambios históricos de taxonomía

Las categorías pueden cambiar con el tiempo.

Ejemplos:

```text
Categorías del IPC
Nombres de productos agrícolas
Categorías de combustibles
Clasificaciones regionales
```

La estandarización histórica debe conservar el linaje de la fuente.

---

# 17. Estrategia preliminar de ingesta

El eventual pipeline de Databricks puede seguir:

```text
FUENTES OFICIALES
       ↓
INGESTA
       ↓
BRONCE
       ↓
VALIDACIÓN
       ↓
PLATA
       ↓
ORO
       ↓
DATABRICKS SQL
       ↓
POWER BI
```

Sin embargo, los mecanismos de ingesta variarán según la fuente.

---

## 17.1 Principio de Bronce

Bronce debe conservar la fuente original lo más fielmente posible.

Metadatos potenciales:

```text
source_id
source_url
source_file
ingestion_timestamp
source_publication_date
file_hash
batch_id
ingestion_status
```

En general, no deben ocurrir transformaciones de negocio en Bronce.

---

## 17.2 Responsabilidades de Plata

Plata se encargará eventualmente de:

```text
Normalización de esquemas
Aplicación de tipos de datos
Normalización de fechas
Normalización de productos
Estandarización de unidades
Manejo de duplicados
Manejo de nulos
Mapeo de categorías
Normalización geográfica
Validación de calidad de datos
```

---

## 17.3 Responsabilidades de Oro

Oro contendrá métricas analíticas listas para el negocio.

Los conjuntos de datos candidatos actuales incluyen:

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

Candidatos de la Fase 2:

```text
gold.energy_price_metrics
gold.housing_price_metrics
```

Siguen siendo conceptuales hasta que se completen el perfilado y el modelado de datos.

---

# 18. Gobernanza de las fuentes

Cada fuente debe mantener eventualmente metadatos como:

```text
source_id
institution
dataset_name
source_role
geographic_scope
source_url
access_method
format
frequency
expected_grain
owner
active_flag
last_successful_ingestion
```

Posible tabla de metadatos futura:

```text
metadata.data_sources
```

Esto permitirá a los pipelines mantener la trazabilidad desde la fuente hasta el resultado analítico.

---

## 18.1 Gobernanza de variables externas

Las fuentes externas requieren:

```text
Rol de la fuente = Variable externa
```

y deben tener:

```text
KPI dominicano vinculado
        +
Propósito analítico documentado
```

De lo contrario, no deben incluirse.

---

# 19. Requerimientos de perfilado de datos

Completar la evaluación de fuentes **no** significa que los conjuntos de datos físicos se hayan validado por completo.

La siguiente actividad técnica es:

# Perfilado de datos

Se deben descargar e inspeccionar los archivos reales de las fuentes.

Para cada conjunto de datos, el perfilado debe evaluar:

### Esquema

```text
Nombres de columnas
Cantidad de columnas
Tipos de datos
Orden de columnas
Estructuras anidadas
```

### Completitud

```text
Cantidad de filas
Cantidad de nulos
Períodos faltantes
Categorías faltantes
```

### Unicidad

```text
Filas duplicadas
Claves de negocio candidatas
Observaciones duplicadas
```

### Cobertura temporal

```text
Fecha mínima
Fecha máxima
Fechas faltantes
Consistencia de la frecuencia
```

### Validación numérica

```text
Valor mínimo
Valor máximo
Promedio
Mediana
Desviación estándar
Valores atípicos
Valores negativos
Ceros inesperados
```

### Validación categórica

```text
Productos distintos
Regiones distintas
Tiendas distintas
Tipos de combustible distintos
Categorías del IPC distintas
Unidades distintas
```

### Requerimientos de estandarización

```text
Normalización de fechas
Normalización de texto
Normalización de productos
Conversión de unidades
Normalización de ubicaciones
Mapeo de categorías
```

---

# 20. Definición de terminado

La evaluación de fuentes de datos se considerará completa para la etapa de descubrimiento de datos cuando:

- Se hayan identificado las fuentes candidatas.
- Se haya clasificado el alcance geográfico.
- Se separen las fuentes domésticas de las externas.
- Cada fuente tenga un rol analítico definido.
- Las fuentes estén mapeadas a KPI.
- La cobertura histórica se haya evaluado de forma preliminar.
- Se documente la frecuencia de actualización esperada.
- Se documente la granularidad esperada.
- Se hayan evaluado los formatos disponibles.
- Se haya evaluado el potencial de automatización.
- Se hayan identificado los principales riesgos de ingeniería.
- Se documenten las decisiones de MVP / Fase 2.
- Las variables externas tengan una justificación documentada.
- Las fuentes no respaldadas se hayan diferido en lugar de incorporarse artificialmente.
- Exista la evaluación detallada en Excel.
- Exista la evaluación en Markdown legible en GitHub.
- Se hayan identificado los conjuntos de datos que requieren perfilado físico.

---

# 21. Próximos pasos

El proyecto ha avanzado por:

```text
01 — Documento de requerimientos de negocio
              COMPLETO
                  ↓
02 — Acta del proyecto
              COMPLETO
                  ↓
03 — Preguntas de negocio y catálogo de KPI
              COMPLETO
                  ↓
04 — Evaluación de fuentes de datos
              COMPLETO
                  ↓
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PERFILADO DE DATOS
              SIGUIENTE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
                  ↓
05 — Diccionario de datos
                  ↓
06 — Mapeo de origen a destino
                  ↓
07 — Arquitectura de la solución
                  ↓
08 — Modelo de datos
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

> **Nota:** esta secuencia refleja el plan original de la fase de descubrimiento. El perfilado, la ingeniería y el análisis ya se completaron; el estado actual está en el [README del proyecto](README.md).

---

## Siguiente actividad inmediata

La siguiente actividad es el **perfilado de datos**.

El orden de perfilado recomendado es:

```text
1. BCRD — USD/DOP
2. BCRD — IPC
3. BCRD — Tasa de política monetaria
4. MICM — Precios de combustibles
5. Pro Consumidor — Precios al consumidor
6. Ministerio de Agricultura — Precios agrícolas
7. WTI / Brent — Variable externa
```

El primer ejercicio de perfilado debe usar **USD/DOP**, porque ofrece un conjunto de datos relativamente claro y manejable para establecer la metodología de perfilado que luego se reutilizará en las fuentes más complejas.

Para cada fuente, el proyecto debe:

```text
Descargar el conjunto de datos real
        ↓
Conservar el archivo original
        ↓
Inspeccionar la estructura
        ↓
Perfilar los datos
        ↓
Documentar los hallazgos
        ↓
Definir la clave de negocio candidata
        ↓
Definir las reglas de calidad de datos
        ↓
Actualizar la evaluación de fuentes
        ↓
Alimentar el diccionario de datos
```

Solo después de perfilar los conjuntos de datos reales debe el proyecto cerrar el diseño de las tablas Bronce y Plata.

---

# Historial del documento

| Versión | Fecha | Descripción | Autor |
|---|---|---|---|
| **1.0** | Septiembre de 2026 | Versión inicial de la evaluación de fuentes de datos | Stanly Fernandez |

---

# Documentación relacionada del proyecto

| Documento | Formato | Estado |
|---|---|---|
| `01_Business_Requirements_Document` | DOCX / Markdown | Completo |
| `02_Project_Charter` | DOCX / Markdown | Completo |
| `03_Business_Questions_KPI_Catalog` | XLSX / Markdown | Completo |
| `04_Data_Source_Assessment` | XLSX / Markdown | Completo |
| `05_Data_Dictionary` | Por definir | Planificado |
| `06_Source_to_Target_Mapping` | Por definir | Planificado |
| `07_Solution_Architecture` | Por definir | Planificado |
| `08_Data_Model` | Por definir | Planificado |
| `09_Data_Quality_Rules` | Por definir | Planificado |

---

# Principio de ingeniería

> **No diseñes pipelines alrededor de suposiciones. Diseña pipelines alrededor de datos validados.**

Por eso el proyecto sigue:

```text
Requerimientos de negocio
        ↓
Preguntas de negocio
        ↓
KPI
        ↓
Evaluación de fuentes
        ↓
Perfilado de datos reales
        ↓
Contrato de datos
        ↓
Arquitectura
        ↓
Ingeniería
        ↓
Analítica
```

Esto asegura que la implementación técnica siga conectada directamente con requerimientos de negocio medibles y con datos de origen validados.

---

**RD Economic & Financial Intelligence Platform**  
*Proyecto de portafolio de ingeniería de datos e inteligencia de negocios de extremo a extremo*
