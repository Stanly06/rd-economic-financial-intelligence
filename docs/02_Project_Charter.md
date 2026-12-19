<p align="center"><b>Español</b> · <a href="02_Project_Charter.en.md">English</a></p>

# Acta del proyecto

## Plataforma de Inteligencia Económica y Financiera de la República Dominicana

> **Proyecto Lakehouse de Databricks de punta a punta para la analítica económica, financiera, de inflación y de costo de vida en la República Dominicana**

---

## Información del documento

| Atributo | Detalle |
|---|---|
| **Nombre del proyecto** | Plataforma de Inteligencia Económica y Financiera de la República Dominicana (*RD Economic & Financial Intelligence Platform*) |
| **Tipo de documento** | Acta del proyecto |
| **Versión del documento** | 1.0 |
| **Estado** | Borrador |
| **Inicio del proyecto** | Septiembre de 2026 |
| **Tipo de proyecto** | Caso de estudio de ingeniería de datos e inteligencia de negocios |
| **Plataforma principal** | Databricks |
| **Arquitectura** | Lakehouse / arquitectura Medallion |
| **Alcance geográfico** | República Dominicana |
| **Responsable del proyecto** | Stanly Fernández |
| **Repositorio** | `rd-economic-financial-intelligence` |

---

## Tabla de contenido

