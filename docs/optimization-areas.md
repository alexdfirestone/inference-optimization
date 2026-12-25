# Optimization areas and roadmap

[Overview](../README.md) · [Research loops](research-loop.md)

Start with a kernel because the inputs, reference output and timing boundary can be isolated. Expand one decision at a time. Each area needs a measurable symptom, a legal change, a representative workload and a regression test.

| Area | Symptom | First change to test | What could go wrong? |
| --- | --- | --- | --- |
| GPU kernels | High exposed operator time | Change tile size or warp count | Numeric drift, slowdown on other shapes |
| Graphs and compilation | CPU gaps between launches | Capture another batch size or fuse a residual operation | Graph memory, recompilation, fallback |
| Attention | Long prompts dominate GPU time | Compare compatible attention backends by length | Masking errors, unsupported layouts |
| KV cache and memory | Preemption or fragmentation | Adjust block size, cache budget or prefix reuse | OOM, eviction, tenant isolation |
| Batching and scheduling | Decode stalls during long prefills | Vary chunk size, token budget or sequence cap | Starvation and tail latency |
| Admission and routing | Queue imbalance across replicas | Route by load, deadline or cached prefix | Unfair rejection, overloaded hot replica |
| Quantization | Weight bandwidth or capacity limit | Compare supported weight, activation or KV formats | Task-specific quality loss, conversion cost |
| Speculative decoding | Slow serial generation | Change draft model or proposal length | Low acceptance, extra memory, sampling errors |
| Sampling and CPU pipeline | GPU waits on host work | Batch tokenization or move sampling operations | Output distribution, streaming delay |
| Multi-GPU parallelism | Collective or pipeline stalls | Compare feasible tensor, pipeline, data and expert layouts | Replica fit, communication and expert imbalance |
| Prefill/decode separation | Incompatible prompt and decode demand | Change replica ratio or KV transfer policy | Network bottleneck, handoff latency |
| Fleet and hardware | High idle spend or saturation | Compare GPU types, replica counts and scaling thresholds | Cold starts and burst capacity |
| Model selection | Smaller models may meet the task | Compare approved model variants or routing policies | Capability loss or changed behavior |

## How the scope grows

1. **One kernel, one GPU.** Establish the [Qwen study](kernel-first.md). Recover the stock result, run several starts, test a finalist in vLLM and explain the outcome.
2. **One server, many users.** Replay bursts and shared prefixes. Tune scheduling and cache parameters. Plot the first [Pareto frontier](research-ui.md) and check short and long request classes separately.
3. **Multiple interacting changes.** Combine kernel and scheduling finalists. Track how the shape distribution changes. Test graph capture, precision and decoding alternatives under explicit quality limits.
4. **Multiple GPUs and replicas.** Add topology, network transfer and fleet cost to the experiment manifest. Use simulations to prune expensive candidates, then replay finalists on real hardware.
5. **Continuous research.** Trigger a new baseline when the model revision, runtime, hardware or traffic mix changes. Reuse earlier results to propose starting points and retest their assumptions.

## Boundaries for automated search

Allow local hill climbing over ordered values such as token budgets. Explore categorical choices such as GPU type or model family in separate branches. Reject layouts that cannot fit memory or violate topology constraints before paying for a run. Keep model changes and lossy precision changes opt-in. The original workload, evaluator and customer quality limits remain fixed throughout a comparison.
