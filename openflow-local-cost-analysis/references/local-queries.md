# Customer-local queries for Openflow cost analysis

All queries run in the customer account against `SNOWFLAKE.ACCOUNT_USAGE` (AU), with optional
`SNOWFLAKE.ORGANIZATION_USAGE` (OU) and `SHOW` commands.

**Placeholders** (substitute at runtime): `{window_days}` (default 30), `{service_users}` and
`{openflow_warehouses}` (quoted, comma-separated lists from §1b), `{runtime_key_users}` (quoted
`'runtime-<key>'` list from §1a), `{warehouse_name}`,
`{destination_dbs}` (quoted list), `{target_table}` (fully-qualified), `{rate_per_credit}`.

**Session setup (run first, every time):**

```sql
ALTER SESSION SET TIMEZONE = 'UTC';
USE ROLE <role_with_snowflake_db_access>;   -- e.g. ACCOUNTADMIN or a USAGE_VIEWER role
USE WAREHOUSE <small_wh>;                   -- an XS warehouse is enough
```

**Window convention:** cost queries use complete UTC days:
`start_time >= DATEADD('day', -{window_days}, CURRENT_DATE()) AND start_time < CURRENT_DATE()`.
Use the same window in every §2 query. The §3 lookbacks (3d / 7d / 14d) are separate,
purpose-specific defaults. Override them only if the user asks.

**Units:** `QUERY_HISTORY` times are **milliseconds** (`/1e3` → s, `/3.6e6` → h). Bytes → GiB is
`/POW(1024,3)`.

---

## §0 Context and access probe (RUN FIRST)

```sql
SELECT CURRENT_ACCOUNT() AS account_locator, CURRENT_ACCOUNT_NAME() AS account_name,
       CURRENT_ORGANIZATION_NAME() AS org_name, CURRENT_REGION() AS region,
       CURRENT_ROLE() AS role, CURRENT_USER() AS user_name;
```

Probe each source; record which succeed. `query_history` and `metering` are **mandatory**: if
either fails, stop and report the missing grant. For the optional sources, a failure means "skip
that module and say so", not "zero cost".

```sql
SELECT 'query_history' AS src, COUNT(*) AS n FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE start_time >= DATEADD('hour',-1,CURRENT_TIMESTAMP());
SELECT 'metering' AS src, COUNT(*) AS n FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
  WHERE start_time >= DATEADD('day',-1,CURRENT_TIMESTAMP());
SELECT 'attribution' AS src, COUNT(*) AS n FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
  WHERE start_time >= DATEADD('day',-2,CURRENT_TIMESTAMP());
SELECT 'openflow_usage' AS src, COUNT(*) AS n FROM SNOWFLAKE.ACCOUNT_USAGE.OPENFLOW_USAGE_HISTORY
  WHERE start_time >= DATEADD('day',-7,CURRENT_TIMESTAMP());
SELECT 'currency' AS src, COUNT(*) AS n FROM SNOWFLAKE.ORGANIZATION_USAGE.USAGE_IN_CURRENCY_DAILY
  WHERE usage_date >= DATEADD('day',-7,CURRENT_DATE());
```

---

## §1 Connector, runtime, service user, warehouses, write pattern

**1a. Openflow runtimes + deployment model (current).**

```sql
SHOW OPENFLOW RUNTIMES;                 -- if supported/visible to this role
-- Fallback/cross-check: which Openflow services billed in the last 30 days
SELECT service_type, entity_type, name, SUM(credits_used) AS credits,
       MIN(start_time)::DATE AS first_d, MAX(start_time)::DATE AS last_d
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE service_type IN ('OPENFLOW_COMPUTE_SNOWFLAKE','OPENFLOW_COMPUTE_BYOC')
  AND start_time >= DATEADD('day',-30,CURRENT_DATE())
GROUP BY 1,2,3 ORDER BY credits DESC;
-- OPENFLOW_COMPUTE_SNOWFLAKE → Snowflake-hosted deployment (NAME = compute pool)
-- OPENFLOW_COMPUTE_BYOC      → BYOC deployment (NAME = runtime)
```

Mapping keys from `SHOW OPENFLOW RUNTIMES`:
- `key` → the runtime's SQL service user is `runtime-<key>` (e.g. key `mssql2-cdc` →
  `runtime-mssql2-cdc`). Use it to cross-check the §1b result.
