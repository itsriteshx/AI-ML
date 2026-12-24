# Day 09 — Machine Learning Development Life Cycle (MLDLC)

- **Original PDF Notes:** [`Day_09_ML_Development_Life_Cycle.pdf`](./Day_09_ML_Development_Life_Cycle.pdf) (19 pages)

---

## SDLC vs MLDLC

| Aspect | SDLC (Traditional Software) | MLDLC (Machine Learning) |
|---|---|---|
| **Purpose** | Build functional software meeting explicit rules | Build data-driven models that learn from data |
| **Focus** | Logic, architecture, UI, functionality | Data quality, feature engineering, model generalization |
| **Iteration** | Defined release cycles (Agile/Waterfall) | Highly experimental & iterative across data, features, and models |
| **Maintenance** | Bug fixes & new features | Drift monitoring, retraining, versioning, fairness checks |

---

## The 9 Phases of MLDLC

1. **Frame the Problem**
   - Define the exact problem, target users, problem type (classification/regression/clustering), success metrics, and constraints *before* coding.
2. **Data Collection & Ingestion**
   - Gather relevant data from databases, APIs, CSVs, web scraping, or third-party sources.
3. **Data Preprocessing**
   - Clean missing values, duplicates, outliers, inconsistent formats, and noise.
4. **Exploratory Data Analysis (EDA)**
   - Understand distributions, correlations, class balance, and anomalies using summary stats and visualizations (histograms, box plots, scatter plots, heatmaps, bar charts).
5. **Feature Engineering & Selection**
   - Create meaningful features, encode categoricals, scale numericals, and drop irrelevant/redundant columns.
6. **Model Training, Evaluation & Selection**
   - Start with simple baseline models, experiment with candidate algorithms, tune hyperparameters, cross-validate, and evaluate with appropriate metrics.
7. **Model Deployment**
   - Serialize the trained model → wrap in an API / service → containerize (Docker) → deploy to cloud/orchestration platform → integrate with frontend/backend.
8. **Testing**
   - Validate offline performance, edge cases, latency, fairness, and A/B test in production/staging.
9. **Monitoring, Optimization & Maintenance**
   - Track live model accuracy, data/concept drift, latency, errors, and automate periodic retraining.

---

## Key Takeaways

1. **Understand the *Why*:** Framing the problem clearly prevents costly mid-project pivots.
2. **Data is King:** Invest heavily in collection, cleaning, and EDA.
3. **MLDLC is Non-Linear:** Expect to loop back between EDA, features, and modeling repeatedly.
4. **Don't Stop at Accuracy:** Real ML engineers own the **entire pipeline** — APIs, Docker, cloud deployment, and live monitoring.
5. **Document & Version Everything:** Track data, features, code, metrics, and model versions.
