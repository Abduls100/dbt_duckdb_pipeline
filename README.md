# Automated Job Posting Pipeline (v1) - dbt + DuckDB

![dbt pipeline diagram](img/dbt_pipeline.png)

A public dbt + DuckDB pipeline over ~692k real job postings, rebuilt and republished automatically on every push.

- Models the raw postings into tested, documented insight marts
- Publishes the docs site and the finished warehouse - open to anyone, no credentials
- Runs itself on GitHub Actions: every push and every Monday

> **v1 of this pipeline** - everyt as the warehouse, GitHub Actions as the schedular. [v2](../project_2/) rebuilds it production-grade on Databricks.

| What I Built | How I Implemented | Where to Look |
| --- | --- | --- |
| **dbt pipeline** | sources → cleaned model → insight marts | [`analytics/models/`](analytics/models/)
| **Data tests** | `unique` / `not_null` on every mart grain | [`schema.yml`](analytics/models/schema.yml) |
| **Hosted dbt docs** | lineage, descriptions, column tests | [Live docs site](https://abduls100.github.io/dbt_duckdb_pipeline/)
|**Public CI** | build + test + publish on every push | [Actions workflow](https://github.com/Abduls100/dbt_duckdb_pipeline/actions)
| **Environments** | local `dev` vs CI `prod` targets | [`ci/profiles.yml`](ci/profiles.yml) |
| **Published warehouse** | one `ATTACH`, queryable by anyone | [Query it](#query-the-published-warehouse) |

## ⚙️ The dbt Pipeline

Raw postings flow through 3 dbt layers - 
declared sources → cleanded staging views →
insights marts - with teste gating every build. The DAG below is the whole flow:

![dbt dag diagram](img/dags_pipeline.png)

And the dbt features doing the work:

| dbt feature | How I Used it |
| --- | --- |
| Declared sources (no hardcoded paths in SQL) | [`sources.yml`](analytics/models/sources.yml) + `source('raw', 'job_postings')` |
| Model dependencies | `ref()` everywhere downstream; dbt resolves order and parallelism |
| MAterilizations | project default `table`; staging overide to `view` |
| Data tests | `unique`/`not_null` on mart grains in [`schema.yml`](analytics/models/schema.yml) |
| Environmects | local `dev` vs CI `prod` targets ([`ci/profiles.yml`](ci/profiles.yml)) |

`dbt build` compiles SQL materialzes models and fails the run if any test fails - same command locally and in CI.

---

## 🚀 Production

GitHub Actions runs the whole pipeline - no laptop required: [`.github/workflows/dbt_build.yml`](.github/workflows/dbt_build.yml)

| Trigger | What happens |
| --- | --- |
| Push to `main` | Full rebuild |
| Weekly (Monday) | Schedule rebuild - pipeline stays fress |
| Manual (`worflow_dispatch`) | Run buttin in the Actions UI |

On each run, Actions:

1. Installs deps with `uv`
2. Downloads raw parquet
3. Runs `dbt build` with the commited CI profile (prod)
4. Publishes `prod.duckdb` as a GitHub Release asset

The badge at the top of thie README links to the lates runs

---

## 🦆 Query the published warehouse

No clone required. [Install DuckDB](https://duckdb.org/docs/installation/) (`brew install duckdb`), then from a `duckdb` session:

```sql
INSTALL httpfs;
LOAD httpfs;
SHOW TABLES;

ATTACH 'https://github.com/Abduls100/dbt_duckdb_pipeline/releases/download/warehouse/prod.duckdb' AS jobs;
USE jobs;
SHOW TABLES;

SELECT * FROM top_locations;
SELECT * FROM monthly_summary;
```

---

## 📖 Docs

Docs are generated with `dbt docs generate` and published on GitHub Pages:

**→[Abduls100.github.io/dbt_duckdb_pipeline](https://abduls100.github.io/dbt_duckdb_pipeline/)

The site shows:

- The full **lineage graph** (sources → models → marts)
- **Model and column descriptions** from the YML
- which columns carry **tests**

--- 

## 💻 Run it yourself

```bash
uv sync
ubv run python scripts/download_data.py
cd analytics && uv run dbt build
```

Optional docs locally:

```bash
uv run dbt docs generate
uv run dbt docs serve
```

---

## 📁 Project layout

```text
.
├── .github/workflows/dbt_build.yml   # public CI: build, test, publish
├── ci/profiles.yml                   # prod DuckDB target for Actions
├── data/                             # raw + warehouses (gitignored; CI regenerates)
├── docs/                             # dbt docs site (GitHub Pages)
├── analytics/
│   ├── dbt_project.yml
│   └── models/                       # sources, staging, marts, schema.yml
└── scripts/download_data.py          # fetch raw parquet before build
```

---

*Reference build for projects #1 of the [dbt for Data Analytics & Engineering course](https://www.lukebarousse.com)(lessons 1.01-2.01). Dataset: real job postings scrapped daily.*

---
*Special Appreciation to the Instructor [Luke Barousse](https://github.com/lukebarousse) for this incredible course.*