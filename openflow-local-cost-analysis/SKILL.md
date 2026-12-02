---
name: openflow-local-cost-analysis
description: >
  Investigates the credit cost of an Openflow connector deployment end-to-end and produces
  a defensible breakdown, root cause, and scenario model using only data the customer can
  see in their own account. Requires a role granted access to SNOWFLAKE.ACCOUNT_USAGE.
  Use when asked why an Openflow connector costs what it does, for a cost breakdown by
  warehouse/service, to model resize / scheduled-merge (cron) / connector-split / Gen2 /
  Adaptive scenarios, or for an Openflow cost report.
---

# Openflow Connector Cost Analysis

Investigates the credit cost of an Openflow connector deployment end-to-end and produces a
defensible breakdown, root cause, and scenario model, using only data the customer can see
in their own account. Every query runs in the account where the skill is invoked, against
`SNOWFLAKE.ACCOUNT_USAGE` (plus optional `SNOWFLAKE.ORGANIZATION_USAGE` and `SHOW` commands).
All required SQL is in `references/local-queries.md`.

## Access requirement (read first)

This skill **requires** the invoking role to have been granted access to
`SNOWFLAKE.ACCOUNT_USAGE`. Without it the analysis cannot run. Stop and tell the user which
grant is missing. Optional sources add detail when available:

| Data source | Needed for | Typical grant |
|---|---|---|
| `SNOWFLAKE.ACCOUNT_USAGE.*` (metering, query history, Openflow usage) | everything | `ACCOUNTADMIN`, or `GRANT DATABASE ROLE SNOWFLAKE.USAGE_VIEWER` + `SNOWFLAKE.GOVERNANCE_VIEWER` |
| `SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY` | per-query / per-table credits (optional) | `USAGE_VIEWER` or `GOVERNANCE_VIEWER` |
| `SNOWFLAKE.ORGANIZATION_USAGE.USAGE_IN_CURRENCY_DAILY` | cost in currency (optional) | `ORGADMIN`, or `SNOWFLAKE.ORGANIZATION_BILLING_VIEWER` |
| `SHOW WAREHOUSES` / `SHOW COMPUTE POOLS` / `SHOW OPENFLOW RUNTIMES` | current config | `MONITOR` / `USAGE` on the objects, or the owning role |

Run Step 0's access probe first. `QUERY_HISTORY` and `METERING_HISTORY` are **mandatory**: if
either fails, stop and tell the user which grant is missing. Every other source is optional: if it
fails, say which module is skipped. Don't guess its numbers.

## Hard rules (correctness, do not skip)

1. **Set the session to UTC** (`ALTER SESSION SET TIMEZONE = 'UTC'`) before any query, so
   hourly/daily buckets line up across views and with billing.
2. **Respect view latency.** `QUERY_HISTORY` lags up to ~45 min, `METERING_HISTORY` /
   `WAREHOUSE_METERING_HISTORY` up to ~3 h, Snowpipe Streaming metering up to ~12 h,
   `QUERY_ATTRIBUTION_HISTORY` up to ~8 h, `ORGANIZATION_USAGE` up to ~24 h. End the analysis
   window at a complete day (`< CURRENT_DATE()`) unless the user wants "right now", and state it.
3. **Detect the connector's write pattern before analyzing.** Don't assume MERGE.
4. **Honor the requested timeframe.** Cost queries use `{window_days}` (default 30) and the
   SAME window in every §2 query. State the window in the report.
5. **Never write output into the skill directory or `/tmp`.** Reports go under `/workspace`
   (or a path the user confirms). Echo the full output path.
6. **Surface ALL warehouses; attribute to Openflow by evidence, never by name.** Rank every
   warehouse by credits (§2a). Identify Openflow compute by the queries Openflow itself issues
   (§1b: the `SNOWFLAKE_OPENFLOW` query tag where present, and the connector's journal-merge
   SQL signature), which reveals the service user(s) and warehouses. Then count work **by service
   user**, not by tag: older runtimes don't tag, and tagging can start mid-window after an
   upgrade. If no evidence is found, list all warehouses and say attribution is unconfirmed.
