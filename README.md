# Dolcy Sareen | Data Analyst & Data Engineer Portfolio

## About

Hi, I'm Dolcy! I'm a Computer Information Systems graduate from **Okanagan College** in Kelowna, BC (GPA 3.9, Dean's Honour List). I work with SQL, Power BI, Python and ETL pipelines, and I've processed and validated 5M+ records as a research assistant, supporting 4 peer-reviewed IEEE publications.

I enjoy taking messy, real-world data and turning it into answers: clean SQL, clear dashboards, and pipelines that run on their own. I'm adding projects here and looking for **Data Analyst and Data Engineer** roles in ** Canada **.

📄 My CV: [Dolcy-Sareen-CV.pdf](./Dolcy-Sareen-CV.pdf)

This repository showcases my skills, shares my projects and tracks my progress in data analytics and data engineering.

**Status key:** ✅ Complete · 🟡 In progress · ⚪ Planned

## Table of Contents

- [About](#about)
- [Skills](#skills)
- [Portfolio Projects](#portfolio-projects)
  - SQL
    - [NYC Taxi Trips: SQL Analysis](#nyc-taxi-trips-sql-analysis)
    - [Messy Open Data: Cleaning & Quality Checks](#messy-open-data-cleaning--quality-checks)
  - Excel
    - [Retail Sales Report with Power Query](#retail-sales-report-with-power-query)
  - Tableau
    - [Cost of Living in Canada](#cost-of-living-in-canada)
  - Python
    - [Data Analyst Job Market in Canada](#data-analyst-job-market-in-canada)
    - [Retail Sales Forecast with Backtesting](#retail-sales-forecast-with-backtesting)
  - Data Engineering
    - [Okanagan Wildfire & Air-Quality Pipeline](#okanagan-wildfire--air-quality-pipeline)
    - [Cloud Data Warehouse on BigQuery](#cloud-data-warehouse-on-bigquery)
  - [Earlier Work](#earlier-work)
- [Experience Highlights](#experience-highlights)
- [Publications](#publications)
- [Education](#education)
- [Certificates](#certificates)
- [Contact](#contact)

## Skills

| Area | Tools |
|---|---|
| Analytics & BI | Power BI (DAX, Power Query, data modelling, Power BI Service), Advanced Excel (PivotTables, VBA), dashboards, report validation, Power Automate; learning Tableau |
| SQL & databases | PostgreSQL, SQL Server, Oracle, schema design, data warehousing |
| Programming | Python (pandas, NumPy, Matplotlib, scikit-learn, PyTorch), Java, JavaScript, C |
| Data engineering & cloud | ETL pipelines, Docker, CI/CD, Git, Azure, AWS, Databricks, REST/SOAP APIs; learning dbt, Airflow, BigQuery |
| Machine learning | Regression, Random Forest, forecasting, OCR pipelines |

_Tools marked "learning" are covered by the planned projects below._

## Portfolio Projects

### NYC Taxi Trips: SQL Analysis

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Find out when and where taxi demand peaks, which zones earn the most, and what affects tipping.

**Description:** Load several months of the public NYC TLC trip record data into PostgreSQL and answer business questions with SQL, including a before-and-after look at query speed with indexes.

**Skills:** joins, CTEs, window functions, aggregation, views, indexing and query performance.

**Technology:** PostgreSQL, SQL.

**Results:** _To be added when complete._

---

### Messy Open Data: Cleaning & Quality Checks

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Turn a messy public dataset into a trustworthy one, and prove it with numbers.

**Description:** Clean a real open-data file (for example business licences from the City of Vancouver or Kelowna open-data portal), document each cleaning rule, and add automated data-quality checks.

**Skills:** data cleaning, validation rules, automated checks, documentation.

**Technology:** SQL, Python (pandas).

**Results:** _Before and after row counts and error rates, to be added when complete._

---

### Retail Sales Report with Power Query

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Show how retail sales in Canada are trending and what a business should watch.

**Description:** Use Statistics Canada monthly retail trade data. Clean it with Power Query, summarise with PivotTables, add a small scenario model, and finish with a one-page written summary.

**Skills:** Power Query, PivotTables, formulas, scenario modelling, business writing.

**Technology:** Excel, Statistics Canada open data.

**Results:** _To be added when complete._

---

### Cost of Living in Canada

**Status:** ⚪ Planned · **Dashboard:** _Tableau Public link coming soon_

**Goal:** Compare how prices, wages and rent have moved across provinces.

**Description:** Combine CPI, wage and rent data from Statistics Canada into an interactive story dashboard published on Tableau Public.

**Skills:** data preparation, dashboard design, storytelling with data.

**Technology:** Tableau Public, Statistics Canada open data.

**Results:** _To be added when complete._

---

### Data Analyst Job Market in Canada

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Find which skills, tools and cities appear most in Canadian data analyst postings.

**Description:** Collect postings from an official API or open dataset (respecting each source's terms of use) and analyse skill demand by city and seniority.

**Skills:** API data collection, text analysis, data cleaning, visualisation.

**Technology:** Python, pandas, matplotlib/seaborn.

**Results:** _To be added when complete._

---

### Retail Sales Forecast with Backtesting

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Forecast retail sales and show how much to trust the forecast.

**Description:** Build and compare forecasting models with proper backtesting and prediction intervals, then present the result as a short business memo.

**Skills:** time-series forecasting, model evaluation, communicating uncertainty.

**Technology:** Python, statsmodels or Prophet.

**Results:** _To be added when complete._

---

### Okanagan Wildfire & Air-Quality Pipeline

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Build an automated daily pipeline showing how wildfires relate to air quality in the Okanagan.

**Description:** Ingest BC Wildfire open data and the Open-Meteo air-quality API into PostgreSQL, transform it into analysis-ready tables, test it, schedule it to run daily, and show the result in a small dashboard.

**Architecture:** _Diagram to be added: sources → ingestion → PostgreSQL → dbt models → dashboard, orchestrated by Airflow._

**Skills:** ETL/ELT, orchestration, data modelling, automated data tests, Docker.

**Technology:** Python, PostgreSQL, dbt, Airflow, Docker Compose.

**Results:** _To be added when complete._

---

### Cloud Data Warehouse on BigQuery

**Status:** ⚪ Planned · **Code:** _coming soon_

**Goal:** Show how warehouse design choices change query cost and speed.

**Description:** Load the taxi dataset into BigQuery, compare partitioned and clustered tables against plain ones, and document the trade-offs.

**Skills:** cloud warehousing, partitioning and clustering, cost awareness.

**Technology:** Google BigQuery (free tier), SQL.

**Results:** _Query cost and speed comparison, to be added when complete._

---

### Earlier Work

Completed projects, before this portfolio build:

- **[Financial Data Warehouse & ML Forecasting System](https://github.com/DolcySareen/Financial-Data-Warehouse-ML-Forecasting-System)** (Sep 2024 – Mar 2025): a warehouse of 5+ years of stock market data fed by automated Python and SQL ETL pipelines, with ML forecasts served through a web dashboard. Dockerised PostgreSQL and Flask app with CI/CD on Azure Pipelines. Published as two IEEE SysCon 2025 papers.
- **[Canadian Population Dashboard](https://github.com/DolcySareen/canada-population-dashboard)** (Mar 2026): Power BI report on Statistics Canada projections (2000–2042, 5 scenarios), with a 4-table data model, 10 DAX measures, custom tooltips and dynamic titles, published to Power BI Service.
- **[Used Car Price Prediction](https://github.com/DolcySareen/CarPriceRegression)** (Feb 2025): Random Forest on 85K+ used-car listings, with cleaning, feature engineering and price-driver analysis.

## Experience Highlights

- **Research Assistant, Okanagan College** (Sep 2024 – Apr 2026): built ETL pipelines that cleaned and validated 5M+ records into analysis-ready datasets, with documented, version-controlled workflows.
- **Machine Learning Intern, Université Paris-Est Créteil** (Sep – Dec 2025): built a 500+ diagram dataset and an OCR pipeline for a Braille accessibility tool.
- **Directed Studies, Interior Health** (May – Sep 2025): designed an 8-table PostgreSQL database for a hospital wayfinding app.

## Publications

- Cormier, K., Sareen, D., et al. (2025). ETL process automation and data warehouse implementation for algorithmic trading ML modeling. *IEEE SysCon 2025.*
- Parihar, A., Sareen, D., et al. (2025). Algorithmic trading using machine learning for forecasting and data warehouse automation. *IEEE SysCon 2025.*
- Cormier, K., Sareen, D., et al. (2026). Cross-platform 2D and 3D wayfinding mobile application for navigation in industrial buildings and parking lots. *CCECE 2026.*
- Sareen, D., Kour, M., Saber, M. (2026). Activity diagrams analysis for visually impaired students. *CCECE 2026.*

## Education

**Okanagan College**, Kelowna, BC
Bachelor of Computer Information Systems (Co-op), Sep 2022 – Jun 2026
Dean's Honour List (consecutive semesters, 2022–2026) · GPA 3.9
Coursework: Data Warehousing, Data Mining, AI & Machine Learning, SQL, Oracle, PostgreSQL, Power BI, Python, Algorithms

## Certificates

- AI For Everyone (DeepLearning.AI)
- Google Cybersecurity Professional Certificate (Google)

## Contact

- LinkedIn: [linkedin.com/in/dolcysareen](https://linkedin.com/in/dolcysareen)
- Email: dolcysareen20@gmail.com
- GitHub: [@DolcySareen](https://github.com/DolcySareen)
