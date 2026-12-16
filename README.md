<div align="center">

# DATA SCIENCE & AI PORTFOLIO

### Doan Ngoc Anh Tho

**MSc Data Science | University of the West of England, UK**

Applied Machine Learning · Statistical Modeling · Time-Series Forecasting  
Natural Language Processing · Experimentation · Optimization

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

[GitHub](https://github.com/thodoan0208) |
[LinkedIn](https://www.linkedin.com/in/tracy-doan-65472742b/)

</div>

---

## About Me

I am a data and analytics professional with an MSc in Data
Science from the University of the West of England, UK, and
over four years of broader professional experience across
Data Analytics, Business Intelligence and Analytics Engineering.

My background combines SQL, ETL/ELT, Data Warehousing and
business analytics with applied Machine Learning, statistical
modeling, predictive analytics and decision optimization.

My portfolio focuses on connecting business problems with
reproducible analytical workflows, appropriate modeling
techniques, rigorous evaluation and actionable recommendations.

---

## Areas of Expertise

| Domain | Skills & Methodologies |
|---|---|
| Programming | Python, SQL, pandas, NumPy |
| Statistics | Probability, Statistical Inference, Hypothesis Testing |
| Machine Learning | Regression, Gradient Boosting, Clustering |
| Time-Series Analysis | Trend, Seasonality, Lag Features, Forecasting |
| Customer Analytics | RFM, K-Means, Customer Value |
| Experimentation | A/B Testing, Statistical Power, Uplift Modeling |
| Natural Language Processing | NLP Concepts, Conversational Data Analysis |
| Optimization | Constrained Regression, Budget Allocation |
| Model Evaluation | MAE, RMSE, WAPE, R², Cross-Validation |
| Data Engineering | ETL/ELT, Data Warehouse, Data Quality |
| Visualization | Matplotlib, Plotly, Power BI |

---

## Featured Data Science Projects

| Project | Methodology | Domain |
|---|---|---|
| [Retail Demand Forecasting](https://github.com/thodoan0208/m5-demand-forecasting) | Feature Engineering, Gradient Boosting, Chronological Validation | Time Series |
| [A/B Testing & Uplift Analysis](https://github.com/thodoan0208/ab-testing-uplift-analysis) | Hypothesis Testing, T-Learner, Qini, AUUC | Experimentation |
| [Olist-style Repeat Purchase Prediction](https://github.com/thodoan0208/applied-data-science-projects/tree/main/02-olist-repeat-purchase) | SQL Customer Snapshots, Temporal Validation, Logistic Regression, Gradient Boosting | Product Retention / Classification |
| [AI Analytics Assistant](https://github.com/thodoan0208/applied-data-science-projects/tree/main/05-ai-analytics-assistant) | Offline Intent Classification, Metric Catalog, Read-only SQL, Verification | Applied AI / Product Analytics |
| [Marketing Mix Modeling](https://github.com/thodoan0208/Marketing-Mix-Modeling-Budget-Optimization) | Regression, Adstock, Saturation, Optimization | Applied Data Science |
| [Customer Segmentation & Customer Value](https://github.com/thodoan0208/Customer-Segmentation-LTV-Prediction) | RFM Analysis, K-Means Clustering | Unsupervised Learning |
| [AI Data Analyst Chatbot & Dissertation](https://github.com/thodoan0208/healthcare-nlp-ml-research) | NLP, Conversational Analytics, Exploratory Analysis | Artificial Intelligence |

---

## Project 01 — Retail Demand Forecasting

**Python | Time Series | Machine Learning | SQL**

Develop a retail demand forecasting workflow to support
inventory planning and commercial decision-making.

### Methodology

- Exploratory Data Analysis.
- Trend and seasonality analysis.
- Lag and rolling-window features.
- Calendar-based feature engineering.
- Seasonal-naïve forecasting baseline.
- Histogram Gradient Boosting.
- Chronological train-test split.

### Model Evaluation

- MAE — Mean Absolute Error.
- RMSE — Root Mean Squared Error.
- WAPE — Weighted Absolute Percentage Error.
- Six fixed-origin seven-day backtests at SKU level, with leakage tests and WAPE/MAE/RMSE/bias.

The updated fixed-origin evaluation uses synthetic retail data: WAPE 10.67% for gradient boosting versus 13.72% for seasonal naive. The optional public Kaggle M5 loader has not been executed on actual M5 files; official WRMSSE is out of scope.

[View Full Project](https://github.com/thodoan0208/m5-demand-forecasting)

---

## Project 02 — A/B Testing & Uplift Analysis

**Python | Statistics | Experimentation | Machine Learning**

Evaluate randomized marketing and product interventions
and identify customers with higher estimated incremental
purchase response.

### Methodology

- Experiment design and randomized assignment.
- Hypothesis testing.
- Confidence intervals.
- Sample Ratio Mismatch (SRM).
- Statistical power and minimum detectable effect.
- Multiple-testing correction using Holm adjustment.
- Intention-to-treat analysis.
- Logistic T-Learner uplift modeling.
- Inverse Propensity Weighting (IPW).

### Evaluation

- Qini Curve.
- AUUC — Area Under the Uplift Curve.
- Held-out treatment-effect evaluation.
- Financial and refund-risk guardrails.

### Synthetic Experiment Results

| Metric | Result |
|---|---:|
| Randomized Users | 74,000 |
| Experiments | 4 |
| Uplift Training Users | 14,400 |
| Uplift Holdout Users | 9,600 |
| Automated Quality Tests | 33 Passed |

![Experiment Analysis](https://raw.githubusercontent.com/thodoan0208/ab-testing-uplift-analysis/main/assets/experiment_dashboard.png)

![Uplift Analysis](https://raw.githubusercontent.com/thodoan0208/ab-testing-uplift-analysis/main/assets/uplift_dashboard.png)

These are synthetic experimental estimates, not verified
production treatment effects or realized business impact.

[View Full Project](https://github.com/thodoan0208/ab-testing-uplift-analysis)

---

## Project 03 — Marketing Mix Modeling & Budget Optimization

**Python | Regression | Time Series | Optimization**

Estimate modeled marketing contributions, carryover effects
and diminishing returns across multiple advertising channels.

### Methodology

- Geometric Adstock.
- Saturation transformation.
- Constrained regression.
- Ridge regularization.
- Trend and seasonality controls.
- Expanding-window cross-validation.
- Chronological holdout evaluation.
- Marginal ROAS.
- Constrained budget optimization using SciPy.

### Synthetic Model Performance

| Metric | Result |
|---|---:|
| Historical Weekly Observations | 208 |
| Training Weeks | 182 |
| Holdout Weeks | 26 |
| Holdout WAPE | 1.52% |
| Seasonal-Naïve WAPE | 4.77% |
| Holdout R² | 0.957 |
| Modeled Media Revenue Lift | 1.29% |

![MMM Model Performance](https://raw.githubusercontent.com/thodoan0208/Marketing-Mix-Modeling-Budget-Optimization/main/assets/model_dashboard.png)

![Budget Optimization](https://raw.githubusercontent.com/thodoan0208/Marketing-Mix-Modeling-Budget-Optimization/main/assets/budget_dashboard.png)

Model performance reflects favorable synthetic data
assumptions. Estimated media contributions do not establish
causality or guarantee real-world commercial improvements.

[View Full Project](https://github.com/thodoan0208/Marketing-Mix-Modeling-Budget-Optimization)

---

## Project 04 — Customer Segmentation & Customer Value

**Python | SQL | Unsupervised Learning | Customer Analytics**

Explore customer purchase behavior and identify meaningful
customer groups to support targeting and retention strategies.

### Methodology

- Recency, Frequency and Monetary analysis.
- Customer lifecycle segmentation.
- Feature preprocessing.
- Exploratory K-Means clustering.
- Customer profile analysis.
- Historical customer value.
- Churn-risk framing.

### Business Applications

- Customer targeting.
- Retention strategies.
- Loyalty program analysis.
- Personalized marketing.
- Customer value prioritization.

Predictive CLV and churn modeling are future extensions
requiring point-in-time features, future outcome labels
and appropriate temporal validation.

[View Full Project](https://github.com/thodoan0208/Customer-Segmentation-LTV-Prediction)

---

## Project 05 — AI Data Analyst Chatbot & Dissertation

**Python | NLP | Artificial Intelligence | Exploratory Analysis**

Academic research and exploratory application development
focused on conversational interaction with data.

### Research Areas

- Machine Learning and Natural Language Processing.
- Conversational interfaces.
- Automated data profiling.
- Exploratory statistical analysis.
- Data visualization.
- Structured dataset exploration.

### Academic Background

MSc Data Science dissertation research explored chatbots
using Machine Learning and Natural Language Processing
in healthcare prediction.

This work does not represent a clinically validated
prediction system or production healthcare application.

[View Full Project](https://github.com/thodoan0208/Dissertation-)

---

## Project 06 — Olist-style Repeat Purchase Prediction

**Python | SQL | Classification | Customer Retention**

Rank previously observed customers by their probability of placing another order within 90 days. This is a reproducible independent portfolio case, not a company deployment.

### Methodology

- Stable customer identity and point-in-time SQL/Python snapshots.
- Recency, frequency, tenure and recent order counts.
- Three training cutoffs, validation and temporal test; no overlapping label windows.
- Logistic regression and histogram gradient boosting, selected on validation average precision.
- Duplicate-key, SQL reconciliation and future-feature leakage tests.

### Synthetic Holdout Results

| Metric | Result |
|---|---:|
| Fictional customers | 11,000 |
| Order events | 23,661 |
| Holdout customers | 9,415 |
| ROC-AUC | 0.9161 |
| Average precision | 0.6011 |
| Precision in top 20% | 41.21% |
| Population repeat-order rate | 10.53% |
| Automated tests | 11 passed |

![Synthetic repeat-order propensity dashboard](https://raw.githubusercontent.com/thodoan0208/applied-data-science-projects/main/02-olist-repeat-purchase/assets/retention_dashboard.svg)

All results above are synthetic; the public Olist loader was tested on fixtures, not actual Kaggle files. Ranking lift does not establish incremental campaign effect.

[View Full Project](https://github.com/thodoan0208/applied-data-science-projects/tree/main/02-olist-repeat-purchase) · [Vietnamese interview walkthrough](https://github.com/thodoan0208/applied-data-science-projects/blob/main/02-olist-repeat-purchase/docs/interview_walkthrough_VI.md)

---

## Project 07 — AI Analytics Assistant

**Python | NLP | SQL | Product Analytics**

A local offline assistant for natural-language KPI questions over fictional mobile-app acquisition cohorts. Bilingual intent classification and guardrails select a fixed parameterized query from a metric catalog. The response includes the formula, cohort dates, numerator, denominator and SQL evidence.

| Validation | Result |
|---|---:|
| Automated tests | 10 passed |
| KPI/date/channel reconciliation cases | 90 |
| Curated prompt outcomes | 23/24 |
| Expected abstentions | 12/12 |

![AI analytics architecture](https://raw.githubusercontent.com/thodoan0208/applied-data-science-projects/main/05-ai-analytics-assistant/assets/architecture.svg)

This is an offline NLP demo using synthetic data, not an LLM/RAG agent or production deployment. The small prompt set is development evidence, not a real-user accuracy benchmark.

[View Full Project](https://github.com/thodoan0208/applied-data-science-projects/tree/main/05-ai-analytics-assistant)

---

## Additional Machine Learning Projects

[Applied Machine Learning Collection](https://github.com/thodoan0208/Machine-Learning-Project)

A collection of earlier Machine Learning exercises and
academic work, separate from the documented end-to-end
portfolio case studies.

---

## Data Science Workflow

```mermaid
flowchart TD
    A[Business Problem] --> B[Data Collection]
    B --> C[Data Quality and Preprocessing]
    C --> D[Exploratory Data Analysis]
    D --> E[Feature Engineering]
    E --> F[Baseline Model]
    F --> G[Model Training]
    G --> H[Model Validation]
    H --> I[Model Interpretation]
    I --> J[Business Recommendations]
```

---

## Model Evaluation Framework

```mermaid
flowchart LR
    A[Source Data] --> B[Training Data]
    A --> C[Holdout Data]
    B --> D[Model Training]
    D --> E[Model Prediction]
    E --> F[Evaluation]
    C --> F
    F --> G[Error and Uncertainty]
    G --> H[Decision]
```

### Evaluation Principles

- Define the target and business objective before modeling.
- Establish a meaningful baseline.
- Apply user-level or chronological validation where appropriate.
- Prevent target leakage and future-feature leakage.
- Evaluate models using relevant statistical and business metrics.
- Distinguish predictive accuracy from causal evidence.
- Document model limitations and uncertainty.
- Ensure reproducibility through code and quality checks.

---

## Professional Experience

| Company | Position | Period |
|---|---|---|
| Sacombank | Analytics Engineer | 2026 |
| THACO Group | Product Data Analyst | 2025 - 2026 |
| FPT Software | Data Analyst | 2024 |
| Wrapex Ltd, UK | Data Analyst | 2021 - 2023 |

Professional experience provides a foundation in analytical
data modeling, ETL/ELT, reporting automation, data validation,
stakeholder communication and business decision support.

---

## Education

### MSc Data Science

**University of the West of England, United Kingdom**

2021 - 2022

Academic areas:

- Statistical Inference.
- Machine Learning.
- Predictive Analytics.
- Data Programming.
- Data Management.
- Natural Language Processing.

### BEng Electronics Engineering

**University of the West of England, United Kingdom**

2019 - 2021

Academic areas:

- Engineering Mathematics.
- Probability and Random Processes.
- Signal Processing.
- Systems Modeling.
- Engineering Programming.

---

## Current Professional Development

- Advanced feature engineering.
- Applied Machine Learning.
- Time-series forecasting.
- Statistical experimentation.
- Reproducible ML pipelines.
- Model deployment and monitoring fundamentals.
- MLOps and production model lifecycle management.

---

## Portfolio Scope & Reproducibility

The forecasting, experimentation, marketing mix modeling
customer segmentation and Olist-style repeat purchase projects use synthetic datasets.

Each repository documents its data sources, analytical
methodology, source code, execution status and limitations.

These projects demonstrate applied analytical techniques.
They do not claim production model deployments, clinically
validated predictions or realized company financial outcomes.

---

## Professional Direction

- Data Scientist
- Applied Data Scientist
- Product Data Scientist
- Marketing Data Scientist
- Data Analytics Specialist

---

<div align="center">

### Turning Data into Intelligence

**Data Science | Machine Learning | Statistics | Applied AI**

[GitHub](https://github.com/thodoan0208) |
[LinkedIn](https://www.linkedin.com/in/tracy-doan-65472742b/)

</div>
