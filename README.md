# Problem 1 — Weekly Demand Forecasting with Promotions & Constraints (2 hours)

**Context:** You support S&OP for two plants and six SKUs. You’re given weekly sales history with price, promo flags, a competitor index, and capacity/supply signals. The ops team wants a *12-week rolling forecast* for each (plant, SKU) that is robust to outliers, missing periods, and changes over time.

**Your task:**
1. Explore and briefly summarize key demand drivers and seasonality.
2. Build a rolling-origin **backtest** (e.g., expanding window) across the last 26 weeks, producing 1–12 week ahead forecasts.
3. Compare a naive seasonal baseline (e.g., last-year same-week or 52-week seasonal naive) vs. at least one model that uses exogenous features (price, promo, competitor index). Any framework is fine (SARIMAX/ETS/Prophet/XGB/LightGBM).
4. Evaluate using **MASE** and **sMAPE** across horizons and series. Show a simple leaderboard.
5. Produce a final 12-week forecast (by horizon) for each (plant, SKU) and save as `weekly_forecast.csv` with columns:
   - `plant_id, sku_id, week_start, horizon, forecast_units`

**Files provided:**
- `demand_forecast.csv` (130 weeks × 2 plants × 6 SKUs ≈ 1,560 rows)

**Realism notes (read carefully):**
- Observed `units_sold` can be **capped** by `production_capacity` during `supply_issue_flag=1` weeks (stockouts). Consider detection/adjustment.
- `holiday_season=1` spikes demand; `on_promo=1` usually helps, but be mindful of **price** (elasticity).
- There is a **change-point** around July 2023.
- There are a few injected **outliers** and a short **missing block**.

**Deliverables:**
- A concise report (Markdown is fine) describing your backtest, modeling choices, and how you handled stockouts/outliers/missingness.
- A CSV with the 12-week forecasts as specified.

**Scoring rubric (guide):**
- Backtest design and leakage avoidance (25%)
- Feature engineering / exogenous signal use (25%)
- Accuracy vs. naive baselines (25%)
- Robust handling of data issues (15%)
- Clarity & business reasoning (10%)
