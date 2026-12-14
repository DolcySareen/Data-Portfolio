# Dolcy Sareen | Data Analyst & Data Engineer Portfolio

## About

Hi, I'm Dolcy! I'm a Computer Information Systems graduate from **Okanagan College** in Kelowna, BC (GPA 3.9, Dean's Honour List). I work with SQL, Power BI, Python and ETL pipelines, and I've processed and validated 5M+ records as a research assistant, supporting 4 peer-reviewed IEEE publications.

I enjoy taking messy, real-world data and turning it into answers: clean SQL, clear dashboards, and pipelines that run on their own. I'm adding projects here and looking for **Data Analyst and Data Engineer** roles in **Canada**.

📄 My CV: [Dolcy-Sareen-CV.pdf](./Dolcy-Sareen-CV.pdf)

This repository showcases my skills, shares my projects and tracks my progress in data analytics and data engineering.

## Table of Contents

- [About](#about)
- [Skills](#skills)
- [Featured Projects](#featured-projects)
- [Project Roadmap](#project-roadmap)
  - [Data Analytics Projects](#data-analytics-projects)
  - [Data Engineering Projects](#data-engineering-projects)
- [Experience Highlights](#experience-highlights)
- [Publications](#publications)
- [Education](#education)
- [Certificates](#certificates)
- [Contact](#contact)

## Skills

| Area | Tools |
|---|---|
| Analytics & BI | Power BI (DAX, Power Query, data modelling, Power BI Service), Advanced Excel (PivotTables, VBA), Tableau |
| SQL & databases | PostgreSQL, SQL Server, Oracle, schema design, data warehousing |
| Programming | Python (pandas, NumPy, Matplotlib, scikit-learn, PyTorch), Java, JavaScript, C |
| Data engineering & cloud | ETL pipelines, Docker, CI/CD, Git, Azure, AWS, Databricks, REST/SOAP APIs |
| Machine learning | Regression, Random Forest, forecasting, OCR pipelines |

## Featured Projects

Completed work.

### Financial Data Warehouse & ML Forecasting System

**Period:** Sep 2024 – Mar 2025 · **Code:** [GitHub](https://github.com/DolcySareen/Financial-Data-Warehouse-ML-Forecasting-System)

A data warehouse of 5+ years of stock market data, fed by automated Python and SQL ETL pipelines, with machine-learning forecasts served through a web dashboard. Packaged as a Dockerised PostgreSQL and Flask application with CI/CD on Azure Pipelines. The work was published as two IEEE SysCon 2025 papers.

**Tools:** Python, SQL, PostgreSQL, Flask, Docker, Azure Pipelines, scikit-learn

---

### Canadian Population Dashboard

**Period:** Mar 2026 · **Code:** [GitHub](https://github.com/DolcySareen/canada-population-dashboard)

An interactive Power BI report on Statistics Canada population projections (2000–2042) across 5 scenarios, comparing age group, geography and year. It uses a 4-table data model built in Power Query, 10 DAX measures (growth, net migration, migration contribution), custom tooltips, dynamic chart titles and slicers, and is published to Power BI Service.

**Tools:** Power BI, DAX, Power Query, Statistics Canada open data

---

### Used Car Price Prediction & Feature Analysis

**Period:** Feb 2025 · **Code:** [GitHub](https://github.com/DolcySareen/CarPriceRegression)

Cleaned and analysed 85K+ used-car listings, engineered features, and trained a Random Forest model to predict price, then visualised the main price drivers.

**Tools:** Python, pandas, scikit-learn, Jupyter

## Project Roadmap

Projects I'm building next. Each one starts from a business question and ends with a recommendation. Status key: ✅ Complete · 🟡 In progress · ⚪ Planned. Links appear as each project is published.

### Data Analytics Projects

| Project | Analysis type | Main tools | Status |
|---|---|---|---|
| [Customer Retention & Revenue Analysis: Olist E-commerce](#customer-retention--revenue-analysis-olist-e-commerce) | Cohorts, segmentation | SQL, Power BI | ⚪ Planned |
| [Rental Affordability Analysis: Kelowna, Vancouver & BC](#rental-affordability-analysis-kelowna-vancouver--bc) | Trend and comparison | Power BI, SQL | ⚪ Planned |
| [A/B Test Analysis: Mobile Game Retention](#ab-test-analysis-mobile-game-retention) | Experimentation | Python, statistics | ⚪ Planned |
| [Data Quality Audit: City Open Data](#data-quality-audit-city-open-data) | Validation and cleaning | SQL, Python | ⚪ Planned |
| [Service Performance Analysis: City 311 Requests](#service-performance-analysis-city-311-requests) | KPIs, dashboards | Power BI, SQL | ⚪ Planned |
| [Short-Term Rental Market Analysis: Vancouver Airbnb](#short-term-rental-market-analysis-vancouver-airbnb) | Segmentation, pricing | SQL, Python | ⚪ Planned |
| [Demand & Operations Analysis: Toronto Bike Share](#demand--operations-analysis-toronto-bike-share) | Time series, operations | Python, SQL | ⚪ Planned |
| [Labour Market Analysis: Data Skills in Canada](#labour-market-analysis-data-skills-in-canada) | Text analysis | Python | ⚪ Planned |

---

#### Customer Retention & Revenue Analysis: Olist E-commerce

**Business question:** Which customers drive revenue, how many come back, and does late delivery hurt reviews?
**Data:** Olist Brazilian E-Commerce public dataset (Kaggle)
**Approach:** Cohort retention, RFM customer segmentation, delivery delay versus review score
**Deliverables:** SQL scripts, one-page recommendation memo, Power BI summary
**Tools:** PostgreSQL, SQL (CTEs, window functions), Power BI
**Results:** _To be added when complete._

---

#### Rental Affordability Analysis: Kelowna, Vancouver & BC

**Business question:** Where is renting becoming unaffordable, and how fast is it changing?
**Data:** CMHC rental market data; Statistics Canada income and CPI
**Approach:** Rent-to-income comparison across BC cities, change over time
**Deliverables:** Interactive Power BI report with a written summary
**Tools:** Power BI, DAX, SQL
**Results:** _To be added when complete._

---

#### A/B Test Analysis: Mobile Game Retention

**Business question:** Did the product change improve player retention, and is the difference real?
**Data:** Public A/B test dataset (Cookie Cats, Kaggle)
**Approach:** Hypothesis and sample-size check, significance tests, confidence intervals
**Deliverables:** Notebook and a ship / don't-ship recommendation memo
**Tools:** Python (pandas, SciPy, statsmodels)
**Results:** _To be added when complete._

---

#### Data Quality Audit: City Open Data

**Business question:** Can this dataset be trusted, and what had to be fixed?
**Data:** Business licences from the City of Vancouver or Kelowna open-data portal
**Approach:** Profile duplicates, missing values and inconsistent formats; document each cleaning rule; add automated checks
**Deliverables:** Cleaned dataset and a data-quality report with before and after row counts and error rates
**Tools:** SQL, Python (pandas)
**Results:** _To be added when complete._

---

#### Service Performance Analysis: City 311 Requests

**Business question:** Where is city service slowest, and what predicts long response times?
**Data:** Open-data 311 service requests from a Canadian city
**Approach:** Response-time KPIs by category and area, with a data-quality review
**Deliverables:** Power BI performance dashboard
**Tools:** Power BI, SQL
**Results:** _To be added when complete._

---

#### Short-Term Rental Market Analysis: Vancouver Airbnb

**Business question:** What drives listing price and occupancy, and how do host types differ?
**Data:** Inside Airbnb public Vancouver listings, calendar and review files
**Approach:** Cleaning, neighbourhood and host segmentation, price drivers
**Deliverables:** Dashboard and a short findings write-up
**Tools:** SQL, Python, Power BI
**Results:** _To be added when complete._

---

#### Demand & Operations Analysis: Toronto Bike Share

**Business question:** When and where is demand highest, and how should bikes be rebalanced?
**Data:** Bike Share Toronto public ridership data
**Approach:** Seasonality, peak hours, station-level imbalance
**Deliverables:** Operations recommendation and dashboard
**Tools:** Python, SQL, Power BI
**Results:** _To be added when complete._

---

#### Labour Market Analysis: Data Skills in Canada

**Business question:** Which skills, tools and cities appear most in Canadian data analyst and data engineer postings?
**Data:** An official job-postings API or open dataset (used within each source's terms of use)
**Approach:** Skill extraction and demand by city and seniority
**Deliverables:** Short report and charts
**Tools:** Python, pandas, matplotlib/seaborn
**Results:** _To be added when complete._

### Data Engineering Projects

| Project | Focus | Main tools | Status |
|---|---|---|---|
| [Okanagan Wildfire & Air-Quality Data Pipeline](#okanagan-wildfire--air-quality-data-pipeline) | Orchestration, testing | Airflow, dbt, PostgreSQL, Docker | ⚪ Planned |
| [Statistics Canada Lakehouse on Microsoft Fabric](#statistics-canada-lakehouse-on-microsoft-fabric) | Cloud lakehouse | Microsoft Fabric, Power BI | ⚪ Planned |

---

#### Okanagan Wildfire & Air-Quality Data Pipeline

**Business question:** How do wildfires relate to air quality in the Okanagan, and can this be tracked automatically each day?
**Data:** BC Wildfire open data; Open-Meteo air-quality API
**Approach:** Ingest into PostgreSQL, transform into analysis-ready tables, add automated data tests, schedule a daily run
**Architecture:** _Diagram to be added: sources → ingestion → PostgreSQL → dbt models → dashboard, orchestrated by Airflow._
**Deliverables:** Working pipeline, test suite, small dashboard, architecture diagram
**Tools:** Python, PostgreSQL, dbt, Airflow, Docker Compose
**Results:** _To be added when complete._

---

#### Statistics Canada Lakehouse on Microsoft Fabric

**Business question:** How can raw public data be turned into a governed, refreshable Power BI report?
**Data:** Statistics Canada open data
**Approach:** Scheduled load into bronze, silver and gold (medallion) layers, with a Power BI semantic model on the gold layer
**Deliverables:** Lakehouse, scheduled pipeline, Power BI report, design notes
**Tools:** Microsoft Fabric (Lakehouse, Data Factory, notebooks), Power BI, DAX, SQL
**Results:** _To be added when complete._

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

Okanagan College, Kelowna, BC: Bachelor of Computer Information Systems (Co-op), Sep 2022 – Jun 2026

## Certificates

- AI For Everyone (DeepLearning.AI)
- Google Cybersecurity Professional Certificate (Google)

## Contact

- LinkedIn: [linkedin.com/in/dolcysareen](https://linkedin.com/in/dolcysareen)
- Email: dolcysareen20@gmail.com
- GitHub: [@DolcySareen](https://github.com/DolcySareen)