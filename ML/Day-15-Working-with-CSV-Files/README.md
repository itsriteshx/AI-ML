# Day 15 — Working with CSV Files (`pandas.read_csv`)

- **Original PDF Notes:** [`Day_15_Working_with_CSV_Files.pdf`](./Day_15_Working_with_CSV_Files.pdf) (18 pages)
- **Notebook:** [`working-with-csv.ipynb`](./working-with-csv.ipynb)
- **Datasets:** [`aug_train.csv`](./aug_train.csv), [`IPL Matches 2008-2020.csv`](./IPL%20Matches%202008-2020.csv), [`movie_titles_metadata.tsv`](./movie_titles_metadata.tsv), [`test.csv`](./test.csv), [`zomato.csv`](./zomato.csv)
- **External Dataset:** [Books Dataset (BX)](http://www2.informatik.uni-freiburg.de/~cziegler/BX/)

---

## Data Gathering Methods

| Method | Use Case | Complexity | Real-time | Example |
|---|---|---|---|---|
| **CSV / TSV** | Structured tabular files | Low | No | Training datasets |
| **JSON / SQL** | Nested / relational data | Medium | Depends | API exports, DB tables |
| **API** | Dynamic web data | Medium–High | Yes | TMDB, weather, Twitter |
| **Web Scraping** | Unstructured HTML pages | High | Depends | Product prices, reviews |

---

## Loading CSVs in Pandas

### Local File
```python
import pandas as pd

df = pd.read_csv('aug_train.csv')
```

### CSV From a URL (with `requests` + `StringIO`)
```python
import requests
from io import StringIO

url = "https://example.com/data.csv"
headers = {"User-Agent": "Mozilla/5.0"}
req = requests.get(url, headers=headers)
df = pd.read_csv(StringIO(req.text))
```

---

## Key `pd.read_csv()` Parameters

| Parameter | Purpose | Example |
|---|---|---|
| **`sep`** | Delimiter for non-comma files (TSV, semicolon, pipe, whitespace) | `sep='\t'`, `sep=';'`, `sep='\|'`, `sep=r'\s+'` |
| **`names`** | Assign custom column names (often with `header=None` or `header=0`) | `names=['sno', 'name', 'year']` |
| **`index_col`** | Set a column as the DataFrame index for fast `.loc[]` lookup | `index_col='enrollee_id'` |
| **`header`** | Row number containing column names (`None` = no header) | `header=1`, `header=None` |
| **`usecols`** | Load only selected columns (saves RAM) | `usecols=['id', 'category', 'value']` |
| **`skiprows`** | Skip specific rows, a range, or via lambda | `skiprows=[0, 5]`, `skiprows=lambda x: x % 2 == 0` |
| **`nrows`** | Read only the first `n` rows (quick exploration) | `nrows=1000` |
| **`encoding`** | Fix `UnicodeDecodeError` on non-UTF-8 files | `encoding='latin-1'`, `encoding='cp1252'` |
| **`on_bad_lines`** | Handle malformed rows (`pandas 1.3+`, replaces `error_bad_lines`) | `on_bad_lines='skip'` or `'warn'` |
| **`dtype`** | Explicitly control column data types to cut memory | `dtype={'id': 'int32', 'cat': 'category'}` |
| **`converters`** | Apply custom cleaning/mapping functions while loading | `converters={'team1': rename_fn}` |
| **`na_values`** | Treat custom sentinel tokens as `NaN` (per-list or per-column dict) | `na_values=['?', '-', 'N/A', '999']` |
| **`parse_dates`** | Parse columns automatically as `datetime64` | `parse_dates=['order_date']` |
| **`chunksize`** | Return an iterator of chunks for huge files | `chunksize=50000` |

### Useful Examples

**Custom converter:**
```python
def rename(name):
    return "RCB" if name == "Royal Challengers Bangalore" else name

df = pd.read_csv('IPL Matches 2008-2020.csv', converters={'team1': rename})
```

**Memory-optimized loading (can cut RAM by 60%+):**
```python
df = pd.read_csv(
    'large.csv',
    dtype={'id': 'int32', 'category': 'category', 'value': 'float32'},
    usecols=['id', 'category', 'value', 'date'],
    parse_dates=['date']
)
print(df.memory_usage(deep=True).sum() / 1024**2, "MB")
```

**Chunked loading for files larger than RAM:**
```python
chunks = []
for chunk in pd.read_csv('huge.csv', chunksize=50000):
    chunks.append(chunk[chunk['age'] > 18])

df = pd.concat(chunks, ignore_index=True)
```

---

## File-Size Loading Strategy

| File Size | Recommended Strategy |
|---|---|
| **`< 100 MB`** | Load directly with `pd.read_csv()` (set `encoding` / `index_col` as needed) |
| **`100 MB – 1 GB`** | Specify `dtype`, use `usecols`, convert low-cardinality text to `category`, check `df.info(memory_usage='deep')` |
| **`> 1 GB`** | Use `chunksize`, process/filter per batch, or use **Dask / Vaex** or a SQL database |

---

## Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| `UnicodeDecodeError` | Wrong file encoding | Try `encoding='latin-1'` or `'cp1252'` |
| `ParserError` | Malformed / inconsistent rows | Use `on_bad_lines='skip'` (pandas 1.3+) |
| `FileNotFoundError` | Wrong path / working dir | Verify path with `ls` / `os.getcwd()` |
| `MemoryError` | File exceeds available RAM | Use `usecols`, compact `dtype`, or `chunksize` |
| `DtypeWarning` | Mixed types inside a column | Pass explicit `dtype` or `low_memory=False` |
