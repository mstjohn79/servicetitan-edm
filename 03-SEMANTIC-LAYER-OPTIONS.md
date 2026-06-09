# Semantic Layer Options

Evaluating semantic layer tooling for the ServiceTitan Gold layer. The semantic layer defines metrics, dimensions, join logic, and business definitions that consumers (ThoughtSpot, Cortex Analyst, ad-hoc SQL) query against.

---

## Decision Matrix

| Criteria | Snowflake Semantic Views | ThoughtSpot Worksheets | dbt MetricFlow |
|----------|------------------------|----------------------|----------------|
| **Where definitions live** | Snowflake (YAML → DDL) | ThoughtSpot platform | dbt project (YAML) |
| **Consumer reach** | Any Snowflake consumer (Cortex Analyst, BI tools, SQL, apps) | ThoughtSpot only | dbt Cloud + limited integrations |
| **Natural language queries** | Yes (Cortex Analyst) | Yes (ThoughtSpot Search) | No |
| **Version control** | Native (YAML in Git) | Export/import only | Native (YAML in Git) |
| **CI/CD** | Standard Snowflake deployment | ThoughtSpot REST API | dbt Cloud CI |
| **Multi-tool support** | Yes — tool-agnostic | No — ThoughtSpot locked | Partial (dbt Semantic Layer API) |
| **Metric consistency** | Enforced at platform level | Per-worksheet definitions (can diverge) | Enforced within dbt |
| **Join logic** | Declared in semantic model | Per-worksheet joins | Declared in semantic model |
| **Additional cost** | Included in Snowflake | Included in ThoughtSpot license | dbt Cloud Business tier required |
| **Maturity** | GA (2024+) | Mature (years in production) | GA but evolving |
| **Migration effort from current MetricFlow** | Medium (re-define in YAML) | Low (worksheets already exist?) | Low (already MetricFlow) |

---

## Option 1: Snowflake Semantic Views (Recommended)

### What It Is
A Snowflake object (defined in YAML, deployed via DDL) that declares tables, columns, dimensions, measures, time dimensions, and join relationships. Consumers query the semantic view; Snowflake resolves it to optimized SQL.

### Why It Fits ServiceTitan

1. **Universal access** — ThoughtSpot, Cortex Analyst, ad-hoc SQL users, and any future BI tool all query the same definitions. No "ThoughtSpot says X but the SQL says Y" problem.
2. **Cortex Analyst unlocked** — executives and non-technical users get natural-language data access for free. "What was revenue by business unit last quarter?" just works.
3. **Single governance point** — one place to define what "revenue" means, how tables join, which dimensions are valid. Data governance team can audit one artifact.
4. **Gold layer alignment** — the semantic view sits directly on `TENANT_LAKE.DIMENSIONAL`. Clean separation: Gold = physical tables, Semantic View = logical business model.
5. **No platform lock-in** — if ServiceTitan evaluates Sigma, Tableau, or any other tool later, the semantic layer doesn't have to be rebuilt.

### Example

```yaml
name: servicetitan_jobs
tables:
  - name: fact_jobs
    base_table:
      database: TENANT_LAKE
      schema: DIMENSIONAL
      table: FACT_JOBS
    dimensions:
      - name: job_status
        expr: STATUS
        data_type: VARCHAR
      - name: business_unit
        expr: BUSINESS_UNIT_NAME
        data_type: VARCHAR
    time_dimensions:
      - name: completed_date
        expr: COMPLETED_ON
        data_type: TIMESTAMP
    measures:
      - name: total_revenue
        expr: SUM(TOTAL_AMOUNT)
        data_type: NUMBER
      - name: job_count
        expr: COUNT(*)
        data_type: NUMBER
    relationships:
      - name: to_customer
        target: dim_customers
        join_type: left
        condition: fact_jobs.customer_sk = dim_customers.customer_sk
```

### Trade-offs
- ThoughtSpot has its own search optimization (SpotIQ, TML) that only works with native worksheets
- Semantic Views are newer — some edge cases may require workarounds
- ServiceTitan's existing MetricFlow definitions need to be re-expressed in Snowflake YAML format

