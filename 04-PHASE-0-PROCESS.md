# Phase 0 Process — How to Run Discovery in Snowflake

Step-by-step execution plan for Phase 0. Designed to be run by the SA (you) with ServiceTitan's data engineering team providing access and domain context.

---

## Phase 0 Deliverables

| # | Deliverable | Format |
|---|-------------|--------|
| 1 | Entity catalog (636 tables classified) | Spreadsheet / Snowflake table |
| 2 | Domain ERD (star schema design) | ERD diagram + DDL |
| 3 | ThoughtSpot worksheet inventory | Spreadsheet |
| 4 | MetricFlow metric catalog | YAML export + summary doc |
| 5 | Performance baseline | Query profile report |
| 6 | Semantic layer tool recommendation | Decision doc (this repo) |
| 7 | Phase 1 detailed plan | SOW / project plan |

---

## Step 1: Environment Access & Orientation

### What You Need
- Read access to `TENANT_LAKE.RAW_REAL` (all 636 tables)
- Access to `SNOWFLAKE.ACCOUNT_USAGE` views
- ThoughtSpot admin access (for worksheet inventory)
- MetricFlow project repo access (for metric catalog)

### First Queries

```sql
-- Confirm schema scope
SELECT COUNT(*) AS table_count
FROM TENANT_LAKE.INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'RAW_REAL';

-- Quick size assessment
SELECT
    TABLE_NAME,
    ROW_COUNT,
    BYTES / (1024*1024*1024) AS size_gb,
    LAST_ALTERED
FROM TENANT_LAKE.INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'RAW_REAL'
ORDER BY ROW_COUNT DESC
LIMIT 50;
```

---

## Step 2: Entity Classification (Deliverable #1)

### Goal
Classify all 636 tables into: **Fact**, **Dimension**, **Bridge/Mapping**, **Operational/Config**, **Unused/Dead**.

### Automated Profiling Queries

```sql
-- Profile all tables: row counts, column counts, freshness
CREATE OR REPLACE TEMPORARY TABLE phase0_entity_profile AS
SELECT
    t.TABLE_NAME,
    t.ROW_COUNT,
    t.BYTES / (1024*1024) AS size_mb,
    t.LAST_ALTERED,
    DATEDIFF('day', t.LAST_ALTERED, CURRENT_TIMESTAMP()) AS days_since_update,
    (SELECT COUNT(*) FROM TENANT_LAKE.INFORMATION_SCHEMA.COLUMNS c
     WHERE c.TABLE_SCHEMA = 'RAW_REAL' AND c.TABLE_NAME = t.TABLE_NAME) AS column_count
FROM TENANT_LAKE.INFORMATION_SCHEMA.TABLES t
WHERE t.TABLE_SCHEMA = 'RAW_REAL'
  AND t.TABLE_TYPE = 'BASE TABLE';

-- Identify likely dimensions (low row count, low change frequency)
SELECT TABLE_NAME, ROW_COUNT, column_count, days_since_update,
    CASE
        WHEN ROW_COUNT < 1000 AND days_since_update > 30 THEN 'CONFIG/LOOKUP'
        WHEN ROW_COUNT < 100000 AND column_count < 20 THEN 'LIKELY DIMENSION'
        WHEN ROW_COUNT > 1000000 THEN 'LIKELY FACT'
        ELSE 'REVIEW'
    END AS classification_hint
FROM phase0_entity_profile
ORDER BY classification_hint, ROW_COUNT DESC;
```

```sql
-- Cross-reference with Access History: which tables are actually queried?
SELECT
    obj.value:objectName::STRING AS table_name,
    COUNT(*) AS query_count,
    MAX(query_start_time) AS last_queried
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
    LATERAL FLATTEN(base_objects_accessed) obj
WHERE obj.value:objectName::STRING LIKE '%RAW_REAL%'
  AND query_start_time > DATEADD('day', -90, CURRENT_TIMESTAMP())
GROUP BY 1
ORDER BY query_count DESC;
```

