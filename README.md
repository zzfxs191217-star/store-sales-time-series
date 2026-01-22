# Store Sales Time Series Forecasting

## Project Overview

This project is based on the Kaggle competition **Store Sales - Time Series Forecasting**.
The objective is to explore historical sales data from multiple stores and product families, identify temporal patterns, and build a simple baseline time series forecasting model.

The focus of this project is on **data cleaning, exploratory data analysis (EDA), and interpretable baseline forecasting**, rather than complex machine learning models.

---

## Dataset

The dataset is provided by Kaggle and includes the following files:

* `train.csv`: Historical daily sales data
* `test.csv`: Dates to be forecasted
* `stores.csv`: Store-level metadata
* `holidays_events.csv`: Holiday and event information
* `oil.csv`: Daily oil prices

Key variables used in this project:

* `date`
* `store_nbr`
* `family`
* `sales`
* `onpromotion`

---

## How to Run

Follow the steps below to reproduce the exploratory data analysis and baseline forecasting:

1. Download the dataset from Kaggle: **Store Sales - Time Series Forecasting**
2. Place all CSV files into the `data/` directory
3. Open `notebooks/01_eda.ipynb`
4. Run the notebook cells sequentially

---

## Exploratory Data Analysis (EDA)

The EDA focuses on understanding sales behavior over time at both aggregated and store levels.

Key analysis steps include:

* Converting date columns to datetime format
* Visualizing overall sales trends
* Analyzing weekly seasonality (day-of-week effects)
* Examining monthly sales patterns
* Comparing aggregated sales with individual store sales

---

## Key Findings

* Overall sales exhibit clear temporal patterns with strong **weekly seasonality**, indicating that time-related features are essential for forecasting.
* Average sales are consistently higher on weekends compared to weekdays, suggesting a significant **day-of-week effect** on consumer behavior.
* Monthly analysis reveals **seasonal fluctuations throughout the year**, reflecting changes in demand across different periods.
* Sales patterns at the individual store level are noticeably more volatile than aggregated sales, highlighting the importance of modeling store-level behavior.

---

## Baseline Forecasting Model

A simple and interpretable baseline model was implemented:

* **7-day moving average** based on historical sales
* Forecasts are generated separately for each `(store_nbr, family)` combination
* Only past information is used to avoid data leakage
* Missing combinations are filled using global average sales

This baseline model serves as a reference point for further model improvements.

---

## Evaluation

The prediction results were submitted to Kaggle and evaluated using **RMSE**.

* **Public Score:** 0.44654

This confirms that the full data processing and forecasting pipeline functions correctly.

---

## Tools & Libraries

* Python
* pandas
* numpy
* matplotlib
* Jupyter Notebook

---

## Future Improvements

* Incorporate holiday and promotion effects
* Add lag features and rolling statistics
* Train separate models for individual stores or product families
* Explore more advanced time series models

---

## Author

Zhang Zefang
Applied Statistics Undergraduate
