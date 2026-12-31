# Day 30 — Function Transformer (Mathematical Transformations)

- **Original PDF Notes:** [`Day_30_Function_Transformer.pdf`](./Day_30_Function_Transformer.pdf) (40 pages)
- **Notebook:** [`day30.ipynb`](./day30.ipynb)
- **Dataset:** [`train.csv`](./train.csv) (Titanic)

---

## Why Make Data More Normal?

Algorithms like **Linear Regression, Logistic Regression, and Neural Networks** perform better when numerical features approximate a **normal (Gaussian) distribution** — symmetric spread, well-defined outliers, and cleaner linear relationships.

---

## How to Check Normality

1. **Histogram / KDE / Distplot** — visual bell-curve check
2. **Skewness (`df[col].skew()`)** — `0` = symmetric, `> 0` = right-skewed, `< 0` = left-skewed
3. **QQ Plot (`scipy.stats.probplot`)** — points lie close to the straight red diagonal if normal!

```python
import scipy.stats as stats
import matplotlib.pyplot as plt

stats.probplot(X_train['Age'], dist='norm', plot=plt)
plt.show()
```

---

## Common `FunctionTransformer` Transforms

| Transform | Function | Best For |
|---|---|---|
| **Log Transform** | `np.log1p` (`log(1 + x)`) | **Right-skewed** positive data with zeros (e.g., `Fare`, income) |
| **Reciprocal** | `lambda x: 1 / x` *(avoid 0!)* | Strongly right-skewed data |
| **Square** | `lambda x: x ** 2` | **Left-skewed** data |
| **Square Root** | `np.sqrt` | Moderately right-skewed count data |

---

## Implementation in Scikit-Learn

```python
import numpy as np
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import FunctionTransformer

trf = FunctionTransformer(func=np.log1p)

# Apply to specific column(s)
trf2 = ColumnTransformer([
    ('log', FunctionTransformer(np.log1p), ['Fare']),
], remainder='passthrough')

X_train_transformed = trf2.fit_transform(X_train)
X_test_transformed = trf2.transform(X_test)
```

> **Tip:** `np.log1p(x)` computes `log(1 + x)`, so it handles `0` values safely without returning `-inf`. Always compare **QQ plots & CV scores before vs after**!
