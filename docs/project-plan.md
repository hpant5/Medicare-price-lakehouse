# Project plan

**Status:** planning. This describes what I intend to build and why. The [README roadmap](../README.md#roadmap) shows what is finished.

## Why this project

Medicare publishes what it pays for medical procedures, but the data is spread across large files that change over time. This project brings those files together so that prices can be compared across places, providers and years.

It grew out of FairCharge, a hackathon prototype that checked medical bills against CMS procedure codes.

## Data

All sources are public. Links, columns and terms of use will be confirmed before each source is loaded.

| Source | What it provides |
|---|---|
| Medicare Physician & Other Practitioners, by Provider and Service | Yearly volumes, charges and payments |
| Medicare Physician Fee Schedule | Official rates by procedure and locality |
| NPPES NPI registry | Provider details that change over time |

Real claims are not publicly available, so the streaming phase will use synthetic claims, labelled as synthetic throughout.

## How the data will flow

1. **Bronze:** source files stored as received, append only, so later layers can always be rebuilt.
2. **Silver:** correct data types, duplicates removed, basic quality checks applied.
3. **Gold:** a star schema ready for analysis.

### Planned gold tables

| Table | Contents |
|---|---|
| `fact_service_payment` | Payments, one row per provider, procedure and year |
| `fact_fee_schedule` | Official Medicare rates |
| `dim_provider` | Providers, with history kept when their details change (SCD Type 2) |
| `dim_procedure` | Procedure codes |
| `dim_locality` | Medicare payment areas |

## Design choices

- **Start with one state.** A small sample makes mistakes quick to find. The full dataset comes after the pipeline works.
- **Loads are safe to re-run.** Loading the same file twice must not create duplicates.
- **Keep the code portable.** The target is Databricks, and the code should also run on local Spark.
- **Publish only measured results.** Row counts and runtimes are added once measured, with the command that produced them.
- **Unusual does not mean wrong.** Outliers are charges that differ from those of similar providers. They are not evidence of fraud.

## First milestone

Load one state from the Physician & Other Practitioners data into bronze, with one automated test.
