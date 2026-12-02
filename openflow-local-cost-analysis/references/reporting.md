# Reporting

## Output location (do not write into the skill)
- Write the report under **`/workspace`** (the workspace mount in Snowsight), or to a durable path
  the user provides or confirms. **Never** write it to `/tmp` (wiped when the session ends) or
  inside the skill's own directory.
- If no path is given, default to `/workspace/` and **echo the full output path** (shown to the
  user without the `/workspace/` prefix).
- Use a descriptive filename, e.g. `openflow_cost_<account_name>_<YYYY-MM-DD>.html`.

## Structure
1. Executive summary: measured cost vs. estimate, and a one-line root cause. State the **total
   Openflow footprint** = Openflow warehouse compute (§2a) + runtime compute (§2e) + Snowpipe
   Streaming compute + client + file migration (§2c) + clustering (§2d) + Openflow event-table
   ingest (§2c) + Openflow's allocated share of billed cloud services (§2b-alloc), not just the
   warehouse.
2. Cost breakdown by warehouse + service type. **List ALL Openflow warehouses ranked by credits**
   (§2a), and show Openflow's share where a warehouse is shared (§2a-share). Include the runtime
   compute bucket (§2e) **with its drill-down** (per compute pool for Snowflake-hosted, per runtime
   rolled up by environment for BYOC). Show cloud services as Openflow's allocated billed share.
3. Snowpipe Streaming detail (compute vs. client vs. file migration), with event-table ingest
   as a separate row (§2c).
4. **How a MERGE executes: the plain-language mechanism (REQUIRED).** Use the wording in
   `scenario-modeling.md`, tied to this account's §3a numbers (partitions scanned vs. rows
   changed, spill). Don't skip it even when the data is dense.
5. Per-table MERGE map + heavy-merge ranking (§3a, §3a-credits), as a table.
6. Root cause: scan/pruning/spill evidence, queue, hour-of-day and minute-of-hour pattern,
   scale-out (§3b–3d), and any failing/retrying tables (§3e). Refer back to the mechanism in item 4.
7. Scenario model (resize / cron / stagger / split / dedicated warehouse / Gen2 / Adaptive /
   clustering), ending with the **"key economic insight"** callout from `scenario-modeling.md`.
8. Tiered recommendation.
9. Verification: how to confirm the savings after the change (re-run §2a-trend, §3c and §3d over
   the post-change window, compare same weekdays).

## Audience
This skill runs in the customer's own account, so the report may reference the views it used
(`SNOWFLAKE.ACCOUNT_USAGE.*`). Include a short "Data sources" section listing them so the
customer can reproduce the numbers.
- Don't mention other accounts in the organization or their spend, even when org-level views
  were readable.
- Keep test/debug notes out of the report unless the user asks for them.

**Source-of-truth statement (include near the top), e.g.:**
> This analysis is based on the account's own usage and query history views. Several figures are
> modeled estimates (labeled as such). If you see a discrepancy, treat the numbers in the
> Snowflake account itself, the results of your own tests, and Snowflake's official
> documentation as the final source of truth.

Also state these caveats plainly (top or end of report):
- **Analysis window:** the exact timeframe the numbers cover (`{window_days}`, and the end date).
  If any section used a different lookback (§3), say so.
- **Data freshness:** Account Usage views lag (query history up to ~45 min, metering up to ~3 h,
  Snowpipe Streaming up to ~12 h, cost attribution up to ~8 h, organization usage up to ~24 h),
  so the most recent activity may be missing.
- **Modeled vs. measured:** scenario numbers are **estimates, not guarantees**. Actual savings
  depend on data volume, clustering, and workload shape.
- **Rate assumption:** use the rate derived from `USAGE_IN_CURRENCY_DAILY` or the customer's
  contract rate, and state which. **Never hardcode a rate.** With neither, report credits only.
- **Attribution method:** how Openflow work was identified (service user(s), query tag start
  date) and, for shared warehouses, how compute was split (attributed credits or execution share).
- **Scope:** the analysis covers the identified connector(s), warehouse(s) and runtime(s) only.

## HTML authoring (Snowsight / CoWork sandbox)
**Load the `html-authoring` skill before writing the file.** It is the authority on what renders
in the Snowflake sandbox (strict CSP, no network). Openflow-specific requirements on top of it:

- `<head>` must contain, exactly:
  `<meta name="viewport" content="width=device-width, initial-scale=1">` and
  `<meta name="snowflake-source" content="cortex-agent-authored">`. Don't put a custom value in
  `snowflake-source`.
- Embed the `<script type="application/json" id="snowflake-report-metadata">` block. Put one
  `sections[]` entry per report section, keyed to that section's anchor id, with every query that
  fed it recorded as `{ "type": "query", "sql": "<the SQL with placeholders substituted>" }`. Use
  these ids so a later run can refresh one section:
  `exec-summary`, `cost-breakdown`, `runtime-compute`, `streaming`, `merge-mechanism`,
  `merge-map`, `root-cause`, `scenarios`, `recommendation`, `verification`, `data-sources`.
  Record the analysis window, `{window_days}`, the service users and the rate source as parameters.
- Charts: use inline SVG / CSS bars, or the vendored `/libs/chart.js@4.4.4/chart.umd.js` (fixed-
  height `.chart-box`, `maintainAspectRatio: false`). No CDN, remote images or fonts.
- Give each data-backed chart the recommended details menu (Chart / SQL / Preview / Info) from
  `html-authoring`, with the real SQL and rows.
- Wrap every `<table>` in `<div style="overflow-x: auto;">`. Theme with
  `:root { color-scheme: light dark; }` + `light-dark()`.
- No inline event handlers, `fetch`, `localStorage`, iframes or forms. Embed all data in the file.

## Publishing
After writing the file, ask whether to publish it as a CoWork report artifact. Only on a yes,
load `snowflake-publish-report` (or call `publish_report` with the file path and a title such as
`Openflow cost analysis – <account_name> – <YYYY-MM-DD>`). Grant only the roles the user names.
Never grant `PUBLIC` unless asked. After a later edit, republish only on request, and say the
published copy is stale until then.

## Confidence + sourcing
- Label every claim VERIFIED / HIGHLY LIKELY / PROBABLE / HYPOTHESIS.
- Cite the query IDs of the key queries in the chat summary.
- Never fabricate a customer name. Use the account name from `CURRENT_ACCOUNT_NAME()`.
