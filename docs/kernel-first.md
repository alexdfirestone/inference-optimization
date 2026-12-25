# First study · Can a faster SwiGLU kernel improve serving?

[Overview](../README.md) · [Example specifications](experiment-specs.md) · [Evaluation rules](research-loop.md)

Use [Qwen3-1.7B](https://huggingface.co/Qwen/Qwen3-1.7B/blob/main/config.json), BF16, one 24 GB RTX 3090 and vLLM. This keeps the first investigation small enough to repeat. The model has 28 decoder layers and an intermediate width of 6,144. Distributed inference and GLM's repeated layers are outside this first study.

## 1. Establish the baseline

Pin the model and tokenizer revisions, vLLM build, GPU, driver, CUDA, PyTorch and Triton versions. Save server flags, cache policy, clocks, thermals and startup logs. Confirm the model responds sensibly. Warm up compilation, graph capture and caches before measuring. Record cold start separately.

| Scenario | Input tokens | Output tokens | Concurrent requests | Main measurement |
| --- | ---: | ---: | ---: | --- |
| Long prompt | 2,048 | 8 | 1 | Time to first token (TTFT) |
| Interactive generation | 128 | 128 | 1 | Inter-token latency (ITL) |
| Shared server | 128 | 64 | 8 | Output tokens per second meeting latency limits |

Start with fixed lengths for diagnosis. Add held-out, mixed-length traffic with recorded arrival times for the serving decision. A server under fixed concurrency receives fewer requests when it slows down. Replaying arrivals independently of completions exposes the resulting queue buildup.

## 2. Follow a token through the trace

Capture short, separate traces for the prompt and generation phases. Inspect the GPU timeline in Perfetto or Nsight Systems. Look for long kernels, repeated launches, idle gaps and CPU scheduling delays. Use Nsight Compute on an isolated operator if hardware counters are available.

Record shapes, strides, dtype, calls per step, selected backend and time on the critical path. Overlapping GPU durations cannot simply be added. If a kernel accounts for 4% of serial time, doubling its speed saves at most 2% of that time with everything else unchanged.

**Decision point.** If SwiGLU barely appears, keep it as a learning exercise and rank the actual bottleneck first for product research. If graph compilation already fused it away, document the fused path. Eager mode can help inspect the operator. Compare both builds under matching production settings before drawing a serving conclusion.

## 3. Reproduce the operation

The MLP projects each scheduled token into a gate vector and an up vector. For a packed contiguous input of shape `[rows, 12288]`, split the last dimension in half and compute `SiLU(gate) × up`. The output is `[rows, 6144]`. Rows count scheduled tokens, which can differ from the number of users.

Compare against [vLLM's fused SiLU-and-multiply path](https://github.com/vllm-project/vllm/blob/v0.13.0/vllm/model_executor/layers/activation.py). Also keep an independent high-precision reference for correctness. Replay observed row counts and test odd sizes, zeros, extreme finite values and representative activations. Reject invalid outputs. Preserve stock dispatch for unsupported layouts, devices and shapes.

## 4. Search, integrate and decide

1. Tune one shape at a time using the [kernel hypothesis](experiment-specs.md). Time warmed GPU work with synchronization and identical allocation boundaries.
2. Benchmark the selected candidate again on fresh inputs against stock. Save every timing, including losses. A small grid can be enumerated to check what hill climbing missed.
3. Route only eligible shapes to the candidate. Verify in a fresh trace that it executed. Include dispatch overhead in the full server test.
4. Replay all scenarios without profiling. Test output quality and compare latency, throughput and memory. Repeat in reverse order to expose drift.
5. Write the decision and next idea. If larger batches win but interactive decode regresses, investigate shape-dependent dispatch. If the operator wins but the server does not, check critical-path share and launch overhead before spending more GPU time.

A complete study leaves a baseline manifest, traces, a shape histogram, trial history, correctness evidence, paired serving results and a decision. No speedup is assumed.
