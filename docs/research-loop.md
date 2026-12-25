# From research ideas to a new baseline

[Overview](../README.md) · [Specifications](experiment-specs.md) · [UI](research-ui.md)

## Three decisions at different timescales

| Loop | Decision | Evidence returned |
| --- | --- | --- |
| Research round | Which bottleneck deserves the next GPU hour? | Ranked hypotheses, revised baseline or reason to stop |
| Campaign | Which competing approaches deserve full testing? | Shortlist, uncertainty and cost by approach |
| Hill climb | Which neighboring change should we keep? | Correctness, timings and parent-child history |

### Research round

Freeze the customer's workload and reproduce stock performance. Profile separately from timing. For every idea, capture the observed symptom, suspected mechanism, expected metric movement, falsifying test and cost. Estimate priority from probability of success × plausible serving benefit divided by GPU minutes. Use critical-path share to bound the benefit and reserve some budget for uncertain ideas.

### Campaign

Branch every search from the same immutable parent. Give each start a seed and a budget. Independent sessions can run on equivalent isolated workers. On one GPU, serialize measurements to avoid interference. Compare the finalists against the original control even when each improved on its immediate parent.

### Hill climb

For each starting point, evaluate legal neighbors by moving one parameter one position in its ordered list. A start of (512, 4) has neighbors (256, 4), (1024, 4), (512, 2) and (512, 8). Reject correctness failures before timing. Move to the best reproducible improvement, then repeat. Stop at a plateau, exhausted budget or repeated infrastructure failure.

Reuse evidence only for matching code, conditions and inputs. Random restarts can escape local optima. Try joint moves when adjacent changes interact. Use enumeration for tiny grids, Bayesian search for expensive continuous parameters and independent branches for different algorithms. A backend switch has no natural numeric neighbor.

## Evaluation and promotion

1. **Build in isolation.** Run generated changes on disposable workers with bounded time, memory and spending. Keep customer secrets and evaluator write access outside the worker.
2. **Verify behavior.** Compare with a trusted reference. Check shapes, numerical tolerances, nonfinite values, model logits and a task-level quality suite. Scheduler changes also need cancellation, fairness and starvation tests.
3. **Screen cheaply.** Warm up each candidate. Interleave paired control and candidate trials on the same device. Record thermal drift and timing distributions. Discard invalid runs with an explicit reason.
4. **Replay finalists.** Confirm the code path in a trace. Turn off profilers for timing. Replay identical traffic with enough independent windows to evaluate tails. Include failures, queue time and timeouts. A handful of requests cannot establish p95 performance.
5. **Decide on fresh data.** Use a paired bootstrap over independent replay windows. Require the lower confidence bound for relative gain to exceed the configured minimum and all quality and service limits to pass. If uncertainty overlaps the threshold, collect more evidence within budget or mark inconclusive. Limit repeated holdout access and refresh it across rounds.
6. **Retain alternatives.** Save feasible trade-offs on the [frontier](research-ui.md). Promote a new research baseline only under the selected objective. Preserve the prior baseline for rollback. Customer deployment requires a separate decision.

## Learning from interactions

Suppose smaller prefill chunks shorten queues while a new kernel accelerates 2,048-row batches. The scheduler may eliminate those batches. Replay stock, scheduler only, kernel only and both together. Compare the shape distributions and the full workload. Never add the two reported gains.

After a promotion, profile again and update the idea queue. After a loss, record whether the hypothesis failed, the implementation failed or the workload rarely exercised the change. Revisit an old result when a new GPU, runtime, shape distribution or code revision changes the premise.

## Responsibilities

The planner proposes ideas and budgets. A runner provisions isolated workers and preserves artifacts. An independent evaluator owns the benchmark, limits and promotion rules. A research store links every decision to its inputs, including negative results. A UI exposes the evidence and lets an operator pause or narrow a campaign. Keep traces tenant-scoped and reuse customer-derived measurements across tenants only with permission.
