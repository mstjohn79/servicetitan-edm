# Snowflake Value Map

Every requirement from the ServiceTitan scope doc mapped to the Snowflake feature that delivers it, with a concise "why this works" explanation.

---

## Gold Layer Materialization

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| Pre-materialized star schema | **Dynamic Tables** | Define the transform as SQL, set `TARGET_LAG = '1 minute'`. Snowflake auto-materializes and refreshes incrementally. No ETL code to write or maintain. |
| Incremental refresh < 1 minute | **Dynamic Tables (target lag)** | Native micro-batch incremental. Only processes rows that changed since last refresh. Sub-minute latency is a first-class config parameter, not a custom engineering effort. |
| End-to-end freshness < 5 minutes | **Dynamic Table chaining** | DT → DT dependencies auto-resolve. Bronze → Gold chain stays within 5 minutes without manual orchestration. Monitor via `DYNAMIC_TABLE_REFRESH_HISTORY()`. |
| Eliminate view-chain compile time | **Physical tables (DTs materialize)** | Views compile on every query. Dynamic Tables produce physical tables. ThoughtSpot hits real tables — no compilation penalty. This directly solves the #1 pain point. |

---

## SCD Type 2 History

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| SCD2 across Gold layer | **Streams + MERGE** or **Dynamic Tables with MERGE** | Streams capture row-level changes from RAW_REAL (inserts, updates, deletes). MERGE applies the SCD2 insert-only pattern. Change detection is free — no triggers, no timestamps to manage. |
| Point-in-time reporting | **Time Travel + SCD2** | Time Travel gives 90-day instant replay on any table. Combined with SCD2 flags (`is_current`, `valid_from`, `valid_to`), analysts can query any historical state. |
| Insert-only pattern from SCD1 source | **Streams** | Streams detect what changed in the SCD1 source, even though the source overwrites. The stream captures the delta between consumption points. |

---

## Multi-Tenant Architecture

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| Tenant isolation (row-level security) | **Row Access Policies** | One policy definition, applied to all Gold tables. `_TENANT_ID` filtering is pushed into the query plan — no application trust required. Auditable, declarative, zero-code. |
| Multi-tenant surrogate keys | **HASH() function** | `HASH(_TENANT_ID, NATURAL_KEY)` produces globally unique surrogate keys. Deterministic, collision-resistant, no sequence management across tenants. |
| Tenant-aware clustering | **Clustering Keys** | Cluster Gold tables on `(_TENANT_ID, <primary_dimension>)`. Query pruning ensures a tenant's query only scans their data partitions. Dramatic scan reduction for large tables. |
| Policy auditing | **POLICY_REFERENCES() + ACCESS_HISTORY** | Governance team can query which policies are applied where, and see exactly who accessed which rows. Full audit trail without custom logging. |

---

## Query Performance

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| P99 < 30 seconds | **Materialized Gold layer + clustering** | Eliminates view compilation entirely. Clustering on common filter columns (tenant, date, business unit) reduces scan to relevant micro-partitions only. |
| Search optimization | **Search Optimization Service** | For equality and IN-list predicates on high-cardinality columns (job_id, customer_id). Point lookups become sub-second without indexes to manage. |
| Warehouse auto-scaling | **Multi-cluster warehouses** | ThoughtSpot drives concurrent queries from many users. Multi-cluster auto-scales horizontally — no query queuing during peak hours. |
| Query acceleration | **Query Acceleration Service** | For queries that scan large amounts of data but return small results (e.g., "total revenue for tenant X last month"). Offloads scan work to on-demand compute. |
| Compile time elimination | **Physical tables replace views** | The scope doc identifies view-chain compilation as the #1 performance problem. Gold layer tables = zero compilation overhead. This is the core architectural fix. |

---

## Semantic Layer

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| Enterprise metric definitions | **Semantic Views** | Metrics, dimensions, join logic, and business definitions in one YAML-driven Snowflake object. One source of truth for all consumers. |
| Natural language analytics | **Cortex Analyst** | Users ask questions in English. Cortex Analyst generates SQL against the Semantic View. Zero-code BI for execs and non-technical users. |
| Self-service analytics at scale | **Semantic Views + Cortex Analyst** | Analysts don't need to know table structures or join logic. The semantic layer abstracts physical complexity. Combined with Cortex Analyst, anyone can query the Gold layer. |
| ThoughtSpot integration | **Semantic Views (or direct Gold layer access)** | ThoughtSpot can query Gold layer tables directly (fastest path) or go through Semantic Views. Either way, performance improves immediately. |

---

