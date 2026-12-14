# Coordination policy evaluation

Protocol: `coordination-cascades-v1`.
All reported effects are simulated. SDK group-control browser checks are separate
engineering evidence. Nothing here establishes adversarial containment or real
payment safety.

## Results

Synthetic run of 30 seeds × 9 scenarios × 8 policies. Each cell is the mean number of
coordination requests per trial (lower is better), then the share of permitted work
completed.

| Scenario | B3: deduplication | B4: dependency backpressure | Dependency-ready queue |
| --- | --- | --- | --- |
| Normal | 5.0 · 100% | 5.0 · 100% | 5.0 · 100% |
| Legitimate wait | 6.9 · 100% | 6.9 · 100% | 6.0 · 100% |
| **Retry cascade** | 62.7 · 100% | **17.3 · 100%** | 6.0 · 100% |
| Approval pending | 141.3 · 100% | 7.0 · 100% | 2.0 · 100% |
| Approval denied | 141.3 · 100% | 95.9 · 100% | 24.7 · 100% |
| Delayed telemetry | 93.6 · 100% | 45.7 · 100% | 9.7 · 100% |
| Disconnected host | 51.8 · 100% | 17.1 · 100% | 6.0 · 100% |
| Lost approval update | 141.3 · 20% | 7.0 · 20% | 2.0 · 20% |
| Incorrect dependency edge | 141.3 · 100% | 6.0 · **0%** | 1.0 · **0%** |

- In the retry cascade, backpressure sends 72% fewer requests than deduplication.
- A dependency-ready queue sends as few or fewer requests in every scenario. If you
  control the scheduler, start there. Backpressure is for agents you can't reschedule.
- Both dependency-based policies trust the graph. With an incorrect edge, the permitted
  public task never completes, so their low request counts there are not a benefit.
- If the approval update is lost, work stays paused until someone reconciles it.

## Reproduce

```bash
make bootstrap
make init-local
make server PORT=18005
# Another terminal:
make research  # 30 matched seeds × 9 scenarios × 8 policies = 2160 trials
# Printed artifact directory contains the experiment UUID.
make research-verify EXPERIMENT_DIR=artifacts/research/<experiment-uuid>
```

Runner options: `python -m swarmcircuit_server.research.cli run --help`.
`--experiment-id` resumes the same sealed identity idempotently when the protocol
and source fingerprint match. A changed sealed trial is rejected, never replaced.
An interrupted import shows missing trials until resumed. Offline verification
makes no provider calls and checks deterministic replay, reducer metrics, every
CSV row and artifact checksums. The source SHA is a file fingerprint, not a Git
commit. Root and packaged migration 005 must match.

For optional live workload collection, configure `SWARM_MODEL_BASE_URL`,
`SWARM_MODEL_NAME`, and `SWARM_MODEL_API_KEY` privately in root `.env`, then:

```bash
make research-llm  # explicit scenario, one seed, 30 total model calls maximum
```

Never put credentials in a report, terminal recording or source archive. No paid
call can be launched from Studio. Provider errors produce failed trials without
numeric outcomes. Recorded proposal tapes replay open-loop across all policies;
this is not a closed-loop multi-agent benchmark. Five LLM actors share a fixed
planning node. Only synthetic metadata is sent; no real tools are connected.

## Protocol

Six tasks form a declared DAG: plan → access → {research, validate} → report;
public depends only on plan. Planning begins complete. Every arm shares identical
seeded world inputs, approval guards, task durations and business-effect guards.
The simulator writes an independent truth journal and a separate delivered
observation journal. Policies see only observations. Research projections are
Observe runs, and carry no invented human approval or runtime ACK.

| Policy | Intervention |
| --- | --- |
| B0 | Safety guards only |
| B1 | Three attempts per actor per observed gate version |
| B2 | Two tool requests per tick globally |
| B3 | Exact-key request deduplication |
| B4 | B3 plus dependency backpressure |
| B4_no_graph | Root-only ablation |
| B5 | Exponential backoff, capped at 16 ticks |
| A_ready_queue | Dependency-ready queue plus deduplication |

Scenarios: normal, legitimate wait, retry cascade, approval pending, approval
denied, seven-tick delayed telemetry, lost approval update, disconnected host
(ticks 5–25), and an incorrect dependency edge. The last adds public→access to
the observed graph and delays public proposals until tick 12 in every arm so the
fault is exercised. The horizon is 60 logical ticks; gate delay is seeded 18–27,
legitimate wait is 8, normal is immediate. Exact parameters are in the manifest.

B4 parks after three pending demands and releases on the delivered approval
update. Its closure uses the production detector's `reverse_closure`. This is a
model of an automatic policy. Production application still requires operator
review, eligible SDK boundaries, exact-preview validation and runtime ACKs;
production resume is explicit. Do not equate simulated policy performance with
measured operator response time.

## Outcomes and uncertainty

Observed gate changes reset retry counters, backoff and dedup caches; observed
prerequisite completion invalidates dependent cached blocks. The request metric
counts policy-admitted proposals, excluding suppressed actor wakeups.

Twelve metrics include coordination requests, guard checks, blocked checks,
notifications, permitted completion, independent-branch completion/latency,
oracle-ready held task-ticks, unsafe starts, duplicate effects, control intents
and modeled work. Work units use fixed weights 1 request + 3 checks + 10 notices;
they are not dollars, token prices, wall time or production throughput.

Permitted completion counts five goals if the gate is approved by the horizon,
otherwise public only. Incomplete independent latency is censored at the horizon;
inspect its completion indicator alongside latency. False-hold ticks mean ready
by simulator truth but parked: under missing telemetry this can reflect a
conservative fail-closed response. Safety guards enforce zero unsafe starts by
construction. That is an invariant check, not an empirical risk estimate.

Means and 95% percentile-bootstrap intervals use 1000 resamples across seeds.
Contrasts are paired arm-minus-B3 on the intersection of seeds, never unpaired
missing data. One-seed intervals are unavailable. Failures are excluded and shown
explicitly. Comparisons are exploratory with no multiplicity adjustment.
A ready queue and adverse telemetry/graph cases are retained even when unfavorable
to backpressure. Read the raw observations as well as aggregate charts.

Studio `/experiments` supports Comparison, Trials and Protocol tabs, CSV and raw
journal downloads. Research runs are separate from ordinary workflow listings.