- `node_type` (SMALL / MEDIUM / …) → on older layouts, the shared pool
  `INTERNAL_OPENFLOW_<n>_<node_type>` that hosts it. Newer layouts put every runtime in one
  `INTERNAL_OPENFLOW_<n>_RUNTIME` pool (see §2e-drill).
- `status` → SUSPENDED / TERMINATED runtimes shouldn't accrue new pool hours.

**1b. Find Openflow's SQL by evidence (tag + journal-merge signature).**
Openflow CDC merges carry the query tag `{"application":"SNOWFLAKE_OPENFLOW",...}` on newer
runtimes, and their SQL has a recognizable shape (`MERGE INTO ... USING (WITH JOURNAL_CHANGES AS
...`, `_JOURNAL_` stream names). Use both, so untagged older runtimes are still found:

```sql
SELECT user_name, warehouse_name,
       IFF(TRY_PARSE_JSON(query_tag):"application"::STRING = 'SNOWFLAKE_OPENFLOW','tagged','untagged') AS tag_state,
       COUNT(*) AS queries,
       COUNT_IF(query_type = 'MERGE') AS merges,
       MIN(start_time)::DATE AS first_d, MAX(start_time)::DATE AS last_d
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND (TRY_PARSE_JSON(query_tag):"application"::STRING = 'SNOWFLAKE_OPENFLOW'
       OR (query_type = 'MERGE' AND (query_text ILIKE '%JOURNAL_CHANGES%' OR query_text ILIKE '%\\_JOURNAL\\_%' ESCAPE '\\')))
GROUP BY 1,2,3 ORDER BY queries DESC;
-- → {service_users} = the USER_NAMEs here; {openflow_warehouses} = their WAREHOUSE_NAMEs.
-- Note the tag start date (first_d of 'tagged') in the report.
-- This misses runtimes that issue no MERGE (streaming-only connectors). Also list every
-- `runtime-<key>` user (from §1a keys) so they are found and can be scoped in or out:
SELECT user_name, warehouse_name, COUNT(*) AS queries, ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE()) AND start_time < CURRENT_DATE()
  AND user_name ILIKE 'runtime-%'
GROUP BY 1,2 ORDER BY exec_hours DESC;
```

Then **include all work by those service users**, tagged or not. Not every Openflow statement
is a tagged MERGE (schema DDL, snapshot loads, stream creation, and so on):

```sql
-- 1b-coverage
SELECT user_name, warehouse_name,
       IFF(TRY_PARSE_JSON(query_tag):"application"::STRING = 'SNOWFLAKE_OPENFLOW','tagged','untagged') AS tag_state,
       query_type, COUNT(*) AS queries,
       ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours,
       ROUND(SUM(credits_used_cloud_services),2) AS cs_credits_gross
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
  AND user_name IN ({service_users})
GROUP BY 1,2,3,4 ORDER BY exec_hours DESC NULLS LAST;
```

If nothing matches (BYOC with no tags, unusual SQL), ask the user for the connector's service
user or destination database. If they can't say, list all warehouses (§2a) and state that
attribution is unconfirmed. Do not infer Openflow from warehouse names.

**1b-runtime-users. Catch runtimes that issue no MERGE.** Streaming-only and batch runtimes
(Kinesis, Kafka, …) have no tagged MERGE, so 1b misses them. Always union in the
`runtime-<key>` users from §1a:

```sql
SELECT user_name, warehouse_name, COUNT(*) AS queries,
       ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours,
       MIN(start_time)::DATE AS first_d, MAX(start_time)::DATE AS last_d
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
  AND user_name IN ({runtime_key_users})      -- 'runtime-' || key for every runtime in §1a
GROUP BY 1,2 ORDER BY exec_hours DESC;
-- Rows with NULL warehouse_name are metadata calls (DESCRIBE, LIST_FILES …) that use no warehouse.
```

**1c. Write pattern + destination databases.**

```sql
SELECT database_name, query_type, COUNT(*) AS n,
       ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-7,CURRENT_DATE())
  AND user_name IN ({service_users})
GROUP BY 1,2 ORDER BY n DESC;
-- MERGE-dominant → CDC module applies. INSERT/COPY → batch. Little SQL but streaming metering → streaming-only.
-- Note: DATABASE_NAME is session context. For the actual target, parse MERGE INTO in §3a.
```

