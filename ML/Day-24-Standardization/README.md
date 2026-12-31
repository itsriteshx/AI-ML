# Day 24 — Feature Scaling: Standardization (`StandardScaler`)

- **Original PDF Notes:** [`Day_24_Standardization.pdf`](./Day_24_Standardization.pdf) (28 pages)
- **Notebook:** [`day24.ipynb`](./day24.ipynb)
- **Dataset:** [`Social_Network_Ads.csv`](./Social_Network_Ads.csv)

---

## Formula (Z-Score Standardization)

$$x' = \frac{x - \mu}{\sigma}$$

- **$\mu$ (`mean_`)** — feature mean learned **from training data only**
- **$\sigma$ (`scale_`)** — feature standard deviation learned **from training data only**
- Result: **mean = `0`**, **standard deviation = `1`**, **distribution shape preserved**!

---

## Implementation

```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

df = pd.read_csv('Social_Network_Ads.csv').iloc[:, 2:]
X_train, X_test, y_train, y_test = train_test_split(
    df.drop('Purchased', axis=1), df['Purchased'], test_size=0.3, random_state=0
)

scaler = StandardScaler()
scaler.fit(X_train)  # Learn mean & std ONLY from X_train (no data leakage!)

X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

- `scaler.mean_` → learned training means
- `scaler.scale_` → learned training standard deviations

---

## Why Scaling Matters

| Model Type | Needs Scaling? | Examples |
|---|---|---|
| **Distance / Gradient-based** | **YES** | K-Means, KNN, PCA, Logistic/Linear Regression, SVM, Neural Networks |
| **Tree-based** | **NO** | Decision Tree, Random Forest, XGBoost, Gradient Boosting |

## Key Takeaways

- Always **`fit` on `X_train`** and **`transform` both `X_train` and `X_test`** to prevent **data leakage**.
- Standardization does **not** remove outliers and does **not** change the shape of the distribution — it only centers (`0`) and rescales (`std = 1`).
