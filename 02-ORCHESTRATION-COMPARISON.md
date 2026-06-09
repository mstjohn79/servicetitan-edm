# Orchestration Comparison

Evaluating orchestration options for the ServiceTitan Gold layer pipeline. The key requirement: incremental refresh < 1 minute, total freshness < 5 minutes.

---

## Decision Matrix

| Criteria | Dynamic Tables | Snowflake Tasks | dbt Cloud | Airflow |
|----------|---------------|-----------------|-----------|---------|
| **Incremental refresh** | Native (automatic) | Manual (Streams + MERGE) | dbt incremental models | Manual (custom SQL) |
| **Sub-minute refresh** | Yes (target_lag = '1 minute') | Yes (CRON or after-stream) | No (min 1-hour schedule on Team; custom on Business) | Yes (with sensor/trigger) |
| **DAG management** | None — auto-resolved | Manual dependency chains | dbt DAG (ref-based) | Full DAG definition |
| **Infrastructure to operate** | Zero | Zero | dbt Cloud SaaS | Self-hosted or MWAA/Astronomer |
| **SQL-only transforms** | Perfect fit | Good fit | Perfect fit | Overkill |
| **Non-SQL steps** | Not supported | Stored procs / Python | Python models, pre/post hooks | Full flexibility |
| **Monitoring** | Built-in (refresh history, INFORMATION_SCHEMA) | TASK_HISTORY, alerts | dbt Cloud UI, Slack alerts | Airflow UI, alerting plugins |
| **Cost model** | Compute on refresh (serverless or warehouse) | Compute on task run | dbt Cloud license + Snowflake compute | Infrastructure + Snowflake compute |
| **Version control** | DDL in Git | DDL in Git | Native Git integration | DAGs in Git |
| **Testing / data quality** | Pair with Tasks or external | Custom implementation | Built-in (dbt test) | Custom operators |
| **Learning curve** | Minimal (one SQL statement) | Moderate (Streams + Tasks pattern) | Moderate (dbt project structure) | High (Python, DAGs, operators) |

---

## Option 1: Dynamic Tables (Recommended)

### How It Works
Define the Gold layer table as a SQL query with a target lag. Snowflake handles change detection, incremental refresh, and dependency ordering automatically.

```sql
CREATE OR REPLACE DYNAMIC TABLE dimensional.fact_jobs
  TARGET_LAG = '1 minute'
  WAREHOUSE = edm_refresh_wh
AS
SELECT
    HASH(_tenant_id, id) AS job_sk,
    _tenant_id,
    id AS job_id,
    customer_id,
    job_type_id,
    technician_id,
    location_id,
    business_unit_id,
    status,
    created_on,
    completed_on,
    total_amount,
    CURRENT_TIMESTAMP() AS _loaded_at
FROM tenant_lake.raw_real.jobs;
```

### Pros
- Zero orchestration infrastructure to build, deploy, or maintain
- Automatic incremental processing — only touches changed rows
- Dependency ordering is automatic (DT-on-DT chains resolve naturally)
- Meets < 1 minute refresh SLA out of the box
- Snowflake manages retries, failure recovery, and backfill
- Cheapest total cost of ownership for pure SQL transformation workloads
- No scheduling logic to debug

### Cons
- SQL-only — cannot call external APIs, run Python ML models, or execute procedural logic
- Less visible DAG (no visual graph like Airflow/dbt)
- Data quality tests must be handled separately (pair with Tasks or external tool)
- Relatively new feature — some teams prefer the familiarity of traditional orchestration
- Cannot easily "pause and backfill" a single table without altering the DT

### Best For
The core Gold layer star schema (dimensions + facts). This is 100% SQL transformation work from RAW_REAL.

---

## Option 2: Snowflake Tasks + Streams

### How It Works
Streams detect changes on RAW_REAL tables. Tasks trigger on stream data availability and run MERGE statements to maintain the Gold layer.

```sql
CREATE OR REPLACE STREAM raw_jobs_stream ON TABLE tenant_lake.raw_real.jobs;

CREATE OR REPLACE TASK refresh_fact_jobs
  WAREHOUSE = edm_refresh_wh
  SCHEDULE = '1 MINUTE'
  WHEN SYSTEM$STREAM_HAS_DATA('raw_jobs_stream')
AS
MERGE INTO dimensional.fact_jobs AS target
USING raw_jobs_stream AS source
ON target.job_sk = HASH(source._tenant_id, source.id)
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...;
```

