# Sales Forecasting using Time Series Analysis

This project analyzes historical sales data to identify trends and seasonality, and builds a time series model to forecast future sales. The analysis is performed using Python with the ARIMA model, and the results are intended for visualization in Power BI. [cite_start]This project was completed as part of an internship with the **Renu Sharma Healthcare and Education Foundation**[cite: 1].

### Objective

[cite_start]The main goal is to analyze past sales data, identify patterns like trends and seasonality, and build an accurate model to forecast future sales[cite: 7]. [cite_start]This helps in understanding sales patterns and planning accordingly[cite: 52].

### Tools Used 🛠️

* [cite_start]**Python**: For advanced time series modeling using the ARIMA model[cite: 10].
* [cite_start]**Power BI**: For creating interactive dashboards to visualize historical data and forecasted results[cite: 11].
* [cite_start]**Excel**: For initial data exploration and basic analysis[cite: 9].

### Project Tasks

1.  [cite_start]**Time Series Decomposition**: The sales data was broken down into three components[cite: 37]:
    * **Trend**: The long-term direction of sales.
    * **Seasonality**: Regular, repeating short-term cycles in the data.
    * **Residual**: Random noise and irregular fluctuations.

2.  [cite_start]**Sales Forecast Modeling**: An **ARIMA (AutoRegressive Integrated Moving Average)** model was built in Python to predict future sales based on historical data[cite: 41, 42]. The model was tuned to find the best parameters for forecasting.

3.  [cite_start]**Visualization**: The project aimed to create interactive charts in Power BI to display past sales trends, seasonal patterns, and future forecasts using line graphs and forecast bands[cite: 43, 47].

### Dataset

[cite_start]The dataset used is `sales_forecast_dataset.csv` [cite: 12][cite_start], which includes the following columns: `Month`, `City`, `State`, `Sales`, `Marketing_Spend`, `Customer_Count`, and `Product_Category`[cite: 13].

### Model Performance

The ARIMA model's performance was evaluated using the following metrics on the training data:
* **Mean Squared Error (MSE)**: 49,005,191,517.29
* **Root Mean Squared Error (RMSE)**: 221,371.16
* **Mean Absolute Error (MAE)**: 163,515.90

### Forecast Results

The model generated a 6-month sales forecast. The final point forecast for the last period is **$1,070,495**, with confidence intervals providing a range of likely outcomes.

| Confidence Interval | Range                               | Width (% of Forecast) |
| :------------------ | :---------------------------------- | :-------------------- |
| 95% CI              | $575,698.10 to $1,565,292.62         | ±46.2%                |
| 80% CI              | $746,964.82 to $1,394,025.90         | ±30.2%                |
| 70% CI              | $808,845.45 to $1,332,145.27         | ±24.4%                |


### How to Run

1.  Clone the repository:
    ```bash
    git clone [https://github.com/your-username/sales-forecasting.git](https://github.com/your-username/sales-forecasting.git)
    ```
2.  Install the required libraries:
    ```bash
    pip install -r requirements.txt
    ```
3.  Run the Python script to see the model training and forecasting process:
    ```bash
    python sales_forecast_model.py
    ```
4.  Open the Power BI file to view the interactive dashboard.
