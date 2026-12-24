# Day 07 — Challenges in Machine Learning

- **Original PDF Notes:** [`Day_07_Challenges_in_Machine_Learning.pdf`](./Day_07_Challenges_in_Machine_Learning.pdf) (55 pages)

---

## Summary Table — All 10 Major Challenges

| # | Challenge | Key Issue | Primary Impact | Main Solution |
|---|---|---|---|---|
| 1 | **Data Collection** | Difficulty obtaining data | No data = no ML | APIs, web scraping, data partnerships |
| 2 | **Insufficient / Unlabeled Data** | Not enough samples or labels | Poor model performance | Data augmentation, transfer learning, semi-supervised & active learning |
| 3 | **Non-Representative Data** | Biased or unbalanced samples | Poor generalization | Stratified/random sampling, diverse sources, fairness checks |
| 4 | **Poor Quality Data** | Missing values, outliers, duplicates, noise, wrong labels | *"Garbage in = garbage out"* | Data profiling, imputation, deduplication, validation rules |
| 5 | **Irrelevant Features** | Useless or redundant variables | Slower training, worse accuracy | Feature selection (Filter, Wrapper, Embedded), domain knowledge |
| 6 | **Overfitting** | Model memorizes training data | Fails on unseen data | More data, regularization, simpler model, early stopping, CV, ensembles |
| 7 | **Underfitting** | Model is too simple for data | Poor accuracy everywhere | More complex model, better features, less regularization, train longer |
| 8 | **Software Integration** | Hard to deploy across platforms | Model stuck in notebooks | REST APIs, ONNX/CoreML/TFLite, Docker containerization |
| 9 | **Offline Learning / Deployment** | Static models go stale | Degrading performance (drift) | Automated retraining, monitoring, feature stores, MLOps |
| 10 | **Cost Involved** | Compute, data, team & hidden costs | Budget overruns | Spot instances, quantization, ROI focus, starting simple |

---

## Detailed Notes

### 1. Data Collection
- Ways to gather data: **official APIs**, **web scraping**, public datasets (Kaggle), or data partnerships.
- **Best Practices:** Verify legality & Terms of Service, respect `robots.txt`, prefer official APIs, implement rate limiting, log sources, validate incoming data.

### 2. Insufficient Data / Labeled Data
- *"Unreasonable effectiveness of data"* — with enough data, even simpler algorithms can perform very well.
- **Solutions:**
  1. **Data Augmentation** (rotate, flip, noise injection for synthetic variants)
  2. **Transfer Learning** (fine-tune pre-trained models)
  3. **Semi-Supervised Learning** (small labeled + large unlabeled)
  4. **Active Learning** (strategically pick the most informative samples to label)
  5. **Crowdsourcing** (with quality checks / inter-annotator agreement)

### 3. Non-Representative Data
- **Sampling Noise:** Small random samples fail to capture the true population.
- **Sampling Bias:** Flawed collection method systematically excludes groups (e.g., age, racial, register, or temporal bias).
- **Solutions:** Stratified sampling, random sampling, diverse data sources, fairness metrics, cross-validation on diverse holdout sets, regular updates.

### 4. Poor Quality Data
- Common issues: **missing values**, **outliers**, **duplicates**, **inconsistent formatting** (`Male/Female` vs `M/F/1/0`), **noise**, and **incorrect labels**.
- **Solutions:** Data profiling, imputation, outlier detection (e.g., Z-score / robust scaling), deduplication, strict validation rules, continuous monitoring.

### 5. Irrelevant Features
- Useless/redundant columns confuse models and slow training.
- **Feature Selection Methods:**
  - **Filter Methods** (statistical scores, correlation analysis)
  - **Wrapper Methods** (iteratively evaluate feature subsets with a model)
  - **Embedded Methods** (feature importance built into training, e.g., tree-based models, L1 regularization)

### 6. Overfitting
- **Symptoms:** Large gap between training and validation accuracy; training loss drops while validation loss rises.
- **Solutions:** Get more training data, reduce model complexity, apply regularization (L1/L2/dropout), early stopping, k-fold cross-validation, data augmentation, ensemble methods.

### 7. Underfitting
- **Symptoms:** Both training and test accuracy are low; model misses obvious patterns.
- **Solutions:** Increase model complexity, add/engineer better features, reduce regularization, train longer, pick a better algorithm.

### 8. Software Integration
- Challenges moving from Python notebooks to mobile, web, or JVM backends.
- **Deployment Patterns:** Embedded model (**CoreML** for iOS, **TFLite** for Android, **ONNX**), **API service** (FastAPI/Flask + Docker), or hybrid.
- **Best Practices:** Standard formats, API-first design, containerization, model versioning, monitoring/logging, testing.

### 9. Offline Learning & Deployment
- Static models degrade due to **concept drift** and face the **update frequency dilemma** + full retraining overhead.
- **MLOps Solutions:** Automated retraining pipelines, model monitoring, feature stores, experiment tracking, version control for code/data/models.

### 10. Cost Involved
- Total Cost of Ownership (Year 1 illustrative breakdown in notes: ~$1.14M):
  - Development team (~40%), Infrastructure/GPUs (~30%), Data labeling (~15%), Hidden technical debt (~15%).
- Hidden maintenance, configuration, and integration costs can dominate 50–80% of lifecycle cost.
- **Optimization:** Spot instances, model shrinking/quantization, data optimization, start small and prove ROI.

---

## Key Takeaways

1. **Data is king** — Challenges 1–5 are all about data.
2. **Balance complexity** — Avoid overfitting and underfitting (Challenges 6–7).
3. **Production is hard** — Integration and deployment (Challenges 8–9) matter as much as accuracy.
4. **Watch total cost** — Hidden MLOps costs add up quickly (Challenge 10).