1. [Visión general del proyecto](#1-visión-general-del-proyecto)
2. [Necesidad de negocio](#2-necesidad-de-negocio)
3. [Propósito del proyecto](#3-propósito-del-proyecto)
4. [Objetivos del proyecto](#4-objetivos-del-proyecto)
5. [Resultados de negocio esperados](#5-resultados-de-negocio-esperados)
6. [Alcance del proyecto](#6-alcance-del-proyecto)
7. [Fuera del alcance](#7-fuera-del-alcance)
8. [Entregables principales](#8-entregables-principales)
9. [Arquitectura de la solución de alto nivel](#9-arquitectura-de-la-solución-de-alto-nivel)
10. [Partes interesadas clave](#10-partes-interesadas-clave)
11. [Roles del proyecto](#11-roles-del-proyecto)
12. [Preguntas de negocio clave](#12-preguntas-de-negocio-clave)
13. [Criterios de éxito](#13-criterios-de-éxito)
14. [Supuestos clave](#14-supuestos-clave)
15. [Restricciones del proyecto](#15-restricciones-del-proyecto)
16. [Riesgos de alto nivel](#16-riesgos-de-alto-nivel)
17. [Hitos de alto nivel](#17-hitos-de-alto-nivel)
18. [Gobernanza del proyecto](#18-gobernanza-del-proyecto)
19. [Gestión de cambios](#19-gestión-de-cambios)
20. [Criterios de finalización del proyecto](#20-criterios-de-finalización-del-proyecto)
21. [Autorización del proyecto](#21-autorización-del-proyecto)
22. [Próximos pasos](#22-próximos-pasos)

> Esta acta es el documento de la fase inicial (septiembre de 2026) y se conserva como se redactó entonces. El estado actual de la implementación está en el [índice de la documentación](README.md).

---

# 1. Visión general del proyecto

La **Plataforma de Inteligencia Económica y Financiera de la República Dominicana** es un proyecto de ingeniería de datos e inteligencia de negocios de punta a punta, diseñado para centralizar, procesar, analizar y visualizar los principales indicadores económicos, financieros, monetarios, energéticos, de precios al consumidor y de costo de vida de la República Dominicana.

El proyecto integrará información hoy repartida entre varias fuentes de datos públicas y externas en un **Lakehouse de Databricks** centralizado.

La solución implementará una **arquitectura Medallion** con capas de datos Bronce, Plata y Oro para transformar progresivamente los datos crudos de origen en conjuntos de datos validados, estandarizados y listos para el análisis.

La capa analítica final soportará **Databricks SQL**, paneles interactivos de Databricks y **Power BI**.

Este proyecto también está diseñado como un caso de estudio de portafolio profesional que demuestra el ciclo de vida completo de una plataforma de datos moderna:

**Requerimientos de negocio → Descubrimiento de datos → Arquitectura → Ingeniería de datos → Calidad de datos → Orquestación → Analítica → Inteligencia de negocios → Hallazgos de negocio**

---

# 2. Necesidad de negocio

La información económica y financiera de la República Dominicana está repartida entre varias instituciones, sitios web, conjuntos de datos, formatos de publicación y frecuencias de actualización.

Quien quiera entender el entorno económico dominicano puede tener que consultar varias fuentes independientes para analizar:

- Inflación
- Índice de Precios al Consumidor (IPC)
- Tipos de cambio
- Política monetaria
- Tasas de interés
- Precios de combustibles
- Precios internacionales del petróleo
- Precios de la canasta básica del hogar
- Precios de productos agrícolas
- Costos de electricidad y energía
- Costos de vivienda y alquileres

Esta fragmentación dificulta crear una vista histórica consolidada de las condiciones económicas y analizar las relaciones entre distintas variables económicas.

El proyecto aborda este problema creando una plataforma analítica centralizada, capaz de integrar conjuntos de datos heterogéneos y transformarlos en indicadores económicos consistentes, confiables y reutilizables.

---

# 3. Propósito del proyecto

El propósito de la **Plataforma de Inteligencia Económica y Financiera de la República Dominicana** es construir una solución centralizada de inteligencia económica que permita monitorear y analizar las condiciones económicas, financieras y de costo de vida de la República Dominicana.

La plataforma transformará conjuntos de datos públicos y externos fragmentados en información analítica estructurada mediante pipelines de datos automatizados.

El proyecto debe permitir pasar de:

**Datos crudos → Datos confiables → Indicadores económicos → Hallazgos analíticos**

---

# 4. Objetivos del proyecto

El proyecto tiene los siguientes objetivos de alto nivel:

1. Identificar fuentes de datos económicos y financieros confiables y relevantes para la República Dominicana.

2. Centralizar los conjuntos de datos seleccionados en un Lakehouse de Databricks.

3. Implementar una arquitectura Medallion compuesta por las capas Bronce, Plata y Oro.

4. Preservar las observaciones históricas para permitir el análisis longitudinal y de tendencias.

5. Implementar ingesta automatizada e incremental siempre que la fuente lo permita.

6. Estandarizar formatos de datos, esquemas, unidades, fechas y clasificaciones heterogéneos.

7. Implementar validaciones de calidad de datos a lo largo del pipeline de transformación.

8. Implementar capacidades de metadatos, registro y auditoría de pipelines.

9. Calcular KPI financieros, económicos y de costo de vida estandarizados.

10. Habilitar el análisis entre dominios de las variables económicas.

11. Implementar la orquestación programada de pipelines con Databricks Workflows.

12. Implementar el manejo de errores y las estrategias de reintento apropiados.

13. Desarrollar conjuntos de datos analíticos optimizados para reportes e inteligencia de negocios.

14. Desarrollar un panel interactivo de Databricks SQL.

15. Desarrollar un panel de Power BI con conjuntos de datos analíticos curados.

16. Documentar el ciclo de vida completo de la solución.

17. Producir un caso de estudio de portafolio profesional y reproducible que demuestre capacidades de ingeniería de datos de punta a punta.

---

# 5. Resultados de negocio esperados

La plataforma terminada debe ofrecer una vista analítica consolidada de las condiciones económicas y de costo de vida seleccionadas de la República Dominicana.

Los resultados esperados incluyen:

- Menor fragmentación de la información económica.
- Acceso más fácil a los datos económicos históricos.
- Identificación más rápida de tendencias de precios.
- Monitoreo centralizado de indicadores económicos.
- Cálculo consistente de los KPI de negocio.
- Mejor comparación entre variables económicas.
- Mejor identificación de anomalías y movimientos inusuales.
- Identificación de patrones estacionales.
- Análisis de las diferencias geográficas de precios donde los datos lo permitan.
- Mejor comprensión de las relaciones entre variables económicas internacionales y nacionales.
- Conjuntos de datos analíticos reutilizables para paneles y análisis futuros.

---

# 6. Alcance del proyecto

## 6.1 Inflación e Índice de Precios al Consumidor

La plataforma debe permitir analizar:

- Índice de Precios al Consumidor (IPC)
- Inflación mensual
- Inflación interanual
- Inflación acumulada del año
- Inflación subyacente, donde esté disponible
- Inflación por categoría de gasto
- Tendencias históricas de inflación

---

## 6.2 Mercado cambiario

El proyecto debe evaluar e integrar indicadores cambiarios relevantes, entre ellos:

- Tipo de cambio USD/DOP
- Tasa de compra
- Tasa de venta
- EUR/DOP, donde haya datos confiables
- Variación diaria
- Variación mensual
- Variación interanual
- Variación acumulada del año
- Medias móviles
- Máximos y mínimos históricos
- Apreciación y depreciación del peso dominicano

---

## 6.3 Indicadores monetarios y financieros

La plataforma debe permitir analizar indicadores monetarios y financieros seleccionados, como:

- Tasa de política monetaria
- Indicadores de tasas de interés
- Cambios en puntos básicos
- Tendencias de la política monetaria
- Tasa de política monetaria frente a la inflación
- Aproximación de la tasa real, donde sea analíticamente apropiado

Se podrán incorporar indicadores financieros adicionales tras la evaluación de fuentes de datos.

---

## 6.4 Mercado de combustibles

La plataforma debe analizar los precios de combustibles, incluyendo, donde haya datos:

- Gasolina premium
- Gasolina regular
- Gasoil premium
- Gasoil regular
- GLP
- Gas natural
- Otros combustibles relevantes

Las métricas analíticas potenciales incluyen:

- Precio actual
- Precio del período anterior
- Variación semanal
- Variación porcentual semanal
- Variación porcentual mensual
- Variación porcentual interanual
- Variación porcentual acumulada del año
- Promedios móviles
- Máximos y mínimos históricos
- Volatilidad del precio

---

## 6.5 Mercado internacional del petróleo

Los indicadores energéticos internacionales deben incluir:

- West Texas Intermediate (WTI)
- Petróleo crudo Brent

El proyecto debe permitir comparar los precios internacionales del petróleo con los precios locales de combustibles.

El análisis potencial incluye:

- Tendencias del precio del petróleo
- Tendencias del precio de los combustibles
- Correlación entre petróleo y combustibles
- Relaciones con rezago
- Efectos del tipo de cambio en los precios locales de combustibles

---

## 6.6 Canasta básica del hogar y productos de consumo

Donde exista información suficientemente detallada y confiable, el proyecto debe analizar los precios de productos de consumo con atributos como:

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

Las métricas potenciales incluyen:

- Precio promedio
- Precio mediano
- Precio mínimo
- Precio máximo
- Variación mensual
- Variación interanual
- Volatilidad del precio
- Estacionalidad
- Diferencias geográficas de precios

---

## 6.7 Productos agrícolas

Los productos agrícolas seleccionados pueden incluir:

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
- Otros productos agrícolas relevantes

El análisis potencial incluye:

- Tendencias históricas de precios
- Volatilidad del precio
- Estacionalidad
- Variación geográfica
- Variaciones mensuales y anuales

---

## 6.8 Electricidad y energía

Donde exista información histórica confiable, la plataforma podrá integrar:

- Tarifas eléctricas
- Costo por kWh
- Categorías tarifarias
- Cambios históricos de tarifas
- Indicadores seleccionados de costo energético

---

## 6.9 Mercado de vivienda y alquileres

Los indicadores de vivienda y alquileres podrán incorporarse cuando se identifiquen fuentes de datos técnica y legalmente apropiadas.

Los atributos potenciales incluyen:

- Precio del alquiler
- Tipo de propiedad
- Habitaciones
- Baños
- Municipio
- Sector
- Área geográfica
- Fecha de observación

La funcionalidad relacionada con vivienda dependerá de los resultados de la evaluación de fuentes de datos.

---

# 7. Fuera del alcance

Las siguientes capacidades quedan excluidas del MVP inicial:

- Recomendaciones automatizadas de inversión
- Recomendaciones de trading
- Asesoría financiera individual
- Pronósticos financieros de producción
- Calificación de riesgo crediticio
- Información bancaria de clientes individuales
- Información financiera de identificación personal
- Streaming en tiempo real de alta frecuencia
- Extracción web (*web scraping*) no autorizada
- Recomendaciones automatizadas de política monetaria
- Despliegue de producción a escala empresarial
- Modelos de pronóstico con aprendizaje automático

Estas capacidades podrán evaluarse como mejoras futuras cuando corresponda.

---

# 8. Entregables principales

## 8.1 Documentación de negocio y del proyecto

- Documento de requerimientos de negocio
- Acta del proyecto
- Preguntas de negocio y catálogo de KPI
- Evaluación de fuentes de datos
- Plan del proyecto / seguimiento de hitos

## 8.2 Documentación de datos

- Diccionario de datos
- Mapeo origen-destino
- Reglas de calidad de datos
- Contratos de datos donde corresponda
- Convenciones de nombres
- Definiciones de metadatos

## 8.3 Arquitectura

- Diagrama de arquitectura de la solución
- Diseño de la arquitectura Medallion
- Modelo de datos lógico
- Modelo de datos físico
- Diagrama de flujo de datos

## 8.4 Ingeniería de datos

- Lakehouse de Databricks
- Capa Bronce
- Capa Plata
- Capa Oro
- Marco de metadatos
- Marco de auditoría
- Marco de calidad de datos

## 8.5 Orquestación y confiabilidad

- Databricks Workflows
- Ingesta programada
- Gestión de dependencias
- Manejo de errores
- Estrategia de reintentos
- Monitoreo de pipelines
- Registro de la ejecución de pipelines

## 8.6 Analítica e inteligencia de negocios

- Capa analítica de Databricks SQL
- Panel de Databricks
- Modelo semántico / analítico de Power BI
- Panel de Power BI
- Hallazgos de negocio

## 8.7 Entregables del portafolio

- Repositorio público de GitHub
- README técnico
- Diagramas de arquitectura
- Documentación técnica
- Resumen de hallazgos de negocio
- Serie de publicaciones del proyecto en LinkedIn
- Recorrido del proyecto en YouTube

---

# 9. Arquitectura de la solución de alto nivel

La arquitectura objetivo inicial sigue el patrón siguiente:

```text
┌─────────────────────────────────────────────┐
│             FUENTES DE DATOS                │
│ BCRD | MICM | ONE | Consumo | Agricultura  │
│ Energía | Datos de mercado internacional   │
└─────────────────────┬───────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│                  INGESTA                    │
│     API | CSV | Excel | JSON | Archivos     │
└─────────────────────┬───────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│                CAPA BRONCE                  │
│          Datos crudos / históricos          │
└─────────────────────┬───────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│     CALIDAD Y VALIDACIÓN DE DATOS           │
│ Esquema | Nulos | Duplicados | Completitud  │
└─────────────────────┬───────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│                CAPA PLATA                   │
│ Limpios | Estandarizados | Validados | Unidos│
└─────────────────────┬───────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│                 CAPA ORO                    │
│        KPI | Agregaciones | Analítica       │
└─────────────────────┬───────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────┐
│            CAPA ANALÍTICA / SQL             │
│                Databricks SQL               │
└───────────────┬─────────────────┬───────────┘
                │                 │
                ▼                 ▼
       ┌────────────────┐ ┌────────────────┐
       │ Paneles de     │ │ Paneles de     │
       │ Databricks     │ │ Power BI       │
       └───────┬────────┘ └───────┬────────┘
               │                  │
               └────────┬─────────┘
                        ▼
              ┌──────────────────┐
              │ HALLAZGOS DE     │
              │ NEGOCIO          │
              └──────────────────┘
```

> **Nota:** esto representa la arquitectura conceptual inicial. La arquitectura final se definirá después de las fases de evaluación de fuentes de datos y de diseño de la solución.

---

# 10. Partes interesadas clave

Como este proyecto es un caso de estudio de portafolio, las partes interesadas de abajo representan usuarios potenciales de una plataforma de inteligencia económica y no partes interesadas organizacionales reales.

| Parte interesada | Interés principal |
|---|---|
| Ejecutivo / tomador de decisiones | Visión económica general e indicadores estratégicos |
| Analista económico | Tendencias macroeconómicas e inflación |
| Analista financiero | Tipo de cambio, tasas de interés y relaciones económicas |
| Analista bancario | Indicadores monetarios y financieros |
| Analista de riesgo | Tendencias económicas y volatilidad |
| Analista de BI | KPI, reportes y visualización |
| Analista de datos | Conjuntos de datos analíticos y análisis exploratorio |
| Ingeniero de datos | Pipelines de datos confiables y automatizados |
| Arquitecto de datos | Arquitectura, modelado y escalabilidad |
| Administrador de la plataforma | Confiabilidad, gobernanza y monitoreo |

---

# 11. Roles del proyecto

En esta implementación de portafolio, el responsable del proyecto desempeña varios roles durante todo el ciclo de vida del proyecto.

| Rol | Responsabilidad principal |
|---|---|
| **Analista de negocio** | Requerimientos, problemas de negocio y preguntas de negocio |
| **Gerente de proyecto** | Alcance, hitos, riesgos y coordinación del proyecto |
| **Analista de datos** | Exploración de datos, análisis y definición de KPI |
| **Ingeniero de datos** | Ingesta, transformación, almacenamiento y orquestación |
| **Arquitecto de datos** | Arquitectura del Lakehouse y modelado de datos |
| **Desarrollador de BI** | Paneles de Databricks SQL y Power BI |
| **Ingeniero de calidad de datos** | Validación, pruebas y monitoreo |
| **Responsable de documentación** | Documentación de negocio y técnica |

> Esta estructura de varios roles busca demostrar el ciclo de vida de un proyecto de datos de punta a punta y no representa el modelo de personal de una organización en producción.

---

# 12. Preguntas de negocio clave

En última instancia, la plataforma debe ayudar a responder preguntas como:

### Inflación

- ¿Cómo evoluciona la inflación en la República Dominicana?
- ¿Cuál es la tasa actual de inflación mensual e interanual?
- ¿Qué categorías de gasto contribuyen más a los cambios en los precios al consumidor?
- ¿Cómo ha evolucionado la inflación subyacente?

### Tipo de cambio

- ¿Cómo ha evolucionado el USD/DOP a lo largo del tiempo?
- ¿El peso dominicano se está apreciando o depreciando?
- ¿Cuáles son las tendencias del tipo de cambio a corto y largo plazo?
- ¿Cómo se comparan los movimientos del tipo de cambio con la inflación?

### Política monetaria

- ¿Cómo ha evolucionado la tasa de política monetaria?
- ¿Cuántos puntos básicos ha cambiado la tasa de política?
- ¿Cómo se compara la política monetaria con la inflación?
- ¿Cómo ha evolucionado la aproximación de la tasa real?

### Combustibles y petróleo

- ¿Cómo han cambiado los precios de los combustibles dominicanos a lo largo del tiempo?
- ¿Qué combustible ha tenido el mayor aumento porcentual?
- ¿Cómo se comparan los precios locales de combustibles con el WTI y el Brent?
- ¿Hay evidencia de un rezago entre los movimientos del precio internacional del petróleo y los cambios en el precio local de combustibles?
- ¿El USD/DOP parece influir en la relación entre el petróleo y los precios locales de combustibles?

### Productos de consumo

- ¿Qué productos han subido más de precio?
- ¿Qué productos han bajado de precio?
- ¿Qué productos son más volátiles?
- ¿Qué patrones estacionales de precios existen?
- ¿Qué zonas geográficas tienen precios más altos?

### Costo de vida

- ¿Cómo está cambiando el entorno general del costo de vida?
- ¿Qué categorías están presionando más los gastos de los hogares?
- ¿Cómo evolucionan en conjunto los indicadores de inflación, alimentos, energía, combustibles, tipo de cambio y vivienda?

---

# 13. Criterios de éxito

El proyecto se considerará exitoso cuando:

1. Se integren con éxito varios conjuntos de datos económicos relevantes.

2. Se preserven los datos históricos de origen.

3. Estén implementadas las capas Bronce, Plata y Oro.

4. Los controles de calidad de datos estén operativos.

5. Los pipelines seleccionados se ejecuten automáticamente según los horarios definidos.

6. Las ejecuciones de los pipelines puedan auditarse.

7. Las ejecuciones fallidas de los pipelines puedan identificarse e investigarse.

8. Los KPI económicos y financieros se calculen de forma consistente.

9. Los conjuntos de datos analíticos soporten el análisis entre dominios.

10. Databricks SQL pueda consultar los conjuntos de datos analíticos curados.

11. Esté implementado un panel funcional de Databricks.

12. Esté implementado un panel funcional de Power BI.

13. La documentación técnica y de negocio esté completa.

14. El repositorio de GitHub explique con claridad cómo se diseñó e implementó la solución.

15. El proyecto final pueda demostrarse como un caso de estudio de portafolio de ingeniería de datos de punta a punta.

---

# 14. Supuestos clave

El proyecto supone que:

- Los conjuntos de datos públicos seleccionados siguen siendo accesibles.
- Existe información histórica de los indicadores clave.
- Las fuentes permiten el método de acceso a los datos previsto.
- Están disponibles los recursos de Databricks necesarios para el proyecto.
- Las frecuencias de publicación de las fuentes pueden diferir.
- Los esquemas de las fuentes pueden evolucionar.
- Algunos requerimientos pueden cambiar después de la evaluación de fuentes de datos.
- Algunos dominios pueden posponerse si no se identifican fuentes confiables.
- No todas las fuentes ofrecerán una API.
- El procesamiento por lotes satisfará los requerimientos del MVP.

---

# 15. Restricciones del proyecto

Las restricciones potenciales del proyecto incluyen:

- Disponibilidad limitada de API públicas.
- Información gubernamental publicada principalmente como Excel, CSV, PDF o tablas web.
- Esquemas históricos inconsistentes.
- Cambios en los sitios web de las fuentes.
- Observaciones históricas faltantes.
- Distintas granularidades geográficas.
- Distintas unidades de medida.
- Distintas frecuencias de publicación.
- Datos históricos limitados en ciertos dominios.
- Limitaciones del cómputo y del entorno de Databricks.
- Restricciones a la recolección automatizada desde plataformas de terceros.
- Implementación del proyecto por un solo desarrollador.

---

# 16. Riesgos de alto nivel

| Riesgo | Impacto potencial | Mitigación inicial |
|---|---|---|
| Una fuente deja de estar disponible | El pipeline no puede obtener datos nuevos | Preservar la historia en Bronce e identificar una fuente alternativa |
| Cambia el esquema de una fuente | Falla la transformación | Validación de esquema y transformaciones controladas |
| Limitaciones de las API | Actualizaciones retrasadas o ausentes | Método de ingesta alternativo aprobado |
| Mala calidad de los datos de origen | Resultados analíticos incorrectos | Reglas de calidad de datos y validación |
| Ingesta duplicada | Métricas incorrectas | Procesamiento idempotente e incremental |
| Observaciones faltantes | Análisis incompleto | Monitoreo de completitud y reportes de calidad |
| Distintas frecuencias de datos | Comparaciones engañosas | Alineación temporal y agregación apropiada |
| Inconsistencias de unidades | Comparaciones inválidas | Estandarización en Plata |
| Falla de un pipeline | Conjuntos de datos analíticos desactualizados | Monitoreo, registro y estrategia de reintentos |
| Crecimiento del alcance | Retrasos del proyecto | Priorización del MVP y lista de mejoras pendientes |
| Restricciones de acceso a las fuentes | El conjunto de datos no se puede automatizar | Reemplazar, posponer o ingerir manualmente según corresponda |
| Recursos de cómputo limitados | Restricciones de rendimiento | Optimizar las cargas de trabajo y controlar el alcance |

Durante la fase de planificación del proyecto podrá desarrollarse un registro de riesgos más detallado.

---

# 17. Hitos de alto nivel

| Fase | Producto principal | Estado |
|---|---|---|
| **Fase 1** | Descubrimiento de negocio | En curso |
| **Fase 2** | Descubrimiento de datos y evaluación de fuentes | Planificada |
| **Fase 3** | Arquitectura de la solución y modelado de datos | Planificada |
| **Fase 4** | Configuración del entorno de Databricks | Planificada |
| **Fase 5** | Desarrollo de la capa Bronce | Planificada |
| **Fase 6** | Desarrollo de la capa Plata | Planificada |
| **Fase 7** | Desarrollo de la capa Oro | Planificada |
| **Fase 8** | Calidad de datos y orquestación | Planificada |
| **Fase 9** | Databricks SQL y panel | Planificada |
| **Fase 10** | Desarrollo en Power BI | Planificada |
| **Fase 11** | Pruebas y validación | Planificada |
| **Fase 12** | Documentación y publicación del portafolio | Planificada |

Las fechas detalladas y las dependencias se mantendrán por separado en el plan del proyecto.

---

# 18. Gobernanza del proyecto

Las decisiones del proyecto deben seguir la secuencia:

```text
Requerimiento de negocio
        ↓
Pregunta de negocio / KPI
        ↓
Validación de la disponibilidad de datos
        ↓
Decisión de arquitectura
        ↓
Desarrollo
        ↓
Pruebas y calidad de datos
        ↓
Validación de negocio
        ↓
Documentación
```

Los cambios importantes de alcance deben documentarse y no introducirse directamente en la implementación.

Las decisiones de arquitectura e implementación deben seguir siendo rastreables hasta un requerimiento de negocio o técnico siempre que sea posible.

---

# 19. Gestión de cambios

Los requerimientos nuevos que surjan durante el proyecto se clasificarán así:

| Clasificación | Definición |
|---|---|
| **Requerido para el MVP** | Necesario para lograr los objetivos mínimos viables del proyecto |
| **Mejora** | Mejora valiosa que no es requerida para el MVP |
| **Fase futura** | Capacidad pospuesta a propósito para una versión posterior del proyecto |

Los cambios que afecten la arquitectura, los sistemas de origen, los KPI, el alcance del proyecto o decisiones técnicas importantes deben documentarse antes de implementarse.

Este enfoque ayudará a controlar el crecimiento del alcance sin perder las ideas futuras.

---

# 20. Criterios de finalización del proyecto

El MVP se considerará completo cuando:

- Estén integrados los conjuntos de datos requeridos del MVP.
- Se preserven los datos históricos de origen.
- La ingesta automatizada esté operativa para las fuentes seleccionadas.
- Los conjuntos de datos de Bronce estén disponibles.
- Los conjuntos de datos de Plata estén estandarizados y validados.
- Los conjuntos de datos analíticos de Oro estén disponibles.
- Se implementen las verificaciones de calidad de datos requeridas.
- Se validen los KPI económicos principales.
- Estén disponibles los metadatos de ejecución de los pipelines.
- Los Databricks Workflows se ejecuten con éxito.
- Las consultas analíticas de Databricks SQL estén operativas.
- El panel de Databricks esté funcional.
- El panel de Power BI esté funcional.
- La arquitectura y los modelos de datos estén documentados.
- La documentación de GitHub esté completa.
- Los hallazgos de negocio finales estén documentados.
- El proyecto pueda reproducirse y explicarse como un caso de estudio de portafolio profesional.

---

# 21. Autorización del proyecto

| Atributo | Valor |
|---|---|
| **Proyecto** | Plataforma de Inteligencia Económica y Financiera de la República Dominicana |
| **Documento** | Acta del proyecto |
| **Versión** | 1.0 |
| **Estado** | Borrador |
| **Responsable del proyecto** | Stanly Fernández |
| **Patrocinador del proyecto** | Hipotético / caso de estudio de portafolio |
| **Estado de aprobación** | Pendiente de completar el descubrimiento de negocio |

Esta acta establece la dirección inicial, el alcance, los objetivos, los entregables, las restricciones y los criterios de éxito del proyecto.

El documento podrá actualizarse a medida que haya más información durante el descubrimiento de datos y el diseño de la solución.

---

# 22. Próximos pasos

Después del acta del proyecto, el proyecto continuará con la secuencia siguiente:

```text
Requerimientos de negocio              COMPLETO
        ↓
Acta del proyecto                      ACTUAL
        ↓
Preguntas de negocio y catálogo de KPI SIGUIENTE
        ↓
Evaluación de fuentes de datos
        ↓
Diccionario de datos
        ↓
Mapeo origen-destino
        ↓
Arquitectura de la solución
        ↓
Modelo de datos
        ↓
Reglas de calidad y contratos de datos
        ↓
Configuración del entorno de Databricks
        ↓
Capa Bronce
        ↓
Capa Plata
        ↓
Capa Oro
        ↓
Orquestación y monitoreo
        ↓
Databricks SQL
        ↓
Panel de Databricks
        ↓
Power BI
        ↓
Pruebas y validación
        ↓
Hallazgos de negocio
        ↓
Publicación del portafolio
```

La implementación técnica en Databricks comenzará después de evaluar las preguntas de negocio, las fuentes de datos, la arquitectura y las estructuras de datos iniciales requeridas.

---

## Historial del documento

| Versión | Fecha | Descripción | Autor |
|---|---|---|---|
| 1.0 | Septiembre de 2026 | Acta inicial del proyecto | Stanly Fernández |

---

## Documentación relacionada del proyecto

| Documento | Estado |
|---|---|
| `01_Business_Requirements_Document` | Completado |
| `02_Project_Charter` | Borrador |
| `03_Business_Questions_KPI_Catalog` | Planificado |
| `04_Data_Source_Assessment` | Planificado |
| `05_Data_Dictionary` | Planificado |
| `06_Source_to_Target_Mapping` | Planificado |
| `07_Solution_Architecture` | Planificado |
| `08_Data_Model` | Planificado |
| `09_Data_Quality_Rules` | Planificado |

---

**Plataforma de Inteligencia Económica y Financiera de la República Dominicana** (*RD Economic & Financial Intelligence Platform*)  
*Proyecto de portafolio de ingeniería de datos e inteligencia de negocios de punta a punta*
