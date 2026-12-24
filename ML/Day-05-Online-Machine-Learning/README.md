# Day 05 — Online Machine Learning

- **Original PDF Notes:** [`Day_05_Online_Machine_Learning.pdf`](./Day_05_Online_Machine_Learning.pdf) (12 pages)

---

## Definition & Core Principles

> **Online Learning** (Incremental Learning) trains models sequentially on live data streams, updating parameters continuously in small batches or single samples without retraining from scratch.

- **Incremental Training:** Gradual updates as each new sample/mini-batch arrives.
- **Sequential Processing:** Processes streaming data one chunk at a time.
- **Low Memory Footprint:** No need to hold the entire dataset in RAM (**out-of-core learning**).
- **Real-Time Adaptation:** Responds quickly to changing patterns and **concept drift**.

---

## Production Flow

```text
1. Initial Training (small dataset)
  → 2. Deploy Model
  → 3. Live Data Stream
  → 4. Real-Time Prediction
  → 5. Incremental Update (e.g., partial_fit)
  → 6. Performance Monitoring & Drift Detection
```

---

## The Learning Rate Dilemma

- **Too Low:** Slow adaptation — model fails to catch up with new patterns.
- **Too High:** **Catastrophic forgetting** — old, established knowledge is rapidly overwritten.
- **Optimal:** Balances **stability** (retaining prior knowledge) and **plasticity** (learning new trends).

---

## Real-World Applications

- **Chatbots & Virtual Assistants:** Google Assistant, Alexa, Siri (improving from interactions)
- **Recommendation Systems:** YouTube, Netflix, Amazon (updating from live clicks)
- **Smart Keyboards:** SwiftKey (adapting to typing habits)
- **Finance:** Fraud detection and stock prediction
- **E-commerce:** Dynamic pricing and live customer behavior tracking

---

## Implementation Example (`scikit-learn`)

```python
import time
import numpy as np
from sklearn import linear_model

n_samples, n_features = 1, 500
X = np.random.randn(n_samples, n_features)
y = np.random.randn(n_samples)

clf = linear_model.SGDRegressor()

start_time = time.time()
clf.partial_fit(X, y)  # Incremental update instead of full fit()
print(f"Training time for single sample: {time.time() - start_time:.6f}s")

# Continue learning when new data arrives
X_new = np.random.randn(n_samples, n_features)
y_new = np.random.randn(n_samples)
clf.partial_fit(X_new, y_new)
```

Key `scikit-learn` methods:
- `partial_fit()` — incremental online training
- `fit()` — traditional batch training
- `predict()` — inference

---

## Top 3 Online ML Libraries

| Library | Description | Strengths |
|---|---|---|
| **River** (`riverml.xyz`) | Python library built specifically for streaming/online ML (merges `creme` + `scikit-multiflow`) | Pythonic API, drift detectors (`ADWIN`, `DDM`) |
| **Vowpal Wabbit** (`vowpalwabbit.org`) | High-speed out-of-core C++ online learning system | Extremely fast, massive sparse datasets |
| **scikit-learn (`partial_fit`)** | Incremental estimators (`SGDRegressor`, `SGDClassifier`, Passive Aggressive) | Familiar API, easy integration |

---

## Advantages vs Disadvantages

| Advantages | Disadvantages |
|---|---|
| Real-time adaptation to new patterns | Implementation & debugging complexity |
| Memory efficient (handles huge streams / out-of-core) | Risk of **concept drift** and **catastrophic forgetting** |
| Low latency & cost effective | Sensitive to noisy or malicious live data |
| Scales smoothly to continuous data | Needs continuous monitoring & careful learning-rate tuning |

---

## Best Practices & Monitoring Checklist

- **Monitor continuously:** Accuracy/precision/recall over time, **data drift**, **prediction drift**, latency, and throughput.
- **Data validation & circuit breakers:** Filter bad/anomalous incoming records before updating.
- **Model versioning & rollback:** Keep backups to revert immediately if live updates degrade performance.
- **Validate offline first** and use **A/B testing** before full rollout.
- **Out-of-core learning:** Split oversized datasets into chunks and train sequentially.
