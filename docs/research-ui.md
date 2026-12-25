# Research UI · Which result would you choose?

[Overview](../README.md) · [Evaluation rules](research-loop.md)

The default view should answer three questions. What limits performance today? Which validated alternatives are available? What should the next experiment test?

## Workload overview

Keep the model revision, hardware, replay version, baseline, budget spent and remaining time visible. Show the active objective and service limits above the chart. Separate exploratory measurements from validated results.

### Example frontier

These invented measurements illustrate the UI. Every point uses the same arrival trace, GPU and evaluation window.

| Run | Change | P95 first token ↓ | Compliant output tok/s ↑ | Status |
| --- | --- | ---: | ---: | --- |
| A | Stock | 420 ms | 800 | Dominated by B |
| B | Kernel dispatch | 390 ms | 840 | Frontier |
| C | Larger batches | 470 ms | 930 | Frontier |
| D | Smaller chunks | 310 ms | 760 | Frontier |
| E | Aggressive batching | 560 ms | 980 | Exceeds 500 ms limit |

```text
Compliant output tokens/s ↑
  980 |                                  |     × E
  930 |                            ● C   |
  840 |               ● B                |
  800 |                    ○ A           |
  760 |  ● D                             |
      +----------------------------------|---------→ P95 TTFT (ms)
        310          390  420     470   500   560
```

For these two axes, a point dominates another when it is at least as good on both and strictly better on one. Filter hard constraints first, then compute the nondominated set. B beats A on both. D gives the quickest first response. C delivers the most compliant work under the limit. E stays visible as an excluded result. Tightening the limit to 400 ms removes C and makes B the throughput choice.

- **Change axes** between latency, compliant throughput, GPU cost per million compliant tokens and peak memory. Label units and optimization direction. Recompute the frontier on the selected axes and retain all other hard limits.
- **Show uncertainty** with intervals, sample counts and an indicator for unresolved differences. A plotted point estimate alone cannot promote a build.
- **Select a point** to inspect its parent, paired results, YAML diff, trace, kernel shapes and correctness evidence. Compare two points or fork an idea from either.
- **Keep comparisons fair.** Separate workload versions and hardware by default. Hardware comparisons need the same demand and an explicit price basis. Keep kernel microseconds on a separate chart from serving results.

### Metric definitions

TTFT includes queuing from request arrival to the first token. For this example, compute the p95 gap between successive output tokens per request, then the p95 of those request values for the ITL limit. Single-token responses have no gap and are reported separately.

Count output tokens only from successful requests meeting the individual TTFT and ITL thresholds. Divide by the full replay duration including drain time. Aggregate latency limits and error rates still apply to the run. Cost per million compliant tokens equals measured GPU spend × 1,000,000 divided by compliant token count. Show zero compliant work as infeasible.

## Research ideas

An idea card should make the proposed next experiment understandable before anyone spends GPU time.

| State | Idea | Evidence to inspect | Next decision |
| --- | --- | --- | --- |
| Needs evidence | Tune SwiGLU tiles | Time by row count and dispatch path | Is there enough exposed time? |
| Ready | Reduce prefill chunks | Decode gaps during prompt bursts | Allocate a replay budget |
| Blocked | Fuse two operations | Trace shows an existing fusion | Revisit after backend change |
| Inconclusive | Increase batch capacity | Wide tail latency interval | Extend replay or stop |

Opening an idea shows the hypothesis, author, expected gain, cost estimate, falsifying condition, editable draft YAML and linked predecessor. Mark estimated benefits separately from measured gains. Starting a campaign snapshots the draft. Editing a running experiment creates a new version.

## Campaign detail

Show a tree of restarts and neighboring trials, a best-so-far curve against GPU minutes, and a table of rejected trials with reasons. Let the researcher pause scheduling, cap spend, compare finalists and queue the next hypothesis. Closing a campaign should leave a decision, a link to the reproducible configuration and an explanation of what could change that decision.
