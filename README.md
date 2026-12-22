# Jaffle Games — analytics dbt project

dbt models for Jaffle Games, a ~180-person studio shipping and operating
live-service games across an eight-title portfolio on six storefronts.
Eleven raw extracts arrive as seeds (12 months ending 2026-08-05); the project
builds staging, intermediate, core and stakeholder marts on top of them.

Runs on DuckDB: `profiles.yml` is checked in and holds no credentials.

```
dbt deps
dbt build --profiles-dir .
```

`dbt build` writes `jaffle_games.duckdb` next to this file.

## dbt Charts

The dbt Charts Cloud project is [Jaffle Games](https://dbtcharts.com/pt1c-03co1/jaffle-games-dbt-pt1c-co1/) in org `pt1c-03co1`. Boards live under `charts/` and read the checked-in seed CSVs through the `games` file source in `dbt_charts.yml`.

To update a board, edit its YAML under `charts/`, render it locally with `dct render charts/<board>.yml --format text`, then commit and push to `main`. Run `dct cloud project sync` after each push; Cloud renders changed boards from the synced commit.
