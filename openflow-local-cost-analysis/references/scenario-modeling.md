# Cost scenario modeling

## Fundamentals
- **Credits = node-hours × rate.** Gen1 standard warehouse rates are XS=1, S=2, M=4, L=8, XL=16
  credits/hr, so **XS×4 clusters = M×1 = 4 cr/hr**. Size never changes the per-node rate. It changes
  per-query speed and memory. Gen2 warehouses bill at a higher per-hour rate. Take the customer's
  actual rate from their contract or from `WAREHOUSE_METERING_HISTORY` (credits ÷ running hours).
- **Billing is per second with a 60-second minimum** each time a warehouse or cluster starts.
  Frequent short bursts on a multi-cluster warehouse pay that minimum on every cluster spin-up.
- **MERGE cost is driven by target-table scan** (partitions scanned / pruning), not change size.
- **Local + remote spill** means the warehouse is undersized for the working set.
- **MAX_CONCURRENCY_LEVEL default = 8 per cluster** (size-independent).

## Scenarios
1. **Resize (bigger warehouse):** removes spill and shortens each MERGE, but a 24/7
   continuous-MERGE floor remains. Bigger size costs proportionally more per hour, so it saves
   only if runtime drops proportionally. It usually removes spikes, not the floor.
2. **Scheduled merge via cron (e.g., 10 min):** batches changes so the warehouse can
   auto-suspend between runs. This is the reliable lever to cut the 24/7 floor.
   10-minute Quartz cron: `0 0/10 * * * ?`. Requires auto_suspend < interval.
   Risks: a heavy merge that runs longer than the interval overlaps the next trigger, and many
   connectors sharing one trigger second create a burst that scales out clusters. Stagger the
   trigger second/minute per connector (e.g. `10 * * * * ?`, `20 * * * * ?`) on shared warehouses.
3. **Connector split (large tables → own connector + own warehouse, batched hourly/daily):**
   the strongest compute lever. It isolates the heavy MERGEs. Drawbacks: extra replication
   slot / log pressure on the source, a re-snapshot unless the new connector starts incremental,
   added operational surface, and a planned cutover.
4. **Dedicated warehouse for one heavy connector:** removes its bursts from a shared warehouse
   (protects other connectors' latency) and lets it be sized for its memory needs. It saves money
   only if it can auto-suspend between runs. A connector that merges all hour keeps it awake.
5. **Gen2 warehouse:** a per-credit premium, but faster on DML/MERGE. It can net cheaper when
   MERGE-bound. Model it as `current_credits × runtime_ratio × gen2_rate_ratio` and validate with a
   benchmark week.
6. **Adaptive Compute:** query-based billing that scales up for performance. Treat it as a
   performance premium, NOT a cost saver, for continuous CDC.
7. **Automatic Clustering:** serverless credits (`AUTOMATIC_CLUSTERING_HISTORY`). Clustering the
   MERGE target on the match key reduces future partitions scanned. Weigh the ongoing clustering
   credits against the MERGE scan savings.

### Branch: the Openflow warehouse is already Adaptive (`type = 'ADAPTIVE'` in §1d)
- Size, cluster count and auto-suspend are NULL, so **skip scenarios 1 and 4's size math** and the
  "XS×4 = M×1" comparison. The knobs are `max_query_performance_level` and
  `query_throughput_multiplier`.
- Baseline from measured credits only (`WAREHOUSE_METERING_HISTORY` for that warehouse, plus the
  Openflow share from §2a-share, since Adaptive warehouses are often the account default and shared).
  Do not derive credits from a size × hours formula.
- Levers that still apply: scheduled merge via cron (fewer, batched MERGEs), clustering the
  MERGE targets (less scan per MERGE), and the connector split. Model them as a reduction in the
  Openflow share of attributed credits (§3a-credits), proportional to the expected scan or
  merge-count reduction. Label the result PROBABLE.
- Comparison scenario: moving the connector to a dedicated Standard/Gen2 warehouse with
  auto-suspend + cron. Model that with the size/hour math above and present it next to the
  measured Adaptive baseline. Validate with a benchmark week before recommending it.
- Lowering `max_query_performance_level` caps per-query scale-up. Present it as a
  latency-for-cost trade-off and do not quote a savings figure without a test.

## Modeling procedure
- Establish the measured baseline (credits/day over the window, §2a/§2e).
- For each scenario, estimate node-hours = active_hours × nodes and apply the rate. Add serverless
  (streaming compute + client + file migration + clustering), which is largely scenario-invariant.
- For burst/scale-out questions, use `WAREHOUSE_LOAD_HISTORY` / `WAREHOUSE_EVENTS_HISTORY` to show
  clusters actually running per minute, rather than inferring from query counts.
- State measured vs. modeled clearly and label confidence.

## Plain-language explanations to INCLUDE in the report (evergreen)
A report must **explain the mechanism, not just tabulate numbers**. Adapt the wording per account,
but always include these concepts, each tied back to the account's own §3a numbers:

### How a MERGE executes (why it costs what it does)
- A `MERGE` applies incoming changes to a target table. Its cost is driven by **how much of the
  target it must read and rewrite, NOT by how many rows changed.**
- If a large table isn't clustered on the column used to match rows, even a tiny change set
  forces the MERGE to scan most or all of the table (a near-full scan).
- What determines MERGE performance:

  | Factor | Effect |
  |---|---|
  | Target size / partitions scanned | Biggest driver: a bigger unpruned target means more scan per MERGE |
  | Clustering on the merge/match key | Good clustering prunes to far fewer partitions |
  | Warehouse memory (size) | Too little and it spills to disk (slower). Spill present = undersized |

- Ground it in the data: contrast **partitions scanned / total** and **bytes scanned** against
  **rows changed** (§3a), and call out spill (or its absence) to say whether the warehouse is undersized.

### Vertical vs. horizontal scaling ("same cost, different shape")
- **Bigger size** (XS→S→M→L) adds memory/CPU **per query**, so each heavy MERGE runs faster
  and stops spilling. **More clusters** adds **copies**, so more queries run at once (clears
  queues), but any single query still runs on one cluster only.
- **XS×4 clusters and M×1 cost the same per hour.** The difference is arrangement, not price.
- Each cluster runs ~8 queries at once (`MAX_CONCURRENCY_LEVEL=8`) regardless of size. A bigger
  size makes each slot more powerful but doesn't add slots. An XS×4 → M×1 swap has fewer total
  slots (8 vs 32), so pair it with a merge schedule so small merges don't queue.

### The key economic insight (state plainly)
- Real-time / zero-lag merging genuinely needs more compute. Adaptive or a big always-on
  warehouse buys **performance, not savings**.
- The path to **lower cost** is to reduce **how much** (clustering → fewer partitions scanned) and
  **how often** (cron batching → the warehouse idles and suspends) the heavy merges run, not to add
  horsepower.
