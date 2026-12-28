# Day 17 — Fetching Data From an API (TMDB API)

- **Original PDF Notes:** [`Day_17_Fetching_Data_From_an_API.pdf`](./Day_17_Fetching_Data_From_an_API.pdf) (14 pages)
- **Notebook:** [`day17.ipynb`](./day17.ipynb)
- **Dataset:** [`movies.csv`](./movies.csv)

---

## What is an API?

An **API (Application Programming Interface)** is a structured intermediary that lets your Python script (**Client**) request data from a remote database (**Server**), usually returning **JSON**.

```text
Client (Python script) ──GET request──▶ API (validates key & params) ──query──▶ Server / DB
Client (DataFrame)     ◀──JSON data──── API                           ◀─rows─── Server / DB
```

---

## Useful Tools & Resources

- **TMDB API:** `https://developers.themoviedb.org/` *(movie ratings, metadata, pagination)*
- **RapidAPI:** `https://rapidapi.com/collection/list-of-free-apis`
- **JSON Viewer:** `http://jsonviewer.stack.hu/` *(inspect nested JSON cleanly)*
- **Libraries:** `requests` (HTTP calls) + `pandas` (DataFrame conversion)

---

## End-to-End Implementation (Paginated API → CSV)

> **Security Tip:** Always store API keys in environment variables (e.g., `os.environ["TMDB_API_KEY"]`) — never commit real keys to GitHub.

```python
import os
import pandas as pd
import requests

API_KEY = os.environ["TMDB_API_KEY"]
cols = ['id', 'title', 'overview', 'release_date', 'popularity', 'vote_average', 'vote_count']

frames = []
for page in range(1, 429):  # Pages 1..428 (~20 movies per page)
    url = (
        f"https://api.themoviedb.org/3/movie/top_rated"
        f"?api_key={API_KEY}&language=en-US&page={page}"
    )
    response = requests.get(url, timeout=15)
    response.raise_for_status()
    temp_df = pd.DataFrame(response.json()['results'])[cols]
    frames.append(temp_df)

# Note: Use pd.concat (df.append was removed in pandas 2.0)
df = pd.concat(frames, ignore_index=True)
print(df.shape)  # (8551, 7)

df.to_csv('movies.csv', index=False)
```

---

## Collected Dataset Summary

- **Rows:** `8,551` movies across `428` pages (~20 results/page)
- **Columns (7):** `id`, `title`, `overview`, `release_date`, `popularity`, `vote_average`, `vote_count`
- **Range in snapshot:** Ratings from `2.2` (*Birdemic: Shock and Terror*) up to `8.7` (*The Shawshank Redemption*, *The Godfather*, *DDLJ*), release years 1972–2020.

---

## Best Practices

### Do's
- **Use pagination** to fetch large datasets safely in chunks.
- **Keep API keys secret** (use `.env` / environment variables).
- **Handle HTTP errors** (`raise_for_status()`, retries, timeouts).
- **Reset indices** with `ignore_index=True` and validate `df.shape`.
- **Save locally** to CSV/Parquet so you don't hammer the API repeatedly during EDA.

### Don'ts
- **Don't ignore rate limits** — exceeding quotas can temporarily or permanently ban your key.
- **Don't push API keys** into public Git repositories.
- **Don't ignore deprecation warnings** (e.g., use `pd.concat()` instead of removed `df.append()`).
