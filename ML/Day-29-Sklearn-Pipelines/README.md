# Day 29 — Scikit-Learn Pipelines

- **Original PDF Notes:** [`Day_29_Sklearn_Pipelines.pdf`](./Day_29_Sklearn_Pipelines.pdf) (27 pages)
- **Notebooks:**
  - [`titanic-without-using-pipeline.ipynb`](./titanic-without-using-pipeline.ipynb) & [`predict-without-pipeline.ipynb`](./predict-without-pipeline.ipynb)
  - [`titanic-using-pipeline.ipynb`](./titanic-using-pipeline.ipynb) & [`predict-using-pipeline.ipynb`](./predict-using-pipeline.ipynb)
- **Dataset:** [`train.csv`](./train.csv) (Titanic)
- **Saved Models:** [`pipe.pkl`](./pipe.pkl), [`model/`](./model/) (`clf.pkl`, `ohe_sex.pkl`, `ohe_embarked.pkl`)

---

## Why Use Pipelines?

Without pipelines, you have to manually track and pickle **every single preprocessor** (imputers, encoders, scalers) and repeat every transform in production — huge risk of bugs, data leakage, and code duplication.

A **`Pipeline`** chains preprocessing steps + model into **one single object** that supports `.fit()`, `.predict()`, `cross_val_score()`, `GridSearchCV()`, and `pickle.dump()`.

---

## Complete Titanic Pipeline Architecture

```text
trf1 (SimpleImputer: Age, Embarked)
  → trf2 (OneHotEncoder: Sex, Embarked)
  → trf3 (MinMaxScaler)
  → trf4 (SelectKBest feature selection)
  → trf5 (DecisionTreeClassifier)
```

```python
from sklearn.compose import ColumnTransformer
from sklearn.feature_selection import SelectKBest, chi2
from sklearn.impute import SimpleImputer
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import MinMaxScaler, OneHotEncoder
from sklearn.tree import DecisionTreeClassifier

trf1 = ColumnTransformer([
    ('impute_age', SimpleImputer(), [2]),
    ('impute_embarked', SimpleImputer(strategy='most_frequent'), [6]),
], remainder='passthrough')

trf2 = ColumnTransformer([
    ('ohe_sex_embarked', OneHotEncoder(sparse_output=False, handle_unknown='ignore'), [1, 6]),
], remainder='passthrough')

trf3 = ColumnTransformer([
    ('scale', MinMaxScaler(), slice(0, 10)),
])

trf4 = SelectKBest(score_func=chi2, k=8)
trf5 = DecisionTreeClassifier()

pipe = Pipeline([
    ('trf1', trf1),
    ('trf2', trf2),
    ('trf3', trf3),
    ('trf4', trf4),
    ('trf5', trf5),
])

pipe.fit(X_train, y_train)
y_pred = pipe.predict(X_test)
```

---

## Exporting & Predicting in Production (1 File!)

```python
import pickle

# Save entire pipeline (preprocessing + model together)
pickle.dump(pipe, open('pipe.pkl', 'wb'))

# Load and predict directly on raw user input
pipe = pickle.load(open('pipe.pkl', 'rb'))
pipe.predict(test_input)
```

- Works out of the box with **`cross_val_score(pipe, X_train, y_train, cv=5)`** and **`GridSearchCV(pipe, params, cv=5)`** (using double-underscore names like `trf5__max_depth`).
