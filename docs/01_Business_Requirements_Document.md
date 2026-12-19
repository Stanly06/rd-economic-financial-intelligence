<p align="center"><b>Español</b> · <a href="01_Business_Requirements_Document.en.md">English</a></p>

# Documento de requerimientos de negocio

## Plataforma de Inteligencia Económica y Financiera de la República Dominicana

> **Plataforma Lakehouse de Databricks de punta a punta para la analítica económica, financiera, de inflación y de costo de vida en la República Dominicana**

---

## Información del documento

| Atributo | Detalle |
|---|---|
| **Nombre del proyecto** | Plataforma de Inteligencia Económica y Financiera de la República Dominicana (*RD Economic & Financial Intelligence Platform*) |
| **Tipo de documento** | Documento de requerimientos de negocio (BRD) |
| **Versión del documento** | 1.0 |
| **Estado** | Borrador |
| **Inicio del proyecto** | Septiembre de 2026 |
| **Tipo de proyecto** | Caso de estudio de ingeniería de datos e inteligencia de negocios |
| **Plataforma objetivo** | Databricks |
| **Enfoque de arquitectura** | Lakehouse / arquitectura Medallion |
| **Alcance geográfico** | República Dominicana |
| **Responsable del proyecto** | Stanly Fernández |
| **Repositorio** | `rd-economic-financial-intelligence` |

---

