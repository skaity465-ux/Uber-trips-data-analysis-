# Uber Trips Data Analysis

End-to-end exploratory data analysis of **50,000 Uber trip records** (6 US cities, 1 Jan to 4 Feb 2023): data audit, feature engineering, univariate / bivariate / multivariate / temporal analysis, formal hypothesis testing and quantified business recommendations.

## Problem Statement

Uber's trip log holds fares, distances, ride outcomes, payment methods, drivers, riders and timestamps. The business needs to know **where revenue leaks, how fares behave, which segments (city, time, payment, driver) differ, and what to do next**.

**Approach**
1. **Audit** the data for quality and for whether it can support the questions asked (including a "telemetry reality check").
2. **Engineer features**: trip duration, average speed, cost per km, fare per minute, hour / weekday / weekend / time-of-day, distance bands, loss flag.
3. **Analyse** every question in the brief across four levels (univariate, bivariate, multivariate, temporal).
4. **Test, don't eyeball:** 19 hypotheses logged in one register with a Bonferroni correction; clustering and driver-inequality results compared against shuffled-label baselines.
5. **Recommend** actions with estimated impact and a way to validate each.

## Summary of Findings

- **Data is clean but structurally flat:** no nulls or duplicates, yet requests arrive at exactly one per minute, every trip runs at exactly 20 km/h (3 min per km), and coordinates ignore city labels (GPS vs reported distance r = 0.002). Congestion, rush-hour, hotspot and driver-quality questions therefore cannot be answered from this extract; this is reported as a data-capture gap.
- **Ride outcomes:** 85.1% Completed, 10.0% Cancelled, 5.0% No-Show. **$119.1k of quoted fares (14.9%) never became revenue**, against $679.7k gross revenue (about $19.6k per full day).
- **The leak is systemic, not local:** loss rate is 14.5% to 15.4% in every city (chi-square p = 0.74) and is independent of hour, time of day, distance band and payment method. A logistic model reaches hold-out AUC 0.48 (chance level).
- **Pricing is distance-driven with a base fare:** fare is about **$2.98 + $1.85 per km** (R² = 0.76). Cost per km falls from $4.46 (0-2 km) to $2.11 (10+ km); short trips earn **$1.49 per trip-minute vs $0.70** for 10+ km trips. 24% of fare variance is unexplained by distance and unrelated to hour, city, payment or weekend.
- **Fares and distance:** median fare $15.43 (mean $15.98), right-skewed; 1% of trips are IQR outliers and they are long trips, not pricing anomalies. Median distance 6.98 km; only 25.2% of rides are under 5 km.
- **Demand is balanced:** each city holds 16.5% to 16.9% of requests; the four payment methods each hold about 25%; average fare is $15.95 to $16.02 for every method (ANOVA p = 0.85).
- **Drivers:** 8,963 drivers average 5.6 trips. Earnings inequality (Gini 0.27, top 10% earn 19.6%) equals what random assignment produces, and K-Means tiers are no better than a shuffled baseline, so driver "tiers" are descriptive, not performance ratings. Drivers also appear in 3.6 cities on average (data-integrity flag).
- **Riders:** 74.8% of 38,352 riders took a single trip; the 25.2% who repeat generate 42.6% of all trips.
- **Time:** no hourly, weekday, weekend or growth pattern (peak/trough 1.03x; revenue slope +$2/day, p = 0.68).
- **Only one statistical effect survives multiple-testing correction:** cost per km falls with distance.

## Business Recommendations

| # | Action | Estimated impact (to validate by A/B test) |
|---|--------|--------------------------------------------|
| 1 | Cut the 14.9% request loss with platform-wide levers (upfront price / ETA confirmation, cancellation nudges, faster re-matching) | about +$8k per percentage point recovered; +$24k (+3.5%) if 20% of the leak is recovered |
| 2 | Second-ride programme for one-time riders | about +$39k (+5.7%) if 10% of one-time riders take one more trip |
| 3 | Pilot distance-tiered pricing / long-trip supplement | protects long-trip driver supply (2.1x per-minute earnings gap) |
| 4 | Capture missing fields (GPS-trace distance and duration, ETA vs actual, cancel reason, surge / promo, city-scoped driver IDs) | unlocks congestion, surge and cancellation-driver analysis |

## Repository Structure

```
Uber_Trips_Analysis_TMP/
├── README.md                      # this file
├── Uber_Trips_EDA.ipynb           # full analysis notebook (executed, outputs included)
├── Uber_Trips_Presentation.pptx   # 9-slide executive presentation
├── data/
│   └── uber_trips_dataset_50k.csv # original dataset (unchanged)
├── images/                        # 17 figures exported from the notebook
└── requirements.txt
```

## How to Reproduce

```bash
pip install -r requirements.txt
jupyter notebook Uber_Trips_EDA.ipynb   # Run All; figures are re-saved to images/
```

## Sample Visuals

| Distance vs fare | Loss rate by city |
|---|---|
| ![Distance vs fare](images/fig05_distance_vs_fare.png) | ![Cancellation by city](images/fig07_cancellation_by_city.png) |

| Telemetry check | Driver earnings vs chance |
|---|---|
| ![Telemetry check](images/fig01_telemetry_check.png) | ![Driver earnings](images/fig09_driver_earnings.png) |

## Tech Stack
Python 3, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn, Jupyter.
