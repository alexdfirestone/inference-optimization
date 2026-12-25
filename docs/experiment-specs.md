# YAML as a research notebook

[Overview](../README.md) · [Research loops](research-loop.md)

Separate the conditions of a fair test from the idea under investigation and the budget for trying it. These are proposed YAML examples embedded in Markdown. The IDs link the examples. All thresholds are illustrative.

## Workload · What must stay fixed?

```yaml
kind: workload
id: qwen3090-v1
model: Qwen/Qwen3-1.7B
revision: 70d244cc86ccca08cf5af4e1e306ecf908b1ad5e
hardware: {gpu: RTX-3090, count: 1, vram_gb: 24}
runtime: {engine: vllm, version: "0.13.0", dtype: bfloat16, max_model_len: 4096}
scenarios:
  - {id: prefill, input_tokens: 2048, output_tokens: 8, concurrency: 1}
  - {id: decode, input_tokens: 128, output_tokens: 128, concurrency: 1}
  - {id: shared, input_tokens: 128, output_tokens: 64, concurrency: 8}
replay:
  development: mixed-arrivals-v1
  holdout: sealed-arrivals-v1
objective: {metric: compliant_output_tokens_per_gpu_hour, direction: maximize}
limits:
  p95_ttft_ms: 500
  p95_itl_ms: 35
  max_error_fraction: 0.001
  max_quality_drop_percentage_points: 0.1
```

Resolve named traces, quality suite and exact software environment to immutable artifacts before starting. Changes to shared test conditions create a new comparison group. Holdout inputs and scoring rules stay outside the search agent's control.

## Hypothesis · What could prove the idea wrong?

```yaml
kind: hypothesis
id: swiglu-01
workload: qwen3090-v1
parent_baseline: stock-01
domain: kernel
evidence_needed: [decode-trace, prefill-trace, row-histogram]
claim: Larger tiles reduce launch-grid overhead for large prefill shapes.
target: {operator: silu_and_mul, dtype: bfloat16, width: 6144}
control: vllm_stock_fused
candidate: triton_swiglu_v1
parameters:
  block_size: [128, 256, 512, 1024, 2048]
  num_warps: [1, 2, 4, 8]
strata: {rows: [1, 8, 128, 2048]}
local_metric: {name: median_kernel_us, direction: minimize}
reject_if: No tested shape beats stock beyond the noise margin.
fallback: stock_for_unverified_shapes
```

A row count is a condition to test, never a knob the optimizer can change to earn a better score. Replace example strata with traced shapes. Save the original hypothesis even if later evidence contradicts it.

## Campaign · How much research is justified?

```yaml
kind: campaign
id: climb-01
hypothesis: swiglu-01
method: multi_start_hill_climb
starts:
  - {block_size: 256, num_warps: 2}
  - {block_size: 1024, num_warps: 4}
  - {block_size: 2048, num_warps: 8}
neighbor: one_adjacent_value_in_one_parameter
budget: {gpu_minutes: 45, max_unique_candidates: 80, reserve_validation_minutes: 15}
screen:
  warmup_ms: 100
  paired_rounds: 7
  min_relative_gain: 0.02
  stop_after_stalled_sweeps: 1
validation:
  reference: fp32_swiglu
  tolerances: {rtol: 0.016, atol: 0.002}
  serving_min_relative_gain: 0.01
  confidence: 0.95
  require_all_workload_limits: true
```

Count each shape and parameter combination once for the unique-candidate cap. Repeated measurements still consume time. Three starts share the budget and cached trials. Resolve ties by preferring the simpler implementation. If screening uses the available 30 minutes, reserve the remainder for validation. If evidence is insufficient, report uncertainty.

## A second idea using the same format

```yaml
kind: hypothesis
id: scheduling-01
workload: qwen3090-v1
parent_baseline: stock-01
domain: scheduling
evidence_needed: [queue-timeline, long-prompt-arrivals, decode-stalls]
claim: Smaller prefill chunks reduce decode stalls during bursts.
target: {scenario: mixed-arrivals-v1}
control: stock_scheduler
candidate: chunked_prefill
parameters:
  max_num_batched_tokens: [512, 1024, 2048, 4096]
  max_num_seqs: [8, 16, 32]
local_metric: {name: compliant_output_tokens_per_gpu_hour, direction: maximize}
reject_if: Long prompts starve or the held-out latency limits fail.
fallback: stock_scheduler
```

This idea needs its own campaign with scheduler starting points, replay windows and fairness checks. Only declared parameters may vary. Reject unknown fields, invalid combinations, missing artifacts and starts outside the search space. Treat identifiers as references to reviewed implementations. Keep shell commands, credentials and raw customer prompts out of specifications.

## What a trial records

Each trial links to its campaign, parent trial, baseline, resolved manifest, code diff and seed. Keep raw samples, correctness checks, resource costs, output artifacts, failure category and decision reason. Distinguish a crash from an invalid result, a valid loss and an inconclusive comparison. A retry creates a linked attempt and preserves the original.
