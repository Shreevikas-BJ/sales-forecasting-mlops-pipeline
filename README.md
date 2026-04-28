# Sales Forecasting MLOps Pipeline

A production-style end-to-end sales forecasting pipeline built with **PySpark, Snowflake, XGBoost, backtesting, monitoring, and Streamlit**.

This project demonstrates how modern data engineering and machine learning workflows can be combined to build a scalable forecasting system for business decision-making.

---

## Live Demo

[View Streamlit App](https://sales-forecasting-mlops.streamlit.app/)

---

## Overview

Accurate sales forecasting is essential for inventory planning, revenue forecasting, demand management, and operational decision-making.

This project builds a complete forecasting pipeline that ingests raw sales data, performs time-series feature engineering, trains both baseline and machine learning models, evaluates model performance using backtesting, stores results in Snowflake, and visualizes forecasts through an interactive Streamlit dashboard.

The goal is to demonstrate a real-world ML pipeline that goes beyond model training and includes the full lifecycle of a forecasting system.

---

## Problem Statement

Businesses often need reliable sales forecasts to answer questions such as:

- What will sales look like over the next few days or weeks?
- Which model performs better against historical sales patterns?
- How accurate are the forecasts over time?
- Can forecast outputs be stored and monitored for business reporting?
- How can forecasting results be made accessible to non-technical stakeholders?

This project solves these problems by creating a structured pipeline for batch forecasting, model evaluation, and dashboard-based decision support.

---

## Key Features

- End-to-end sales forecasting pipeline
- Raw data ingestion and cleaning
- Time-series feature engineering using PySpark
- Lag features and rolling window statistics
- Snowflake-backed feature, forecast, and monitoring tables
- Baseline forecasting model for benchmark comparison
- XGBoost model for machine learning-based forecasting
- Rolling backtesting for realistic model evaluation
- MAE and MAPE-based performance tracking
- Batch forecast generation
- Monitoring metrics written back to Snowflake
- Interactive Streamlit dashboard for business users
- Versioned model artifacts

---

## Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python |
| Data Engineering | PySpark |
| Data Warehouse | Snowflake |
| Machine Learning | XGBoost, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Visualization | Streamlit |
| MLOps | Model artifacts, batch pipeline, monitoring metrics |
| Configuration | `.env`, Streamlit secrets |
| Deployment | Streamlit Community Cloud |

---

## System Architecture

      Raw CSV Sales Data
              ↓
      PySpark ETL Pipeline
              ↓
      Data Cleaning and Transformation
              ↓
      Time-Series Feature Engineering
              ↓
      Snowflake Feature Tables
              ↓
      Baseline Model + XGBoost Model
              ↓
      Rolling Backtesting
              ↓
      Forecast Generation
              ↓
      Metrics and Monitoring Tables
              ↓
      Streamlit Dashboard

## Pipeline Workflow
1. Data Ingestion

The pipeline starts by loading raw sales data from CSV files.

2. Data Cleaning

The raw data is cleaned and prepared for forecasting. This includes handling missing values, formatting date columns, and preparing the target sales variable.

3. Feature Engineering

PySpark is used to create time-series forecasting features such as:

Lag features
Rolling averages
Rolling statistics
Date-based features
Historical sales patterns
4. Snowflake Storage

Processed features, forecasts, and monitoring metrics are stored in Snowflake tables.

Main logical tables include:

FEATURES
FORECASTS
METRICS_MONITORING
5. Model Training

The project compares two forecasting approaches:

Model	Purpose
Baseline Model	Simple benchmark using recent historical sales behavior
XGBoost Model	Machine learning model trained on engineered time-series features
6. Backtesting

Rolling backtests are used to evaluate how the models would have performed on historical periods.

Evaluation metrics include:

MAE: Mean Absolute Error
MAPE: Mean Absolute Percentage Error
7. Forecast Generation

After model evaluation, the pipeline generates future sales forecasts for a defined forecast horizon.

8. Dashboard Visualization

A Streamlit dashboard reads forecast and monitoring outputs from Snowflake and displays them in an interactive format.

## Dashboard Features

The Streamlit dashboard includes:

Actual sales vs forecasted sales
Baseline model vs XGBoost comparison
Future forecast horizon
Backtesting performance summaries
Forecast monitoring metrics
Business-friendly visualizations

## Model Evaluation

The project evaluates models using common forecasting metrics.

Mean Absolute Error

MAE measures the average absolute difference between actual and predicted sales.

MAE = average(|actual - predicted|)
Mean Absolute Percentage Error

MAPE measures forecast error as a percentage of actual values.

MAPE = average(|actual - predicted| / actual) × 100

These metrics help compare the baseline model and XGBoost model in a business-readable way.

## Project Structure

      sales-forecasting-mlops-pipeline/
      │
      ├── dashboards/
      │   └── Streamlit dashboard application
      │
      ├── data/
      │   └── Raw or sample sales data
      │
      ├── models/
      │   └── Saved model artifacts
      │
      ├── sql/
      │   └── Snowflake table setup and SQL scripts
      │
      ├── src/
      │   └── Core pipeline modules
      │
      ├── requirements.txt
      ├── run_pipeline.py
      └── README.md

## Getting Started

1. Clone the Repository
git clone https://github.com/Shreevikas-BJ/sales-forecasting-mlops-pipeline.git
cd sales-forecasting-mlops-pipeline
2. Create a Virtual Environment
python -m venv venv

Activate the environment:

Windows

venv\Scripts\activate

macOS / Linux

source venv/bin/activate
3. Install Dependencies
pip install -r requirements.txt

## Snowflake Configuration

Create a .env file in the project root and add your Snowflake credentials.

SNOWFLAKE_ACCOUNT=your_account
SNOWFLAKE_USER=your_username
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_ROLE=your_role
SNOWFLAKE_WAREHOUSE=your_warehouse
SNOWFLAKE_DATABASE=your_database
SNOWFLAKE_SCHEMA=your_schema

Do not commit your .env file to GitHub.

## Run the Pipeline Locally

python run_pipeline.py

This command will:

Ingest raw sales data
Clean and transform the data
Generate time-series features using PySpark
Write feature tables to Snowflake
Train baseline and XGBoost models
Run rolling backtests
Generate batch forecasts
Save model artifacts
Log monitoring metrics

## Run the Streamlit Dashboard
streamlit run dashboards/app.py

If your Streamlit app file has a different name, update the command accordingly.

## Example Forecasting Flow
      Historical Sales Data
              ↓
      Create lag and rolling features
              ↓
      Train XGBoost model
              ↓
      Compare against baseline forecast
              ↓
      Evaluate using MAE and MAPE
              ↓
      Generate future sales forecast
              ↓
      Display results in dashboard

## Why This Project Matters

This project demonstrates practical skills used in real data engineering, analytics engineering, and machine learning engineering roles.

It shows the ability to:

Build scalable data pipelines
Use PySpark for feature engineering
Work with cloud data warehouses like Snowflake
Train and evaluate machine learning models
Apply MLOps principles to model outputs
Store metrics for monitoring
Build dashboards for business stakeholders
Connect data engineering, ML, and business analytics into one workflow
## Business Value

A sales forecasting system like this can help companies:

Improve inventory planning
Reduce stockouts and overstocking
Support revenue planning
Improve demand forecasting
Track forecast accuracy over time
Compare model performance before deployment
Make data-driven operational decisions
## Future Improvements
Add multi-series forecasting by region, product, or category
Add automated model retraining
Add CI/CD using GitHub Actions
Add Docker support
Add advanced drift detection
Add model registry integration
Add Airflow or Dagster orchestration
Add MLflow experiment tracking
Add real-time forecast monitoring
Add more advanced models such as LightGBM, Prophet, or LSTM
Add unit tests for pipeline modules
## Repository Description

Production-style sales forecasting system using PySpark, Snowflake, XGBoost, backtesting, monitoring, and a Streamlit dashboard.

## Author

Shreevikas Bangalore Jagadish
Graduate Student, Information Technology and Management
Illinois Institute of Technology

GitHub: Shreevikas-BJ

LinkedIn: shreevikasbj

Portfolio: datascienceportfol.io/shreevikasbj


## Repository

https://github.com/Shreevikas-BJ/sales-forecasting-mlops-pipeline

::contentReference[oaicite:0]{index=0}
