# Global Health Statistics — Exploratory Data Analysis

**ALY 6000 | Project 4E | Edward Agyemang**
Master of Professional Studies in Data Analytics, Northeastern University Vancouver

---

## About

This project explores a one-million-row global health dataset covering 20 countries, 20 diseases, and 24 years (2000–2024). The dataset was published by Malaiarasugraj on Kaggle and contains variables across three domains: health outcomes (mortality, recovery, DALYs), healthcare infrastructure (access, physicians, hospital beds), and socioeconomic context (income, education, urbanisation).

The analysis was built entirely in Python using Jupyter Notebook and covers six research questions, from correlating social determinants with mortality to training a Random Forest model with SHAP explainability.

Dataset source: https://www.kaggle.com/datasets/malaiarasugraj/global-health-statistics

---

## Research Questions

| # | Question | Method |
|---|----------|--------|
| RQ1 | Do income, education, and urbanisation predict mortality? | Pearson correlation, OLS regression |
| RQ2 | Does healthcare infrastructure drive recovery and disease burden? | Grouped bar, dual-axis chart |
| RQ3 | Is there an equity gap in treatment availability by income group? | Chi-square test, stacked bar |
| RQ4 | How has disease burden trended from 2000 to 2024? | Time series, trend lines |
| RQ5 | Can machine learning predict recovery rate? | Random Forest + SHAP |
| RQ6 | Do mortality and DALYs differ by age group and gender? | ANOVA, violin plots |

---

## Key Findings

All six research questions returned near-zero relationships between social determinants and health outcomes. Income, education, healthcare access, age, and gender showed no meaningful association with mortality, recovery rate, or DALYs. The Random Forest model achieved an R-squared of approximately zero, and the SHAP beeswarm confirmed that no feature exerted any consistent directional influence on predictions.

These results reflect the synthetic nature of the dataset: variables were generated independently rather than drawn from real administrative health records. The analysis demonstrates a complete, working analytics pipeline — the null findings are a property of the data, not the methods.

---

## Visualizations

All 11 charts are saved in the `viz/` folder and embedded in the report.

| File | Description |
|------|-------------|
| viz1_distributions.png | Histograms + KDE for all key variables |
| viz2_correlation_heatmap.png | Pearson r matrix across 10 variables |
| viz3_mortality_income.png | Box plots and OLS scatter by income quartile |
| viz4_healthcare_recovery_dalys.png | Recovery rate and DALYs by healthcare access |
| viz5_treatment_equity.png | Vaccine availability by income group |
| viz6_temporal_trends.png | Four outcome metrics from 2000 to 2024 |
| viz7_mortality_by_category_trend.png | Mortality trend by disease category |
| viz8_feature_importance.png | Random Forest feature importance |
| viz9_shap_summary.png | SHAP beeswarm — explainability of predictions |
| viz10_age_gender_disparities.png | Violin plots by age group and gender |
| viz11_disease_age_heatmap.png | Mortality by disease category and age group |

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Global_Health_Analysis.ipynb
```

Update the `FILE_PATH` variable in Cell 2 to point to your local copy of the CSV before running.

---

## Stack

Python 3 · pandas · numpy · matplotlib · seaborn · scipy · scikit-learn · shap · Jupyter Notebook

---

## Author

Edward Agyemang
github.com/EdwardAgyemang