```sql
-- Find tables NEVER queried (strong "operational only" signal)
SELECT p.TABLE_NAME, p.ROW_COUNT, p.size_mb
FROM phase0_entity_profile p
WHERE p.TABLE_NAME NOT IN (
    SELECT SPLIT_PART(obj.value:objectName::STRING, '.', 3)
    FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY,
        LATERAL FLATTEN(base_objects_accessed) obj
    WHERE obj.value:objectName::STRING LIKE '%RAW_REAL%'
      AND query_start_time > DATEADD('day', -90, CURRENT_TIMESTAMP())
)
ORDER BY p.ROW_COUNT DESC;
```

### Domain Expert Review
After automated classification, schedule a 2-hour working session with ServiceTitan's analytics engineering team to:
1. Validate automated classifications
2. Identify tables with misleading row counts (e.g., high-row config tables, low-row critical facts)
3. Map tables to business domains (Jobs, Invoicing, Membership, Payroll, etc.)
4. Identify relationships between tables (foreign keys, business logic joins)

---

## Step 3: Performance Baseline (Deliverable #5)

### Goal
Measure current ThoughtSpot query performance to establish the "before" for success criteria.

```sql
-- P50, P95, P99 query execution times for ThoughtSpot queries
SELECT
    PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY total_elapsed_time/1000) AS p50_seconds,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY total_elapsed_time/1000) AS p95_seconds,
    PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY total_elapsed_time/1000) AS p99_seconds,
    COUNT(*) AS total_queries,
    AVG(compilation_time/1000) AS avg_compile_seconds,
    AVG(execution_time/1000) AS avg_exec_seconds
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE warehouse_name IN ('THOUGHTSPOT_WH', '%TS%')  -- adjust to actual WH name
  AND start_time > DATEADD('day', -30, CURRENT_TIMESTAMP())
  AND execution_status = 'SUCCESS';
```

```sql
-- Identify worst-performing queries (compilation time breakdown)
SELECT
    query_id,
    query_text,
    total_elapsed_time/1000 AS total_seconds,
    compilation_time/1000 AS compile_seconds,
    execution_time/1000 AS exec_seconds,
    rows_produced,
    partitions_scanned,
    partitions_total
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE warehouse_name IN ('THOUGHTSPOT_WH', '%TS%')
  AND start_time > DATEADD('day', -30, CURRENT_TIMESTAMP())
  AND execution_status = 'SUCCESS'
ORDER BY total_elapsed_time DESC
LIMIT 50;
```

```sql
-- View chain depth analysis: how deep are the view dependencies?
SELECT
    referencing_object_name AS view_name,
    referenced_object_name AS source_object,
    referenced_object_domain
FROM SNOWFLAKE.ACCOUNT_USAGE.OBJECT_DEPENDENCIES
WHERE referencing_database = 'TENANT_LAKE'
  AND referencing_schema = 'RAW_REAL'
  AND referencing_object_domain = 'VIEW'
ORDER BY referencing_object_name;
```

### Key Metrics to Capture
- Current P99 execution time (target: reduce from ~60s to <30s)
- Average compilation time (this is the view-chain tax)
- Top 20 slowest queries (these become the "before" for Phase 1 comparison)
- View chain depth (how many layers of views does a typical query traverse?)

---

## Step 4: ThoughtSpot Worksheet Inventory (Deliverable #3)

### What to Capture

| Field | Why |
|-------|-----|
| Worksheet name | Inventory |
| Source tables/views referenced | Maps to Gold layer migration targets |
| Join logic defined | Must be preserved in semantic layer |
| Calculated fields / formulas | Business logic to migrate |
| Usage (query count, users) | Prioritize high-traffic worksheets |
| Filters / row-level security | Tenant isolation requirements |

### How
- Export ThoughtSpot TML (ThoughtSpot Modeling Language) for all worksheets
- Cross-reference with Snowflake Access History to identify which worksheets drive the most queries
- Prioritize: worksheets with highest usage become Phase 1 migration targets

---

## Step 5: MetricFlow Metric Catalog (Deliverable #4)

### What to Capture

| Field | Why |
|-------|-----|
| Metric name | Inventory of business KPIs |
| Metric definition (SQL) | Must be preserved in Gold layer or semantic view |
| Dimensions available | Informs star schema dimension design |
| Source table(s) | Maps metric to RAW_REAL entity |
| Grain | Determines fact table grain |
| Filters / where clauses | Business logic to preserve |

