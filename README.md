# Seguridad de ciclistas y peatones — Nueva York 2025

**Tópicos de Big Data · Proyecto 3er Parcial · Ago–Dic 2026**

| Matrícula | Integrante |
|---|---|
| 81943 | Hernández Zarate Dariana Montserrat |
| 82463 | Soots Maldonado Alfonso |

**Área:** Movilidad peatonal

**Pregunta:** ¿Cómo difirieron los incidentes con ciclistas y peatones durante 2025?

## Fuentes de datos (01/01/2025 – 31/12/2025)

1. Motor Vehicle Collisions – Crashes: https://data.cityofnewyork.us/d/h9gi-nx95
2. Motor Vehicle Collisions – Person: https://data.cityofnewyork.us/d/f55k-p6yu
3. Población por distrito, Censo EE. UU. 2020 (referencia histórica, solo para calcular tasas)

## Contenido

├── notebooks/seguridad_ciclistas_peatones_2025.ipynb   ← notebook de Databricks (ejecutado)
├── data/exportaciones/                                 ← CSV exportados por el notebook y usados en Tableau
El procesamiento se realizó en **Databricks** (PySpark, SQL, Unity Catalog y Delta Lake), en el catálogo `seguridad_vial_nyc` con los esquemas `stage`, `clean` y `datamart`.

## Dashboard

Tableau Public: https://public.tableau.com/views/SeguridaddeciclistasypeatonesNYC2025/Dashboard1