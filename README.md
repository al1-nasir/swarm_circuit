<div align="center">

# SwarmCircuit

### Circuit breakers for AI agent teams

When one agent gets stuck, SwarmCircuit pauses only the work that depends on it.<br>
Everything else keeps running.

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-native-425CC7?logo=opentelemetry&logoColor=white)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

[Quick start](#quick-start) · [How it works](#how-it-works) · [Research](#research) · [Limits](#limits)

</div>

![Six agents share one pending approval: public work continues, protected work waits, one decision resumes it](assets/swarmcircuit-demo.gif)

## Why

Agents don't wait politely. When a step blocks on an approval or a slow tool, the
others retry, ask for the same approval again, or report "done" on work nobody
checked. One stuck step becomes a team-wide failure.

SwarmCircuit stops that spread. It's a Python SDK, a local server and a web Studio
that work with any Python agent framework.

## How it works

![One pending approval pauses only the tasks that depend on it](assets/swarmcircuit-backpressure.png)

- **Observe.** See a live graph of which agent is waiting on which task.
- **Detect.** Catch approval storms, retry cascades, stalls and dependency cycles
  with fixed rules, not a model.
- **Contain.** Pause the blocked branch at checkpoints in your code. A human makes
  the decision, then the branch resumes.

The demo also shows [verified handoffs](assets/swarmcircuit-handoff.png): a non-model
checker recomputes an agent's numbers before anything is published.

## Quick start

You need Python 3.11+, [uv](https://docs.astral.sh/uv/) and Node.js 22.18+.

```bash
git clone https://github.com/al1-nasir/swarm_circuit.git && cd swarm_circuit
make bootstrap init-local db-init
make server                          # terminal 1
make studio-install studio           # terminal 2
```

Open **http://127.0.0.1:3000** and choose the guided demo. It runs offline, with no
API keys.

## Add it to your agents

```python
from swarmcircuit import SwarmCircuit

with SwarmCircuit(project_id, sdk_token) as sc:
    with sc.run("research", mode="control") as run:
        collect = run.task("collect", agent="researcher")
        write = run.task("write", agent="writer")
        write.depends_on(collect)

        with run.runtime("my-host") as runtime:
            with collect:
                gather_sources()
            with write:
                runtime.checkpoint(write, action="before_publish")
                publish()  # runs only once nothing upstream is blocking it
```

`make init-local` writes the project ID and token to `.env`. See
[examples/](examples) for approvals, retries and containment.

<details>
<summary><b>Use it alongside Langfuse or another OpenTelemetry backend</b></summary>

<br>

Tracing tools tell you what each LLM call did. SwarmCircuit tells you whether the next
step should run. One tracer can feed both:

```python
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from swarmcircuit import SwarmCircuit
from swarmcircuit.instrumentation import create_otlp_provider

provider = create_otlp_provider("http://127.0.0.1:8000", sdk_token)
provider.add_span_processor(
    BatchSpanProcessor(
        OTLPSpanExporter(
            endpoint="https://<langfuse-host>/api/public/otel/v1/traces",
            headers={"Authorization": "Basic <base64 public:secret key>"},
        )
    )
)
sc = SwarmCircuit(project_id, sdk_token, tracer=provider.get_tracer("my-app"))
```

</details>

## Research

The design starts from published work on how agent teams fail:

| Source | What it informs here |
| --- | --- |
| [OWASP ASI08: Cascading Failures](https://genai.owasp.org/agentic-applications-2026/asi08-cascading-failures/) | The threat: one fault spreading through connected agents |
| [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) (MAST) | Tracking coordination, and checking work before handoff |
| [Multi-Agent Risks from Advanced AI](https://arxiv.org/abs/2502.14143) | The scope: miscoordination, not conflict or collusion |
| [AI Control](https://arxiv.org/abs/2312.06942) | The boundary: hostile agents need stronger controls than these |

I then compared eight coordination policies across nine simulated scenarios (2,160
trials). In a retry cascade, pausing the dependent branch cut repeated requests by
**72%** compared with deduplication, and all permitted work still finished.

It isn't the best policy everywhere. A dependency-aware scheduler sent even fewer
requests, and a wrong dependency or lost approval update can leave work paused.
[See all results and the method →](experiments/README.md#results)

## Limits

- **Cooperative, not a sandbox.** It pauses agents only at your checkpoints and won't
  stop a malicious one.
- **Local and single-operator.** Put it behind TLS if your agents span machines.
- **It never approves anything.** Decisions stay with people and your own systems.

## Contributing

Issues and pull requests are welcome. Run `make check` and `make studio-check` first.

[MIT](LICENSE) © 2026 Muhammad Ali Nasir