**1d. Warehouse configuration (current).**

```sql
SHOW WAREHOUSES;
SELECT "name", "type", "size", "min_cluster_count", "max_cluster_count", "scaling_policy",
       "auto_suspend", "auto_resume", "enable_query_acceleration", "resource_constraint", "generation",
       "query_throughput_multiplier", "max_query_performance_level"
FROM TABLE(RESULT_SCAN(LAST_QUERY_ID()))
WHERE "name" IN ({openflow_warehouses});
-- Columns vary by release. If one errors, SELECT * and read what is there.
-- Gen2 shows as resource_constraint = 'STANDARD_GEN_2' ("generation" may be NULL).
-- type = 'ADAPTIVE' → size / cluster / auto_suspend are NULL. The warehouse is described by
-- max_query_performance_level (e.g. X-Large) and query_throughput_multiplier instead. The
-- size/cluster resize math does not apply. Use the Adaptive branch in scenario-modeling.md.
```

Configuration history (resizes, policy changes) is not in this output. Use the size actually
seen per query: `QUERY_HISTORY.WAREHOUSE_SIZE` grouped by day.

**1e. Openflow event table (for telemetry ingest attribution).**

```sql
SHOW PARAMETERS LIKE 'EVENT_TABLE' IN ACCOUNT;
-- value = the account's active event table. If the Openflow deployment writes to that same
-- table, it is SHARED with every other producer (UDFs, apps, services). Then its
-- TELEMETRY_DATA_INGEST credits (§2c) are an upper bound for Openflow, not Openflow's cost.
-- Label them PROBABLE and report them separately. If the customer configured a dedicated
-- Openflow event table, confirm its name with them and attribute only that table.
```

---

## §2 Cost breakdown (all use `{window_days}`, default 30)

**2a. Rank ALL warehouses by credits.**

```sql
SELECT warehouse_name,
       ROUND(SUM(credits_used_compute),1)        AS compute_credits,
       ROUND(SUM(credits_used_cloud_services),1) AS cs_credits_gross,
       ROUND(SUM(credits_used),1)                AS total_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
  AND warehouse_id > 0                     -- skip pseudo-warehouses such as CLOUD_SERVICES_ONLY
GROUP BY 1 ORDER BY compute_credits DESC;
-- Mark the {openflow_warehouses} rows. Report every Openflow warehouse, not just the largest.
```

**2a-share. Openflow's share of a SHARED warehouse.** If an Openflow warehouse also runs
non-Openflow work, don't count its whole meter. Use attributed credits when available:

```sql
SELECT warehouse_name,
       ROUND(SUM(IFF(user_name IN ({service_users}), credits_attributed_compute, 0)),2) AS openflow_attributed,
       ROUND(SUM(credits_attributed_compute),2) AS all_attributed
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
  AND warehouse_name IN ({openflow_warehouses})
GROUP BY 1;
-- Openflow compute ≈ metered compute (2a) × openflow_attributed / all_attributed.
-- Attribution excludes idle time and queries ≤ ~100 ms, so scale by the share, not the absolute.
-- Without attribution access: use the share of QUERY_HISTORY.EXECUTION_TIME instead (label PROBABLE).
-- ADAPTIVE warehouses have no rows in QUERY_ATTRIBUTION_HISTORY (observed). Always use the
-- execution-time share for them. A warehouse missing from this result is not zero-cost.
```

**2a-trend. Daily trend for the Openflow warehouses.**

```sql
SELECT DATE_TRUNC('day',start_time) AS d, warehouse_name,
       ROUND(SUM(credits_used_compute),2) AS compute_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND warehouse_name IN ({openflow_warehouses})
GROUP BY 1,2 ORDER BY 1,2;
```

**2b. Cloud services.** Gross per warehouse is in 2a (`cs_credits_gross`). Openflow's gross CS
comes from its own statements:

```sql
SELECT warehouse_name, COUNT(*) AS queries,
       ROUND(SUM(credits_used_cloud_services),2) AS openflow_cs_gross
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
  AND user_name IN ({service_users})
GROUP BY 1 ORDER BY openflow_cs_gross DESC NULLS LAST;
```