## Tabla de contenido

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Problema de negocio](#2-problema-de-negocio)
3. [Objetivo de negocio](#3-objetivo-de-negocio)
4. [Metas del proyecto](#4-metas-del-proyecto)
5. [Usuarios y partes interesadas](#5-usuarios-y-partes-interesadas)
6. [Dominios de negocio](#6-dominios-de-negocio)
7. [Preguntas de negocio clave](#7-preguntas-de-negocio-clave)
8. [KPI de alto nivel](#8-kpi-de-alto-nivel)
9. [Requerimientos funcionales](#9-requerimientos-funcionales)
10. [Requerimientos no funcionales](#10-requerimientos-no-funcionales)
11. [Requerimientos de actualización de datos](#11-requerimientos-de-actualización-de-datos)
12. [Entregables de alto nivel](#12-entregables-de-alto-nivel)
13. [Alcance del proyecto](#13-alcance-del-proyecto)
14. [Supuestos](#14-supuestos)
15. [Restricciones](#15-restricciones)
16. [Criterios de éxito](#16-criterios-de-éxito)
17. [Fases del proyecto](#17-fases-del-proyecto)
18. [Trazabilidad de requerimientos](#18-trazabilidad-de-requerimientos)
19. [Aprobación del documento](#19-aprobación-del-documento)
20. [Próximos pasos](#20-próximos-pasos)

> Este documento es el de la fase inicial de descubrimiento de negocio (septiembre de 2026) y se conserva como se redactó entonces. El estado actual de la implementación está en el [índice de la documentación](README.md).

---

# 1. Resumen ejecutivo

La **Plataforma de Inteligencia Económica y Financiera de la República Dominicana** es una iniciativa de ingeniería de datos e inteligencia de negocios de punta a punta, diseñada para centralizar, procesar, analizar y visualizar los principales indicadores económicos, financieros, monetarios, energéticos, de precios al consumidor y de costo de vida de la República Dominicana.

La información económica relevante para hogares, empresas, analistas y tomadores de decisiones está hoy repartida entre varias instituciones, sitios web, archivos, informes y formatos de publicación.

La plataforma propuesta consolidará fuentes de datos seleccionadas en un **Lakehouse de Databricks** centralizado, donde los datos se ingerirán, validarán, estandarizarán, transformarán y prepararán para el consumo analítico.

Se espera que la plataforma apoye:

- El análisis económico histórico
- El monitoreo de la inflación
- El análisis del tipo de cambio
- El análisis de la política monetaria
- El análisis de combustibles y petróleo internacional
- El monitoreo de precios al consumidor
- El análisis de precios agrícolas
- El análisis de costos de energía
- El análisis del costo de vida
- El análisis económico entre dominios

La solución final ofrecerá conjuntos de datos analíticos curados para **Databricks SQL**, paneles interactivos y **Power BI**.

---

# 2. Problema de negocio

La información económica y financiera de la República Dominicana está repartida entre varias fuentes independientes.

Estas fuentes pueden diferir en:

- Formato de publicación
- Cobertura histórica
- Frecuencia de actualización
- Granularidad de los datos
- Unidades de medida
- Cobertura geográfica
- Convenciones de nombres
- Estructuras de datos
- Métodos de acceso

Por ejemplo, un analista que quiera entender la evolución del costo de vida dominicano puede tener que obtener por separado información sobre:

- Inflación
- Tipo de cambio
- Política monetaria
- Precios de combustibles
- Precios internacionales del petróleo
- Productos de consumo
- Productos agrícolas
- Electricidad
- Vivienda

La falta de una capa analítica centralizada dificulta comparar estas variables de manera consistente a lo largo del tiempo.

Por lo tanto, el problema de negocio puede resumirse así:

> **La información económica y de costo de vida de la República Dominicana está fragmentada en varias fuentes, lo que limita el análisis histórico eficiente, la comparación entre dominios y el monitoreo centralizado.**

---

# 3. Objetivo de negocio

El objetivo de negocio principal es crear una plataforma de inteligencia económica centralizada, capaz de transformar datos públicos y externos fragmentados en información analítica confiable, estructurada y reutilizable.

La plataforma debe permitir a los usuarios:

- Monitorear indicadores económicos importantes.
- Analizar tendencias históricas.
- Comparar variables económicas.
- Identificar movimientos de precios significativos.
- Evaluar presiones inflacionarias.
- Monitorear los movimientos del tipo de cambio.
- Analizar los mercados de combustibles y de petróleo internacional.
- Evaluar componentes seleccionados del costo de vida.
- Identificar estacionalidad y volatilidad.
- Producir KPI económicos consistentes.
- Consumir la información analítica mediante paneles interactivos.

---

# 4. Metas del proyecto

El proyecto tiene las siguientes metas de alto nivel:

1. Identificar fuentes de datos económicos relevantes y confiables.

2. Centralizar los conjuntos de datos seleccionados en un Lakehouse de Databricks.

3. Preservar las observaciones históricas.

4. Estandarizar conjuntos de datos heterogéneos.

5. Implementar una arquitectura Medallion escalable.

6. Desarrollar procesos de ingesta automatizados donde sea técnicamente posible.

7. Implementar la validación de calidad de datos.

8. Crear conjuntos de datos analíticos reutilizables.

9. Definir y calcular KPI económicos estandarizados.

10. Habilitar el análisis económico entre dominios.

11. Automatizar los flujos de trabajo recurrentes de procesamiento de datos.

12. Desarrollar capacidades analíticas con Databricks SQL.

13. Desarrollar paneles interactivos de Databricks.

14. Desarrollar paneles de Power BI.

15. Mantener la documentación técnica y de negocio.

16. Crear un proyecto de portafolio de ingeniería de datos de punta a punta y reproducible.

---

# 5. Usuarios y partes interesadas

La plataforma está diseñada como un caso de estudio de portafolio; por lo tanto, lo siguiente representa usuarios potenciales y no partes interesadas organizacionales confirmadas.

| Usuario / parte interesada | Necesidad principal |
|---|---|
| **Ejecutivo / tomador de decisiones** | Visión económica general de alto nivel |
| **Analista económico** | Tendencias macroeconómicas y análisis histórico |
| **Analista financiero** | Tipo de cambio, tasas de interés, indicadores monetarios |
| **Analista bancario** | Condiciones monetarias y financieras |
| **Analista de riesgo** | Volatilidad e indicadores de riesgo económico |
| **Analista de negocio** | Tendencias de negocio e interpretación de KPI |
| **Analista de datos** | Conjuntos de datos analíticos limpios |
| **Analista de BI** | Conjuntos de datos para informes y paneles |
| **Ingeniero de datos** | Pipelines y modelos de datos confiables |
| **Arquitecto de datos** | Arquitectura escalable y gobernanza |

---

# 6. Dominios de negocio

## 6.1 Inflación e Índice de Precios al Consumidor

La plataforma debe permitir analizar:

- Índice de Precios al Consumidor (IPC)
- Inflación mensual
- Inflación interanual
- Inflación acumulada del año
- Inflación subyacente, donde esté disponible
- Inflación por grupo de gasto
- Tendencias históricas de inflación

El análisis potencial debe permitir identificar qué categorías están experimentando los mayores cambios de precios.

---

## 6.2 Tipo de cambio

La plataforma debe permitir analizar indicadores relevantes del tipo de cambio.

Las variables potenciales incluyen:

- Tipo de cambio USD/DOP
- Tasa de compra
- Tasa de venta
- EUR/DOP, donde haya información confiable
- Variaciones diarias
- Variaciones mensuales
- Variaciones interanuales
- Variaciones acumuladas del año
- Medias móviles
- Máximos y mínimos históricos
- Apreciación y depreciación del peso dominicano

---

## 6.3 Indicadores monetarios y financieros

La plataforma debe permitir analizar indicadores monetarios y financieros seleccionados.

Los indicadores potenciales incluyen:

- Tasa de política monetaria
- Tasas de interés
- Cambios en la tasa de política
- Movimientos en puntos básicos
- Tendencias de la política monetaria
- Tasa de política monetaria frente a la inflación
- Aproximación de la tasa de política real

Se podrán incorporar indicadores adicionales según la disponibilidad de datos y la relevancia para el negocio.

---

## 6.4 Mercado de combustibles

La plataforma debe permitir el análisis histórico de los precios de los combustibles dominicanos.

Las categorías potenciales de combustible incluyen:

- Gasolina premium
- Gasolina regular
- Gasoil premium
- Gasoil regular
- GLP
- Gas natural
- Otros productos combustibles relevantes

Las métricas analíticas potenciales incluyen:

- Precio actual
- Precio del período anterior
- Variación semanal del precio
- Variación porcentual semanal
- Variación porcentual mensual
- Variación porcentual interanual
- Variación porcentual acumulada del año
- Medias móviles
- Máximos históricos
- Mínimos históricos
- Volatilidad del precio

---

## 6.5 Mercado internacional del petróleo

La plataforma debe incorporar referencias internacionales del petróleo seleccionadas.

Las referencias iniciales son:

- West Texas Intermediate (WTI)
- Petróleo crudo Brent

La plataforma debe permitir comparar los precios internacionales del petróleo con los precios de los combustibles dominicanos.

Las relaciones analíticas potenciales incluyen:

- WTI frente a los precios locales de combustibles
- Brent frente a los precios locales de combustibles
- Cambios en el precio del petróleo frente a cambios en el precio de los combustibles
- Relaciones con rezago entre el petróleo internacional y los precios locales de combustibles
- Interacción entre los precios internacionales del petróleo y el USD/DOP

---

## 6.6 Canasta básica del hogar y productos de consumo

Donde exista información suficientemente detallada y confiable, la plataforma debe permitir el análisis de productos de consumo.

Los atributos potenciales incluyen:

- Producto
- Categoría
- Subcategoría
- Marca
- Presentación
- Cantidad
- Unidad de medida
- Precio
- Tienda o establecimiento
- Municipio
- Provincia
- Región
- Fecha de recolección

El análisis potencial incluye:

- Precio promedio
- Precio mediano
- Precio mínimo
- Precio máximo
- Variación mensual
- Variación interanual
- Variación acumulada del año
- Volatilidad del precio
- Estacionalidad
- Diferencias geográficas de precios

---

## 6.7 Productos agrícolas

La plataforma debe evaluar la disponibilidad de información de precios agrícolas.

Los productos potenciales incluyen:

- Arroz
- Plátanos
- Guineos
- Pollo
- Huevos
- Habichuelas
- Papas
- Tomates
- Cebollas
- Ajo
- Otros productos relevantes

El análisis potencial incluye:

- Tendencias históricas de precios
- Variaciones mensuales
- Variaciones anuales
- Volatilidad
- Estacionalidad
- Variación geográfica

---

## 6.8 Energía y electricidad

Donde exista información histórica confiable, la plataforma debe permitir analizar:

- Tarifas eléctricas
- Costo por kWh
- Categorías tarifarias
- Cambios históricos de tarifas
- Indicadores seleccionados de costo energético

El alcance analítico exacto dependerá de los resultados de la evaluación de fuentes de datos.

---

## 6.9 Mercado de vivienda y alquileres

La información de vivienda y alquileres podrá incorporarse como un dominio analítico futuro.

Los atributos potenciales incluyen:

- Precio del alquiler
- Tipo de propiedad
- Habitaciones
- Baños
- Municipio
- Sector
- Área geográfica
- Fecha de observación

La funcionalidad de vivienda solo se implementará cuando se identifique una fuente legal y técnicamente adecuada.

---

# 7. Preguntas de negocio clave

La plataforma debe ayudar a responder preguntas como:

## Inflación

- ¿Cómo evoluciona la inflación en la República Dominicana?
- ¿Cuál es la tasa de inflación mensual?
- ¿Cuál es la tasa de inflación interanual?
- ¿Qué grupos de gasto experimentan los mayores cambios de precios?
- ¿Cómo ha evolucionado la inflación subyacente?

## Tipo de cambio

- ¿Cómo ha evolucionado el USD/DOP?
- ¿El peso dominicano se está apreciando o depreciando?
- ¿Cuáles son las tendencias del tipo de cambio a corto plazo?
- ¿Cuáles son las tendencias del tipo de cambio a largo plazo?
- ¿Cómo se comparan los movimientos del tipo de cambio con la inflación?

## Política monetaria

- ¿Cómo ha evolucionado la tasa de política monetaria?
- ¿Cuántos puntos básicos ha cambiado la tasa?
- ¿Cómo se compara la política monetaria con la inflación?
- ¿Cómo ha evolucionado la aproximación de la tasa de política real?

## Combustibles y petróleo

- ¿Cómo han cambiado los precios de los combustibles dominicanos?
- ¿Qué combustible ha tenido el mayor aumento porcentual?
- ¿Cómo se comparan los precios de los combustibles dominicanos con el WTI?
- ¿Cómo se comparan los precios de los combustibles dominicanos con el Brent?
- ¿Hay evidencia de relaciones con rezago entre los precios internacionales del petróleo y los precios locales de combustibles?
- ¿Cómo interactúa el USD/DOP con el petróleo internacional y los precios locales de combustibles?

## Productos de consumo

- ¿Qué productos de consumo han subido más de precio?
- ¿Qué productos han bajado?
- ¿Qué productos son más volátiles?
- ¿Qué productos muestran patrones estacionales?
- ¿Qué zonas geográficas tienen precios más altos?

## Productos agrícolas

- ¿Qué productos agrícolas han subido más?
- ¿Qué productos son más volátiles?
- ¿Qué productos muestran estacionalidad?
- ¿Cómo difieren los precios geográficamente?

## Costo de vida

- ¿Cómo está cambiando el entorno general del costo de vida?
- ¿Qué categorías contribuyen más a las presiones sobre los costos de los hogares?
- ¿Cómo evolucionan en conjunto los indicadores de alimentos, combustibles, electricidad, tipo de cambio, inflación y vivienda?

---

# 8. KPI de alto nivel

Las definiciones detalladas de los KPI se mantienen en el **Catálogo de preguntas de negocio y KPI** del proyecto.

Las categorías de KPI de alto nivel incluyen:

## KPI de inflación

- Índice IPC
- Inflación mensual %
- Inflación interanual %
- Inflación acumulada del año %
- Inflación subyacente %
- Inflación por grupo de gasto

## KPI de tipo de cambio

- Tasa de compra USD/DOP
- Tasa de venta USD/DOP
- Variación diaria del tipo de cambio %
- Variación mensual del tipo de cambio %
- Variación interanual del tipo de cambio %
- Variación acumulada del año del tipo de cambio %
- Media móvil
- Máximo de 52 semanas
- Mínimo de 52 semanas

## KPI monetarios

- Tasa de política monetaria
- Cambio en la tasa de política
- Cambio acumulado del año de la tasa de política
- Diferencial entre inflación y tasa de política
- Aproximación de la tasa de política real

## KPI de combustibles

- Precio actual del combustible
- Variación semanal del precio
- Variación semanal del precio %
- Variación mensual del precio %
- Variación interanual del precio %
- Variación acumulada del año del precio %
- Medias móviles
- Máximo / mínimo de 52 semanas
- Volatilidad del precio del combustible

## KPI del petróleo

- Precio del WTI
- Precio del Brent
- Variación semanal %
- Variación mensual %
- Medias móviles

## KPI de productos de consumo y agrícolas

- Precio promedio
- Precio mediano
- Precio mínimo
- Precio máximo
- Variación mensual del precio %
- Variación interanual del precio %
- Variación acumulada del año del precio %
- Volatilidad del precio
- Diferencia regional de precio %
- Indicadores estacionales

---

# 9. Requerimientos funcionales

## FR-01 — Ingesta de datos de múltiples fuentes

El sistema debe soportar la ingesta desde varias fuentes de datos aprobadas.

Los formatos potenciales incluyen:

- API
- CSV
- Excel
- JSON
- Archivos estructurados
- Métodos de acceso web aprobados

---

## FR-02 — Preservación de datos históricos

El sistema debe preservar las observaciones históricas necesarias para el análisis de tendencias y la reproducibilidad.

La información histórica cruda debe conservarse donde sea técnica y legalmente apropiado.

---

## FR-03 — Arquitectura Medallion

La plataforma debe organizar los datos en:

- Bronce
- Plata
- Oro

Cada capa debe tener una responsabilidad claramente definida.

---

## FR-04 — Estandarización de datos

El sistema debe estandarizar, según corresponda:

- Fechas
- Formatos numéricos
- Unidades
- Nombres de productos
- Categorías
- Valores geográficos
- Valores de moneda
- Identificadores de fuente

---

## FR-05 — Validación de calidad de datos

La plataforma debe implementar controles de calidad de datos.

Las validaciones potenciales incluyen:

- Validación del esquema
- Verificación de nulos
- Detección de duplicados
- Validación de rangos
- Verificaciones de completitud
- Validación referencial
- Validación de frescura

---

## FR-06 — Procesamiento incremental

Donde la fuente lo permita, los pipelines deben procesar solo la información nueva o modificada en lugar de reprocesar repetidamente todo el conjunto histórico.

---

## FR-07 — Orquestación de pipelines

Los pipelines recurrentes se orquestarán mediante Databricks Workflows o la capacidad de orquestación de Databricks que se seleccione.

---

## FR-08 — Manejo de errores

El sistema debe ofrecer mecanismos para identificar fallos en los pipelines.

Donde corresponda, la solución debe soportar:

- Registro de errores
- Lógica de reintentos
- Estado de fallo
- Registros de auditoría

---

## FR-09 — Capa de datos analítica

El sistema debe crear conjuntos de datos curados diseñados para el consumo analítico.

Estos conjuntos deben soportar:

- El cálculo de KPI
- El análisis histórico
- El filtrado en paneles
- El análisis entre dominios

---

## FR-10 — Analítica con Databricks SQL

Los conjuntos de datos curados deben ser accesibles para consultas analíticas con Databricks SQL.

---

## FR-11 — Paneles

La plataforma debe ofrecer resultados analíticos mediante:

- Paneles de Databricks
- Power BI

---

## FR-12 — Documentación y trazabilidad

El proyecto debe mantener documentación que conecte:

**Requerimiento de negocio → Pregunta de negocio → KPI → Datos de origen → Transformación → Conjunto de datos Oro → Panel**

---

# 10. Requerimientos no funcionales

## 10.1 Calidad de datos

Los conjuntos de datos analíticos deben cumplir expectativas de calidad definidas en:

- Exactitud
- Completitud
- Consistencia
- Validez
- Unicidad
- Oportunidad

---

## 10.2 Confiabilidad

Los pipelines deben ejecutarse de forma consistente según el horario esperado.

Los fallos deben poder identificarse y rastrearse.

---

## 10.3 Escalabilidad

La arquitectura debe permitir agregar más:

- Fuentes de datos
- Indicadores
- Productos
- Dimensiones geográficas
- Observaciones históricas

sin necesidad de un rediseño completo.

---

## 10.4 Mantenibilidad

La solución debe usar:

- Convenciones de nombres claras
- Transformaciones modulares
- Lógica documentada
- Código reutilizable donde corresponda
- Configuración separada de la lógica de negocio donde sea práctico

---

## 10.5 Trazabilidad

Los resultados analíticos deben poder rastrearse hasta su fuente original y su lógica de transformación.

---

## 10.6 Rendimiento

Los conjuntos de datos analíticos de Oro deben estructurarse para soportar consultas eficientes desde paneles y análisis.

---

## 10.7 Reproducibilidad

El repositorio del proyecto debe contener documentación y artefactos de implementación suficientes para explicar y reproducir los componentes principales de la solución.

---

# 11. Requerimientos de actualización de datos

Los distintos dominios requerirán distintos calendarios de actualización.

Las frecuencias iniciales esperadas incluyen:

| Dominio | Frecuencia esperada |
|---|---|
| Tipo de cambio | Diaria |
| Petróleo internacional | Diaria |
| Precios de combustibles | Semanal |
| Inflación / IPC | Mensual |
| Política monetaria | Por evento / mensual |
| Productos de consumo | Según la fuente |
| Productos agrícolas | Según la fuente |
| Electricidad | Según la fuente |
| Vivienda | Según la fuente |

Estas frecuencias son preliminares y deben validarse durante la **evaluación de fuentes de datos**.

El marco de orquestación general podría ejecutarse a diario y determinar si hay datos nuevos para cada fuente.

---

# 12. Entregables de alto nivel

Se espera que el proyecto produzca:

### Documentación de negocio

- Documento de requerimientos de negocio
- Acta del proyecto
- Preguntas de negocio y catálogo de KPI
- Evaluación de fuentes de datos

### Documentación de datos

- Diccionario de datos
- Mapeo origen-destino
- Reglas de calidad de datos
- Contratos de datos donde corresponda

### Arquitectura

- Arquitectura de la solución
- Arquitectura Medallion
- Diagrama de flujo de datos
- Modelo de datos lógico
- Modelo de datos físico

### Ingeniería

- Entorno de Databricks
- Capa Bronce
- Capa Plata
- Capa Oro
- Marco de metadatos y auditoría
- Marco de calidad de datos
- Databricks Workflows

### Analítica

- Capa analítica con Databricks SQL
- Panel de Databricks
- Panel de Power BI
- Análisis económico

### Portafolio

- Repositorio de GitHub
- README técnico
- Diagramas de arquitectura
- Serie de publicaciones del proyecto en LinkedIn
- Recorrido del proyecto en YouTube
- Caso de estudio final

---

# 13. Alcance del proyecto

## 13.1 Dentro del alcance

Se espera que el MVP evalúe y, donde sea factible, integre:

- Inflación / IPC
- Tipo de cambio
- Política monetaria
- Precios de combustibles
- Precios internacionales del petróleo
- Precios de la canasta básica / de consumo
- Precios agrícolas

La energía y electricidad podrá incorporarse según la factibilidad de las fuentes.

La plataforma incluirá:

- Datos históricos
- Ingesta de datos
- Transformación de datos
- Calidad de datos
- Modelado analítico
- Cálculo de KPI
- Orquestación
- Analítica en Databricks
- Informes en Power BI
- Documentación

---

## 13.2 Fuera del alcance

El MVP inicial excluye:

- Recomendaciones automatizadas de inversión
- Recomendaciones de trading
- Asesoría financiera individual
- Calificación de riesgo crediticio
- Información bancaria personal
- Datos de trading de mercado de alta frecuencia
- Streaming en tiempo real, salvo que luego se justifique
- Extracción web (*web scraping*) no autorizada
- Pronósticos financieros de producción
- Despliegue a escala empresarial
- Pronósticos con aprendizaje automático

La analítica de vivienda y alquileres puede quedar inicialmente fuera del MVP hasta que se valide una fuente apropiada.

---

# 14. Supuestos

El proyecto supone que:

- Existen conjuntos de datos económicos públicos relevantes.
- Se puede acceder a los conjuntos de datos históricos seleccionados.
- Las fuentes permiten el método de acceso previsto.
- Están disponibles los recursos de Databricks necesarios para el desarrollo.
- Los distintos conjuntos de datos tendrán frecuencias de actualización diferentes.
- Algunas fuentes pueden no ofrecer API.
- El procesamiento por lotes será suficiente para el MVP.
- Los requerimientos pueden cambiar después de la evaluación de fuentes.
- Ciertos dominios pueden posponerse cuando la calidad o la accesibilidad de los datos sea insuficiente.

---

# 15. Restricciones

Las restricciones potenciales incluyen:

- API públicas limitadas.
- Publicaciones solo en Excel.
- Publicaciones en PDF.
- Cambios en los sitios web del gobierno.
- Inconsistencias históricas de esquema.
- Observaciones históricas faltantes.
- Diferencias en la granularidad geográfica.
- Diferencias en las unidades de medida.
- Diferentes frecuencias de publicación.
- Restricciones de acceso a los datos.
- Información histórica limitada de vivienda.
- Limitaciones del entorno y del cómputo de Databricks.
- Implementación del proyecto por un solo desarrollador.

---

# 16. Criterios de éxito

El proyecto se considerará exitoso cuando:

1. Las fuentes de datos relevantes del MVP estén identificadas y documentadas.

2. Los conjuntos de datos seleccionados se ingieran con éxito.

3. Se preserve la información histórica.

4. Estén implementadas las capas Bronce, Plata y Oro.

5. Las reglas de calidad de datos estén operativas.

6. Los KPI económicos principales se calculen de forma consistente.

7. Los pipelines puedan ejecutarse según los horarios definidos.

8. Las ejecuciones de los pipelines puedan monitorearse o auditarse.

9. Databricks SQL pueda consultar los conjuntos de datos analíticos curados.

10. Exista un panel funcional de Databricks.

11. Exista un panel funcional de Power BI.

12. Se pueda realizar análisis económico entre dominios.

13. La documentación técnica esté completa.

14. La documentación de negocio esté completa.

15. La solución completa se presente como un caso de estudio de portafolio profesional y reproducible.

---

# 17. Fases del proyecto

El proyecto se desarrollará en las siguientes fases:

| Fase | Descripción | Estado |
|---|---|---|
| **Fase 1** | Descubrimiento de negocio | Completa |
| **Fase 2** | Descubrimiento de datos y evaluación de fuentes | Completa |
| **Fase 3** | Arquitectura de la solución y modelado de datos | En curso: arquitectura y ADR publicados; falta el modelo de datos formal |
| **Fase 4** | Configuración del entorno de Databricks | Completa |
| **Fase 5** | Desarrollo de la capa Bronce | Completa |
| **Fase 6** | Desarrollo de la capa Plata | Completa |
| **Fase 7** | Desarrollo de la capa Oro | Completa |
| **Fase 8** | Calidad de datos y orquestación | En curso: Job semanal en operación y reglas de calidad activas; falta el documento formal |
| **Fase 9** | Databricks SQL y panel | En curso: 17 preguntas en SQL completas; falta el panel nativo de Databricks |
| **Fase 10** | Desarrollo en Power BI | Completa |
| **Fase 11** | Pruebas y validación | En curso: KPI Oro conciliados con las fuentes oficiales |
| **Fase 12** | Documentación y publicación del portafolio | En curso: plataforma web, portafolio y video publicados; documentación en español e inglés al día |

> Estado actualizado en diciembre de 2026. El detalle por documento está en la [hoja de ruta](README.md).

---

# 18. Trazabilidad de requerimientos

Uno de los principios centrales del proyecto es mantener la trazabilidad desde la necesidad de negocio hasta el resultado analítico final.

El modelo de trazabilidad previsto es:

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
Fuente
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

Este enfoque ayudará a asegurar que los componentes técnicos se implementen porque apoyan un requerimiento analítico o de negocio definido.

---

# 19. Aprobación del documento

| Atributo | Valor |
|---|---|
| **Documento** | Documento de requerimientos de negocio |
| **Versión** | 1.0 |
| **Estado** | Borrador |
| **Responsable del proyecto** | Stanly Fernández |
| **Estado de aprobación** | Pendiente de la evaluación de fuentes de datos |

El BRD debe permanecer en estado de **Borrador** hasta que se haya evaluado la factibilidad de los requerimientos de datos principales.

Los requerimientos pueden modificarse si la evaluación de fuentes de datos identifica limitaciones significativas de disponibilidad, cobertura histórica, granularidad, licencias o automatización.

---

# 20. Próximos pasos

Después del documento de requerimientos de negocio, la secuencia de documentación del proyecto es:

```text
01 — Documento de requerimientos de negocio   COMPLETO
                 ↓
02 — Acta del proyecto                         COMPLETO
                 ↓
03 — Preguntas de negocio y catálogo de KPI    EN CURSO
                 ↓
04 — Evaluación de fuentes de datos            SIGUIENTE
                 ↓
05 — Diccionario de datos
                 ↓
06 — Mapeo origen-destino
                 ↓
07 — Arquitectura de la solución
                 ↓
08 — Modelo de datos
                 ↓
09 — Reglas de calidad y contratos de datos
                 ↓
Implementación en Databricks
```

La implementación técnica debe comenzar después de evaluar los requerimientos de negocio, los KPI, las fuentes de datos y la arquitectura principales.

---

## Historial del documento

| Versión | Fecha | Descripción | Autor |
|---|---|---|---|
| **1.0** | Septiembre de 2026 | Documento inicial de requerimientos de negocio | Stanly Fernández |

---

## Documentación relacionada del proyecto

| Documento | Estado |
|---|---|
| `01_Business_Requirements_Document` | Borrador |
| `02_Project_Charter` | Borrador |
| `03_Business_Questions_KPI_Catalog` | En curso |
| `04_Data_Source_Assessment` | Planificado |
| `05_Data_Dictionary` | Planificado |
| `06_Source_to_Target_Mapping` | Planificado |
| `07_Solution_Architecture` | Planificado |
| `08_Data_Model` | Planificado |
| `09_Data_Quality_Rules` | Planificado |

---

**Plataforma de Inteligencia Económica y Financiera de la República Dominicana** (*RD Economic & Financial Intelligence Platform*)  
*Proyecto de portafolio de ingeniería de datos e inteligencia de negocios de punta a punta*
