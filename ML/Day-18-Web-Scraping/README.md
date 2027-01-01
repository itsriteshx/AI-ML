# Day 18 — Fetching Data Using Web Scraping (`BeautifulSoup`)

- **Original PDF Notes:** [`Day_18_Web_Scraping.pdf`](./Day_18_Web_Scraping.pdf) (21 pages)
- **Notebook:** [`day18.ipynb`](./day18.ipynb)

---

## Overview

When a website does not provide an API, **web scraping** extracts structured data directly from HTML pages into a Pandas DataFrame.

Case study: **AmbitionBox** — scraping company listings (name, rating, review count, company type, headquarters, age, employee count).

```text
HTTP GET (with User-Agent) → HTML Response → BeautifulSoup(html, 'lxml') → Find Card Containers → Extract Fields (try/except) → Pagination Loop → DataFrame → CSV
```

---

## Required Libraries

```bash
pip install requests beautifulsoup4 lxml pandas numpy
```

| Library | Role |
|---|---|
| `requests` | Send HTTP GET requests to fetch webpage HTML |
| `beautifulsoup4` (`bs4`) | Parse HTML and navigate/extract tags |
| `lxml` | Fast HTML/XML parser passed to `BeautifulSoup` |
| `pandas` / `numpy` | Organize scraped lists into a DataFrame & handle missing values |

---

## Step-by-Step Implementation

### 1. Avoid `403 Forbidden` Errors with Headers
```python
import numpy as np
import pandas as pd
import requests
from bs4 import BeautifulSoup

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 6.3; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/80.0.3987.162 Safari/537.36'
}
url = 'https://www.ambitionbox.com/list-of-companies?page=1'
webpage = requests.get(url, headers=headers, timeout=15).text
```

### 2. Parse HTML
```python
soup = BeautifulSoup(webpage, 'lxml')
# soup.prettify()  # pretty-print HTML to inspect structure
```

| Parser | Speed | Lenient | External Dependency |
|---|---|---|---|
| `'html.parser'` | Medium | Medium | No (built-in) |
| `'lxml'` | Fast | High | Yes (`pip install lxml`) |
| `'html5lib'` | Slow | Very lenient | Yes (`pip install html5lib`) |

### 3. Core BeautifulSoup Methods
- `soup.find(tag, class_=...)` → returns the **first matching element**
- `soup.find_all(tag, class_=...)` → returns a **list of all matching elements**
- `.text.strip()` → extracts clean text inside a tag

### 4. Scrape by Card Container (Key Best Practice!)
Instead of searching the whole page separately (which risks misaligned columns when a field is missing), grab each company card container first and search **inside** it:

```python
companies = soup.find_all('div', class_='company-content-wrapper')

name, rating, reviews, ctype, hq, how_old, no_of_employee = [], [], [], [], [], [], []

for i in companies:
    name.append(i.find('h2').text.strip())
    rating.append(i.find('p', class_='rating').text.strip())
    reviews.append(i.find('a', class_='review-count').text.strip())
    info = i.find_all('p', class_='infoEntity')
    try: ctype.append(info[0].text.strip())
    except: ctype.append(np.nan)
    try: hq.append(info[1].text.strip())
    except: hq.append(np.nan)
    try: how_old.append(info[2].text.strip())
    except: how_old.append(np.nan)
    try: no_of_employee.append(info[3].text.strip())
    except: no_of_employee.append(np.nan)

df = pd.DataFrame({
    'name': name, 'rating': rating, 'reviews': reviews,
    'company_type': ctype, 'hq': hq, 'old': how_old,
    'employees': no_of_employee
})
```

### 5. Updated AmbitionBox Selectors (2026 Live HTML — Tested ✅)

AmbitionBox redesigned its frontend since the 2021 video (switched to Tailwind CSS), so the old `p.rating` / `a.review-count` / `div.company-content-wrapper` selectors now return `[]`.

| Field | Old Video Selector (2021) | Working Selector (2026) |
|---|---|---|
| **Company Card** | `div.company-content-wrapper` | `div[data-testid^="loc-company-card-"]` |
| **Company Name** | `h2` | `h2` |
| **Rating** | `p.rating` | `span.text-primary-text.font-pn-700` *(full: `text-primary-text font-pn-700 text-sm !text-[14px] !leading-[14px]`)* |
| **Reviews** | `a.review-count` | `span.pl-1.font-pn-400` *(full: `pl-1 text-[14px] font-pn-400 leading-5 text-[#4E597B] max-md:text-[12px]`)* |
| **Industry \| Location** | `p.infoEntity` | `span.overflow-hidden.text-left` *(full: `overflow-hidden text-left text-[14px] font-pn-400 leading-5 tracking-[0.25px] text-[#394468] max-md:text-[12px] max-md:leading-4`)* |

**Direct one-liners (matching the video style):**
```python
# Rating
soup.find_all('span', class_='text-primary-text font-pn-700 text-sm !text-[14px] !leading-[14px]')

# Reviews
soup.find_all('span', class_='pl-1 text-[14px] font-pn-400 leading-5 text-[#4E597B] max-md:text-[12px]')

# Industry | Location
soup.find_all('span', class_='overflow-hidden text-left text-[14px] font-pn-400 leading-5 tracking-[0.25px] text-[#394468] max-md:text-[12px] max-md:leading-4')
```

**Working 2026 card-container scraper (returns 20/20 companies per page):**
```python
import re
import pandas as pd

cards = soup.find_all('div', attrs={'data-testid': re.compile(r'^loc-company-card-')})
rows = []
for c in cards:
    name = c.find('h2').get_text(strip=True) if c.find('h2') else None
    rating_el = c.select_one('span.text-primary-text.font-pn-700')
    rating = rating_el.get_text(strip=True) if rating_el else None
    rev_el = c.select_one('span.pl-1.font-pn-400')
    reviews = re.sub(r'[^0-9.kKmMlL]', '', rev_el.get_text()) if rev_el else None
    info_el = c.select_one('span.overflow-hidden.text-left')
    info = info_el.get_text(strip=True) if info_el else None
    rows.append({'name': name, 'rating': rating, 'reviews': reviews, 'info': info})

df = pd.DataFrame(rows)
```

### 6. Pagination Loop
Loop over `?page={j}` and combine per-page DataFrames using `pd.concat(frames, ignore_index=True)` *(replaces deprecated `df.append()`)*.

---

## Best Practices & Ethics

1. **Check `robots.txt` & Terms of Service** before scraping any site.
2. **Rate limit requests** (e.g., `time.sleep(1–2)`) to avoid overloading servers.
3. **Wrap optional fields in `try/except`** and fall back to `np.nan`.
4. **Validate scraped data** — check missing values, dtypes, and duplicates before saving to CSV.
5. Note: Live website CSS classes change over time (and many sites use anti-bot protection); inspect current HTML in DevTools first.