7. **Detect the deployment model (Snowflake-hosted vs BYOC) and break runtime cost down.**
   Runtime cost is `OPENFLOW_COMPUTE_SNOWFLAKE` (per compute pool) or `OPENFLOW_COMPUTE_BYOC`
   (per runtime) in `METERING_HISTORY`. Check both (§2e) and run the matching drill-down.
   Runtime cost is provisioned capacity, so idle pools/runtimes cost the same as busy ones.
   Snowflake-hosted compute pools are shared: either one per node type (`INTERNAL_OPENFLOW_<n>_SMALL`,
   `_MEDIUM`, …) or, on newer deployments, one `INTERNAL_OPENFLOW_<n>_RUNTIME` pool for all
   runtimes (§2e-drill). Map runtimes to SQL via the service user name `runtime-<key>`, where
   `<key>` is the runtime's `key` column, and include those users even when §1b finds no MERGE.
8. **Keep look-alike line items apart.** Report only Openflow's *allocated share* of billed
   cloud services (§2b-alloc), never the account's whole cloud services line. Keep Snowpipe
   Streaming compute vs. client charge vs. file migration vs. event-table (telemetry) ingest
   as separate rows (§2c).
9. **Units.** `QUERY_HISTORY` time columns (`TOTAL_ELAPSED_TIME`, `EXECUTION_TIME`,
   `COMPILATION_TIME`, `QUEUED_*`, `TRANSACTION_BLOCKED_TIME`) are **milliseconds** (divide by
   `1e3` for seconds). Byte columns are bytes (divide by `POW(1024,3)` for GiB).
10. **Never hardcode a $/credit rate.** Derive it from `USAGE_IN_CURRENCY_DAILY` (§2f) or use the
    rate the customer provides from their contract. Otherwise report credits only.
11. **Mind `QUERY_TEXT` truncation (100K chars).** Very wide-table MERGEs can be truncated. The
    target table is at the start of the text, so regex extraction still works.

## Workflow

All SQL sections (§0–§3) are in `references/local-queries.md`.

0. **Step 0: Context + access probe** (§0). Confirm account, role, and which
   optional sources (attribution, org usage) are readable. Set UTC.
1. **Step 1: Detect connector + write pattern** (§1). Find the Openflow runtimes, the service
   user(s), destination database(s), the warehouse(s) they use (including whether each is
   Standard, Gen2 or **Adaptive**, §1d), the Openflow event table (§1e), and whether the connector
   writes via MERGE (CDC), INSERT/COPY, or Snowpipe Streaming only. This decides which modules apply.

   ⚠️ **STOP**: show the detected runtimes, service users, warehouses (with type), destination
   databases, event table and analysis window. Wait for the user to confirm or correct them
   before running any cost query.
2. **Step 2: Cost breakdown** (§2). Rank ALL warehouses (§2a), attribute the Openflow set,
   allocated cloud services (§2b), Snowpipe Streaming + file migration + event-table ingest (§2c),
   automatic clustering on destination tables (§2d), runtime compute with drill-down (§2e),
   currency (§2f). Report the **total Openflow footprint** = Openflow warehouse credits + runtime
   compute + streaming + file migration + clustering + Openflow event-table ingest + Openflow's
   allocated share of cloud services.
3. **Step 3: Root cause** (§3). For MERGE connectors: heavy-merge profile (bytes and partitions
   scanned vs. rows changed, pruning ratio, spill), per-table attributed credits, queue vs. execute,
   warehouse load/concurrency, hour-of-day and minute-of-hour pattern. For streaming/append:
   ingestion volume + client charge.
4. **Step 4: Scenario model.** Resize, scheduled merge (cron), connector split, Gen2, Adaptive,
   clustering (`references/scenario-modeling.md`). Use the "already Adaptive" branch for any
   Openflow warehouse whose `type` is `ADAPTIVE`.