**2b-alloc. Openflow's share of BILLED cloud services.** The 10% adjustment applies account-wide
per day, so allocate the billed amount by Openflow's share of daily gross CS:

```sql
WITH of_cs AS (
  SELECT start_time::DATE AS d, SUM(credits_used_cloud_services) AS openflow_cs
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
    AND start_time <  CURRENT_DATE()
    AND user_name IN ({service_users})
  GROUP BY 1
),
acct AS (
  SELECT usage_date AS d,
         SUM(credits_used_cloud_services)       AS acct_cs_gross,
         SUM(credits_adjustment_cloud_services) AS acct_cs_adj      -- negative
  FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_DAILY_HISTORY
  WHERE usage_date >= DATEADD('day',-{window_days},CURRENT_DATE())
    AND usage_date <  CURRENT_DATE()
  GROUP BY 1
)
SELECT ROUND(SUM(o.openflow_cs),2) AS openflow_cs_gross,
       ROUND(SUM(a.acct_cs_gross),2) AS acct_cs_gross,
       ROUND(SUM(a.acct_cs_gross + a.acct_cs_adj),2) AS acct_cs_billed,
       ROUND(SUM((a.acct_cs_gross + a.acct_cs_adj) * o.openflow_cs / NULLIF(a.acct_cs_gross,0)),2) AS openflow_cs_billed
FROM acct a LEFT JOIN of_cs o ON o.d = a.d;
-- Use openflow_cs_billed in the footprint (label HIGHLY LIKELY: proportional allocation).
-- Also compare openflow_cs_gross to Openflow warehouse compute: a high ratio (>30%) means
-- very many small statements, a symptom that scheduled merges would cut.
```

**2c. Snowpipe Streaming, file migration, event-table ingest.**

```sql
-- Streaming compute (per target table / pipe) vs. client charge (NAME contains ':')
SELECT IFF(CONTAINS(name, ':'), 'client', 'compute') AS streaming_cost_type,
       DATE_TRUNC('day',start_time) AS d,
       ROUND(SUM(credits_used),3) AS credits,
       ROUND(SUM(bytes)/POW(1024,3),2) AS gib
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE service_type = 'SNOWPIPE_STREAMING'
  AND start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1,2 ORDER BY 2,1;

-- Per destination table: restrict to Openflow destinations
SELECT database_name, schema_name, name, ROUND(SUM(credits_used),3) AS credits
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE service_type = 'SNOWPIPE_STREAMING' AND NOT CONTAINS(name, ':')
  AND start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1,2,3 ORDER BY credits DESC LIMIT 50;
-- Keep rows whose database_name is in {destination_dbs} (journal tables live there).

-- File migration (streaming files → table storage)
SELECT DATE_TRUNC('day',start_time) AS d, database_name,
       ROUND(SUM(credits_used),3) AS credits
FROM SNOWFLAKE.ACCOUNT_USAGE.SNOWPIPE_STREAMING_FILE_MIGRATION_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1,2 ORDER BY 1,2;

-- Event-table (telemetry) ingest: report SEPARATELY. It is Openflow cost when the table is the
-- Openflow event table (the one the deployment writes its logs and metrics to).
SELECT database_name, schema_name, name, ROUND(SUM(credits_used),3) AS credits,
       ROUND(SUM(bytes)/POW(1024,4),3) AS tib
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE service_type = 'TELEMETRY_DATA_INGEST'
  AND start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1,2,3 ORDER BY credits DESC;
-- Streaming metering can lag up to ~12 h. Make sure the window ends at least a day back.
```

**2d. Automatic clustering on Openflow destination tables.**

```sql
SELECT database_name, schema_name, table_name,
       ROUND(SUM(credits_used),2) AS credits,
       ROUND(SUM(num_bytes_reclustered)/POW(1024,3),1) AS gib_reclustered
FROM SNOWFLAKE.ACCOUNT_USAGE.AUTOMATIC_CLUSTERING_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
  AND database_name IN ({destination_dbs})
GROUP BY 1,2,3 ORDER BY credits DESC;
```

**2e. Openflow runtime / platform compute (separate bucket, easy to miss).**

