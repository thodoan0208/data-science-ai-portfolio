# Data Science & AI Portfolio

**Doan Ngoc Anh Tho** | MSc Data Science, University of the West of England, UK  
Applied Machine Learning · Statistics · Time-Series Forecasting · NLP · Optimization

[GitHub](https://github.com/thodoan0208) · [LinkedIn](https://www.linkedin.com/in/tracy-doan-65472742b/)

## Overview

I am a data and analytics professional with over four years of broader experience in data analytics, business intelligence and analytics engineering. My MSc in Data Science provides a foundation in statistical inference, programming and predictive analytics.

This portfolio develops that foundation through applied projects that connect a well-defined business problem with reproducible data preparation, appropriate modeling, rigorous evaluation and transparent limitations.

## Featured projects

| Project | Problem and approach | Evaluation focus |
|---|---|---|
| [Retail Demand Forecasting](https://github.com/thodoan0208/m5-demand-forecasting) | Forecast daily SKU demand using seasonal-naïve benchmarks, lag/rolling/calendar features and histogram gradient boosting. | Chronological holdout; MAE, RMSE and WAPE; rolling one-step-ahead interpretation. |
| [A/B Testing & Uplift Analysis](https://github.com/thodoan0208/ab-testing-uplift-analysis) | Evaluate randomized interventions and rank customers by estimated incremental purchase response using a logistic T-learner. | ITT, SRM, Holm correction, confidence intervals, held-out IPW, Qini and AUUC. |
| [Marketing Mix Modeling & Budget Optimization](https://github.com/thodoan0208/Marketing-Mix-Modeling-Budget-Optimization) | Model media carryover and diminishing returns using geometric adstock, saturation and constrained regression; simulate a fixed-budget allocation. | Expanding-window CV, held-out WAPE, seasonal benchmark and sensitivity analysis. |
| [Customer Segmentation & Customer Value](https://github.com/thodoan0208/Customer-Segmentation-LTV-Prediction) | Explore lifecycle segments using RFM and K-means; distinguish observed customer value from predictive CLV. | Segment interpretation and data-quality checks; predictive CLV/churn validation remains future work. |
| [AI Data Analyst Chatbot & Dissertation](https://github.com/thodoan0208/Dissertation-) | Academic research on ML/NLP chatbots and exploratory conversational analysis of structured data. | Data profiling, exploratory statistics and visualization; not a validated clinical prediction system. |

Additional repository: [Applied machine learning collection](https://github.com/thodoan0208/Machine-Learning-Project). This is a legacy collection rather than a fully documented end-to-end case study.

## Selected project previews

### Experimentation — incremental customer targeting

![Synthetic held-out uplift evaluation](https://raw.githubusercontent.com/thodoan0208/ab-testing-uplift-analysis/main/assets/uplift_dashboard.png)

The simulated experiment covers 74,000 randomized users across four interventions. A 9,600-user campaign holdout is used to assess ranking performance. The model evaluates incremental response rather than simply predicting purchase probability. These are synthetic estimates, not realized commercial outcomes.

### Marketing mix modeling — budget optimization

![Synthetic marketing mix modeling diagnostics](https://raw.githubusercontent.com/thodoan0208/Marketing-Mix-Modeling-Budget-Optimization/main/assets/model_dashboard.png)

208 weekly observations support a chronological 182-week train / 26-week holdout evaluation. The selected synthetic model achieved 1.52% holdout WAPE versus 4.77% for a seasonal-naïve benchmark. The favorable generator assumptions and the use of observed holdout covariates limit generalization to real forecasts.

## Analytical workflow

```mermaid
flowchart LR
    A[Business problem] --> B[Data quality and EDA]
    B --> C[Feature engineering]
    C --> D[Baseline and model]
    D --> E[Validation and uncertainty]
    E --> F[Decision and limitations]
```

## Technical toolkit

| Area | Tools and methods |
|---|---|
| Programming | Python, SQL, pandas, NumPy, Jupyter / Google Colab-ready notebooks |
| Statistics | SciPy, hypothesis testing, confidence intervals, experimental design |
| Machine learning | scikit-learn, regression, gradient boosting, clustering, uplift modeling |
| Time series | Lag features, rolling statistics, chronological validation and adstock |
| Optimization | Constrained optimization with SciPy |
| Reproducibility | Git, requirements files, automated quality checks and documented evaluation |
| Communication | Model diagnostics, visualization, business recommendations |

## Evaluation principles

- Define the target, observation grain and decision before selecting a model.
- Use appropriate baselines and time-ordered or user-level validation.
- Avoid feature leakage and distinguish predictive accuracy from causal evidence.
- Interpret error metrics and uncertainty alongside business constraints.
- State assumptions and limitations rather than treating simulation results as production impact.

## Scope and reproducibility

The retail, experimentation, MMM and customer segmentation projects use generated datasets. Each linked repository documents its own execution status and limitations. Some projects contain learning-oriented code or proposed extensions; no production ML deployment, clinical validation or business savings are claimed.

For implementation details, sample data, notebooks, SQL and local execution instructions, open the individual project repositories.

## Professional direction

Data Scientist · Applied Data Scientist · Product Data Scientist · Marketing Data Scientist

My current development focus is model validation, feature engineering, reproducible ML pipelines and model deployment/monitoring fundamentals.
