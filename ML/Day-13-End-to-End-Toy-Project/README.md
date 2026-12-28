# Day 13 — End to End Toy Project (Student Placement Prediction)

- **Original PDF Notes:** [`Day_13_End_to_End_Toy_Project.pdf`](./Day_13_End_to_End_Toy_Project.pdf) (18 pages)
- **Dataset:** [`placement.csv`](./placement.csv) (100 samples, 4 columns before dropping `Unnamed: 0`)

---

## Project Overview

- **Problem Type:** Binary Classification (`1 = Placed`, `0 = Not Placed`)
- **Features (`X`):** `cgpa` (float64), `iq` (float64)
- **Target (`y`):** `placement` (int64)
- **Algorithm:** Logistic Regression
- **Scaling:** `StandardScaler`
- **Split:** 90% train (90 rows) / 10% test (10 rows)
- **Result:** **90% accuracy** (9/10 correct on test set)

---

## Step-by-Step ML Pipeline

```text
Load CSV → Preprocess → EDA → Split X & y → Train-Test Split → Feature Scaling → Train Model → Evaluate → Plot Decision Boundary → Save Model (pickle)
```

### Step 0 — Load & Preprocess
```python
import numpy as np
import pandas as pd

df = pd.read_csv('placement.csv')
df.shape          # (100, 4)
df = df.iloc[:, 1:]  # Drop 'Unnamed: 0' index column → (100, 3)
```

### Exploratory Data Analysis (EDA)
```python
import matplotlib.pyplot as plt

plt.scatter(df['cgpa'], df['iq'], c=df['placement'])
```
- Scatter plot shows clear visual clustering — roughly **linearly separable** by `cgpa` and `iq`.

### Step 1 — Extract Input & Output Columns
```python
X = df.iloc[:, 0:2]  # (100, 2) → cgpa, iq
y = df.iloc[:, -1]   # (100,)   → placement
```

### Step 2 — Train-Test Split
```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.1)
```

### Step 3 — Feature Scaling (Standardization)
Formula: `z = (x - μ) / σ`

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)  # Always transform test using train stats!
```
- Without scaling: `iq` (range ~37–233) dominates `cgpa` (range ~3.5–8.5).
- With scaling: both sit roughly around `-3` to `+3` → faster convergence & fair feature comparison.

### Step 4 — Model Training (Logistic Regression)
- Linear combination: `z = β₀ + β₁·CGPA + β₂·IQ`
- Sigmoid: `P(placement = 1) = 1 / (1 + e^(-z))`
- Decision rule: `>= 0.5 → Placed (1)`, `< 0.5 → Not Placed (0)`

```python
from sklearn.linear_model import LogisticRegression

clf = LogisticRegression()
clf.fit(X_train, y_train)
```

Default key parameters: `C=1.0`, `penalty='l2'`, `solver='lbfgs'`, `max_iter=100`, `fit_intercept=True`.

### Step 5 — Evaluation
```python
from sklearn.metrics import accuracy_score

y_pred = clf.predict(X_test)
accuracy_score(y_test, y_pred)  # 0.9 (90%)
```

| Metric | Formula | Meaning |
|---|---|---|
| **Accuracy** | `(TP + TN) / Total` | Overall correctness |
| **Precision** | `TP / (TP + FP)` | Of predicted placements, how many are correct |
| **Recall** | `TP / (TP + FN)` | Of actual placements, how many we caught |
| **F1-Score** | `2 × (P × R) / (P + R)` | Harmonic mean of precision & recall |

### Step 6 — Decision Boundary Visualization
Decision boundary equation: `β₀ + β₁·CGPA + β₂·IQ = 0`

```python
from mlxtend.plotting import plot_decision_regions

plot_decision_regions(X_train, y_train.values, clf=clf, legend=2)
```

### Step 7 — Save & Deploy Model (`pickle`)
```python
import pickle

pickle.dump(clf, open('model.pkl', 'wb'))
# Later:
# clf = pickle.load(open('model.pkl', 'rb'))
```

---

## Suggested Improvements (Production Best Practices)

1. **Use a `Pipeline`** (bundles scaler + model together to prevent data leakage and avoid forgetting to scale new inputs at inference):
   ```python
   from sklearn.pipeline import Pipeline

   pipeline = Pipeline([
       ('scaler', StandardScaler()),
       ('classifier', LogisticRegression())
   ])
   pipeline.fit(X_train, y_train)
   ```
2. **Cross-Validation** (`cross_val_score(pipeline, X, y, cv=5)`) — much more reliable than a single 10-sample test split.
3. **Compare multiple models** — SVM, Decision Tree, Random Forest alongside Logistic Regression.
4. **Report full metrics** (confusion matrix, precision, recall, F1) — not just accuracy.
