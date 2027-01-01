# Medicare Price Lakehouse

An end-to-end data platform that tracks what Medicare pays for medical procedures, how those prices change, and which charges look unusual.

> **Status:** planning. Nothing below is built until it is ticked in the roadmap.

## The questions it answers

- How much does the same procedure cost in different states and between providers?
- How have Medicare rates changed over time, and which procedures changed most?
- Which providers bill far above others in the same specialty and area?

## Architecture

```mermaid
flowchart LR
  A[CMS and NPI public files] --> B[Python ingestion]
  K[Simulated claims on Kafka] --> S[Spark Structured Streaming]
  B --> BR[(Bronze Delta)]
  S --> BR
  BR --> SI[(Silver Delta)]
  SI --> G[dbt models and snapshots]
  G --> GO[(Gold marts)]
  GO --> D[Dashboard]
  GO --> M[Outlier detection]
  Q[Data quality checks] -.-> SI
  Q -.-> GO
  O[Airflow] -.-> B
  O -.-> G
```

## Planned stack

| Layer | Tool |
|---|---|
| Lakehouse | Databricks, Delta Lake, Unity Catalog |
| Processing | PySpark, Spark Structured Streaming |
| Streaming | Kafka (simulated claims) |
| Modelling | dbt: incremental models, SCD Type 2 snapshots, tests, docs |
| Orchestration | Airflow |
| Quality | dbt tests, Great Expectations |
| Infrastructure | Terraform, Docker |
| CI/CD | GitHub Actions |
| Dashboard | Streamlit or Databricks AI/BI |

## Roadmap

- [ ] **1. Foundation:** repo, one CMS file loaded to bronze, one test
- [ ] **2. Batch lakehouse:** silver and gold tables, star schema
- [ ] **3. dbt:** incremental models, tests, price history with snapshots
- [ ] **4. Quality and orchestration:** Airflow, Great Expectations, alerts
- [ ] **5. CI and infrastructure:** GitHub Actions, Terraform
- [ ] **6. Dashboard:** live link and screenshots
- [ ] **7. Streaming:** simulated claims through Kafka
- [ ] **8. Outliers:** flag unusual charges and explain why

See the [project plan](docs/project-plan.md) for the data sources, table design and reasoning.

## Setup

There is no pipeline to run yet. To get the repo and a Python environment ready on Windows (PowerShell):

```powershell
git clone https://github.com/hpant5/Medicare-price-lakehouse.git
cd Medicare-price-lakehouse
python -m venv .venv
.venv\Scripts\Activate.ps1
```

## Results

Added only after they are measured.
