# Day 20 — EDA Using Univariate Analysis

- **Original PDF Notes:** [`Day_20_EDA_Univariate_Analysis.pdf`](./Day_20_EDA_Univariate_Analysis.pdf) (42 pages)
- **Notebook:** [`day20.ipynb`](./day20.ipynb)
- **Dataset:** [`train.csv`](./train.csv) (Titanic dataset)

---

## What is Univariate Analysis?

Analyzing **one single column (variable) at a time** to understand its distribution, frequency, spread, skewness, and outliers.

First classify every column into one of two types:
- **Categorical Data** (discrete groups/labels — e.g., `Survived`, `Pclass`, `Sex`, `Embarked`)
- **Numerical Data** (continuous/quantitative values — e.g., `Age`, `Fare`)

---

## 1. Categorical Data

### a. Count Plot (Bar Chart)
Shows frequency count of each category.
```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv('train.csv')

sns.countplot(data=df, x='Embarked')
# Alternative with pandas:
# df['Survived'].value_counts().plot(kind='bar')
```

### b. Pie Chart
Shows percentage / proportional share of each category (best when categories are few, e.g., 2–5).
```python
df['Sex'].value_counts().plot(kind='pie', autopct='%.2f')
```

---

## 2. Numerical Data

### a. Histogram
Groups continuous values into **bins** to reveal shape, peaks, and gaps.
```python
plt.hist(df['Age'], bins=5)
```

### b. Distribution Plot (`histplot` / `kdeplot`)
Visualizes the **Probability Density Function (PDF)** and skewness.
```python
# Modern Seaborn (0.12+): replaces deprecated sns.distplot()
sns.histplot(df['Age'], kde=True)
# Or smooth density curve only:
# sns.kdeplot(df['Age'])
```

### c. Box Plot (5-Number Summary & Outliers)
Shows **`min`, `Q1 (25%)`, `median (Q2 / 50%)`, `Q3 (75%)`, `max`**, and flags outliers beyond the IQR whiskers:
- `IQR = Q3 - Q1`
- Lower bound: `Q1 - 1.5 × IQR`
- Upper bound: `Q3 + 1.5 × IQR`

```python
sns.boxplot(x=df['Age'])
```

### d. Key Numerical Summary Stats
```python
df['Age'].min()
df['Age'].max()
df['Age'].mean()
df['Age'].skew()  # 0 = symmetric, >0 = right-skewed, <0 = left-skewed
```

---

## Cheat Sheet

| Data Type | Best Plots | What to Look For |
|---|---|---|
| **Categorical** | `countplot`, bar chart, pie chart | Class imbalance, dominant categories, rare labels |
| **Numerical** | `hist`, `histplot(kde=True)`, `boxplot` | Distribution shape, skewness, multimodality, outliers, missing range |
