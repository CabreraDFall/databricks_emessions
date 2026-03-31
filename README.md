# 🌍 US Emissions Analytics Case Study (EPA 2023)

[![Databricks](https://img.shields.io/badge/Platform-Databricks-orange?style=flat-square&logo=databricks)](https://www.databricks.com/)
[![EPA Data](https://img.shields.io/badge/Source-EPA--2023-green?style=flat-square)](https://www.epa.gov/)
[![Architecture](https://img.shields.io/badge/Architecture-Medallion-blue?style=flat-square)](#)

Este proyecto implementa una solución de **Analytics Engineering** sobre Databricks para procesar el dataset oficial de la **EPA (Environmental Protection Agency)** del año 2023. El objetivo es transformar datos granulares de consumo energético en una herramienta de toma de decisiones para políticas ambientales, utilizando una arquitectura Medallion escalable.

---

## 🏗️ Arquitectura y Gobernanza de Datos

El pipeline se despliega sobre **Unity Catalog**, asegurando gobernanza, linaje y seguridad de los datos desde la ingesta.

### 1. Configuración del Entorno (Bronze)
Se inicializa el catálogo `Emissions` como la base del lago de datos, permitiendo una gestión centralizada de los activos.

![Unity Catalog Setup](./images/create_catalog.png)
*Configuración inicial del catálogo de datos en Databricks.*

---

## 🛠️ Ingeniería de Datos y Transformación

El proceso sigue el flujo **Bronze -> Silver -> Gold**, donde los datos crudos de la EPA son limpiados y enriquecidos con métricas de valor agregado.

### Lógica de Transformación (Silver to Gold)
El cálculo crítico del proyecto es la normalización de emisiones por densidad poblacional (**Emisiones Per Cápita**), lo que permite comparar de forma justa el impacto ambiental de diferentes regiones.

![SQL Logic](./images/sql_per_capita_logic.png)
*Implementación de la lógica de negocio en el SQL Editor de Databricks.*

---

## 📊 Dashboard de Impacto Ambiental

El resultado final es un dashboard interactivo de alta fidelidad que ofrece una vista 360° del impacto ambiental nacional. Aquí se presentan los hallazgos clave:

![Full Dashboard](./images/dashboard_emissions_breakdown.png)

### 🔍 Análisis Detallado

| Distribución por Estado | Impacto Local (Top Counties) |
| :---: | :---: |
| ![State Donut](./images/dashboard_state_donut_chart.png) | ![Top Counties](./images/dashboard_top_counties_chart.png) |
| *Texas (20.6%) y Florida (16.4%) lideran las emisiones.* | *Maricopa, AZ y Harris, TX son los focos de mayor impacto.* |

### Análisis de Correlación
Se utiliza un gráfico de dispersión para identificar anomalías donde condados con baja población presentan huellas de carbono desproporcionadamente altas.

![Scatter Plot](./images/dashboard_per_capita_scatter.png)
*Relación entre Población y Emisiones Per Cápita.*

---

## 🖥️ Entorno Tecnológico

Todo el desarrollo se realizó utilizando **Databricks SQL Warehouse**, permitiendo una ejecución de consultas de alta performance y una interfaz de desarrollo intuitiva.

![SQL Editor](./images/databricks_sql_editor_full.png)
*Entorno de desarrollo integral dentro de Databricks.*

---

## 📂 Estructura del Proyecto
- `db/`: Dataset original distribuido por la EPA.

---

## 🎓 Créditos y Referencias

Este proyecto se basa en el excelente contenido educativo de **Alex The Analyst**, adaptando las técnicas de ingeniería de datos y visualización al ecosistema de Databricks.

- **Instructor**: [Alex Freberg (Alex The Analyst)](https://www.youtube.com/@AlexTheAnalyst)
- **Tutorial de Referencia**: [Databricks Portfolio Project | End-to-End Data Engineering](https://www.youtube.com/watch?v=jegmI_hSx84&t=2100s)

