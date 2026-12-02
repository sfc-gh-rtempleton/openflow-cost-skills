# openflow-cost-skills

Cortex Code (CoCo) skills for analyzing the Snowflake credit cost of Snowflake Openflow connector
deployments. Every query runs in **your own account** against `SNOWFLAKE.ACCOUNT_USAGE`; no data leaves it.

> **Community skill, not an official Snowflake product.** It is not supported by Snowflake Support.
> Cost figures it produces include modeled estimates. Verify the results against your own account, your
> own tests, and the [Snowflake documentation](https://docs.snowflake.com/) before making decisions.

## Skills

| Skill | What it does |
|---|---|
| [`openflow-local-cost-analysis`](openflow-local-cost-analysis/SKILL.md) | Investigates the credit cost of an Openflow connector deployment end to end: detects runtimes, service users and warehouses, breaks cost down by warehouse / runtime compute / cloud services / streaming, finds the root cause (MERGE frequency, scan, spill, queueing, failing tables), models scenarios (cron merge, resize, connector split, Gen2, Adaptive, clustering), and writes a self-contained HTML report. |

Each skill is a top-level folder containing a `SKILL.md` and its `references/`.

## Requirements

- A role with access to `SNOWFLAKE.ACCOUNT_USAGE` (**required**), e.g. `ACCOUNTADMIN`, or:
  ```sql
  GRANT DATABASE ROLE SNOWFLAKE.USAGE_VIEWER TO ROLE <your_role>;
  GRANT DATABASE ROLE SNOWFLAKE.GOVERNANCE_VIEWER TO ROLE <your_role>;
  ```
- Optional, for extra detail:
  - `SNOWFLAKE.ORGANIZATION_USAGE.USAGE_IN_CURRENCY_DAILY` for cost in currency (`ORGADMIN` or
    `SNOWFLAKE.ORGANIZATION_BILLING_VIEWER`). Without it, results are reported in credits.
  - `MONITOR` / `USAGE` on the Openflow warehouses, compute pools and runtimes, for `SHOW` commands.
- A small warehouse (X-Small is enough) to run the queries.

## Install

### Option 1: share it in your Snowflake account (recommended)

1. In Snowsight, create a Git-backed workspace from this repository
   (**Projects » Workspaces » From Git repository**).
2. Open Cortex Code in that workspace and run:
   ```
   /share-skill-and-plugin openflow-local-cost-analysis
   ```
   or, from the CoCo CLI:
   ```bash
   cortex skill catalog publish openflow-local-cost-analysis --discoverable --roles <ROLE>
   ```
3. Users with that role can then find it in the Skill Catalog, or install it from the `snow://skill_catalog/...`
   link the publish step prints.

The skill is scanned for security issues when it's published to your account.

### Option 2: use it locally with the CoCo CLI

```bash
git clone <this-repo-url>
cp -r openflow-cost-skills/openflow-local-cost-analysis ~/.snowflake/cortex/skills/
```

## Usage

Example prompts:

- "Analyze our Openflow connector cost for the last 30 days."
- "Why is our Openflow SQL Server connector more expensive than the estimate?"
- "Give me a 14-day Openflow cost breakdown, then model a 10-minute cron merge."
- "Build an Openflow cost report and rank the heaviest MERGE tables."

The skill stops to confirm the detected runtimes, service users, warehouses and analysis window before it runs
any cost query, and again before it writes the report.

## Updating

This repository is the source of truth. After you pull a new version, re-publish it in each account
(`/share-skill-and-plugin` detects the existing catalog entry and updates its content). Catalog copies
in different accounts do not sync with each other.

## Privacy

Reports contain your account's usage, cost, table and service-user names. **Don't commit generated reports**
to this repository; the `.gitignore` excludes them by default.

## Contributing

Issues and pull requests are welcome. Please don't include account identifiers, query IDs, real cost
figures or customer object names in examples, issues or test data.

## License

[Apache License 2.0](LICENSE)