```sql
SELECT service_type, ROUND(SUM(credits_used),1) AS credits
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE service_type IN ('OPENFLOW_COMPUTE_SNOWFLAKE','OPENFLOW_COMPUTE_BYOC')
  AND start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1;
-- Cross-check daily totals with METERING_DAILY_HISTORY for the same service types.
-- Don't add SNOWPARK_CONTAINER_SERVICES unless the pools are confirmed to be Openflow's.
```

**2e-drill (Snowflake-hosted): per compute pool.** ENTITY_ID/NAME = compute pool.

```sql
SELECT name AS compute_pool, entity_id,
       ROUND(SUM(credits_used),1) AS credits,
       COUNT(DISTINCT start_time::DATE) AS days_billed,
       COUNT(*) AS hours_billed,
       MIN(start_time)::DATE AS first_d, MAX(start_time)::DATE AS last_d
FROM SNOWFLAKE.ACCOUNT_USAGE.METERING_HISTORY
WHERE service_type = 'OPENFLOW_COMPUTE_SNOWFLAKE'
  AND start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1,2 ORDER BY credits DESC;

SHOW COMPUTE POOLS;   -- instance family, MIN/MAX_NODES, AUTO_SUSPEND_SECS, state, for the pools above
-- hours_billed ≈ window_days × 24 → always on. Compare against the Openflow warehouse's
-- active days (2a-trend) to spot pools left running with no work (temp/backfill runtimes, non-prod).
-- Pool layouts vary by deployment version. Older layouts use one pool per node type
-- (INTERNAL_OPENFLOW_<n>_SMALL / _MEDIUM / …). Newer layouts host every runtime in a single
-- INTERNAL_OPENFLOW_<n>_RUNTIME pool (a deployment can switch mid-window: look for one pool's
-- billing stopping the day another starts). Both have a _CONTROL_POOL for the deployment itself.
-- To apportion a shared pool to runtimes, count the ACTIVE runtimes it hosted in that period
-- (node-type pools: same node_type from §1a; RUNTIME pool: all active runtimes) and split evenly
-- (label PROBABLE). The control pool is fixed deployment overhead: report it as a separate row.
```

**2e-drill (BYOC): per runtime.**

```sql
SELECT runtime_name, runtime_key, entity_type,
       ROUND(SUM(runtime_credits_used),1) AS credits,
       COUNT(DISTINCT start_time) AS hours_billed,
       ROUND(SUM(runtime_credits_used)/NULLIF(COUNT(DISTINCT start_time),0),3) AS credits_per_hour,
       MIN(start_time)::DATE AS first_d, MAX(start_time)::DATE AS last_d
FROM SNOWFLAKE.ACCOUNT_USAGE.OPENFLOW_USAGE_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND start_time <  CURRENT_DATE()
GROUP BY 1,2,3 ORDER BY credits DESC;
-- A flat credits_per_hour across the window means the runtime sits at a fixed size 24/7. Its
-- cost is set by runtime COUNT × node size, not data volume. Roll up by name prefix
-- (prod/uat/dev/qa/poc) to find consolidation and non-prod scheduling levers.
-- BYOC node CPU/heap utilization is not in Snowflake. Label right-sizing estimates PROBABLE.
```

**2f. Currency + effective $/credit (optional; needs OU access).**

```sql
SELECT service_type, ROUND(SUM(usage),1) AS usage, ROUND(SUM(usage_in_currency),2) AS cost, MAX(currency) AS currency
FROM SNOWFLAKE.ORGANIZATION_USAGE.USAGE_IN_CURRENCY_DAILY
WHERE account_locator = CURRENT_ACCOUNT()
  AND usage_date >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND usage_date <  CURRENT_DATE()
GROUP BY 1 ORDER BY cost DESC;

SELECT ROUND(SUM(usage_in_currency)/NULLIF(SUM(usage),0),4) AS eff_rate_per_credit
FROM SNOWFLAKE.ORGANIZATION_USAGE.USAGE_IN_CURRENCY_DAILY
WHERE account_locator = CURRENT_ACCOUNT()
  AND service_type = 'WAREHOUSE_METERING'
  AND usage_date >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND usage_date <  CURRENT_DATE();
-- If OU isn't accessible (or this account isn't where billing lands), ask for the contract rate
-- ({rate_per_credit}). If none is given, report credits only. Never assume a rate.
-- OU lags up to ~24 h. Openflow and some serverless types may price differently, so prefer the
-- per-service_type rates over one blended rate.
```

