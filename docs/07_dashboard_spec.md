# Looker Studio dashboard: specification and reconciliation (BR-09)

> **Project:** Last-Mile Delivery Pulse (weather-driven delivery risk pipeline)  
> **Release:** v1.0.1 | **Last updated:** 2026-12-29  
> **Repository:** https://github.com/Nithin-Krishna-Molaganuru/last-mile-delivery-pulse  
> **Dashboard:** https://datastudio.google.com/reporting/73449615-e042-49d7-b211-8af938e6b5e1  
> **dbt docs:** https://nithin-krishna-molaganuru.github.io/last-mile-delivery-pulse/

The dashboard reads only the BigQuery **marts** tables, never `raw`. Every metric below is defined exactly as in dbt,
so the cards can be reconciled to a SQL query on the same tables.

## Status
The dashboard is built and public: **Last-Mile Delivery Pulse** with the pages *Operations Overview* and *Next 7 days outlook*.
Looker Studio connected to the project's BigQuery marts successfully. If a screen ever asks you to enable billing or add a card, stop: this project is designed to stay on free tiers.

### Reconciliation (dashboard cards against BigQuery SQL on the marts)
| Check | BigQuery | Dashboard |
|---|---|---|
| Orders | 43,739 | 43,739 |
| On-time rate | 76.95% | 76.95% |
| Average delivery time (min) | 124.9 | 124.91 |
| Average delay (min) | 8.39 | 8.39 |
| Orders matched to weather | 39,997 | not shown as a card |
| Page 2: location-days / flagged / with rain / hottest C (22 Dec 2026 outlook) | 203 / 0 / 13 / 35.3 | 203 / 0 / 13 / 35.3 |

Evidence: `docs/images/bigquery_reconciliation.png`, `docs/images/dashboard_operations_overview.png`, `docs/images/dashboard_next_7_days.png`.

## Data sources (create both in Looker Studio)
Looker Studio, Create, Data source, **BigQuery**, My projects, your project:
1. `marts.fact_deliveries`  (name it "Deliveries")
2. `marts.fact_forecast_risk`  (name it "Forecast outlook")

In each data source, click **Edit connection / Edit fields** and check:
- Data credentials: **Owner's credentials** (needed so a public viewer can see data).
- Deliveries: set `order_hour` Default aggregation to **None** (so it can be used as an axis); `order_date` type is Date.
- Forecast outlook: `weather_date` and `load_date` type Date.

## Calculated fields
Create each field **in the data source named in the first column**, because a formula can only use columns that exist in that data source.
Open it with: **Resource, Manage added data sources, Edit** (next to the data source), then **Add a field**.

| Data source | Field name | Looker Studio formula | dbt / SQL equivalent |
|---|---|---|---|
| Deliveries | Orders | `COUNT(order_id)` | `count(*)` of fact_deliveries |
| Deliveries | Total delivery minutes | `SUM(delivery_time_min)` | `sum(delivery_time_min)` |
| Deliveries | Avg delivery time (min) | `AVG(delivery_time_min)` | `avg(delivery_time_min)` |
| Deliveries | On-time rate (format as percent, 2 decimals) | `SUM(is_on_time) / COUNT(order_id)` | `sum(is_on_time) / count(*)`; on time = delivery time <= 160 min |
| Deliveries | Avg delay (min) | `AVG(delay_minutes)` | `avg(delay_minutes)`; delay = max(delivery time - 160, 0) |
| Deliveries | Orders matched to weather (optional) | `SUM(CASE WHEN has_weather_match THEN 1 ELSE 0 END)` | `count(*) filter (where has_weather_match)` |
| Deliveries | Category group | `CASE WHEN category = "Grocery" THEN "Grocery" ELSE "All other categories" END` | category = 'Grocery' |
| Forecast outlook | Location label | `CONCAT(REPLACE(cell_id, "|", "N, "), "E")` (turns `27.0|76.0` into `27.0N, 76.0E`) | cell_id is 'lat\|lon' |
| Forecast outlook | Location-days | `COUNT(forecast_risk_key)` | `count(*)` of fact_forecast_risk |
| Forecast outlook | Flagged location-days | `SUM(risk_flag)` | `sum(risk_flag)` |
| Forecast outlook | Location-days with rain | `SUM(CASE WHEN max_precip_mm >= 0.1 THEN 1 ELSE 0 END)` | `count(*) filter (where max_precip_mm >= 0.1)` |
| Forecast outlook | Hottest forecast (C) | `MAX(max_temp_c)` | `max(max_temp_c)` |

