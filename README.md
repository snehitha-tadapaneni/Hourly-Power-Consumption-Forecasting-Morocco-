# Hourly Power Consumption Forecasting – Morocco

## Project Overview
This project focuses on forecasting **hourly electricity consumption in Morocco** using classical and stochastic time series models. The goal is to understand consumption patterns, compare multiple forecasting approaches, and identify the most accurate model for short-term demand prediction.

The analysis uses hourly data from **January 1, 2017 to December 30, 2017 (8,736 observations)** and evaluates deterministic models, exponential smoothing, regression-based approaches, and stochastic time series models.

📄 All methodology, diagnostics, and results are documented in the final project report.

---

## Course Information
- **Course:** Time Series Analysis for Forecasting (DNSC 6319)  
- **Institution:** The George Washington University  
- **Instructor:** Prof. Refik Soyer  

---

## Contributors
- Deepankar Makwana  
- **Snehitha Tadapaneni**  
- Carissa Paul  
- Vansh Kumar  

---

## 📊 Dataset Description
- **Target Variable:** Total hourly power consumption  
- **Time Period:** Jan 1, 2017 – Dec 30, 2017  
- **Frequency:** Hourly  
- **Total Observations:** 8,736  

### Exogenous Variables
- Temperature (°C)  
- Humidity (%)  
- Wind Speed (m/s)  
- General Diffuse Flow  
- Diffuse Flow  

### Train–Test Split
- **Training set:** First 7,500 observations  
- **Test set:** Final 1,236 observations  

---

## 🔍 Exploratory Data Analysis
- Strong **daily seasonality (24-hour cycle)** and long-term trends
- Non-stationarity confirmed via ACF and PACF analysis
- Hourly, daily, and monthly boxplots reveal structured consumption behavior
- Additive decomposition separates trend, seasonal, and residual components

---

## Models Implemented

### 1️. Deterministic Time Series Models
- **Seasonal Dummy + Trend Model**
  - Hour-of-day dummy variables with segmented time trends
  - Captures daily usage patterns effectively
- **Cyclical Trend Model**
  - Harmonic terms derived from periodogram analysis
  - Models dominant frequencies in the data

### 2️. Exponential Smoothing
- **Holt–Winters (Additive Seasonality)**
  - Captures trend and seasonality with minimal complexity
  - Performs well for short-term forecasting

### 3️. Regression-Based Models
- **Multiple Linear Regression**
  - Uses meteorological variables as predictors
  - Temperature shows the strongest positive association with consumption
- **Corrected Regression Model**
  - Incorporates seasonal autoregressive components to address residual autocorrelation

### 4️. Stochastic Time Series Models
- **Seasonal ARIMA (SARIMA)**
  - Seasonal differencing (lag 24) and first differencing applied
  - Effectively captures temporal dependence and seasonality

---

## Model Evaluation
Models were evaluated using:
- Mean Absolute Percentage Error (MAPE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

### Key Findings
- **SARIMA** achieved the best overall performance on both training and test data
- **Corrected regression models** performed closely behind SARIMA
- **Holt–Winters** offered a strong balance between simplicity and accuracy
- Seasonal dummy models performed well but were more complex to generalize

---

## Conclusion
- Electricity demand in Morocco exhibits **strong seasonality and temporal dependence**
- Simple regression models are insufficient without time-series corrections
- **Seasonal ARIMA models are the most effective** for hourly demand forecasting
- Exponential smoothing remains competitive for short-term prediction tasks

---

## 📁 Repository Notes
- Full R scripts are not included in this repository
- All modeling steps, diagnostics, figures, and results are documented in the **final project report (PDF)**
- This repository focuses on showcasing **analytical reasoning, modeling strategy, and comparative evaluation**

---

## Tools & Techniques
- R (forecast, TSA, lubridate, corrplot)
- Time series decomposition
- ACF / PACF diagnostics
- Holt–Winters exponential smoothing
- SARIMA and regression with exogenous variables
