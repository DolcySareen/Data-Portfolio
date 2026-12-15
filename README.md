# Dolcy Sareen - Data Analyst & Data Engineer Portfolio

## About

Hi, I'm Dolcy! I recently graduated from Okanagan College in Kelowna, BC with a Bachelor of Computer Information Systems (Co-op) and a 3.9 GPA. I'm looking for data analyst and data engineer roles in Canada, where I can keep doing what I enjoy most: taking messy data, making it reliable, and turning it into something people can use to decide.

For the last two years of my degree I worked as a research assistant, building the ETL pipelines that cleaned and validated more than 5 million records. That data supported four peer-reviewed IEEE papers. Along the way I learned that most of the real work in analytics happens before the first chart: checking the data, documenting every step, and making sure someone else can reproduce it.

My favourite projects have been the ones with a real person on the other end. In France, I spent a term at Université Paris-Est Créteil building an OCR pipeline for a Braille accessibility tool, and I reworked its output after feedback from visually impaired users. For a directed studies project at Okanagan College, I designed the PostgreSQL database behind a hospital wayfinding app for Interior Health. Throughout my degree I also worked retail at Walmart, where I got used to listening first and explaining things in plain language.

My CV in [pdf](./Dolcy-Sareen-CV.pdf).

This is a repository to showcase my skills, share my projects and track my progress in data analytics and data engineering.

## Table of Contents

