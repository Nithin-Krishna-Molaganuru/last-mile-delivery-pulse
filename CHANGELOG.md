# Changelog

Links: [repository](https://github.com/Nithin-Krishna-Molaganuru/last-mile-delivery-pulse) |
[dashboard](https://datastudio.google.com/reporting/73449615-e042-49d7-b211-8af938e6b5e1) |
[dbt docs](https://nithin-krishna-molaganuru.github.io/last-mile-delivery-pulse/)

## v1.0.2: 2026-12-31
- Documentation rebuilt with document headers, last-updated dates and live links (dashboard, dbt docs, repository).
- Added `CHANGELOG.md`, `docs/README.md` (document index) and `dashboards/README.md`.
- Business requirements document v2.1: traceability matrix updated, BR-09 (public dashboard) now Met.
- Assumptions log updated: A-16 added, open items refreshed, resolved items listed.
- Removed the promise of a fixed run time from public documents: the daily run is scheduled for 02:30 UTC and GitHub may start it later.

## v1.0.1: December 2026
- Public dashboard link added to the README and the executive summary.
- Repository renamed to `last-mile-delivery-pulse`; badges and docs-site link updated.
- README image paths fixed; MIT licence now shown in the repository sidebar.
- Repository tidy-up: cache and stray files removed.

## v1.0.0: December 2026
- Complete pipeline: Python ingestion, DuckDB and BigQuery raw layers, dbt staging, intermediate and marts (11 models, 1 seed, 69 data tests), 13 pytest tests.
- Frozen 2022 weather snapshot for reproducible results (assumption A-15).
- GitHub Actions: daily BigQuery run, pull-request CI, dbt docs published to GitHub Pages.
- Two-page Looker Studio dashboard reconciled to BigQuery SQL.
- Documentation pack: BRD with traceability matrix, data dictionary, assumptions and limitations, insights, executive summary, career pack.
