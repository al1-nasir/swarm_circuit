<div align="center">

# SwarmCircuit

### Circuit breakers for AI agent teams.

When one step gets stuck, SwarmCircuit pauses only the work that depends on it,
checks agents' claims before they're used, and records why every decision was made.

![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-native-425CC7?logo=opentelemetry&logoColor=white)
![Next.js](https://img.shields.io/badge/Studio-Next.js-000000?logo=nextdotjs&logoColor=white)
![Framework](https://img.shields.io/badge/agent%20framework-any-2f9e44)
![Local first](https://img.shields.io/badge/runs-100%25%20local-6741d9)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

</div>

![SwarmCircuit guided demo: one blocked step, one human decision, an exact resume](assets/swarmcircuit-demo.gif)

<sub>Recorded from the bundled offline demo (captions added): six agents, one shared approval. Public work keeps running, protected work waits, and one decision resumes it exactly once. No API keys needed.</sub>

## The problem

When a team of agents hits a blocker, such as a pending approval, a slow tool or a
missing dataset, the agents rarely wait politely:

- They **retry** until the retries become a storm.
- They **re-ask for approval** until a human clicks "yes" just to make it stop.
- They **report "done"** on work nobody checked, and the next agent builds on it.
- They **stall each other** through dependencies nobody can see.

This is a recognized failure class. OWASP lists **cascading failures** as a top
risk for agentic applications
([ASI08](https://genai.owasp.org/agentic-applications-2026/asi08-cascading-failures/)).
A study of real multi-agent traces ([MAST, NeurIPS 2025](https://arxiv.org/abs/2503.13657))
traces many failures to **poor coordination between agents and weak task
verification**, not to the individual models.

![How SwarmCircuit stops a cascade in an agent team](assets/swarmcircuit-overview.png)

## A circuit breaker that understands dependencies

In a distributed system, a circuit breaker stops one failing service from taking
the others down with it. SwarmCircuit applies the same idea to agent teams. The
difference is that it trips on the **dependency graph**, not on an error rate:

- **Trip:** a detector sees a cascade forming around a blocked step, such as an
  approval storm, retry amplification or a stall.
- **Isolate:** only the tasks that depend on that step pause, at safe checkpoints.
  Everything else keeps running.
- **Reset:** one explicit human decision clears the blocker, and each paused task
  resumes exactly once.

The breaker never decides for you. No trace, model output or dashboard click can
approve an action, and a pause counts as applied only when the agent's runtime
confirms it.

## Adopt it one step at a time

![Observe, Detect, Control](assets/swarmcircuit-ladder.png)

**1. Observe.** Wrap the tasks you already run to get a live task and agent graph
plus a timeline.

```python
from swarmcircuit import SwarmCircuit

with SwarmCircuit(project_id, sdk_token) as sc:
    with sc.run("research") as run:
        collect = run.task("collect", agent="researcher")
        with collect:
            ...                                   # your agent code, unchanged
```

**2. Detect.** Tell SwarmCircuit what depends on what, and what each agent is
waiting for. Detectors flag approval storms, retry cascades and stalls, each linked
to the events behind it.

```python
write = run.task("write", agent="writer")
write.depends_on(collect)                         # an explicit, real dependency

with collect:
    collect.retry_requested(2, "fetch-sources")   # retries are counted, not hidden
    collect.record_progress()                     # shows the task is still moving

with write:
    write.wait_for_approval({                     # the exact action that needs sign-off
        "principal": "writer-agent", "purpose": "quarterly report",
        "resource": "crm:customers", "counterparty": "internal",
        "permission_scope": "read", "policy_revision": "v1",
    })
```

**3. Control.** Add a checkpoint before each risky step. When the breaker trips,
only that branch pauses, and it resumes after one human decision.

```python
with sc.run("research", mode="control") as run:
    ...
    with run.runtime("my-host") as runtime:
        with write:
            runtime.checkpoint(write, action="before_publish", timeout=60)
            publish()                             # runs only when it's safe
```

## How it works

### Isolate the blocked branch

![Causal Backpressure](assets/swarmcircuit-backpressure.png)

When an approval is pending, SwarmCircuit computes exactly which tasks depend on
it. The operator previews that list, the agent runtime parks those tasks at
checkpoints, and one decision unblocks them. In a 2,160-trial simulated study,
this cut repeated approval requests from **62.7 to 17.3** compared with plain
deduplication, with **100% task completion**.
([Protocol and caveats](experiments/README.md))

### Check claims before they're used

![Verified handoffs](assets/swarmcircuit-handoff.png)

An agent's "done" is a claim. In the verified-handoff flow, a reviewer agent
critiques the real draft. A checker that is *not a model* then recomputes the
source data, and the current authority is rechecked before anything is
published. Failures are blocked and kept as evidence, never quietly replaced.

## Works alongside Langfuse and your existing tracing

SwarmCircuit doesn't replace your LLM observability. It covers a different layer:

| | LLM observability (e.g. Langfuse) | SwarmCircuit |
| --- | --- | --- |
| Looks at | Each LLM call | The team: who is waiting on whom |
| Answers | What did this call cost, and was it good? | Is a stuck step cascading? Should the next step run? |
| Acts | No, it records | Yes, it pauses dependent work at checkpoints |

Both are built on OpenTelemetry, so one tracer can feed both:

```python
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from swarmcircuit.instrumentation import create_otlp_provider

provider = create_otlp_provider("http://127.0.0.1:8000", sdk_token)   # SwarmCircuit
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(      # Langfuse, or any OTel backend
    endpoint="https://<langfuse-host>/api/public/otel/v1/traces",
    headers={"Authorization": "Basic <base64 public:secret key>"},
)))
sc = SwarmCircuit(project_id, sdk_token, tracer=provider.get_tracer("my-app"))
```

SwarmCircuit keeps the spans that belong to a run. SDK spans are tagged
automatically, and you can tag your own with `run.attributes()`. Your other backend
receives everything as usual. See your backend's OpenTelemetry guide for its exact
endpoint and auth.

## Quick start

You need Python 3.11+, [uv](https://docs.astral.sh/uv/) and Node.js 22.18+.

```bash
make bootstrap && make init-local && make db-init
make server                          # API on :8000
make studio-install && make studio   # Studio on :3000 (second terminal)
```

Open **http://127.0.0.1:3000 → Explore the guided demo**. Six agents write a sales
brief. Public research finishes on its own while the protected branch waits behind
**one** access request. Approve it, and the brief is analyzed, validated and
published. Deny it, and nothing protected runs.

The demo runs offline by default, with no API keys and no model calls. To watch real
model agents do the writer → reviewer handoff (capped at 3 calls), add any
OpenAI-compatible endpoint to `.env`:

```bash
SWARM_MODEL_BASE_URL=https://your-endpoint/v1
SWARM_MODEL_NAME=your-model
SWARM_MODEL_API_KEY=...
```

## Studio

![Workflow graph in Studio](design/refinement-2026-11-04/workflow.png)

| Overview | Incidents |
| --- | --- |
| ![Overview](design/refinement-2026-11-04/overview.png) | ![Incidents](design/refinement-2026-11-04/incidents.png) |

## More examples

| Command | What you'll see |
| --- | --- |
| `make demo SEED=7` | Six agents pile onto a shared approval, and the detectors flag the storm and the cascade |
| `make demo-control` | A task parks at a checkpoint, independent work finishes, then it resumes exactly once |
| `make demo-containment` | The breaker isolating a whole dependent branch |
| `make demo-payment` | Optional [GateKeep402](https://github.com/al1-nasir/gatekeep402) payment guard: ASK pauses the branch, DENY can never become ALLOW (`make init-mock && make server-mock` first) |
| `make research` | The full 2,160-trial policy comparison, with replay verification |

## Scope and security model

These are design choices, and it's better to know them up front:

- **Python SDK.** Traces can come from anywhere through OpenTelemetry, but
  detection and control need the Python SDK.
- **Cooperative control.** Pausing works where your code places checkpoints. It is
  not process isolation, and it does not defend against a malicious host.
- **Local, single operator.** Credentials stay on the server and never reach the
  browser. Prompts, tool bodies and payment headers are never stored.
- **Authority stays outside.** Approvals and payments belong to their own systems.
  SwarmCircuit never approves, retries or settles anything on its own.
- **No transport encryption.** Run it behind TLS/mTLS if your agents span machines.
  Inside, tokens are compared in constant time, session tokens are stored only as
  hashes, live-update tickets are HMAC-signed and single-use, and evidence is
  fingerprinted with SHA-256.

## Project structure

```text
packages/sdk/      Python SDK: tasks, signals, checkpoints, OpenTelemetry helper
packages/server/   FastAPI: ingestion, detectors, controller, payments, research
apps/studio/       Next.js + React Flow Studio
contracts/         OpenAPI contracts
examples/          Runnable scenarios
experiments/       Evaluation protocol
assets/            Demo GIF and diagrams (PNG + editable .excalidraw sources)
```

Development: run `make check` for ruff, mypy and pytest, and `make studio-check`
for TypeScript, tests and the production build.

## License

[MIT](LICENSE) © 2026 Muhammad Ali Nasir

---

<div align="center">

Built by **Muhammad Ali Nasir** · If SwarmCircuit is useful to you, a ⭐ helps others find it.

</div>
