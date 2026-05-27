# Real Estate Time Series Forecasting Project

## Project Overview

This project focuses on forecasting real estate sale prices using time series analysis techniques. Historical real estate transaction data was analyzed and transformed into a monthly time series dataset to predict future sale price trends.

The main objective of this project is to demonstrate a simple and practical time series forecasting workflow using Python and ARIMA modeling.

---

# Objectives

- Understand the structure of the real estate dataset
- Prepare and preprocess time series data
- Explore historical sale price trends
- Build a forecasting model using ARIMA
- Evaluate forecasting performance using error metrics

---

# Dataset Information

The dataset contains historical real estate transaction records with features such as:

- Date
- Year
- Locality
- Estimated Value
- Sale Price
- Property Type
- Number of Rooms
- Number of Bathrooms
- Carpet Area
- Property Tax Rate

The target variable used for forecasting is:

- **Sale Price**

The time variable used is:

- **Date**

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn
- JupyterLab

---

# Project Structure

## 1. Problem Statement
Defined the forecasting objective and explained the importance of predicting real estate price trends.

## 2. Dataset Understanding
Explored dataset structure, column information, and summary statistics.

## 3. Data Preprocessing
Performed:
- Date conversion
- Missing value handling
- Time-based sorting
- Monthly aggregation of sale prices

## 4. Exploratory Time Series Analysis
Visualized:
- Monthly average sale prices
- Moving average trends

## 5. Time Series Forecasting
Built an ARIMA forecasting model to predict future sale prices.

## 6. Model Evaluation
Evaluated forecasting performance using:
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

## 7. Conclusion
Summarized forecasting performance and discussed possible future improvements.

---

# Forecasting Model

The project uses:

- **ARIMA (1,1,1)**

ARIMA was selected because it is a commonly used statistical method for time series forecasting and is suitable for short forecasting projects.

---

# Evaluation Results

| Metric | Value |
|---|---|
| MAE | 163346.08 |
| RMSE | 198168.50 |

---

# Key Insights

- Real estate sale prices fluctuate over time with noticeable trends.
- Monthly aggregation helps simplify forecasting analysis.
- ARIMA can capture the general direction of price movements.
- Forecasting accuracy could potentially improve with more advanced models and additional features.

---

# Future Improvements

Possible improvements for future versions of this project include:

- Hyperparameter tuning for ARIMA
- Using Facebook Prophet
- Using LSTM deep learning models
- Adding external economic indicators
- Seasonal decomposition analysis
- Feature engineering based on locality and property type

---

# How to Run the Project

## 1. Install Required Libraries

```bash
pip install pandas numpy matplotlib statsmodels scikit-learn
```

## 2. Open JupyterLab

```bash
jupyter lab
```

## 3. Run the Notebook

Execute the notebook cells sequentially from Part 1 to Part 7.

---

# Conclusion

This project successfully demonstrated a complete yet compact workflow for real estate time series forecasting. The project focused on simplicity, clarity, and practical implementation while maintaining a standard data science structure suitable for portfolio and learning purposes.