# CodeAlpha Data Analytics Internship — Tasks

**Intern:** Muhammad Humza Majeed  
**University:** Beaconhouse National University (BNU), Lahore  
**Domain:** Data Analytics  
**Internship Provider:** [CodeAlpha](https://www.codealpha.tech)

---

## Completed Tasks

### ✅ Task 1 — Web Scraping
**Notebook:** `Task1_Web_Scraping.ipynb`

Scraped book data from [books.toscrape.com](https://books.toscrape.com) — a publicly available website designed for web scraping practice.

**What was done:**
- Used `requests` + `BeautifulSoup` (lxml parser) to scrape 50 pages (~1,000 books)
- Extracted: title, price (£), star rating, availability
- Enriched with genre and review count from individual book detail pages
- Exported clean dataset to `books_scraped.csv`

**Tools:** Python · Requests · BeautifulSoup4 · lxml · Pandas · Matplotlib · Seaborn

---

### ✅ Task 2 — Exploratory Data Analysis (EDA)
**Notebook:** `Task2_EDA.ipynb`  
**Dataset:** `books_scraped.csv` (output of Task 1)

**Analysis performed:**
- Data types, missing values, and duplicate detection
- Descriptive statistics (mean, median, std, IQR)
- Price distribution (histogram, box plot, violin plot)
- Star rating distribution (bar chart, pie chart)
- Genre breakdown (books per genre, average rating per genre)
- Price vs rating correlation (scatter + regression, Pearson r)
- Availability analysis (pie chart, price/rating by stock status)
- Outlier detection using IQR method
- Correlation heatmap for all numeric features

**Key Insights:**
1. Prices range from £10–£60 with a mean of ~£35
2. 4-star and 5-star books dominate (~62% of all books)
3. No significant correlation between price and rating (r ≈ 0.006)
4. ~83% of books are in stock
5. Genre distribution is fairly uniform across 15 categories

**Tools:** Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy

---

## Repository Structure

```
codealpha_tasks/
├── Task1_Web_Scraping.ipynb     # Web scraping notebook
├── Task2_EDA.ipynb              # EDA notebook
├── books_scraped.csv            # Dataset (Task 1 output → Task 2 input)
├── eda_master_dashboard.png     # EDA visualization dashboard
└── README.md                    # This file
```

## Setup

```bash
pip install requests beautifulsoup4 lxml pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook
```

---

*Submitted for CodeAlpha May 2026 Batch — Data Analytics Internship*
