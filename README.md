# TSLA Stock Price Forecast

**30-day ahead prediction using Facebook Prophet**

---

## Business Problem

Can we predict Tesla's stock price 30 days into the future with reasonable accuracy?  
This project answers that question using 4 years of historical data (2020-2025).

---

## Key Results

| Metric | Value |
|--------|-------|
| **MAE** | $23.88 |
| **RMSE** | $30.52 |
| **MAPE** | 11.53% |

> After parameter tuning (`changepoint_prior_scale=0.15`), error reduced by ~14%.

---

## Tools & Technologies

| Tool | Purpose |
|------|---------|
| `yfinance` | Download live TSLA stock data |
| `Prophet` (Facebook) | Time series forecasting |
| `Matplotlib` | Visualization |
| `scikit-learn` | Error metrics (MAE, RMSE, MAPE) |

---


---

## Forecast Visualization

**30-day ahead forecast with confidence intervals:**

![Forecast](images/tsla_forecast.png)

**Forecast components (trend, weekly, yearly patterns):**

![Components](images/tsla_forecast_components.png)

---

## Key Takeaways

- Prophet handles missing values and outliers well without manual intervention
- The model captures weekly patterns (higher volatility on certain days)
- Error increases slightly after 15 days (confidence intervals widen)
- 4 years of daily data (1507 days) was sufficient for reasonable accuracy
- Parameter tuning improved MAE by 14% ($27.88 → $23.88)

---

## How to run this yourself

```bash
git clone https://github.com/your-username/stock-forecasting.git
cd stock-forecasting
pip install -r requirements.txt
jupyter notebook notebooks/02_prophet_forecast.ipynb