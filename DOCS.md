# QBO Marketing Data Platform — Technical Manual

This document describes the end-to-end **Bronze → Silver → Gold** ETL pipeline for the QuickBooks Online (QBO) Bot Assessment marketing dataset. It is aligned with `EDA_Report.txt`, `plan.txt`, and `Data Dictionary.md`.

---

## 1. Architecture overview

```
  Raw CSV (vendor)
        │
        ▼
  ┌─────────────┐   Landing: typed, governed, auditable; preserves source grain
  │   BRONZE    │   PII hashed; DQ flags; lineage metadata
  └──────┬──────┘
         ▼
  ┌─────────────┐   Analytical grain: Date × Channel × Campaign × Product
  │   SILVER    │   SUM metrics; merge duplicates (EDA §5.1)
  └──────┬──────┘
         ▼
  ┌─────────────┐   Star schema: dim_* + fact_marketing + KPIs
  │    GOLD     │   Parquet tables + SQLite serving DB
  └─────────────┘
```

| Layer | Purpose | Output location |
| --- | --- | --- |
| Bronze | Ingest & standardize without losing source fidelity | `lake/bronze/qbo_marketing/` |
| Silver | Fix documented grain violation via aggregation | `lake/silver/qbo_marketing/` |
| Gold | Dimensional model + business KPIs for BI/API | `lake/gold/qbo_marketing/` + `lake/gold/qbo_marketing.db` |

---

## 2. ETL flow (step by step)

### 2.1 Bronze — Ingestion → Standardize → Hash → Flag

1. **Ingest** — Read CSV with all columns as strings (no silent type inference).
2. **Standardize** — Rename headers to `snake_case`; parse `Date` with `%m/%d/%Y`; coerce `"Free"` / blanks in spend to `0.0`.
3. **Hash** — If `Customer_Email` exists, SHA-256 hash with salt → `hashed_email_id`; raw email is dropped.
4. **Flag** — Set DQ booleans (`dq_clicks_gt_pageviews`, etc.); **do not drop** flagged rows.
5. **Write** — Append-only Parquet partition + manifest + optional quarantine.

### 2.2 Silver — Aggregate → Normalize → Lineage

1. **Aggregate** — `SUM` all numeric measures by `date`, `acquisition_channel`, `campaign_name`, `attach_product`.
2. **DQ rollup** — `ANY` across merged Bronze rows; set `dq_grain_duplicate` when `source_bronze_row_count > 1`.
3. **Normalize** — Round `total_revenue_usd` to 2 decimal places.
4. **Write** — Silver Parquet + manifest.

### 2.3 Gold — Model → KPIs → Load

1. **Dimensions** — Build `dim_dates`, `dim_campaigns`, `dim_products` with stable surrogate keys.
2. **Fact** — Join Silver to dimensions → `fact_marketing` with measures + DQ columns.
3. **KPIs** — Compute CTR, LPVR, trial/signup/attach rates, ARPU, churn rate, CAC, ROAS (see §4).
4. **Write** — Gold Parquet tables + reload SQLite star schema.

---

## 3. Environment variables

| Variable | Required | Description |
| --- | --- | --- |
| `QBO_PII_SALT` | When email column present | High-entropy salt for SHA-256 PII hashing at Bronze |
| `QBO_DB_URL` | Optional | SQLAlchemy URL for Gold SQLite (overrides default path) |

**Defaults**

- SQLite path: `lake/gold/qbo_marketing.db` (from `pipeline_config.yaml`)
- Never commit secrets; use `.env` locally or your secret manager in production.

**Example (PowerShell)**

```powershell
$env:QBO_PII_SALT = "your-production-salt"
$env:QBO_DB_URL = "sqlite:///C:/data/qbo_marketing.db"
```

---

## 4. KPI definitions (Gold)

| KPI | Formula | Notes |
| --- | --- | --- |
| `ctr` | clicks / impressions | |
| `lpvr` | page_views / clicks | Landing-page view rate |
| `trial_rate` | trial_starts / page_views | |
| `signup_rate` | gns_signups / trial_starts | |
| `attach_rate` | gross_new_attach / gns_signups | |
| `arpu_usd` | revenue_usd / gns_signups | |
| `churn_rate` | churned_customers / active_users_30d | |
| `cac_usd` | spend_usd / gns_signups | **Null** when spend = 0 (organic) |
| `roas` | revenue_usd / spend_usd | **Null** when spend = 0; capped at `9999.99` |

Organic / zero-spend rows are excluded from CAC and ROAS per EDA guidance (divide-by-zero would distort ROI).

