# 🧭 Master Curriculum: Data Analyst Roadmap (Actualizado 2026)
*Extracción profunda completa desde roadmap.sh para integración con NotebookLM y arquitectura de Portafolio.*

Este documento detalla cada nodo y sub-nodo crítico que la industria tecnológica demanda para un rol de Analista de Datos, cruzado con los proyectos de nuestro "Master Vault".

---

## 1. Introducción y Fundamentos (Business Intelligence Core)
*   **Concepto de Aportación de Valor:** Cómo traducir datos fríos en decisiones estratégicas.
*   **Tipos de Analítica (El Espectro de Datos):**
    *   *Descriptive Analytics:* ¿Qué pasó? (Tableros de control básicos).
    *   *Diagnostic Analytics:* ¿Por qué pasó? (Cruces de variables).
    *   *Predictive Analytics:* ¿Qué pasará? (Regresiones y machine learning).
    *   *Prescriptive Analytics:* ¿Qué deberíamos hacer? (Modelos de optimización).

> **Cobertura Actual:** Cubrimos la analítica descriptiva y diagnóstica en nuestro Proyecto de _Retail Data Pipeline_ y el _Student Performance BI_.

## 2. Hojas de Cálculo (El Cimiento Universal)
*Lo que pide el mercado: Excel/Google Sheets avanzado.*
*   **Funciones Core:** `IF`, `VLOOKUP`, `INDEX/MATCH`, `DATEDIF`, `SUBSTITUTE`, `PROPER`.
*   **Gestión de Datos:** Tablas Dinámicas (Pivot Tables), Power Pivot, Formato Condicional avanzado.
*   **Visualización:** Gráficos de tendencias, Pareto, barras apiladas.

> **Cobertura Actual:** Validado magistralmente en el **[Project 03: Student Performance BI]**. Pasando de un simple uso de sumas a un motor BI transaccional (Bronze/Silver/Gold).

## 3. Lenguajes de Programación Maestros (Scripting)
*Lo que pide el mercado: Automatización y manipulación masiva.*
*   **SQL (El rey indiscutible):** Consultas, Joins, Agregaciones complejas, Subconsultas, Window Functions.
*   **Python:** Para flujos ETL.
*   **Librerías Python:** `Pandas` (manipulación tabular), `NumPy` (manipulación matricial).

> **Cobertura Actual:** Validado en el **[Project 01: Retail Data Pipeline]** usando SQL (DuckDB/SQLite) y Python para la ingesta y manipulación.

## 4. Limpieza y Preparación de Datos (Data Wrangling)
*Lo que pide el mercado: De "basura" a "oro".*
*   Manejo algorítmico de datos nulos (Imputación por media, mediana, eliminación).
*   Identificación y gestión de Outliers (Z-Scores).
*   Normalización y estandarización de columnas.
*   Transformación de tipos de datos.

> **Cobertura Actual:** Validado a través de Python en los proyectos _Retail_ y _Marketing A/B_. Validado mediante fórmulas nativas en el proyecto _Student Performance (Silver Layer)_.

## 5. Estadística y Técnicas de Análisis (Science)
*Lo que pide el mercado: El "por qué" detrás del "qué".*
*   **Análisis Descriptivo:** Media, Mediana, Moda, Varianza, Desviación Estándar.
*   **Distribución:** Análisis de sesgos (Skewness).
*   **Análisis Inferencial:**
    *   Pruebas de Hipótesis (A/B Testing, T-Test, P-Values).
    *   Correlación (Pearson, Spearman).
    *   Regresión (Lineal Simple y Múltiple).

> **Cobertura Actual:** Demostrado rigurosamente en el **[Project 02: Marketing AB Testing]** y en la matriz de correlación del _Student Performance BI_.

## 6. Visualización Profesional e Inteligencia de Negocios (BI)
*Lo que pide el mercado: Dashboarding ejecutivo.*
*   Herramientas Estándar: **Tableau**, **Power BI**.
*   Teoría de la visualización (Carga cognitiva mínima, Regla de 5 segundos).
*   Formatos: Heatmaps, Scatter plots, Histogramas, Barras interactivas.

> **Plan de Acción Inmediato:** Nuestro Dashboard en Excel (Project 03) es un primer paso. El **próximo proyecto debe ser una inmersión profunda en Power BI** para cubrir este nodo al 100%.

## 7. Conceptos Avanzados (El camino hacia Data Scientist)
*Lo que pide el mercado: Predicciones precisas y alta volumetría.*
*   **Machine Learning (Scikit-Learn):** Algoritmos supervisados y no supervisados (K-Means, Árboles de Decisión, Regresión Logística).
*   **Big Data:** Conceptos de Hadoop, Apache Spark, Data Lakes vs Data Warehouses.
*   **Deep Learning (Opcional):** Redes neuronales (TensorFlow/PyTorch) para NLP o Visión por computadora.

> **Plan Futuro:** Creación de un proyecto predictivo (Ej: ML para calcular riesgo de pérdida de clientes - Churn Prediction).

---

## 🤖 Directiva para el Agente Tutor (NotebookLM)
1. **Paso 1:** Procesa esta arquitectura de conocimiento contra todos los archivos de mis proyectos cargados.
2. **Paso 2:** Genera escenarios de simulación donde yo deba tomar decisiones de un "Senior Data Analyst" (Ej: "La base de datos tiene 50% de nulos en edad, ¿qué técnica de las mencionadas en tu roadmap usarías y por qué?").
3. **Paso 3:** Audita mis resúmenes ejecutivos para asegurar que utilizo el vocabulario correcto de la industria (ETL, A/B Testing, Outliers, Window Functions).
