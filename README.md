# Proyecto Data Science — Mercado de Videojuegos

**Autor:** Mauro Fetingis  
**Curso:** Data Science I — CoderHouse  
**Dataset:** [vgsales](https://www.kaggle.com/datasets/gregorut/videogamesales) — ventas globales de videojuegos (1980–2020)

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `vgsales.csv` | Dataset original |
| `ProyectoDSParteI_Fetingis.ipynb` | 1° entrega — EDA, visualizaciones, hipótesis |
| `ProyectoDSParteII_Fetingis.ipynb` | Entrega final — Feature selection, ML, métricas |

## Requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

## Ejecución

Abrir los notebooks en Jupyter / VS Code / Cursor y ejecutar **Run All**.

> **Nota:** el CSV usa separador `;` y decimales con `,` (formato europeo).

## Parte I — Exploración

- Abstract, preguntas de interés e hipótesis (P1–P3, H1–H3)
- Identificación de valores perdidos
- Visualizaciones univariadas, bivariadas y multivariadas
- Vinculación de hallazgos con las hipótesis

## Parte II — Machine Learning

- Imputación de `Year` y `Publisher`
- Feature selection con `SelectKBest` (ANOVA F-value)
- Clasificación con `RandomForestClassifier` (Hit ≥ 1M ventas)
- Métricas: Accuracy, Precision, Recall, F1, ROC-AUC
- Conclusiones integradas con la Parte I
