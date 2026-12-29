# Day 21 — EDA Using Bivariate and Multivariate Analysis

- **Original PDF Notes:** [`Day_21_EDA_Bivariate_and_Multivariate_Analysis.pdf`](./Day_21_EDA_Bivariate_and_Multivariate_Analysis.pdf) (19 pages)
- **Notebook:** [`day21.ipynb`](./day21.ipynb)
- **Dataset:** [`train.csv`](./train.csv) (Titanic) + Seaborn built-in datasets (`tips`, `flights`, `iris`)

---

## Overview

- **Bivariate Analysis:** Relationship between **2 variables**.
- **Multivariate Analysis:** Relationship among **3 or more variables** (using `hue`, `style`, `size`, pairplots, heatmaps).

```python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset('tips')
titanic = pd.read_csv('train.csv')
flights = sns.load_dataset('flights')
iris = sns.load_dataset('iris')
```

---

## Quick Plot Selection Cheat Sheet

| Variable Pair | Plot | Seaborn / Pandas Code *(modern Seaborn 0.12+ syntax)* |
|---|---|---|
| **Numerical × Numerical** | **Scatterplot** | `sns.scatterplot(data=tips, x='total_bill', y='tip', hue='sex', style='smoker', size='size')` |
| **Numerical × Numerical (time/trend)** | **Lineplot** | `sns.lineplot(data=new, x='year', y='passengers')` |
| **Numerical × Categorical** | **Bar Plot** | `sns.barplot(data=titanic, x='Pclass', y='Age', hue='Sex')` |
| **Numerical × Categorical** | **Box Plot** | `sns.boxplot(data=titanic, x='Sex', y='Age', hue='Survived')` |
| **Numerical × Categorical** | **KDE / Distplot** | `sns.kdeplot(data=titanic, x='Age', hue='Survived')` |
| **Categorical × Categorical** | **Heatmap** | `sns.heatmap(pd.crosstab(titanic['Pclass'], titanic['Survived']))` |
| **Categorical × Categorical** | **Clustermap** | `sns.clustermap(pd.crosstab(titanic['Parch'], titanic['Survived']))` |
| **All Numerical Pairs** | **Pairplot** | `sns.pairplot(iris, hue='species')` |

---

## Extra Useful Patterns from Notebook

### Groupby Survival Rate (%)
```python
titanic.groupby('Embarked')['Survived'].mean() * 100
```

### Time-Series Aggregation Before Lineplot
```python
new = flights.groupby('year', as_index=False).sum(numeric_only=True)
sns.lineplot(data=new, x='year', y='passengers')
```

### Pivot Table + Clustermap (Seasonal Patterns)
```python
sns.clustermap(flights.pivot_table(values='passengers', index='month', columns='year'))
```

---

## Notes on Seaborn 0.12+ & Pandas 2.0+
- Pass **`data=df, x='col1', y='col2'`** as keyword arguments (positional `x, y` was removed in Seaborn 0.12+).
- Use **`sns.kdeplot()`** / **`sns.histplot()`** instead of deprecated `sns.distplot()`.
- Pass **`numeric_only=True`** to `.mean()` / `.sum()` when non-numeric columns exist.