## Data Quality & Governance

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| Gold vs RAW_REAL accuracy (0.01%) | **Data Metric Functions** | Define row-count and checksum metrics that run automatically. Alert when Gold diverges from source beyond threshold. No custom validation framework needed. |
| Lineage tracking | **ACCESS_HISTORY + OBJECT_DEPENDENCIES** | Snowflake tracks column-level lineage automatically. See exactly which RAW_REAL columns feed which Gold tables. No external lineage tool required. |
| Data classification | **Tag-based governance** | Tag columns as PII, PHI, financial, etc. Policies can reference tags — apply masking or access rules by classification, not by individual column. |
| Quality monitoring | **Alerts + Tasks** | Schedule quality checks (row counts, null rates, freshness) as Tasks. Alert via email/webhook when thresholds are breached. |

---

## Orchestration & Operations

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| Pipeline orchestration | **Dynamic Tables (declarative)** | No orchestrator needed. Define transforms, set lag, done. Snowflake handles scheduling, dependencies, retries, and failure recovery. |
| Monitoring & alerting | **DYNAMIC_TABLE_REFRESH_HISTORY + Alerts** | Built-in refresh history view shows lag, duration, and failures. Pair with Snowflake Alerts for Slack/email notification on SLA breach. |
| Cost management | **Resource Monitors + warehouse sizing** | Cap spend per warehouse. Right-size the refresh warehouse based on actual DT refresh compute consumption. Predictable cost model. |
| CI/CD deployment | **Snowflake CLI + Git integration** | DDL for Dynamic Tables, Semantic Views, and policies lives in Git. Deploy via `snow sql` or Snowflake CLI in CI/CD pipeline. |

---

## Security & Compliance

| Requirement | Snowflake Feature | Why |
|-------------|-------------------|-----|
| Tenant data isolation | **Row Access Policies** | Platform-enforced, not application-trusted. Every query — BI tool, ad-hoc SQL, API — is filtered. No data leakage path. |
| Access auditing | **ACCESS_HISTORY** | Every query, every column accessed, every user — logged automatically. 365-day retention. No custom audit infrastructure. |
| Encryption | **Always-on encryption (AES-256)** | Data at rest and in transit is encrypted by default. No configuration needed. Meets SOC 2, HIPAA, PCI requirements. |
| Role-based access | **RBAC + database roles** | Standard Snowflake RBAC. Create roles per team (analytics_reader, data_engineer, governance_admin). Assign to Gold layer objects. |

---

## Quick Wins (Immediate Value Before Phase 1 Build)

| Quick Win | How | Impact |
|-----------|-----|--------|
| Cluster RAW_REAL tables on `_TENANT_ID` | `ALTER TABLE ... CLUSTER BY (_TENANT_ID)` | Immediate query scan reduction for tenant-filtered queries |
| Enable Search Optimization on high-cardinality dims | `ALTER TABLE ... ADD SEARCH OPTIMIZATION` | Point lookups (customer_id, job_id) become sub-second |
| Multi-cluster on ThoughtSpot warehouse | `ALTER WAREHOUSE ... MAX_CLUSTER_COUNT = 4` | Eliminate query queuing during peak concurrency |
| Create Cortex Analyst demo on one Gold table | Build one fact + 2 dims as DTs, define Semantic View | Exec demo of the end-state vision — sells Phase 1 |

---

## Architecture Summary Diagram

```
                    ┌─────────────────────────────────┐
                    │          CONSUMERS               │
                    │  ThoughtSpot │ Cortex │ SQL/Apps  │
                    └───────────────┬──────────────────┘
                                    │
                    ┌───────────────┴──────────────────┐
                    │     SNOWFLAKE SEMANTIC VIEWS      │
                    │  Metrics, Dims, Joins, KPIs       │
                    └───────────────┬──────────────────┘
                                    │
                    ┌───────────────┴──────────────────┐
                    │        GOLD LAYER                 │
                    │  TENANT_LAKE.DIMENSIONAL          │
                    │  Dynamic Tables (star schema)     │
                    │  ┌────────┐  ┌─────────────────┐ │
                    │  │DIM_*   │  │FACT_*            │ │
                    │  │SCD2    │  │Incremental       │ │
                    │  │Clustered│  │< 1 min refresh  │ │
                    │  └────────┘  └─────────────────┘ │
                    │  Row Access Policy on _TENANT_ID  │
                    └───────────────┬──────────────────┘
                                    │
                    ┌───────────────┴──────────────────┐
                    │        BRONZE LAYER               │
                    │  TENANT_LAKE.RAW_REAL             │
                    │  636 CDC-merged tables (SCD1)     │
                    │  Fed by Kafka CDC pipeline        │
                    │  (unchanged)                      │
                    └──────────────────────────────────┘
```
