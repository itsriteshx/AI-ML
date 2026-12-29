# Day 22 — Pandas Profiling (Automated EDA)

- **Original PDF Notes:** [`Day_22_Pandas_Profiling.pdf`](./Day_22_Pandas_Profiling.pdf) (19 pages)
- **Notebook:** [`day22.ipynb`](./day22.ipynb)
- **Dataset:** [`train.csv`](./train.csv) (Titanic dataset)
- **Generated Report:** [`output.html`](./output.html) *(3.1 MB interactive HTML report)*

---

## Overview

**Pandas Profiling** (now maintained as **`ydata-profiling`**) automates initial Exploratory Data Analysis — generating a complete, interactive HTML report with just **3 lines of Python**!

---

## Installation & Usage

> **Important Update:** `pandas-profiling` was renamed to **`ydata-profiling`**. Use `ydata-profiling` on modern Python / Pandas!

```bash
pip install ydata-profiling
```

```python
import pandas as pd
from ydata_profiling import ProfileReport  # (legacy: from pandas_profiling import ProfileReport)

df = pd.read_csv('train.csv')
prof = ProfileReport(df)
prof.to_file(output_file='output.html')
```

---

## What the Report Generates Automatically

1. **Overview** — dataset size, variable types, missing cells %, duplicate rows %, warnings/alerts.
2. **Variables (Univariate)** —
   - *Categorical:* distinct count, mode, missing %, bar/count chart, pie chart.
   - *Numerical:* 5-number summary (`min`, `Q1`, `median`, `Q3`, `max`), mean, std, variance, skewness, kurtosis, histogram, KDE, IQR outliers, memory usage.
3. **Interactions (Bivariate)** — scatter plots between pairs of numerical variables.
4. **Correlations** — interactive heatmaps (**Pearson**, **Spearman**, etc.) revealing relationships (e.g., `Pclass ↔ Fare`, `Survived ↔ Pclass`, `SibSp ↔ Parch`).
5. **Missing Values** — matrix, bar chart, and missingness correlation heatmap (e.g., `Cabin` heavy, `Age` medium, `Embarked` low).
6. **Sample Rows** — first, last, and random rows.

---

## When to Use Automated EDA vs Manual EDA

- **Great for:** Fast first pass on small/medium datasets, spotting missingness/duplicates/correlations instantly, sharing reports with teammates (`output.html`).
- **Limitations:**
  - Slow and memory-heavy on very large datasets → **sample rows first** or pass `minimal=True`.
  - Limited customization compared to manual Matplotlib/Seaborn plots.
  - Still requires **domain knowledge & manual EDA** to ask deeper, problem-specific questions.

> **Best Workflow:** Run `ProfileReport` first for a bird's-eye overview → then do targeted **manual EDA** (Days 20–21) to validate hypotheses and engineer features.