Totals: 7 fields in Deliveries (6 required, 1 optional) and 5 fields in Forecast outlook.

## Page 1: Operations overview (source: Deliveries)
**Controls (top):** Date range control (see the gotcha below), drop-down for Category group, drop-down for `weather_band`.
**Scorecards:** Orders, On-time rate, Avg delivery time (min), Avg delay (min).
**Charts:**
1. Table "Delivery time by weather band": dimension `weather_band`; metrics Orders, Avg delivery time, On-time rate, Avg delay.
2. Column chart "On-time rate by order hour": dimension `order_hour` (sorted ascending), metric On-time rate.
3. Time series "Average delivery time by day": dimension `order_date`, metric Avg delivery time. (11 days in the range have no orders, so expect gaps.)
4. Bar chart "On-time rate: Grocery vs other": dimension Category group, metric On-time rate.
5. (Optional) Bar chart "Average delivery time by weekday": try changing the type of `order_date` to a Day of week option. If your version does not offer it, skip this chart for now; the weekday effect was small (0.53% of variation).
**Text box (honest caption):** "Feb to Apr 2022 orders. No detectable weather effect on delivery time (see docs/05_insights.md). Order hour and the Grocery service matter far more."

## Page 2: Next-7-days outlook (source: Forecast outlook)
**Controls:** drop-down for Location label; date range left on automatic.
**Scorecards:** Location-days, Flagged location-days, Location-days with rain, Hottest forecast (C).
**Charts:**
1. Table: Location label, `weather_date`, `max_temp_c`, `max_precip_mm`, `adverse_hours`, `risk_flag`, with conditional formatting on `max_temp_c`.
2. Time series "Hottest forecast by day": dimension `weather_date`, metric `max_temp_c` (Max), breakdown by Location label if readable.
**Text box:** "Flags stay at 0 because the 2022 analysis found no weather band that slowed deliveries. This page is an outlook, not a risk alert."

## Gotchas
- **Default date range:** Looker Studio's default is often "last 28 days", which would show nothing for 2022 orders. Set the Page 1 date range control to a **fixed range 2022-02-11 to 2022-04-06**.
- **Public sharing:** Share, Manage access, "Anyone with the link can view". The data source must use Owner's credentials.
- **Sandbox expiry:** marts tables are rebuilt daily by the pipeline, so the dashboard stays live. If the daily run is stopped for over 60 days, the tables expire and the dashboard shows errors.
- **Dashboard shows the marts as they are:** the order-level fact has no coordinates, agent details or other personal data.

## VERIFY: reconcile the cards to SQL
Run in the BigQuery console (replace `YOUR_PROJECT_ID`):
```sql
SELECT COUNT(*) AS orders,
       SUM(delivery_time_min) AS total_delivery_min,
       ROUND(100 * SUM(is_on_time) / COUNT(*), 2) AS on_time_pct,
       ROUND(AVG(delivery_time_min), 1) AS avg_delivery_min,
       ROUND(AVG(delay_minutes), 2) AS avg_delay_min,
       COUNTIF(has_weather_match) AS matched_to_weather
FROM `YOUR_PROJECT_ID.marts.fact_deliveries`;
```
Expected (from the Phase 5 run): `43739, 5463248, 76.95, 124.9, 8.39, 39997`.
Page 1 cards, with the fixed date range and no other filters, must show Orders 43,739, On-time rate 76.95%, Avg delivery 124.9, Avg delay 8.39.
Weather-band table expected: clear 38,695 / 125.1; no_weather_match 3,742 / 122.8; extreme_heat 769 / 124.6; rain 533 / 126.4.

Page 2 check (values change daily, so compare to the query result at the same time):
```sql
SELECT COUNT(*) AS location_days, SUM(risk_flag) AS flagged,
       COUNTIF(max_precip_mm >= 0.1) AS rain_location_days,
       ROUND(MAX(max_temp_c), 1) AS hottest_c
FROM `YOUR_PROJECT_ID.marts.fact_forecast_risk`;
```
Expected: `203` location-days (29 cells x 7 days) and `0` flagged.
