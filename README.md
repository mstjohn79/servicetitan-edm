# ServiceTitan Enterprise Data Model

Architecture guidance, Phase 0 execution plan, and Snowflake tooling recommendations for the ServiceTitan EDM engagement.

---

## Repository Contents

| File | Description |
|------|-------------|
| `01-OPEN-ITEMS-AND-RECOMMENDATIONS.md` | Answers to all open questions from the scope doc with Snowflake recommendations and value-adds |
| `02-ORCHESTRATION-COMPARISON.md` | Pros/cons of Dynamic Tables vs dbt Cloud vs Airflow vs Snowflake Tasks |
| `03-SEMANTIC-LAYER-OPTIONS.md` | Snowflake Semantic Views vs ThoughtSpot Worksheets vs MetricFlow comparison |
| `04-PHASE-0-PROCESS.md` | Step-by-step Phase 0 execution: profiling, classification, baselining, domain modeling |
| `05-SNOWFLAKE-VALUE-MAP.md` | Every scope requirement mapped to the Snowflake feature that solves it |

---

## Engagement Context

| Field | Detail |
|-------|--------|
| **Customer** | ServiceTitan |
| **Snowflake AE** | Sean Guillen |
| **Evolv SA** | Marty St John |
| **Evolv Lead** | Andrew Collins |
| **Scope** | Enterprise dimensional data model (Gold layer) on Snowflake |
| **Current State** | ThoughtSpot queries RAW_REAL (636 CDC tables) via view chains; high compile times |
| **Target** | Star schema in `TENANT_LAKE.DIMENSIONAL` with < 5 min freshness, P99 < 30s queries |

---

## Open Items Tracker

| # | Open Item | Status | Owner | Decision |
|---|-----------|--------|-------|----------|
| 1 | Semantic layer tool selection | Open | ServiceTitan | -- |
| 2 | Entity classification (636 tables) | Open | Phase 0 | -- |
| 3 | Tenant isolation model (RLS vs app-layer) | Open | ServiceTitan | -- |
| 4 | SCD2 historical depth / cutoff | Open | ServiceTitan | -- |
| 5 | Orchestration preference | Open | ServiceTitan | -- |

---

## How to Use This Repo

1. Start with `04-PHASE-0-PROCESS.md` for the execution playbook
2. Use `01-OPEN-ITEMS-AND-RECOMMENDATIONS.md` to prep for discovery calls
3. Reference `02-ORCHESTRATION-COMPARISON.md` and `03-SEMANTIC-LAYER-OPTIONS.md` when those decisions come up
4. Keep `05-SNOWFLAKE-VALUE-MAP.md` handy as a quick-reference during architecture discussions

Update this README's Open Items Tracker as decisions are made.
