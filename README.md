# Inference optimization research

**Which change would let this model serve more users on this hardware, within their latency and quality limits?**

This repository describes a proposed research system. Start with one GPU kernel, learn how to evaluate a change reliably, then use the same process for scheduling, memory and distributed inference. All examples are design sketches. No experiments have run.

## Start here

| Question | Design note |
| --- | --- |
| What should we try first on one affordable GPU? | [A kernel experiment on Qwen3](docs/kernel-first.md) |
| What belongs in YAML? | [Workloads, hypotheses and search parameters](docs/experiment-specs.md) |
| How do many searches build on one another? | [Research loops and evaluation](docs/research-loop.md) |
| How do I choose between a faster first token and more users? | [Research UI and Pareto frontier](docs/research-ui.md) |
| What else can we optimize? | [Optimization areas and roadmap](docs/optimization-areas.md) |

## One research round

```mermaid
flowchart TD
  A[Freeze workload and measure stock server] --> B[Profile prefill and decode]
  B --> C[Rank ideas by evidence, potential gain and cost]
  C --> D[Choose a hypothesis and bounded search space]
  D --> E[Run hill climbs from different starting points]
  E --> F[Check correctness and replay finalists]
  F --> G{Validated improvement?}
  G -->|Yes| H[Save a new baseline and rollback reference]
  H --> B
  G -->|No or uncertain| I[Record evidence and keep current baseline]
  I --> C
  C -->|Budget exhausted or no promising ideas| J[Report trade-offs and open questions]
```

The first milestone is a reproducible decision about one kernel. A faster microbenchmark with unchanged serving performance is a useful negative result. The research record should explain why it happened and what to test next.

## What a customer gets

A comparison against their starting deployment, a set of measured trade-offs, and the exact model, runtime and configuration behind each result. A recommendation should include its workload limits, evidence, research cost and rollback target. Production rollout is a separate customer decision.
