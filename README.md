# Intelligent Demand Forecasting & Inventory Segmentation

This project is based on my work as a Data Scientist
Intern at Hercules Industries during Summer 2026.

The project explored how time-series forecasting
and machine learning could support inventory
planning and demand prediction.

My internship project received the
Best Internship Project Award.



## Explore the Project

- [Project Case Study](https://dev-neuronet.github.io/forecasting.html)
- [Interactive Forecasting Demo](https://dev-neuronet.github.io/forecast-demo.html)
- [Jupyter Notebook](notebooks/demand_forecasting_inventory.ipynb)

The notebook demonstrates forecasting, rolling
validation, model selection and inventory
segmentation using synthetic weekly demand data.

It can be run in Google Colab or Jupyter Notebook
without downloading any external datasets.
## Project Objectives

- Understand different patterns of product demand.
- Compare statistical and machine learning models.
- Select suitable forecasting models for individual
  warehouse-item combinations.
- Generate forecasts for a 65-week planning horizon.
- Explore inventory segmentation using machine learning.
- Support data-driven inventory planning.

## Forecasting Models

- Last Value
- Recent Mean
- Simple Exponential Smoothing
- Holt Trend
- ARIMA
- SARIMA
- XGBoost

A two-stage XGBoost approach was also explored
for intermittent demand.

## Model Evaluation

Forecasting performance was evaluated using:

- Root Mean Squared Error (RMSE)
- Weighted Absolute Percentage Error (WAPE)
- Rolling-window validation

The objective was to identify suitable models
for different demand patterns rather than rely
on a single forecasting model.

## Technologies Used During the Internship

- Python
- SQL
- Snowflake
- Snowpark
- Pandas
- NumPy
- XGBoost
- Time-Series Forecasting
- Statistical Analysis
- Machine Learning

## About This Repository

This repository is intended to demonstrate the
general methodology using synthetic data.

It does not contain confidential company data,
original company notebooks, proprietary code
or internal business results.

## Author

Debasis Pani

MS Applied Data Science & AI
University of Denver

[Portfolio](https://dev-neuronet.github.io/)
