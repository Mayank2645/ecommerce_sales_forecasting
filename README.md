# E-Commerce Sales Performance & Demand Forecasting

A clean Python project analyzing 18 months of e-commerce sales trends, Average Order Value (AOV), Month-over-Month (MoM) growth, and forecasting the next 3 months of demand using **Pandas**, **Matplotlib**, and **Linear Regression**.

## Files Included
- `ecommerce_sales_forecasting.ipynb` — Google Colab notebook with KPI calculations, trend modeling, and visualization.
- `sales_forecast_chart.png` — Line chart comparing historical sales with the 3-month forecast.

## Key Metrics & Workflow
1. **Performance KPIs:** Computed AOV (`sales_inr / orders`) and MoM growth (`pct_change()`).
2. **Demand Forecasting:** Trained a `LinearRegression` model on sequential monthly indices to project sales for the upcoming quarter.
3. **Visualization:** Exported an actual-vs-forecast trend chart for business planning.

![Sales Forecast Chart](sales_forecast_chart.png)
