# Day 12 — Setting Up Data Science Tools

- **Original PDF Notes:** [`Day_12_Setting_Up_Data_Science_Tools.pdf`](./Day_12_Setting_Up_Data_Science_Tools.pdf) (26 pages)

---

## The 3 Core Tools

1. **Anaconda + Jupyter Notebook** — local Python & data science environment
2. **Google Colab** — cloud notebooks with free GPU/TPU access
3. **Kaggle (Notebooks + API)** — datasets, competitions, and cloud GPU notebooks

---

## 1. Anaconda & Jupyter Notebook (Local)

- **Anaconda** bundles Python, conda, **Jupyter Notebook**, **JupyterLab**, **Spyder**, and major DS packages (NumPy, Pandas, Matplotlib, Scikit-learn).
- **Launching Jupyter:**
  ```bash
  jupyter notebook
  ```
  Opens in browser at `http://localhost:8888` *(keep the terminal window open)*.
- **Cell Types:**
  - **Code Cells** — run Python code interactively (`Shift + Enter`).
  - **Markdown Cells** — formatted headings (`#`, `##`, `###`), notes, lists, and links.
- **Why Jupyter:** Incremental testing, inspect intermediate variables, fast iteration and debugging.

---

## 2. Google Colab (Cloud)

- **Enable GPU:** `Runtime → Change runtime type → Hardware accelerator → GPU → Save`
- **Shell commands:** Prefix with `!` (e.g., `!nvidia-smi`, `!pip install ...`, `!git clone ...`).
- **Mount Google Drive (persistent storage):**
  ```python
  from google.colab import drive
  drive.mount('/content/drive')
  ```
  *(Uploaded files in `/content/` are temporary and disappear when the runtime disconnects.)*
- **Limitations & Workarounds:**
  - Idle timeout (~90 min) & limited GPU quotas → save checkpoints regularly.
  - Temporary disk → store datasets and outputs in Google Drive.
  - Stops when browser tab closes → keep tab open for long runs.

---

## 3. Kaggle API Setup

1. Go to `kaggle.com` → Profile → **Account / Settings** → **API** → **Create New API Token** (downloads `kaggle.json`).
2. Place `kaggle.json` in `~/.kaggle/` and restrict permissions:
   ```bash
   mkdir -p ~/.kaggle
   mv kaggle.json ~/.kaggle/
   chmod 600 ~/.kaggle/kaggle.json
   ```
3. Search & download datasets directly (ideal in Colab for large datasets):
   ```bash
   kaggle datasets list -s titanic
   kaggle datasets download -d <dataset-slug>
   unzip <dataset>.zip
   ```

---

## Tool Comparison

| Feature | Jupyter (Local) | Google Colab | Kaggle |
|---|---|---|---|
| **Cost** | Free | Free (paid tiers) | Free (quotas) |
| **Offline Work** | Yes | No | No |
| **GPU/TPU Access** | Local hardware only | Free (limited quota) | Free (limited quota) |
| **Package Installs** | Permanent | Per session | Per session |
| **Privacy** | Local machine | Google cloud | Kaggle cloud |
| **Best For** | Full control & offline work | Quick experiments & free GPU | Large datasets & competitions |

---

## Best Practices

- Structure notebooks cleanly: **Imports → Configuration & Seeds → Helper Functions → Analysis → Results**.
- Clear heavy cell outputs before committing `.ipynb` files to Git.
- Optimize memory for large CSVs using efficient dtypes, `usecols`, or chunked reading (`chunksize`).