- [About](#about)
- [Portfolio Projects](#portfolio-projects)
  - SQL
    - [Financial Data Warehouse & ML Forecasting System](#financial-data-warehouse--ml-forecasting-system)
    - [Customer Retention & Revenue Analysis: Olist E-commerce](#customer-retention--revenue-analysis-olist-e-commerce)
  - Power BI
    - [Canadian Population Dashboard](#canadian-population-dashboard)
    - [Rental Affordability Analysis: Kelowna, Vancouver & BC](#rental-affordability-analysis-kelowna-vancouver--bc)
  - Python
    - [Used Car Price Prediction](#used-car-price-prediction)
    - [A/B Test Analysis: Mobile Game Retention](#ab-test-analysis-mobile-game-retention)
  - Excel
    - [Retail Sales Trends Report: Statistics Canada](#retail-sales-trends-report-statistics-canada)
  - AWS
    - [Okanagan Wildfire & Air-Quality Data Pipeline on AWS](#okanagan-wildfire--air-quality-data-pipeline-on-aws)
- [Experience](#experience)
- [Publications](#publications)
- [Education](#education)
- [Certificates](#certificates)
- [Contact](#contact)

## Portfolio Projects

In this section I list the data projects I have built and the ones I am building next, with the technology used for each.

## SQL

### Financial Data Warehouse & ML Forecasting System

**Code:** [GitHub](https://github.com/DolcySareen/Financial-Data-Warehouse-ML-Forecasting-System)

**Goal:** To build a reliable data warehouse for stock market data and use it to forecast prices with machine learning.

**Description:** The warehouse holds more than five years of stock market data, loaded and refreshed by automated Python and SQL ETL pipelines. The same pipelines prepare the features for the forecasting models, and a Flask web dashboard serves the forecasts. The application runs in Docker and is deployed through an Azure Pipelines CI/CD pipeline. I built it between September 2024 and March 2025 with a research team.

**Skills:** data warehousing, ETL design, SQL, feature preparation, time-series forecasting, containerisation, CI/CD.

**Technology:** Python, SQL, PostgreSQL, Flask, Docker, Azure Pipelines, scikit-learn.

**Results:** A working warehouse and forecasting system, published as two IEEE SysCon 2025 papers.

### Customer Retention & Revenue Analysis: Olist E-commerce

**Status:** Planned

**Goal:** To find out which customers drive revenue, how many of them come back, and whether late deliveries lead to worse reviews.

**Description:** The project uses the public Olist Brazilian e-commerce dataset in PostgreSQL. It covers cohort retention, RFM customer segmentation, and the link between delivery delays and review scores, and it ends with a short recommendation memo and a Power BI summary.

**Skills:** joins, CTEs, window functions, cohort analysis, customer segmentation, business writing.

**Technology:** PostgreSQL, SQL, Power BI.

## Power BI

### Canadian Population Dashboard

**Code:** [GitHub](https://github.com/DolcySareen/canada-population-dashboard)

**Goal:** To show how Canada's population is projected to change through 2042 and what drives that change.

**Description:** The report uses Statistics Canada population projections from 2000 to 2042 across five scenarios. It has a four-table data model built in Power Query and ten DAX measures for population growth, net migration and migration's contribution to growth. Custom tooltips, dynamic chart titles and slicers let readers compare age groups, provinces and years.

**Skills:** data modelling, Power Query, DAX, dashboard design.

**Technology:** Power BI Desktop, Power BI Service, DAX, Statistics Canada open data.

**Results:** An interactive report published to Power BI Service for comparing demographic scenarios by age group, geography and year.

### Rental Affordability Analysis: Kelowna, Vancouver & BC

**Status:** Planned

**Goal:** To show where renting is becoming unaffordable in British Columbia and how quickly that is changing.

**Description:** The report compares rents with incomes and inflation across BC cities over time, using CMHC rental market data and Statistics Canada income and CPI data. It focuses on Kelowna and Vancouver and ends with a written summary of the main findings.

**Skills:** data modelling, DAX, trend analysis, data storytelling.

**Technology:** Power BI, DAX, SQL, CMHC and Statistics Canada open data.

## Python

### Used Car Price Prediction

**Code:** [GitHub](https://github.com/DolcySareen/CarPriceRegression)

**Goal:** To predict the price of a used car the model has not seen before.

**Description:** I cleaned and analysed more than 85,000 used-car listings, handled extreme outliers in price and mileage, and engineered features from make, model, state and city. I trained a Random Forest model and compared it on my own test split and on a Kaggle leaderboard. Removing outliers improved my own split but hurt the Kaggle score, so I kept them.

**Skills:** data cleaning, outlier handling, feature engineering, model evaluation.

**Technology:** Python, pandas, scikit-learn, Jupyter.

**Results:** A Random Forest model that explains about 91% of the variance in car prices on held-out data.

### A/B Test Analysis: Mobile Game Retention

**Status:** Planned

**Goal:** To decide whether a product change should ship, and to explain the decision in plain language.

**Description:** The analysis uses a public mobile-game A/B test dataset. It checks sample size and statistical power, runs significance tests, reports confidence intervals, and finishes with a ship or don't-ship recommendation.

**Skills:** experiment design, hypothesis testing, confidence intervals, communicating uncertainty.

**Technology:** Python, pandas, SciPy, statsmodels.

## Excel

### Retail Sales Trends Report: Statistics Canada

**Status:** Planned

**Goal:** To show how Canadian retail sales move through the year and across sectors, and what a retailer should plan for.

**Description:** The workbook uses Statistics Canada monthly retail trade data. Power Query cleans and reshapes the source tables, PivotTables and charts summarise seasonality and sector trends, a small scenario model tests sales assumptions, and a VBA macro refreshes the report. It ends with a one-page summary written for a non-technical reader.

**Skills:** Power Query, PivotTables, formulas, scenario modelling, VBA, business writing.

**Technology:** Excel, Power Query, VBA, Statistics Canada open data.

## AWS

### Okanagan Wildfire & Air-Quality Data Pipeline on AWS

**Status:** Planned

**Goal:** To track, automatically and every day, how wildfires relate to air quality in the Okanagan.

**Description:** A scheduled AWS pipeline collects BC Wildfire open data and air-quality readings from the Open-Meteo API, stores the raw files in Amazon S3, transforms them into analysis-ready tables, and makes them queryable with SQL. A small dashboard shows the results, and automated checks flag missing or unusual data.

**Skills:** cloud data pipelines, scheduling, data lake design, data quality checks, SQL on cloud storage.

**Technology:** AWS (S3, Lambda, EventBridge, Glue, Athena), Python, SQL.

## Experience

**Research Assistant, Okanagan College** (Sep 2024 – Apr 2026). Built ETL pipelines that cleaned, validated and processed more than 5 million records into analysis-ready datasets, and automated the validation workflows in documented, version-controlled pipelines.

**Machine Learning Intern, Université Paris-Est Créteil, France** (Sep – Dec 2025). Built and annotated a dataset of 500+ academic diagrams and developed an OCR pipeline for a Braille accessibility tool, using feedback from visually impaired users.

**Directed Studies, Okanagan College with Interior Health** (May – Sep 2025). Designed an 8-table PostgreSQL database and the SQL queries for a hospital wayfinding mobile app, working in a cross-functional team of 10+.

## Publications

- Cormier, K., Sareen, D., et al. (2025). ETL process automation and data warehouse implementation for algorithmic trading ML modeling. IEEE SysCon 2025.
- Parihar, A., Sareen, D., et al. (2025). Algorithmic trading using machine learning for forecasting and data warehouse automation. IEEE SysCon 2025.
- Cormier, K., Sareen, D., et al. (2026). Cross-platform 2D and 3D wayfinding mobile application for navigation in industrial buildings and parking lots. CCECE 2026.
- Sareen, D., Kour, M., Saber, M. (2026). Activity diagrams analysis for visually impaired students. CCECE 2026.

## Education

Okanagan College, Kelowna, BC:
Bachelor of Computer Information Systems (Co-op), GPA 3.9, Dean's Honour List,
Sep 2022 - Jun 2026

## Certificates

- Google Cybersecurity Professional Certificate (Google)
- AI For Everyone (DeepLearning.AI)

## Contact

- LinkedIn: [@dolcysareen](https://linkedin.com/in/dolcysareen)
- Email: dolcysareen20@gmail.com
- GitHub: [@DolcySareen](https://github.com/DolcySareen)
