# Dashboard: Last-Mile Delivery Pulse

> **Last updated:** 2026-12-29 | **Release:** v1.0.1

**Live dashboard (Looker Studio):** https://datastudio.google.com/reporting/73449615-e042-49d7-b211-8af938e6b5e1

It reads only the BigQuery marts, `marts.fact_deliveries` and `marts.fact_forecast_risk`, never the raw layer.

| Page | What it shows |
|---|---|
| Operations Overview | Orders, on-time rate, average delivery time, average delay; delivery time by weather band; on-time rate by order hour; daily trend; Grocery versus other orders; weekday view |
| Next 7 days outlook | Location-days, flagged location-days, location-days with rain, hottest forecast; a location-by-day table with temperature heat-map; hottest forecast by day |

Metric definitions (identical to dbt), calculated fields and the reconciliation SQL: [`docs/07_dashboard_spec.md`](../docs/07_dashboard_spec.md).

![Operations overview](../docs/images/dashboard_operations_overview.png)
![Next 7 days outlook](../docs/images/dashboard_next_7_days.png)

Data credits: weather data by Open-Meteo.com (CC BY 4.0); orders from the Kaggle Amazon Delivery Dataset (MIT).