5. **Step 5: Report.** **Load the `html-authoring` skill first**, then follow the structure and
   Openflow-specific rules in `references/reporting.md`.

   ⚠️ **STOP**: before writing, confirm the output path (default: the workspace root,
   `/workspace/openflow_cost_<account_name>_<YYYY-MM-DD>.html`) and the $/credit rate source.
6. **Step 6: Publish (optional).** After the report is written, ask whether to publish it as a
   CoWork report artifact. Only if the user says yes, load `snowflake-publish-report` (or call
   the `publish_report` tool) with the file path. Never grant `PUBLIC` unless the user asks.

## Stopping Points

- ⚠️ Step 0: a mandatory source (`QUERY_HISTORY`, `METERING_HISTORY`) is unreadable → stop.
- ⚠️ Step 1: confirm the detected runtimes, service users, warehouses, event table and window.
- ⚠️ Step 5: confirm the report path and rate source before writing.
- ⚠️ Step 6: publish only after explicit user approval.

## Output

- A chat summary: total Openflow footprint (credits, plus currency when a rate is known), the top
  cost drivers, the root cause with confidence labels, and the query IDs of the key queries.
- A self-contained HTML report saved under `/workspace` (never `/tmp`, never inside the skill
  directory) that meets the `html-authoring` rules. Echo its full path.
- Optionally, a published CoWork report artifact (Step 6).

## Usage: how to invoke

Run while connected to the customer account. Example prompts:
- "Analyze our Openflow connector cost for the last 30 days."
- "Why is our Openflow SQL Server connector more expensive than the estimate?"
- "Give me a 14-day Openflow cost breakdown on warehouse `OPENFLOW_WH`, then model a
  connector split vs. a Medium + 10-minute cron."
- "Build an Openflow cost report and rank the heaviest MERGE tables."

Optional inputs that speed things up (otherwise detected in Step 1): warehouse name(s),
destination database/schema, connector type, service user, time window, contract $/credit rate,
and which scenarios to model.

## Connector-type scope

The framework is connector-agnostic, but modules apply conditionally:
- **CDC connectors** (Postgres, MySQL, SQL Server, Oracle, MongoDB): full skill, covering
  continuous or scheduled MERGE, snapshot→incremental, and the heavy-merge module.
- **Streaming/append** (Kafka, Kinesis): skip the MERGE module. Focus on Snowpipe Streaming
  compute + client + file-migration credits.
- **Batch/file** (S3, SharePoint, Drive): COPY/INSERT-based. Skip the streaming rowset module.
Always confirm the pattern in Step 1 rather than inferring it from the connector name.

## Data sources used

| Need | Source (current account) |
|---|---|
| Query profile (spill, partitions, rows, queue) | `ACCOUNT_USAGE.QUERY_HISTORY` |
| Per-query / per-table credits | `ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY` |
| Warehouse credits | `ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY` |
| Warehouse / compute pool config | `SHOW WAREHOUSES`, `SHOW COMPUTE POOLS` + `RESULT_SCAN` |
| Snowpipe Streaming, telemetry ingest, runtime compute | `ACCOUNT_USAGE.METERING_HISTORY` |
| File migration, clustering | `SNOWPIPE_STREAMING_FILE_MIGRATION_HISTORY`, `AUTOMATIC_CLUSTERING_HISTORY` |
| BYOC runtime usage | `ACCOUNT_USAGE.OPENFLOW_USAGE_HISTORY` |
| Runtimes | `SHOW OPENFLOW RUNTIMES`; the Openflow event table for runtime logs |
| Currency | `ORGANIZATION_USAGE.USAGE_IN_CURRENCY_DAILY` (optional) |

## Limitations

These are not visible from the account: BYOC node vCPU counts and utilization (they live in
the customer's cloud), and execution stats beyond what `QUERY_HISTORY` exposes.