---

## 5. Star schema (Gold)

### `dim_dates`

| Column | Description |
| --- | --- |
| `date_id` | PK — `YYYYMMDD` integer |
| `date` | Calendar date |
| `year`, `quarter`, `month`, `day_of_week` | Reporting attributes |

### `dim_campaigns`

| Column | Description |
| --- | --- |
| `campaign_id` | PK — stable hash surrogate |
| `campaign_name` | e.g. `IG_Lookalike` |
| `channel_name` | e.g. `Paid Social` |

### `dim_products`

| Column | Description |
| --- | --- |
| `product_id` | PK — stable hash surrogate |
| `product_name` | e.g. `QBO Payroll` |

### `fact_marketing`

Grain: one row per `date_id` × `campaign_id` × `product_id` (matches Silver grain).

Core measures: `spend_usd`, `impressions`, `clicks`, `page_views`, `trial_starts`, `gns_signups`, `gross_new_attach`, `active_users_30d`, `churned_customers`, `revenue_usd`, plus KPI columns and DQ flags.

### `sys_users` (seed)

Placeholder rows for future RBAC (`ADMIN`, `ANALYST`, `EXECUTIVE`) per plan Phase 3. Replace password hashes before any real deployment.

---

## 6. How to run

```powershell
cd C:\Users\ponna.dsp.lv\Desktop\Cursor
pip install -r etl/requirements.txt
$env:QBO_PII_SALT = "change-me-in-prod"

# Full stack (recommended)
python -m etl.pipeline --source "QBO_Bot_Assessment_Dataset_1000 - QBO_Bot_Assessment_Dataset_1000.csv"

# Or layer by layer
python -m etl.bronze.bronze_ingest --source "QBO_Bot_Assessment_Dataset_1000 - QBO_Bot_Assessment_Dataset_1000.csv"
python -m etl.silver.silver_transform
python -m etl.gold.gold_load

# Tests
python -m pytest etl/tests/ -v
```

---

## 7. Change management

### Adding a new acquisition channel or campaign

1. New values appear automatically in Bronze on next ingest.
2. Silver aggregates them with existing logic.
3. Gold `dim_campaigns` is rebuilt each run — new `(campaign_name, channel_name)` pairs receive new `campaign_id` values.
4. No config change required unless you introduce **column renames** in the vendor file.

### Adding a new attach product

1. Ensure the raw CSV uses a consistent product label.
2. Gold `dim_products` will pick up the new `attach_product` value on the next Gold run.
3. Update dashboards to include the new `product_name` filter.

### Adding a new source column

1. Add mapping under `header_map` in `etl/config/pipeline_config.yaml`.
2. Add to `required_columns` / `dtypes` if it must exist in Bronze.
3. Add to `silver.sum_columns` if numeric and should aggregate.
4. Add to `gold.fact.measure_columns` if it should land in the fact table.
5. Extend `etl/gold/schema.py` and `database.py` if persisting to SQLite.

### Changing KPI logic

Edit `etl/gold/transformations.py` → `compute_kpis()` and adjust `gold.kpis` in config (e.g. `roas_cap`).

---

## 8. Outputs & observability

Each layer writes:

- **Parquet** — Partitioned under `lake/{bronze|silver|gold}/qbo_marketing/`
- **Manifest** — `lake/manifests/{bronze|silver|gold}_<load_id>.json`
- **Log** — `lake/logs/{bronze|silver|gold}_<load_id>.log`

Manifests record row counts, DQ summaries, and file paths for lineage.

---

## 9. Testing & validation

| Test | Expectation |
| --- | --- |
| Spend = `"Free"` | Bronze → `0.0`; Gold ROAS computable or null if spend still 0 |
| Duplicate grain rows | Silver merges; `dq_grain_duplicate = true` |
| Organic spend = 0 | `cac_usd` and `roas` are null in Gold |
| High ROAS edge case | Capped at `roas_cap` (default 9999.99) |
| PII | Raw email never stored after Bronze hash step |

Run: `python -m pytest etl/tests/ -v`

---

## 10. Related documents

- `EDA_Report.txt` — Data quality findings and grain violation analysis
- `plan.txt` — Original architecture and RBAC roadmap
- `etl/README.md` — Layer-by-layer contracts and diagrams
- `Data Dictionary.md` — Source column definitions

---

## 11. Future work (out of scope for ETL)

- FastAPI app with JWT + `@require_role` masking (plan Phase 3)
- Executive summary dashboards (aggregated, no row-level data)
- PII vault table for controlled re-identification (if legally required)
