# Day 31 — Power Transformer (Box-Cox & Yeo-Johnson)

- **Original PDF Notes:** [`Day_31_Power_Transformer.pdf`](./Day_31_Power_Transformer.pdf) (37 pages)
- **Notebook:** [`day31.ipynb`](./day31.ipynb)
- **Dataset:** [`concrete_data.csv`](./concrete_data.csv)

---

## Overview

**`PowerTransformer`** finds the optimal exponent **$\lambda$** automatically (via Maximum Likelihood Estimation) to make skewed features more **Gaussian-like**, and **standardizes** them (`mean = 0, std = 1`) by default (`standardize=True`).

---

## Box-Cox vs Yeo-Johnson

| Aspect | Box-Cox (`method='box-cox'`) | Yeo-Johnson (`method='yeo-johnson'`, default) |
|---|---|---|
| **Allowed Input Values** | **Strictly positive only (`x > 0`)** | **All real numbers (positive, zero, negative)** |
| **Special Cases** | $\lambda = 0 \to \ln(x)$, $\lambda = 0.5 \to \sqrt{x}$ | Generalizes Box-Cox smoothly across zero |
| **Handling Zeros/Negatives** | Must add a small offset (e.g., `+ 1e-6`) | Works natively with zero extra work |
| **Learned Exponent** | `pt.lambdas_` | `pt.lambdas_` |

---

## Implementation

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import PowerTransformer

df = pd.read_csv('concrete_data.csv')
X = df.drop(columns=['Strength'])
y = df['Strength']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Box-Cox (strictly positive data; +0.000001 avoids zeros)
pt = PowerTransformer(method='box-cox')
X_train_bc = pt.fit_transform(X_train + 0.000001)
X_test_bc = pt.transform(X_test + 0.000001)

# Yeo-Johnson (default — handles 0 and negative values)
pt_yj = PowerTransformer()
X_train_yj = pt_yj.fit_transform(X_train)
X_test_yj = pt_yj.transform(X_test)

print("Learned lambdas:", pt_yj.lambdas_)
```

> **Best Practice:** Always compare **Linear Regression R² / cross-validation scores** and **before/after histograms** to verify the power transform actually improves performance.
