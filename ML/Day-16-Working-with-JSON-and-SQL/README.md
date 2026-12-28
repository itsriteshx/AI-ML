# Day 16 — Working with JSON and SQL in Pandas

- **Original PDF Notes:** [`Day_16_Working_with_JSON_and_SQL.pdf`](./Day_16_Working_with_JSON_and_SQL.pdf) (20 pages)
- **Notebook:** [`day16.ipynb`](./day16.ipynb)
- **Dataset:** [`train.json`](./train.json)
- **External Dataset:** [World SQL Dataset (Kaggle)](https://www.kaggle.com/busielmorley/worldcities-pop-lang-rank-sql-create-tbls?select=world.sql) • [XAMPP Download](https://www.apachefriends.org/index.html)

---

## Overview

- **JSON (JavaScript Object Notation):** Lightweight, human-readable key-value text format — standard bridge between **APIs** and languages like Python.
- **SQL (Structured Query Language):** Standard query language for **relational databases** (MySQL, PostgreSQL, SQLite, etc.).

---

## Part 1 — Working with JSON (`pd.read_json`)

### Loading Local File or API URL
```python
import pandas as pd

# Local JSON file
df = pd.read_json('train.json')

# Directly from a JSON URL
rates_df = pd.read_json('https://api.exchangerate-api.com/v4/latest/INR')
```

### Key `pd.read_json()` Parameters
| Parameter | Description | Example |
|---|---|---|
| **`orient`** | Expected JSON layout | `'records'`, `'index'`, `'columns'`, `'values'`, `'split'` |
| **`typ`** | Return object type | `'frame'` (default), `'series'` |
| **`dtype`** | Explicit column dtypes | `{'id': 'int32'}` |
| **`convert_dates`** | Parse date fields automatically | `True`, `['created_at']` |
| **`precise_float`** | Higher precision float decoding | `True` / `False` |
| **`encoding`** | Text encoding | `'utf-8'` |
| **`lines`** | Read JSON Lines (`.jsonl`) format | `True` |

### JSON Orientations Cheat Sheet
| `orient` | Shape | Best For |
|---|---|---|
| **`'records'`** | `[{"id": 1, "name": "Alice"}, ...]` | REST API responses, row logs |
| **`'index'`** | `{"row1": {"id": 1, ...}, ...}` | DB exports with unique IDs |
| **`'columns'`** | `{"id": {"0": 1}, "name": {"0": "Alice"}}` | Column-oriented data |
| **`'values'`** | `[[1, "Alice"], [2, "Bob"]]` | Compact raw arrays/matrices |
| **`'split'`** | `{"columns": [...], "index": [...], "data": [...]}` | Preserving schema + metadata |

### Nested JSON & List Columns
```python
from pandas import json_normalize

# Flatten deeply nested dicts
df = json_normalize(nested_json, sep='_')

# Expand a list column into separate rows
df_exploded = df.explode('ingredients')
```

---

## Part 2 — Working with SQL in Pandas

### Setup (Local MySQL via XAMPP)
1. Install **XAMPP** (`apachefriends.org`) → start Apache & MySQL *(default port `3306`, user `'root'`, empty password `''`)*.
2. Install connector package:
   ```bash
   pip install mysql-connector-python
   ```

### Connect & Query
```python
import pandas as pd
import mysql.connector

conn = mysql.connector.connect(
    host='localhost',
    user='root',
    password='',
    database='world'
)

df = pd.read_sql_query("SELECT * FROM countrylanguage", conn)
conn.close()  # Always close the connection when done
```

### Pandas SQL Functions
| Function | Purpose | When to Use |
|---|---|---|
| **`pd.read_sql_query(sql, conn)`** | Execute custom SQL query | Filters, `JOIN`, `GROUP BY`, aggregations |
| **`pd.read_sql_table(table, conn)`** | Read an entire table | Simple full-table loads (requires SQLAlchemy) |
| **`pd.read_sql(sql_or_table, conn)`** | Auto-detects query vs table | Quick general reads |

### Safe Parameterized Query (Prevents SQL Injection)
```python
query = "SELECT * FROM countrylanguage WHERE CountryCode = %(code)s"
df = pd.read_sql_query(query, conn, params={'code': 'USA'})
```

### Writing DataFrame to SQL (`to_sql`)
```python
df.to_sql(
    name='new_table',
    con=conn,
    if_exists='replace',  # 'fail' (default), 'replace', or 'append'
    index=False,
    chunksize=1000
)
```

### SQL Performance Tips
- Use **`LIMIT`**, select **only needed columns**, add **indexes** on filter/join keys, and use **`chunksize`** for very large tables.

---

## JSON vs SQL Comparison

| Aspect | JSON | SQL |
|---|---|---|
| **Structure** | Flexible, nested, schema-less | Rigid, tabular, relational |
| **Best For** | APIs, configs, logs, NoSQL | Large datasets, complex joins & BI |
| **Relationships** | Embedded objects/arrays | Foreign keys & `JOIN` |
| **Performance** | Best for small–medium in-memory files | Excellent for large disk-backed queries |
| **Setup** | None (load file/URL directly) | Requires database server / connection |