---

## Option 2: ThoughtSpot Worksheets

### What It Is
ThoughtSpot's native semantic layer. Worksheets define which tables/columns are searchable, how they join, and what formulas/aggregations are available.

### Why It Could Fit

1. **Already invested** — ServiceTitan already uses ThoughtSpot. Worksheets may already exist on the current view-chain architecture. Migrating worksheets to point at Gold layer tables is the lowest-effort path.
2. **ThoughtSpot-optimized** — SpotIQ, search suggestions, and AI-driven analytics work best with native worksheets.
3. **Mature** — well-understood, well-documented, production-proven.

### Why It Falls Short

1. **ThoughtSpot-only** — any consumer outside ThoughtSpot (data science notebooks, operational dashboards, Cortex Analyst, SQL analysts) cannot use the semantic definitions.
2. **No Cortex Analyst** — forfeits natural-language querying via Snowflake's native AI. This is a significant missed value-add.
3. **Governance gap** — metric definitions live inside ThoughtSpot, not alongside the data. Auditing requires ThoughtSpot access.
4. **Lock-in** — if ServiceTitan evaluates alternatives to ThoughtSpot, the semantic layer must be rebuilt.
5. **Divergence risk** — multiple worksheets can define the same metric differently. No platform-level enforcement of consistency.

### Best For
Quick wins. Point existing worksheets at Gold layer tables for immediate performance improvement while building the Snowflake Semantic View in parallel.

---

## Option 3: dbt MetricFlow

### What It Is
dbt's semantic layer. Metrics, dimensions, and entities are defined in YAML within the dbt project. The dbt Semantic Layer API serves metric queries to integrations.

### Why It Could Fit

1. **Already in use** — ServiceTitan currently uses MetricFlow. Migration effort is lowest if they stay on it.
2. **Testing built-in** — dbt tests validate metric definitions alongside model tests.
3. **Git-native** — full version control and CI/CD.
4. **ThoughtSpot integration** — ThoughtSpot has a native dbt MetricFlow connector.

### Why It Falls Short

1. **Limited consumer reach** — only tools with dbt Semantic Layer API integration can query metrics. Ad-hoc SQL users are excluded.
2. **No Cortex Analyst** — same gap as ThoughtSpot worksheets. Natural-language queries not available.
3. **Additional infrastructure** — requires dbt Cloud Business tier ($$$) to serve the Semantic Layer API.
4. **Performance concern** — MetricFlow compiles metrics to SQL at query time. This is the exact view-chain compilation problem ServiceTitan is trying to eliminate. The Gold layer mitigates this, but the compilation overhead remains.
5. **Redundancy** — if the Gold layer is pre-materialized (which it will be), MetricFlow's query-time compilation adds latency without adding value. The star schema already embodies the metric logic.

### Best For
Teams deeply invested in dbt who want metrics-as-code and already have MetricFlow definitions. Less compelling when the Gold layer already materializes the business logic.

---

## Recommendation

### Primary: Snowflake Semantic Views
Build the canonical semantic model in Snowflake. All consumers (ThoughtSpot, Cortex Analyst, SQL) get consistent definitions.

### Transitional: ThoughtSpot Worksheets
Keep existing worksheets but repoint them at Gold layer tables for immediate performance wins. Migrate definitions into Snowflake Semantic Views over time.

### Migration Path

```
Phase 0:  Audit MetricFlow catalog → document all metrics/dimensions
Phase 1:  Build Gold layer → ThoughtSpot Worksheets point at Gold (immediate perf win)
Phase 1+: Define Snowflake Semantic Views on Gold layer
Phase 2:  ThoughtSpot queries via Semantic Views; Cortex Analyst enabled
Phase 2+: Deprecate standalone worksheets where Semantic Views cover the use case
```

This gives ServiceTitan immediate value (Phase 1 perf improvement) while building toward the strategic end-state (universal semantic layer).
