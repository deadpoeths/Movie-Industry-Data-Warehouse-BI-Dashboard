# 🎬 Movie Industry Data Warehouse & BI Dashboard

End-to-end data warehousing and business intelligence project built on a **1.12M+ record** 
movies dataset (TMDB + IMDb), covering the full pipeline from raw data ingestion and ETL 
processing to star schema modeling and interactive Power BI dashboards.

---

## 📊 Project Highlights

| Metric | Value |
|--------|-------|
| Total Movies Analyzed | 1.12M+ |
| Total Revenue Tracked | $812 Billion |
| Avg IMDb Rating | 2.05 |
| Avg Runtime | 44.63 mins |
| Genres Covered | 20+ |
| Languages Covered | 100+ |
| Top Director Revenue | $10B+ (Spielberg) |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.9+ | Core programming language |
| Pandas & NumPy | Data manipulation and preprocessing |
| DuckDB | High-performance in-process SQL analytics |
| Jupyter Notebook | Development and documentation |
| Power BI | Interactive dashboard and visualization |

---

```

> `movies_fact.csv` and raw dataset not included due to file size limits.
> Download the raw dataset from Kaggle (link below).

---

## 🗃️ Dataset

- **Source:** [The Ultimate 1Million Movies Dataset — Kaggle](https://www.kaggle.com/)
- **Size:** 1.12M+ records
- **Format:** CSV
- **Coverage:** 1874 — 2025

| Feature | Description |
|---------|-------------|
| movie_id | Unique movie identifier |
| title | Movie title |
| genres | Pipe-separated genre list |
| language | Original language code |
| budget | Production budget (USD) |
| revenue | Box office revenue (USD) |
| popularity | TMDB popularity score |
| vote_average | IMDb average rating |
| runtime | Movie duration (minutes) |
| release_date | Original release date |
| production_companies | Associated production houses |
| director_name | Movie director |

---

## ⚙️ ETL Pipeline

The pipeline follows a standard **Extract → Transform → Load** workflow:

### 1. Extract
- Loaded 1.12M+ raw records into Python using Pandas and DuckDB
- Inspected schema, data types, and null distributions

### 2. Transform
- Handled missing values and null records across all columns
- Standardized column names and parsed date fields into year/month components
- Normalized genre and director data into separate dimension tables
- Filtered invalid year ranges and revenue/budget outliers
- Applied consistent data types across numerical and categorical fields

### 3. Load
- Structured data into a **Star Schema** (detailed below)
- Exported all tables as CSV files for Power BI consumption
- Established relationships between fact and dimension tables in Power BI

---

### Table Descriptions

| Table | Type | Description |
|-------|------|-------------|
| `movies_fact` | Fact | Core table — movie-level measures (budget, revenue, popularity, ratings) |
| `dim_genre` | Dimension | Genre lookup table (genre_id, genre name) |
| `dim_director` | Dimension | Director lookup table (director_id, director name) |
| `dim_language` | Dimension | Language lookup table (language_id, language code) |
| `movie_genre` | Bridge | Many-to-many junction between movies and genres |
| `top_genres_sample` | Aggregate | Pre-aggregated genre stats for dashboard visuals |
| `top_revenue_sample` | Aggregate | Pre-aggregated top movies by revenue/popularity |
| `year_trend_sample` | Aggregate | Yearly movie count trend for line chart visual |

---

## 📈 Power BI Dashboard

### Main Dashboard
| Visual | Description |
|--------|-------------|
| KPI Cards | Total Movies (1.12M), Revenue ($812B), Avg Rating, Avg Runtime |
| Line Chart | Yearly movie production trend from 1874 to 2025 |
| Pie Chart | Language distribution — English leads at 49.33% |
| Scatter Chart | Revenue vs. Budget correlation |
| Bar Chart | Top 12 directors by total revenue |
| Bar Chart | Top genres by movies produced |

### Genre Detail Page (Drill-Through)
| Visual | Description |
|--------|-------------|
| KPI Cards | Genre movie count, avg revenue, popularity score, year range |
| Donut Chart | Top 5 movies in selected genre by popularity/revenue |

> 📎 Full dashboard screenshots available in `report.pdf` and `dashboard/screenshots/`  
> 📦 Power BI `.pbix` file coming soon (too large for direct GitHub upload)

---

## 🔍 Key Insights

- **Drama** is the most produced genre with **206,800+ movies**, followed by Documentary (163K) and Comedy (67.9K)
- **English** accounts for nearly **49.33%** of all global movie production across 100+ languages
- **Steven Spielberg** leads all directors in total revenue, followed by James Cameron and Peter Jackson
- Movie production grew **exponentially post-2000**, peaking at **60K+ releases per year**
- Higher budgets show a **positive but non-linear** correlation with revenue — high budget does not guarantee high returns

---