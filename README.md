#  Movie Streaming Analytics

An end-to-end data analytics and engineering project that processes flat streaming catalog data, structures it into an embedded relational database engine, and surfaces programmatic insights through both static and interactive business intelligence dashboards.

## Project Overview
This project showcases how to bridge the gap between file-based data structures and relational SQL analytics natively inside a Python environment. It takes a standard streaming dataset, injects synthetic audience telemetry metrics, builds an in-memory SQLite database (`streaming_analytics.db`), and runs highly complex analytic queries. The final tier abstracts this data into an interactive, user-driven dashboard.

## Tech Stack
* **Language:** Python 3.x
* **Database Engine:** SQLite (via standard library `sqlite3`)
* **Data Pipelines:** Pandas, NumPy
* **Static Visualizations:** Seaborn, Matplotlib
* **Interactive Dashboard Panel:** Plotly Express, Plotly Graph Objects

---

## Core Features & SQL Architecture

### 1. Data Augmentation & Ingestion Layer
* Ingests the baseline `netflix_titles.csv` file into a high-performance Pandas DataFrame.
* Programmatically scales the metadata footprint using NumPy statistical random distributions (`np.random.uniform` and `np.random.randint`) to generate deterministic `imdb_rating` and `imdb_votes` variables for deep business intelligence querying.
* Converts and stages the final structured dataset straight into a relational SQLite table named `netflix_titles`.

### 2. Advanced Relational SQL Implementations
The workbook executes several advanced SQL techniques directly via the `pd.read_sql_query` abstraction engine:
* **String Manipulation & Parsing:** Leverages a combination of `SUBSTRING`, `TRIM`, `SUBSTR`, and `INSTR` to clean raw string inputs—such as parsing out the primary genre from a comma-separated list or extracting clean calendar years.
* **Conditional Aggregations:** Utilizes multi-tier `CASE WHEN` statements to divide titles into historical decades or map platform catalog distribution percentages (e.g., content added pre-2018 vs. post-2020).
* **Analytical Window Functions:** Employs Common Table Expressions (CTEs) paired with `DENSE_RANK() OVER (PARTITION BY ... ORDER BY ...)` to dynamically isolate the top 3 highest-rated titles across explicit genre arrays.
* **Weighted Multi-Factor Recommendation Matrix:** Computes a composite recommendation ranking natively inside an analytical query using the following mathematical weights:
  $$\text{Final Score} = (\text{Genre Affinity} \times 0.5) + (\text{Normalized Rating} \times 0.3) + (\text{Recency Modifier} \times 0.2)$$

### 3. Dual-Layer Visualization Systems
* **Executive Summary Panel:** Implements a three-column Seaborn visual matrix detailing overall content distributions, top-producing nations, and catalog longevity groupings.
* **Interactive Web UI Dashboard:** Uses Plotly Express wrapped around Colab interactive widgets (`#@param`). This enables users to slide through desired minimum IMDb thresholds, dynamically change geographic scopes, and auto-render dynamic pie, horizontal bar, and scatter charts instantly.

---

##  Repository Structure

├── netflix_titles.csv            # Raw platform catalog source file
├── Movie_Streaming_Analytics.ipynb# Main Jupyter notebook containing pipelines & queries
└── README.md                     # Technical portfolio documentation
