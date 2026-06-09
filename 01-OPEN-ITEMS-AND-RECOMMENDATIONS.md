# Open Items & Recommendations

Answers and guidance for every open question in the ServiceTitan EDM scope document.

---

## 1. Semantic Layer Tool Decision

**Question:** ThoughtSpot Worksheets directly on Gold, Snowflake Semantic Views, or ThoughtSpot's native dbt MetricFlow integration?

### Recommendation: Snowflake Semantic Views

**Why:**
- **Single source of truth** — the semantic model lives in Snowflake, not locked inside ThoughtSpot. Any consumer (Cortex Analyst, ad-hoc SQL, other BI tools) gets the same metrics and join logic.
- **Cortex Analyst integration** — ServiceTitan gets natural-language querying for free on top of the Gold layer. Execs ask questions in English; Cortex Analyst generates SQL against the semantic view.
- **Tool-agnostic** — if ServiceTitan ever moves off ThoughtSpot (or adds a second BI tool), the semantic layer doesn't have to be rebuilt.
- **Version-controlled** — Semantic Views are defined in YAML, stored in Git, deployed via CI/CD. Full audit trail.
- **No additional licensing** — included in Snowflake; no MetricFlow infrastructure to manage.

**Trade-off:** ThoughtSpot Worksheets give ThoughtSpot-specific optimizations (search indexing, SpotIQ). Hybrid approach is possible: Snowflake Semantic Views as the canonical definition, ThoughtSpot Worksheets generated from it for TS-specific features.

**Action for Phase 0:** Audit the MetricFlow metric catalog. Count metrics, dimensions, and join paths. Assess effort to migrate definitions into Snowflake Semantic View YAML.

---

## 2. Entity Classification (636 Tables)

**Question:** How many of the 636 CDC task targets are analytics-relevant vs operational/config?

### Recommendation: Automated Profiling + Domain Expert Review

**Why Snowflake makes this fast:**
- Run `INFORMATION_SCHEMA` queries to get row counts, last-modified timestamps, and column counts for all 636 tables in minutes
- Use `APPROX_COUNT_DISTINCT` on key columns to identify low-cardinality config/lookup tables vs high-cardinality transactional facts
- Cross-reference with ThoughtSpot worksheet audit — any table already queried by TS is analytics-relevant by definition
- Use Access History (`SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY`) to find tables that are never queried — strong signal for "operational only"

**Expected outcome:** Most CDC pipelines exist for operational sync (app database replication). Typical analytics-relevant percentage is 15-25% of total entities. For ServiceTitan, the 17 tables already identified in the scope doc are likely the core; expect 50-80 additional tables for supporting dimensions and edge-case facts.

**Action for Phase 0:** Run the profiling queries in `04-PHASE-0-PROCESS.md`. Deliver a classified entity catalog as the first Phase 0 artifact.

---

## 3. Tenant Isolation Model

**Question:** Is row-level security on the Gold layer required, or does ThoughtSpot handle isolation at the application layer?

### Recommendation: Snowflake Row Access Policies (RLS)

**Why:**
- **Defense in depth** — even if ThoughtSpot filters by tenant, the data layer enforces isolation. A misconfigured worksheet or ad-hoc SQL cannot leak cross-tenant data.
- **Zero-trust principle** — multi-tenant SaaS data demands platform-level enforcement, not application-trust.
- **Simple implementation** — a single Row Access Policy on `_TENANT_ID` applied to all Gold layer tables. One policy, one mapping table.
- **No performance penalty** — Row Access Policies are pushed into the query plan as a predicate filter. With clustering on `_TENANT_ID`, scan pruning is excellent.
- **Compliance-ready** — auditors can inspect the policy definition directly; no need to trust ThoughtSpot's application logic.

**Implementation pattern:**

```sql
CREATE OR REPLACE ROW ACCESS POLICY tenant_isolation
AS (_tenant_id VARCHAR) RETURNS BOOLEAN ->
  _tenant_id IN (
    SELECT tenant_id FROM governance.tenant_role_mapping
    WHERE role_name = CURRENT_ROLE()
  );

ALTER TABLE tenant_lake.dimensional.dim_customers
  ADD ROW ACCESS POLICY tenant_isolation ON (_tenant_id);
```

**Action for Phase 0:** Confirm with ServiceTitan whether ThoughtSpot connects with per-tenant roles or a single service account. This determines the mapping table design.

---

## 4. SCD Type 2 Historical Depth

**Question:** Is point-in-time reporting required? How far back must history be available?

### Recommendation: Start SCD2 from Gold Layer Go-Live + Backfill Window

**Why:**
- RAW_REAL is SCD Type 1 (destructive overwrites). Historical state is lost by design in the source.
- Snowflake Time Travel provides up to 90 days of historical state on RAW_REAL tables. This is the maximum backfill window without external history.
- The pragmatic approach: begin SCD2 capture from Day 1 of the Gold layer pipeline. History accumulates going forward.
- If ServiceTitan needs deeper history, check whether the Kafka CDC topic retains historical events (common retention: 7-30 days). Those events contain before/after states that can seed SCD2.

**Implementation pattern:**

```sql
-- Insert-only SCD2 pattern using MERGE
MERGE INTO dimensional.dim_customers AS target
USING (SELECT * FROM raw_real.customers) AS source
ON target.surrogate_key = source.surrogate_key
   AND target.is_current = TRUE
WHEN MATCHED AND target.hash_diff != source.hash_diff THEN
  UPDATE SET is_current = FALSE, valid_to = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN
  INSERT (surrogate_key, ..., is_current, valid_from, valid_to)
  VALUES (source.surrogate_key, ..., TRUE, CURRENT_TIMESTAMP(), NULL);
```

**Action for Phase 0:** Query Time Travel to assess available history depth. Check Kafka topic retention with ServiceTitan's data engineering team.

---

## 5. Orchestration Preference

**Question:** Does ServiceTitan have an existing orchestration standard that the Gold layer build must integrate with?

### Recommendation: Dynamic Tables (primary) with Tasks for edge cases

See `02-ORCHESTRATION-COMPARISON.md` for the full comparison. Summary:

**Why Dynamic Tables for this use case:**
- The Gold layer is a series of SQL transformations from RAW_REAL — exactly what Dynamic Tables are built for
- Declarative: define the query, set the target lag (`1 minute`), Snowflake handles the rest
- No DAG to manage, no scheduler to operate, no orchestration infrastructure
- Automatic incremental refresh — only processes changed rows
- Built-in monitoring via `DYNAMIC_TABLE_REFRESH_HISTORY()`
- Meets the < 1 minute refresh SLA natively

**When to use Tasks instead:** Non-SQL steps (Python UDFs, external API calls, complex conditional logic). Likely needed for data quality validation jobs that run post-refresh.

**Action for Phase 0:** Confirm ServiceTitan doesn't have an Airflow/dbt Cloud investment they want to leverage. If they do, the Gold layer can still use Dynamic Tables with dbt managing the semantic/test layer on top.
