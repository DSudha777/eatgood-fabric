# CLAUDE.md — Eat Good on Microsoft Fabric

## 1. The project
Eat Good is a cloud kitchen company with 75 kitchens in Mumbai, Bengaluru, Hyderabad and Chennai.
We build its data pipeline in Microsoft Fabric (bronze → silver → gold → report).
I am learning: explain in simple words, and show me the result of every step.

## 2. My setup
- Fabric workspace: `fabriclab_sudha`
- Tools on this laptop, use them yourself: Fabric MCP server, Fabric CLI (`fab`), Azure CLI (`az`).
- Source data: SQLite files in `data/` (e.g. `data/eatgood_drop1.db`).
- Every table and column is in data_dictionary.md.
- Business rules are in domain_context.md. Read it before deciding how to clean anything.

## 3. Names we always use
- Lakehouses (no schemas): `lh_bronze`, `lh_silver`, `lh_gold`
- `.db` files go to `lh_bronze` under `Files/source`
- Tables: `bronze_<table>`, `silver_<table>`, `silver_rejects`, `dim_<thing>`, `fact_sales`
- Notebooks: `nb_00_config` (every name and path), `nb_01_bronze`, `nb_02_silver`, `nb_03_gold`
- Pipeline: `pl_daily`
- Semantic model: `sm_eatgood_sales`
- Report: `rpt_eatgood_sales`

## 4. How we build
- Spark notebooks with `lh_bronze` as the default lakehouse; reach the others by name (`lh_silver.silver_orders`).
- `nb_01` to `nb_03` start with `%run nb_00_config`.
- In a notebook, copy a `.db` file to `/tmp` before opening it (SQLite needs a local disk).
- Upload files with `fab cp`.
- Every notebook ends with a check that prints `PASS` or `FAIL`.
- I review every plan in plan mode and approve it before you build.
- Never put a password, key or token in a file.

## 5. Rules we added
(every time we fix a mistake, add one line here)
- `fab` is not on PATH: run it as `C:\Users\ravik\AppData\Roaming\Python\Python315\Scripts\fab.exe` (in PowerShell, not Bash).
- `[NotFound]` when creating items = capacity `capacityfabricnew` (F2) is paused; ask me to resume it first.
- `fab cp` has no `-r` flag: copy files one by one.
- The fabric-sqlendpoint MCP tool gets "insufficient permissions": count Delta rows from `_delta_log` (add/remove `numRecords`) instead.
- Small tables are replaced on every run; orders and order_lines load only rows newer than the latest _loaded_at already in the table.
- If `fab job run` loses the network while waiting, the job still runs in Fabric: check it with `fab job run-status <item> --id <job id>`; never start a second run.
- A job's printed output can't be read back: notebooks save their check results as JSON in `lh_bronze/Files/checks/` (`CHECKS_DIR`), then `fab cp` it down.
- Notebooks live in `notebooks/<name>.Notebook/` (ipynb + .platform); deploy with `fab import ... --format .ipynb -f`.
- The semantic model lives in `semantic_models/sm_eatgood_sales.SemanticModel/` (TMDL); deploy with `fab import ... -f`, then refresh (`fab api -A powerbi -X post groups/<ws>/datasets/<id>/refreshes`) and test with DAX via `.../executeQueries`.
- In PowerShell, JSON for `fab api -i` loses its quotes: write `'{\"type\":\"full\"}'` or pass a JSON file path.
- Previous-month DAX: don't use DATEADD; it treats a partial last month (Nov 1–7, the end of dim_date) as a whole month. Shift the first/last date with EDATE/EOMONTH and use DATESBETWEEN.
- The report lives in `reports/rpt_eatgood_sales.Report/` (PBIR JSON, bound `byConnection` to the model id); deploy with `fab import ... -f`. The import checks every visual.json against its schema and names the exact bad property.
- "Export report to image" is off in this tenant (403), so a report can't be rendered here: check visuals with the same DAX instead, and ask me to look at the page.
- Run the notebooks through `pl_daily` (`pipelines/pl_daily.DataPipeline/`), not one by one: high concurrency for pipelines is on in the workspace Spark settings and every notebook step has sessionTag `eatgood_daily`, so they share one Spark session (no HTTP 430). A new notebook step gets the same tag.
- In the .db, dates are text like `2026-10-31 00:00:00`: compare `substr(col,1,10)`, not the full text, against a date.