### Pros
- Full control over merge logic, ordering, and error handling
- Can include procedural logic (stored procedures, Python)
- Explicit dependency chains (AFTER task_a, task_b)
- Mature pattern, well-documented
- Can pause/resume individual tasks

### Cons
- Manual DAG wiring for 50+ tables = significant setup and maintenance
- Must handle failures, retries, and dead-letter logic yourself
- Stream consumption is all-or-nothing per task run (no partial retry)
- More expensive to develop and maintain than Dynamic Tables for the same output
- No automatic incremental optimization — you write the MERGE logic

### Best For
Edge cases: data quality validation jobs, complex conditional refreshes, Python-based transformations, or post-processing steps that Dynamic Tables can't handle.

---

## Option 3: dbt Cloud

### How It Works
Gold layer defined as dbt incremental models. dbt Cloud runs on a schedule, executes the DAG, and manages dependencies via `ref()`.

```sql
-- models/dimensional/fact_jobs.sql
{{ config(
    materialized='incremental',
    unique_key='job_sk',
    incremental_strategy='merge'
) }}

SELECT
    {{ dbt_utils.generate_surrogate_key(['_tenant_id', 'id']) }} AS job_sk,
    _tenant_id,
    id AS job_id,
    ...
FROM {{ source('raw_real', 'jobs') }}
{% if is_incremental() %}
WHERE _loaded_at > (SELECT MAX(_loaded_at) FROM {{ this }})
{% endif %}
```

### Pros
- Best-in-class testing framework (schema tests, data tests, freshness checks)
- Visual DAG in dbt Cloud UI
- Native Git integration and CI/CD (PR-based deployments)
- Strong community, documentation, and package ecosystem (dbt_utils, dbt_expectations)
- Familiar to most analytics engineers
- Built-in documentation generation

### Cons
- **Cannot meet < 1 minute refresh SLA** — dbt Cloud minimum schedule is 1 hour (Team plan) or custom cron (Business plan, but practical minimum ~5 minutes with overhead)
- Additional SaaS cost (dbt Cloud Business: ~$100/seat/month + compute)
- dbt compiles and re-runs full model SQL each execution — no native change detection (must build your own incremental logic)
- Adds another platform to operate alongside Snowflake
- MetricFlow (dbt's semantic layer) may conflict with ThoughtSpot's existing MetricFlow setup

### Best For
Teams that already use dbt and prioritize testing/documentation over sub-minute freshness. Could work as a **complement** to Dynamic Tables: DTs handle the Gold layer refresh, dbt handles testing, documentation, and the semantic layer definition.

---

## Option 4: Apache Airflow (Astronomer / MWAA)

### How It Works
Python DAGs define the transformation pipeline. Airflow schedules and orchestrates task execution against Snowflake.

### Pros
- Maximum flexibility — any Python logic, any external system integration
- Mature ecosystem with 1000+ operators
- Visual DAG monitoring and alerting
- Battle-tested for complex, multi-system pipelines
- Can orchestrate non-Snowflake steps (API calls, file processing, ML pipelines)

### Cons
- **Massive overkill** for SQL-only transformations — this is a bulldozer for a garden bed
- Infrastructure to deploy, scale, and maintain (even managed services like Astronomer/MWAA)
- Highest total cost of ownership for this use case
- Steepest learning curve for the analytics engineering team
- DAG development cycle is slower than SQL-first tools
- Adds operational complexity ServiceTitan must staff and support

### Best For
Organizations with complex multi-system pipelines (not this use case). ServiceTitan's Gold layer is Snowflake-to-Snowflake SQL — Airflow adds cost and complexity without proportional benefit.

---

## Recommendation Summary

| Layer | Tool | Rationale |
|-------|------|-----------|
| **Gold layer refresh** | Dynamic Tables | Meets SLA, zero ops, perfect for SQL transforms |
| **Data quality checks** | Snowflake Tasks (post-DT) or dbt test | Run validation after DT refresh completes |
| **Semantic layer CI/CD** | dbt (optional) | If ServiceTitan wants dbt for testing/docs without owning refresh |
| **Complex edge cases** | Snowflake Tasks | Any non-SQL or procedural requirements |

The hybrid pattern: **Dynamic Tables own the pipeline, Tasks handle quality gates, dbt (optional) handles testing and documentation.**