**Total Openflow footprint** = Openflow warehouse compute (2a/2a-share) + runtime compute (2e)
+ Snowpipe Streaming compute + client (2c, Openflow destinations) + file migration (2c)
+ clustering on destination tables (2d) + Openflow event-table ingest (2c)
+ Openflow's billed cloud services (2b-alloc).

---

## §3 Heavy-MERGE profile (MERGE connectors only)

`QUERY_HISTORY` exposes the execution stats directly:

| Metric | Column |
|---|---|
| Bytes scanned (target read) | `bytes_scanned` |
| Partitions scanned / total | `partitions_scanned`, `partitions_total` |
| Local / remote spill | `bytes_spilled_to_local_storage`, `bytes_spilled_to_remote_storage` |
| Rows changed | `rows_inserted`, `rows_updated`, `rows_deleted` |
| Bytes written | `bytes_written` |
| Execute / compile / queue / lock (ms) | `execution_time`, `compilation_time`, `queued_overload_time`, `queued_provisioning_time`, `transaction_blocked_time` |
| Warehouse size / cluster | `warehouse_size`, `cluster_number` |
| Load share of the warehouse | `query_load_percent` |
| Cache hit | `percentage_scanned_from_cache` |
| Per-query credits | `QUERY_ATTRIBUTION_HISTORY.credits_attributed_compute` (join on `query_id`) |

**3a. Per-table MERGE map + heavy-merge ranking (last 3d).**

```sql
WITH m AS (
  SELECT query_id,
         UPPER(REGEXP_SUBSTR(query_text, 'MERGE\\s+INTO\\s+([^\\s(]+)', 1, 1, 'ie', 1)) AS target_table,
         execution_time, compilation_time, queued_overload_time, transaction_blocked_time,
         bytes_scanned, partitions_scanned, partitions_total,
         bytes_spilled_to_local_storage, bytes_spilled_to_remote_storage,
         rows_inserted, rows_updated, rows_deleted, execution_status
  FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
  WHERE start_time >= DATEADD('day',-3,CURRENT_TIMESTAMP())
    AND user_name IN ({service_users})
    AND query_type = 'MERGE'
)
SELECT target_table,
       COUNT(*) AS merges,
       COUNT_IF(execution_status <> 'SUCCESS') AS failed,
       ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours,
       ROUND(MEDIAN(execution_time)/1e3,1) AS p50_exec_s,
       ROUND(MAX(execution_time)/1e3,0) AS max_exec_s,
       ROUND(AVG(bytes_scanned)/POW(1024,3),2) AS avg_scan_gib,
       ROUND(AVG(partitions_scanned / NULLIF(partitions_total,0))*100,1) AS avg_pct_partitions_scanned,
       ROUND(SUM(bytes_spilled_to_local_storage)/POW(1024,3),1) AS local_spill_gib,
       ROUND(SUM(bytes_spilled_to_remote_storage)/POW(1024,3),1) AS remote_spill_gib,
       ROUND(AVG(rows_inserted + rows_updated + rows_deleted)) AS avg_rows_changed,
       ROUND(AVG(compilation_time)/1e3,1) AS avg_compile_s,
       ROUND(AVG(queued_overload_time)/1e3,1) AS avg_queue_s
FROM m GROUP BY 1 ORDER BY exec_hours DESC LIMIT 50;
```

Interpretation: high `avg_pct_partitions_scanned` or `avg_scan_gib` with small `avg_rows_changed`
means the MERGE re-scans a poorly pruned target for a small change, the primary Openflow
cost driver. Spill means the warehouse is undersized for that table's working set. Remote spill
is the severe case. High `avg_compile_s` on wide tables points at compile-bound merges.
`failed` > 0 with no successes means a table is stuck retrying: check `error_message`
(§3e) before tuning anything.

**3a-credits. Per-table attributed credits (needs attribution access).**

