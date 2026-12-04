# SwarmCircuit

**Oversight and safe control for multi-agent AI workflows.**

When a team of AI agents hits a blocker, it usually makes things worse. Agents
retry, send duplicate approval requests and stall each other. An agent saying
"done" doesn't prove its output is correct or that the next step is still allowed.

SwarmCircuit shows how your agents hand work to each other and detects these
coordination failures with clear evidence. It can also pause and resume only the
affected branch at safe checkpoints. It never bypasses an approval or authorizes
anything on its own.

It is framework-neutral: a plain Python SDK, an OpenTelemetry-compatible backend
and a visual Studio.

![Workflow graph](design/refinement-2026-11-04/workflow.png)

## Core principles

- **Observation is not authorization.** Traces, model outputs and dashboard clicks
  never approve a protected action.
- **Completion is not correctness.** Agent handoff claims are checked against
  independently computed source data before anything is published.
- **Requested is not applied.** A pause counts only when the agent runtime confirms it.
- **Contain, don't kill.** Only work that depends on a blocker is paused. Independent
  work keeps running.

## Features

| | |
| --- | --- |
| **Observe** | Ingests OpenTelemetry traces and SDK lifecycle events, then builds a live task graph and agent graph for each run. |
| **Detect** | Explainable rules for approval storms, retry amplification, stalled tasks, circular dependencies and retry cascades. Each finding links to its source events. |
| **Control** | Cooperative pause/resume at SDK checkpoints. **Causal Backpressure** pauses only the dependents of a pending approval. |
| **Verify handoffs** | A writer agent drafts, a separate reviewer agent critiques, and an independent checker recomputes the facts before publishing. |
| **Payment evidence** | Optional [GateKeep402](https://github.com/al1-nasir/gatekeep402) adapter. It records ALLOW/ASK/DENY decisions and payment outcomes without storing wallet secrets, and DENY can never become ALLOW. |
| **Evaluate** | Reproducible experiments that compare coordination policies across failure scenarios. |
| **Studio** | Web workspace with the graph, timeline, incidents, approvals, payments, controls and experiments. |

| Overview | Incidents |
| --- | --- |
| ![Overview](design/refinement-2026-11-04/overview.png) | ![Incidents](design/refinement-2026-11-04/incidents.png) |

## Quick start

Requirements: Python 3.11+, [uv](https://docs.astral.sh/uv/), Node.js 22.18+.

```bash
make bootstrap      # install Python dependencies
make init-local     # create a private .env with random tokens
make db-init        # set up the local SQLite database
make server         # API at http://127.0.0.1:8000 (docs at /docs)
```

In another terminal:

```bash
make studio-install
make studio         # Studio at http://127.0.0.1:3000
```

Open **Overview → Explore the guided demo**.

### The guided demo

The demo is a six-task agent workflow that writes a sales brief. Public research
finishes on its own. The protected branch waits behind **one** access request.
If you approve, it analyzes, validates and publishes the brief. If you deny,
nothing protected runs.

By default the demo runs offline with no model calls. For the **live writer/reviewer**
mode, add an OpenAI-compatible endpoint to `.env`. Live mode is capped at three
model calls.

```bash
SWARM_MODEL_BASE_URL=https://your-endpoint/v1
SWARM_MODEL_NAME=your-model
SWARM_MODEL_API_KEY=...
```

## Using the SDK

```python
from swarmcircuit import SwarmCircuit

with SwarmCircuit(project_id, sdk_token) as sc:
    with sc.run("research", mode="control") as run:
        collect = run.task("collect", agent="researcher")
        review = run.task("review", agent="validator")
        review.depends_on(collect)

        with collect:
            ...                                   # your agent code
        with run.runtime("my-host") as runtime:
            with review:
                runtime.checkpoint(review, action="before_publish", timeout=60)
                ...                               # runs only once it is safe to continue
```

Other task signals include `handoff()`, `retry_requested()`, `wait_for_approval()`
and `record_progress()`. The SDK depends only on HTTPX and the OpenTelemetry API,
and it works with your existing tracer.

## Examples

| Command | What it shows |
| --- | --- |
| `make demo SEED=7` | Six agents stall on a shared approval; detectors flag the storm and the cascade |
| `make demo-control` | A task pauses at a checkpoint, independent work finishes, then it resumes exactly once |
| `make demo-containment` | Group containment through Causal Backpressure |
| `make demo-payment` | GateKeep402 ASK/DENY flow with simulated payments (run `make init-mock` and `make server-mock` first) |

## Evaluation

The research runner compares 8 coordination policies across 9 failure scenarios.
The scenarios include retry cascades, denied approvals, lost updates, delayed
telemetry and wrong dependency edges. A 2,160-trial study found:

- Dependency backpressure cut repeated approval-gate requests from **62.7** with
  deduplication to **17.3**. The 95% CI of the paired difference is [−49.7, −40.9].
- Task completion stayed at 100%.
- Cases where it performs worse, such as a wrong dependency edge or a lost
  approval update, are reported too.

All results are simulated. Run `make research`; see [experiments/README.md](experiments/README.md).

## Project structure

```text
packages/sdk/        Python SDK: telemetry, checkpoints, GateKeep402 adapter
packages/server/     FastAPI server: ingestion, detectors, controller, payments, research
apps/studio/         Next.js + React Flow Studio
contracts/           OpenAPI contracts
migrations/          Database schema
examples/            Runnable scenarios
experiments/         Evaluation protocol
tests/               Test suite
```

## Development

```bash
make check          # ruff, mypy, pytest
make studio-check   # prettier, TypeScript, unit tests, production build
```

## Security model

SwarmCircuit is a **local, single-operator** tool. Control is cooperative. It works
where your code places checkpoints before protected actions, and it does not
isolate processes or defend against a malicious host. Approval and payment
decisions stay with their own authorities. Credentials stay on the server and
never reach the browser. Prompts, tool bodies and payment headers are never stored.

---

**Author:** Muhammad Ali Nasir · [github.com/al1-nasir/swarm_circuit](https://github.com/al1-nasir/swarm_circuit)
