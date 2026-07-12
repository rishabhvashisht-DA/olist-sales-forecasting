# Olist E-Commerce Sales Forecasting & Predictive Analysis

## Project Overview
This project delivers a production-grade predictive forecasting pipeline using over 15,000 transaction records from the Brazilian Olist E-Commerce Public Dataset. The system processes raw, noisy transactional data to accurately predict daily Gross Merchandise Volume (GMV) to optimize operational resource allocation and demand planning.

## Directory Structure
```text
olist-sales-forecasting/
│
├── data/                  # Raw Olist CSV files (Local only, ignored by Git)
├── notebooks/             # Advanced feature engineering & modeling scripts
├── outputs/               # Metric performance plots & error distribution charts
├── .gitignore             # Prevents large data uploads
├── requirements.txt       # Python environment dependencies
└── README.md              # Project documentation
```

## Advanced Feature Engineering
* **Cyclical Trigonometric Transformations:** Encoded `DayOfWeek` and `Month` parameters using Sine and Cosine transformations to capture true cyclical temporal seasonality without introducing artificial scalar bias.
* **Historical Rolling Momentum Lags:** Constructed 1-day, 2-day, and 7-day autoregressive revenue lag vectors combined with a rolling 7-day standard deviation to capture sudden market volatility.

## Model Validation Framework
To guarantee robust generalization and entirely prevent data leakage, evaluation was conducted via a high-rigor **5-Fold Forward-Chaining Time Series Cross-Validation** strategy (`TimeSeriesSplit`).

### Validated Metric Performance
* **Mean Cross-Validated R² Score:** `0.6830` (Explains 68.3% of total revenue variance, peaking at `0.9038` in the final operational fold).
* **Mean Cross-Validated RMSE:** `BRL R$ 4,352.24`

### Key Mathematical Revenue Drivers
Based on trained regularized Ridge model coefficient weights:
1. `Month_Cos` (-525.02) — Quantifies macroeconomic seasonal retail drops/crests.
2. `order_id` (+153.10) — Scalable absolute transaction volume multiplier.
3. `Day_Cos` (-59.90) — Captures structural weekly customer checkout habits.

## How To Reproduce
1. Clone the repository: `git clone https://github.com`
2. Install dependencies: `pip install -r requirements.txt`
3. Run notebooks inside the `notebooks/` directory.
