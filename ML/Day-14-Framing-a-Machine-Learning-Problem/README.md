# Day 14 — How to Frame a Machine Learning Problem

- **Original PDF Notes:** [`Day_14_Framing_a_Machine_Learning_Problem.pdf`](./Day_14_Framing_a_Machine_Learning_Problem.pdf) (25 pages)

---

## 7-Step ML System Design Framework

Case study used throughout: **Netflix Churn Prediction**

1. **Business Problem → ML Problem**
2. **Choose the Problem Type**
3. **Establish a Current Solution (Baseline)**
4. **Plan Data Collection & Features**
5. **Define Metrics (ML + Business)**
6. **Choose Online vs Batch vs Hybrid Prediction**
7. **Validate Assumptions & Plan for Production**

---

## 1. Business Problem → ML Problem

| Business Problem | ML Problem Type | Target Variable | Success Metric |
|---|---|---|---|
| Reduce customer churn | Binary Classification | `churn` (Yes/No) | Precision, Recall, F1, AUC |
| Increase revenue | Regression | Revenue amount | RMSE, MAE |
| Personalize content | Recommendation | User-item rating/click | NDCG, MAP |
| Detect fraud | Anomaly Detection | `fraud` (Yes/No) | Precision, Recall |
| Customer segmentation | Clustering | Segment ID | Silhouette Score |

**Netflix Example:**
- *Business Problem:* Reduce subscriber churn (e.g., from ~5% down to `< 3%`).
- *ML Problem:* Predict probability each user will churn → trigger targeted retention campaigns (`ROI = (Saved Revenue - Campaign Cost) / Campaign Cost`).

---

## 2. Type of Problem

- **Supervised:** Labeled historical outcomes (`Classification` — e.g., Logistic Regression, RF, XGBoost; `Regression` — Linear Regression, Trees).
- **Unsupervised:** Unlabeled patterns (`Clustering` — K-Means/DBSCAN; `Association Rules` — Apriori/FP-Growth).
- **Reinforcement Learning:** Sequential actions maximizing reward (Q-Learning, DQN).

Netflix churn = **Supervised Binary Classification** (`0` = retained, `1` = churned).

---

## 3. Current Solution (Baseline)

Always establish a baseline to benchmark performance, justify ML ROI, and define *"good enough"*:
- **Rule-Based** (e.g., *"inactive > 30 days → at risk"*)
- **Statistical** (low watch-time threshold)
- **Random / Majority Class** (worst-case floor; important for imbalanced data)
- **Simple ML** (e.g., Logistic Regression)

---

## 4. Getting Data & Features

### Data Sources
| Source | Latency | Use Case |
|---|---|---|
| **OLTP (Operational DB)** | Real-time | Active user sessions |
| **Data Warehouse (DW)** | Batch (hourly/daily) | Historical 90-day behavior |
| **Event Logs / Streams** | Near real-time | Clickstreams, searches |
| **External APIs** | Variable | Enrichment / demographics |

### Key Netflix Feature Categories
- **Engagement:** Watch time, sessions, failed searches (`result = 0`), abandonment rate, recommendation CTR.
- **Behavioral:** Login/watch frequency, recency (days since last watch), genre diversity, weekend vs weekday patterns.
- **Content Preferences:** Genre, language, ratings, binge patterns.

---

## 5. Metrics to Measure

### ML Metrics (from Confusion Matrix)
- **Precision** `= TP / (TP + FP)` — avoids wasting retention offers on safe users *(goal: > 80%)*.
- **Recall** `= TP / (TP + FN)` — catches as many actual churners as possible *(goal: > 85%)*.
- **F1-Score** `= 2 × (P × R) / (P + R)` — balances Precision & Recall *(goal: > 82%)*.
- **AUC-ROC** — overall ranking/discrimination quality *(goal: > 0.85)*.
- **Specificity** `= TN / (TN + FP)` *(goal: > 90%)*.

### Business Impact Metrics
- **Churn Rate** (`< 3%`) & **Retention Rate** (`> 97%`)
- **Customer LTV** (Avg Monthly Revenue × Avg Lifetime)
- **Retention ROI** (`> 200%`) & **Cost per Save** (`< $20`)

---

## 6. Batch vs Online vs Hybrid Prediction

| Aspect | Batch Prediction | Online Prediction |
|---|---|---|
| **Timing** | Scheduled (daily/weekly) | Real-time |
| **Latency** | Hours to days | `< 100 ms` |
| **Volume** | All users at once | One request/user at a time |
| **Infra** | Spark / Hadoop cluster | REST API / microservice |
| **Cost** | Lower per prediction | Higher per prediction |
| **Data Freshness** | Yesterday's snapshot | Live session signals |

**Recommended Hybrid Approach:** Daily **batch** base risk score + real-time **online** signals triggering immediate in-app retention offers.

---

## 7. Assumptions, Pitfalls & Production Architecture

### Common Pitfalls
| Pitfall | Risk | Mitigation |
|---|---|---|
| **Data Leakage** | Using post-churn / future info | Strict temporal train-test split |
| **Selection Bias** | Non-random sample | Stratified random sampling |
| **Label Noise** | Ambiguous churn definition | Clear churn window (e.g., 60 days) |
| **Feature Correlation** | Redundant features | Feature selection / PCA |
| **Class Imbalance** | 95% no-churn vs 5% churn | Class weights / SMOTE |

### Production Stack (End-to-End)
- **Data Lake:** S3 / HDFS
- **Pipelines:** Kafka / Spark
- **Feature Store:** Feast / Tecton
- **Training & Registry:** MLflow / Kubeflow
- **Serving:** TensorFlow Serving / SageMaker
- **Monitoring:** Prometheus / Grafana *(track model drift, data anomalies `> 5%`, latency `p99 > 100 ms`, business churn delta `> 1%`)*
