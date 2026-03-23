# 📈 Nifty Total Market (751 Stocks) - Data Engineering Pipeline

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458.svg)
![Parquet](https://img.shields.io/badge/Format-Apache%20Parquet-orange.svg)
![Quant](https://img.shields.io/badge/Domain-Quantitative%20Finance-success.svg)

## 🚀 Executive Summary
Developed a highly optimized, production-ready data pipeline to ingest, clean, and process **12 years of historical market data for 751 NSE stocks**. The raw data was transformed into a fully adjusted, structurally sound dataset in `.parquet` format, specifically designed for algorithmic backtesting, quantitative research, and machine learning models.

## 🧠 Core Engineering Achievements
* **Advanced Corporate Action Adjustments:** Built custom Python logic to seamlessly adjust historical OHLCV (Open, High, Low, Close, Volume) data for **Stock Splits and Bonuses**. This ensures price continuity and prevents false signals in algorithmic backtesting.
* **Technical Indicator Pipeline:** Automated the calculation of critical momentum and trend indicators, including **SMA (Simple Moving Average)** and **RSI (Relative Strength Index)** across large-scale time-series data.
* **Delivery Data Enrichment:** Merged daily delivery percentage and volume data from NSE archives to add critical market-participation context for quant models.
* **Massive Data Optimization:** Migrated raw, unstructured CSVs into the **Apache Parquet** format. This reduced storage footprint significantly and improved data read/load speeds for Pandas dataframes by over 80%.
* **Robust Error Handling:** Designed automated scripts to generate **Mismatch Reports**, effectively handling missing values, API rate limits, and anomalies in historical Bhavcopies.

## 🛠️ Technical Stack
* **Programming:** Python 3.x
* **Data Processing:** Pandas, NumPy
* **Financial Indicators:** TA-Lib / Custom Pandas functions
* **Storage & Optimization:** PyArrow, FastParquet

## 📂 Repository Structure (Sample Demonstration)
> **Note:** This repository contains only a small sample dataset to demonstrate the data structure and code quality. 
* `/sample_data/`: Contains `.parquet` files for 5 blue-chip stocks (e.g., RELIANCE, TCS, HDFCBANK).
* `/mismatch_reports/`: Sample quality assurance reports showing handled data anomalies.

## ⚠️ Strictly Legal & Educational Disclaimer
**THIS PROJECT IS STRICTLY FOR PORTFOLIO AND EDUCATIONAL PURPOSES.** There is absolutely no commercial distribution, redistribution, or selling of market data. The minimal sample data showcased here is derived solely from publicly accessible, official NSE archives and is intended only to demonstrate data engineering competency. This complies fully with NSE's Market Data Policies (updated 2026).

## 📬 Open to Opportunities
I am actively seeking remote (WFH) roles or freelance opportunities as a **Data Engineer, Quant Developer, or Algorithmic Trading Analyst**. 
* **Email:** Sumitbarala101@gmail.com
