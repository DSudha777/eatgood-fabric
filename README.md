# Eat Good on Microsoft Fabric

A sales data platform for **Eat Good**, a cloud-kitchen company with 75 kitchens in Mumbai, Bengaluru, Hyderabad and Chennai, built end to end in Microsoft Fabric:

```
SQLite drops ──► lh_bronze ──► lh_silver ──► lh_gold ──► sm_eatgood_sales ──► rpt_eatgood_sales
  (.db files)     raw copy      cleaned       star schema   Direct Lake model     Power BI report
                  └──────────── pl_daily pipeline (one shared Spark session) ────────────┘
```

Every item here was built and deployed from VS Code with Claude Code, the Fabric CLI (`fab`), the Azure CLI and the Fabric MCP server.

## What each layer does

| Layer | Item | What it does |
|---|---|---|
| Config | `nb_00_config` | Every lakehouse, table and path name in one place; the other notebooks `%run` it. |
| Bronze | `nb_01_bronze` | Copies the `.db` file to local disk, reads each SQLite table into `bronze_<table>`. Small tables are replaced on each run; orders and order lines load only rows newer than the latest `_loaded_at` already loaded. |
| Silver | `nb_02_silver` | Applies the business rules (below). Bad rows are not deleted: they go to `silver_rejects` with the reason. |
| Gold | `nb_03_gold` | Star schema: `fact_sales` plus `dim_date`, `dim_kitchen`, `dim_channel`, `dim_menu_item`. Late rows rewrite only the business dates they touch. |
| Orchestration | `pl_daily` | Runs bronze → silver → gold, each only if the step before succeeded. All steps share one Spark session (`sessionTag: eatgood_daily`). |
| Model | `sm_eatgood_sales` | Direct Lake on `lh_gold`. Measures: Revenue, Delivered orders, Avg order value, Items per order, each with % vs the previous month over the same days. |
| Report | `rpt_eatgood_sales` | One page: Month and City slicers, 4 KPI cards with ▲/▼, daily revenue with a 7-day average, city and menu tables, channel bars. |

Every notebook ends with checks that print `PASS` or `FAIL` and save their results to `lh_bronze/Files/checks/`.

## Business rules applied in silver

From [domain_context.md](domain_context.md):

- The app re-sends an order whenever it changes: keep only the copy with the newest `_loaded_at`.
- Count **delivered** orders only; cancelled orders earn nothing.
- Report on `business_date` (kitchens close at 2 AM), never on the date of `order_ts`.
- Revenue = food sales = sum of delivered line amounts, in rupees (source is in paise). Fees, tips and delivery charges are not revenue.
- Lines with no amount or quantity ≤ 0 are junk: kept in `silver_rejects` with a reason, because finance audits them.
- 12 hand-typed city spellings (`Bombay`, `BLR`, `bangalore `…) map to the 4 proper city names.
- Items removed from the menu still count, shown as `Unknown item`.

## Results (drops 1 and 2, business dates 1 Aug – 7 Nov 2026)

| Month | Revenue (₹) | Delivered orders |
|---|---:|---:|
| Aug 2026 | 54,791,210.58 | 111,719 |
| Sep 2026 | 54,544,442.74 | 108,735 |
| Oct 2026 | 55,191,499.08 | 110,406 |
| Nov 2026 (1–7) | 13,629,985.98 | 27,291 |
| **Total** | **178,157,138.38** | **358,151** |

These were checked against an independent recalculation straight from the SQLite source, not only layer-to-layer.

## Repository layout

```
notebooks/        nb_00_config … nb_03_gold, nb_eda_bronze   (.ipynb + .platform)
pipelines/        pl_daily.DataPipeline                       (pipeline-content.json)
semantic_models/  sm_eatgood_sales.SemanticModel              (TMDL)
reports/          rpt_eatgood_sales.Report                    (PBIR JSON)
data/             report_mockup.png  (the .db source files are not in git)
CLAUDE.md         project rules and lessons learned
data_dictionary.md, domain_context.md, terms.md, eatgood_erd.png
```

## Deploying

With the Fabric CLI signed in, to a workspace that has `lh_bronze`, `lh_silver` and `lh_gold`:

```powershell
fab cp ./data/eatgood_drop1.db <workspace>.Workspace/lh_bronze.Lakehouse/Files/source/
fab import <workspace>.Workspace/nb_01_bronze.Notebook -i ./notebooks/nb_01_bronze.Notebook --format .ipynb -f
fab import <workspace>.Workspace/pl_daily.DataPipeline -i ./pipelines/pl_daily.DataPipeline -f
fab import <workspace>.Workspace/sm_eatgood_sales.SemanticModel -i ./semantic_models/sm_eatgood_sales.SemanticModel -f
fab import <workspace>.Workspace/rpt_eatgood_sales.Report -i ./reports/rpt_eatgood_sales.Report -f
fab job run <workspace>.Workspace/pl_daily.DataPipeline
```

Import every notebook the same way. The pipeline, model and report point at item ids in the original workspace; in a new workspace, update those ids first.

## Open questions

Late-arriving orders currently restate months that were already reported (October rose by ₹540,053.68 after drop 2). Whether to restate, snapshot or lock closed months is a finance decision, still open. See also the open questions in [domain_context.md](domain_context.md).
