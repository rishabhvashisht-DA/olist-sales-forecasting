# Olist E-Commerce Sales Forecasting & Predictive Analysis

## Project Overview
This project delivers a production-grade predictive forecasting pipeline using over 90,000 transaction records from the Brazilian Olist E-Commerce Public Dataset. The system aggregates raw, noisy transactional data into a uniform daily calendar time-series to predict Gross Merchandise Volume (GMV). This architecture allows enterprise supply chain managers to accurately optimize operational resource allocation and inventory buffers.

## Directory Structure
```text
olist-sales-forecasting/
¦
+-- data/                  # Raw Olist CSV files (Local only, ignored by Git)
+-- notebooks/             # Advanced feature engineering & modeling scripts
+-- outputs/               # Metric performance plots & error distribution charts
+-- .gitignore             # Prevents large data uploads
+-- requirements.txt       # Python environment dependencies
+-- README.md              # Project documentation
```

## Advanced Feature Engineering & Seasonality
* **Cyclical Trigonometric Transformations:** Encoded `DayOfWeek` and `Month` parameters using Sine and Cosine transformations to capture calendar trends. This preserves spatial continuity (mapping Sunday next to Monday) without introducing false sequential scale bias.
* **Historical Rolling Momentum Lags:** Constructed 1-day, 2-day, and 7-day autoregressive revenue lag variables combined with a rolling 7-day standard deviation to capture unexpected baseline tracking volatility.

### Seasonal EDA Insights
The underlying transaction distribution shows a heavy structural surge during middle-of-the-week checkout windows compared to lower traffic during weekend blocks:

![Weekly Seasonality](outputs/weekly_seasonality.png)

## Model Validation Framework
To guarantee robust generalization and completely prevent chronological data leakage, performance evaluation was conducted using a rigorous **5-Fold Forward-Chaining Time Series Cross-Validation** strategy (`TimeSeriesSplit`).

### Validated Metric Performance
* **Mean Cross-Validated R² Score:** `0.6830` (Explains 68.3% of total revenue variance, peaking at `0.9038` in the final operational fold).
* **Mean Cross-Validated RMSE:** `BRL R$ 4,352.24`

The final model alignment tracks historical demand movements effectively across the out-of-sample forward validation set:

![Forecast vs Actual Performance](outputs/forecast_vs_actual.png)

## Statistical Soundness & Residual Analysis
To validate the underlying parameters, the forecasting error distribution (residuals) was plotted. The results confirm that the errors are normally distributed and centered near zero, verifying that the model extracted almost all available signals, leaving behind only unsystematic white noise.

![Forecasting Residuals Distribution](outputs/residuals_distribution.png)

### Key Mathematical Revenue Drivers
Based on trained regularized Ridge model coefficient weights:
1. `Month_Cos` (-525.02) — Quantifies macroeconomic seasonal retail drops/crests.
2. `order_id` (+153.10) — Scalable absolute transaction volume multiplier.
3. `Day_Cos` (-59.90) — Captures structural weekly customer checkout habits.

## How To Reproduce
1. Clone the repository: `git clone https://github.com`
2. Install dependencies: `pip install -r requirements.txt`
3. Open and run the scripts within the `notebooks/` directory.
