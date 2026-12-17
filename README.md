# us-tariff-economic-impact-analysis
U.S. tariff and trade analysis using Python, econometrics, machine learning, and Tableau (2017–2026).
# U.S. Tariff & Trade Analysis | 2017–2026

![Python](https://img.shields.io/badge/Python-Analytics-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white) ![Tableau](https://img.shields.io/badge/Tableau-Interactive_Dashboards-1F77B4) ![XGBoost](https://img.shields.io/badge/XGBoost-Machine_Learning-16803C)

**Independent research by Maximino Villanueva, MBA**

[Explore the 5 interactive Tableau dashboards](https://public.tableau.com/views/U_S_TariffTradeAnalysis20172026/ExecutiveOverview)

## Executive summary

This project investigates how effective U.S. tariff rates are associated with international trade patterns, import concentration, industry exposure and import values. It combines data engineering, exploratory analysis, econometric modeling, machine learning and business intelligence using monthly USITC DataWeb records from January 2017 through October 2026.

| Trade observations | Trading partner labels | Months | Reported customs value | Calculated duties |
| ---: | ---: | ---: | ---: | ---: |
| 891,130 | 234 | 118 | $28.56 trillion | $1.01 trillion |

### Key findings

- China's import market share declined from 21.43% to 7.65% between January–October 2017 and the corresponding period in 2026.
- The industry panel estimates a negative association of approximately 2.02% in nominal import value per percentage point increase in the effective tariff rate, conditional on fixed effects.
- Country level estimates are not statistically significant under robust inference; results differ by level of aggregation.
- XGBoost reduced test RMSE by 26.83% relative to a historical import baseline. Historical tariff features added only modest predictive value.

## Interactive dashboards

The Tableau workbook presents five views: Executive Overview, Global Trade & Market Share, Industry Tariff Exposure & Risk Analysis, Econometric & Statistical Analysis, and Machine Learning & Predictive Analytics.

## 1. Data engineering and validation

Source: [USITC DataWeb](https://dataweb.usitc.gov/), imports for consumption, monthly country and two-digit HTS chapter records. Measures include customs value, dutiable value and calculated duties. The pipeline cleans annual Excel exports, pivots measures into a unified panel, checks duplicate keys and validates totals against an independent aggregate query.

All 354 monthly measure totals reconciled exactly. Effective tariff rates are calculated as 100 × calculated duties / customs value; aggregate rates use sums rather than averages of row-level rates. Zero denominators are treated as undefined. Special chapters 98 and 99 remain in the master data but are excluded from industry modeling.

## 2. Trade trends and market share

![Monthly effective tariff rates](images/tariff_trends.png)

![Trading partner market share](images/market_share.png)

Annual comparisons use January through October for each year to avoid comparing partial 2026 data against complete prior years.

## 3. Industry exposure and concentration

The Herfindahl–Hirschman Index (HHI) measures concentration across trading partner shares. Combining HHI with effective tariff rates and import value identifies categories with concentrated sourcing and elevated tariff exposure. Country concentration is not a measure of individual supplier concentration.

![Industry exposure matrix](images/industry_risk.png)

## 4. Econometric analysis

The analysis includes Pearson and Spearman correlations, OLS with HC3 robust inference, influence diagnostics, fixed effects panel regressions, calendar-aligned lag models and sample sensitivity checks.

![Country correlation and influence](images/country_correlation.png)

The primary industry log import model uses 823,018 observations, country–commodity fixed effects, commodity–month fixed effects and standard errors clustered by country and month. The estimated association is −2.02% per percentage point of effective tariff rate (95% CI: −2.46% to −1.57%). Of 96 chapter regressions, 33 remain significant after Holm adjustment.

![Industry regression estimates](images/industry_regression.png)

![Lagged tariff associations](images/lagged_associations.png)

Lag models are estimated separately; their coefficients are not cumulative or independent lag effects.

## 5. Machine learning and explainability

Random Forest and XGBoost predict log(1 + import value) using verified historical import and tariff features and calendar variables. Median imputation is fitted on training data only. Model selection uses validation RMSE, with a separate chronological test period.

| Split | Period | Observations |
| --- | --- | ---: |
| Training | Jan 2017 – Oct 2023 | 581,819 |
| Validation | Nov 2023 – Apr 2025 | 131,119 |
| Test | May 2025 – Oct 2026 | 132,335 |

![Validation model comparison](images/model_rmse.png)

### Held out test results (log scale)

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| XGBoost with tariff features | 0.6773 | 1.0992 | 0.8913 |
| XGBoost without tariff features | 0.6755 | 1.1013 | 0.8909 |
| Historical import baseline | 0.8570 | 1.5022 | 0.7971 |

![Validation tariff feature ablation](images/tariff_ablation.png)

SHAP analysis explains model predictions and shows the dominance of historical import activity.

![SHAP feature importance](images/shap_importance.png)

![SHAP distribution](images/shap_beeswarm.png)

## 6. Business implications and limitations

The findings can inform sourcing risk reviews, industry monitoring and import planning. They do not establish causal tariff effects. Effective rates are realized ratios that share a denominator with import value, and may reflect changing product composition, policy and demand. Imports are nominal dollar values rather than physical quantities. Predictive evaluation is retrospective, conditional on observed entity-month records and historical data availability; it is not a real-time or fixed-origin multistep forecast. SHAP explains model behavior, not causal economic mechanisms.

## 7. Reproduction and technical stack

The original notebooks were developed in Google Colab with Google Drive storage. Obtain the annual DataWeb exports for 2017–2026 and the independent monthly aggregate export. Configure the notebook data paths, run data cleaning first, then run the analysis notebook in order. The analysis uses pandas, NumPy, Matplotlib, SciPy, statsmodels, linearmodels, scikit-learn, XGBoost, SHAP, openpyxl, PyArrow and joblib. Data redistribution and licensing should be reviewed before publishing raw or processed datasets.

Planned notebook paths:

- `notebooks/01_data_cleaning.ipynb`
- `notebooks/02_statistical_and_machine_learning_analysis.ipynb`

The figures in `images/` are saved outputs from the analysis notebook.

## About the author

Maximino Villanueva holds an MBA in Business Analytics from The University of Texas Rio Grande Valley (4.0 GPA), with prior scientific research experience at Columbia University and UT Southwestern Medical Center and contributions to three scientific publications.

[LinkedIn](https://www.linkedin.com/in/maximino-villanueva) · [GitHub](https://github.com/mvillanueva336-cyber)