```sql
SELECT UPPER(REGEXP_SUBSTR(q.query_text, 'MERGE\\s+INTO\\s+([^\\s(]+)', 1, 1, 'ie', 1)) AS target_table,
       COUNT(*) AS merges,
       ROUND(SUM(a.credits_attributed_compute),2) AS attributed_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY a
JOIN SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY q ON q.query_id = a.query_id
WHERE a.start_time >= DATEADD('day',-7,CURRENT_DATE())
  AND q.start_time >= DATEADD('day',-8,CURRENT_DATE())     -- bound the join scan
  AND q.user_name IN ({service_users})
  AND q.query_type = 'MERGE'
GROUP BY 1 ORDER BY attributed_credits DESC LIMIT 50;
-- Attribution excludes idle time, so per-table totals sum below the metered warehouse credits.
-- Use these for ranking and shares. Scale shares to the metered total when quoting credits.
```

**3b. Queue vs. execute, by hour (contention).**

```sql
SELECT DATE_TRUNC('hour', start_time) AS hr, warehouse_name,
       COUNT(*) AS merges,
       ROUND(SUM(execution_time)/1e3) AS exec_s,
       ROUND(SUM(queued_overload_time)/1e3) AS queued_s,
       ROUND(SUM(queued_provisioning_time)/1e3) AS provisioning_s,
       ROUND(SUM(transaction_blocked_time)/1e3) AS lock_wait_s,
       MAX(cluster_number) AS max_cluster_used
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-7,CURRENT_DATE())
  AND user_name IN ({service_users}) AND query_type = 'MERGE'
GROUP BY 1,2 ORDER BY 1,2;
```

**3c. Hour-of-day and minute-of-hour load (cron / burst modeling).**

```sql
SELECT HOUR(start_time) AS hod, COUNT(*) AS merges,
       ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours,
       ROUND(AVG(queued_overload_time)/1e3,2) AS avg_queue_s
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-14,CURRENT_DATE())
  AND user_name IN ({service_users}) AND query_type = 'MERGE'
GROUP BY 1 ORDER BY 1;

-- Minute-of-hour: a scheduled merge (cron) shows a spike at its trigger minute(s). Spikes
-- shared by many connectors on one warehouse drive multi-cluster scale-out.
SELECT MINUTE(start_time) AS moh, COUNT(*) AS merges,
       ROUND(SUM(execution_time)/3.6e6,2) AS exec_hours,
       ROUND(AVG(queued_overload_time)/1e3,2) AS avg_queue_s
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-7,CURRENT_DATE())
  AND user_name IN ({service_users}) AND query_type = 'MERGE'
GROUP BY 1 ORDER BY 1;
```

**3d. Warehouse load: clusters actually running vs. queued.**

```sql
SELECT DATE_TRUNC('hour', start_time) AS hr, warehouse_name,
       ROUND(AVG(avg_running),2) AS avg_running, ROUND(AVG(avg_queued_load),2) AS avg_queued,
       ROUND(MAX(avg_running),2) AS peak_running
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_LOAD_HISTORY
WHERE start_time >= DATEADD('day',-7,CURRENT_DATE())
  AND warehouse_name IN ({openflow_warehouses})
GROUP BY 1,2 ORDER BY 1,2;
-- WAREHOUSE_EVENTS_HISTORY (RESUME/SUSPEND/SPINUP_CLUSTER/SPINDOWN_CLUSTER) gives exact
-- cluster up/down times if scale-out burstiness needs proving.
```

**3e. Failures and retries (wasted compute).**

```sql
SELECT UPPER(REGEXP_SUBSTR(query_text, 'MERGE\\s+INTO\\s+([^\\s(]+)', 1, 1, 'ie', 1)) AS target_table,
       error_code, LEFT(MAX(error_message),200) AS sample_error,
       COUNT(*) AS failures, MIN(start_time) AS first_seen, MAX(start_time) AS last_seen,
       ROUND(SUM(execution_time)/3.6e6,2) AS wasted_exec_hours
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD('day',-{window_days},CURRENT_DATE())
  AND user_name IN ({service_users}) AND query_type = 'MERGE'
  AND execution_status <> 'SUCCESS'
GROUP BY 1,2 ORDER BY wasted_exec_hours DESC NULLS LAST;
-- A table with many long failures and zero successes is burning compute on retries and is not
-- being updated. Raise it separately: it is a data-freshness problem, not just a cost one.
```