### How
- Pull the MetricFlow YAML definitions from their dbt project
- Catalog all `metrics:` and `semantic_models:` definitions
- Map each metric to its source table(s) in RAW_REAL
- This directly informs which tables must be in the Gold layer and at what grain

---

## Step 6: Domain ERD & Star Schema Design (Deliverable #2)

### Process
1. Group classified entities by business domain:
   - **Jobs & Dispatch** — JOBS, JOB_TYPES, TECHNICIANS, LOCATIONS, JOB_RESCHEDULED_LOG
   - **Invoicing & Payments** — INVOICES, INVOICE_ITEMS, PAYMENTS
   - **Membership & Agreements** — SERVICE_AGREEMENTS, CUSTOMER_MEMBERSHIP
   - **Payroll** — GROSS_PAY_ITEMS, EMPLOYEES
   - **Procurement** — PURCHASE_ORDERS
   - **Customer** — CUSTOMERS, LOCATIONS, EQUIPMENT

2. Define fact tables (one per grain):
   - `FACT_JOBS` — grain: one row per job
   - `FACT_INVOICE_ITEMS` — grain: one row per invoice line item
   - `FACT_PAYMENTS` — grain: one row per payment transaction
   - `FACT_PAY_ITEMS` — grain: one row per technician pay line item
   - (additional facts from classification)

3. Define conformed dimensions:
   - `DIM_CUSTOMERS` — SCD2
   - `DIM_EMPLOYEES` / `DIM_TECHNICIANS` — SCD2
   - `DIM_LOCATIONS` — SCD2
   - `DIM_BUSINESS_UNITS` — SCD2
   - `DIM_JOB_TYPES` — Type 1 (reference data)
   - `DIM_DATE` — standard date dimension (generated, not from source)

4. Define surrogate key strategy:
   ```
   SK = HASH(_TENANT_ID || '|' || NATURAL_KEY)
   ```
   Every Gold table gets `_TENANT_ID` as a partition/cluster key for RLS performance.

5. Document the ERD and present for sign-off.

---

## Step 7: Semantic Layer Tool Decision (Deliverable #6)

### Decision Inputs (gathered in Steps 4-5)
- How many metrics exist in MetricFlow? (effort to migrate)
- How many ThoughtSpot worksheets exist? (effort to repoint)
- Does ServiceTitan want Cortex Analyst? (drives toward Snowflake Semantic Views)
- Does ServiceTitan plan to stay on ThoughtSpot long-term?

### Decision Meeting Agenda
1. Present findings from metric catalog and worksheet inventory
2. Demo Cortex Analyst on a prototype Gold layer table
3. Walk through `03-SEMANTIC-LAYER-OPTIONS.md` trade-offs
4. Get decision or narrow to 2 options for POC

---

## Step 8: Phase 1 Detailed Plan (Deliverable #7)

### What the Plan Covers
- Prioritized build order (which facts/dimensions first)
- Sprint-by-sprint breakdown
- Staffing requirements (Evolv vs ServiceTitan responsibilities)
- Success criteria checkpoints
- Risk register

### Prioritization Criteria
1. **Highest query volume** — Gold layer tables that eliminate the most ThoughtSpot pain
2. **Simplest joins** — start with straightforward 1:1 dimensions before complex bridges
3. **Highest business value** — revenue and job metrics likely first (exec visibility)

---

## Timeline Structure

| Week | Activity | Output |
|------|----------|--------|
| Week 1 | Access setup, entity profiling, performance baseline | Profile table, baseline metrics |
| Week 2 | ThoughtSpot audit, MetricFlow catalog, domain mapping | Worksheet inventory, metric catalog |
| Week 3 | Star schema design, semantic layer decision workshop | Draft ERD, tool recommendation |
| Week 4 | Phase 1 plan, sign-off | SOW-ready Phase 1 plan |

---

## Tools / Resources Needed

| Tool | Purpose |
|------|---------|
| Snowflake (ACCOUNTADMIN or SECURITYADMIN for ACCOUNT_USAGE) | Profiling, performance analysis |
| ThoughtSpot Admin | Worksheet export, TML access |
| dbt project repo | MetricFlow YAML definitions |
| ERD tool (dbdiagram.io, Lucidchart, or draw.io) | Domain model visualization |
| This repo | Living documentation throughout Phase 0 |
