# Basalt benchmark handover

Basalt v0.11.0 · DeepSeek V4.1 Flash 1214 STQ 3.250 bpw · 1M configured context

[Local inference guide](README.md#local-inference) · [Wiki.js benchmark summary](https://labonsky.com/infrastructure#basalt-inference-benchmarks)

**Verified on 27 December 2026.** Keep split mode, one request, default speculation, direct NVMe reads and automatic CPU placement (15 workers). [All benchmark tables and test conditions](https://github.com/labonsky/basalt-cloud-lab#verified-results).

| Test | Result on this host |
| --- | --- |
| GPU placement | At 3,600 MT/s split beat peer and single GPU across all four workloads. Conversation reached 50.6, 42.3 and 31.6 tokens/s respectively. |
| Memory speed | Raising DDR5 from 3,600 to 6,000 MT/s increased read bandwidth from about 50 to 70 GB/s. Generation rose 30–37%, reaching 67.5 tokens/s for conversation, 197.3 for JSON, 68.1 for prose and 76.2 for code. |
| CPU workers | At 6,000 MT/s, 15 and 16 workers tied within noise. Eight workers averaged 2.3% less throughput and used 7–8% less CPU and GPU energy per token. Using 32 workers reduced throughput by 4.8%. |
| Speculation | At 3,600 MT/s, a window of 3 reduced JSON throughput by 26%. The conversation gain did not repeat reliably. |
| Concurrent requests | Four simultaneous requests delivered 45 tokens/s combined in one run at 3,600 MT/s. Two requests were not tested. |
| Context | A 128K limit gave no consistent advantage over 1M in short console tests. A 197K-token prompt passed recall and generated 47 tokens/s. The full 1M limit remains untested. |

## Worker count and power

At 6,000 MT/s the geometric means across four workloads were as follows. Each run had three warm passes. A separate screening at 3,600 MT/s found no speed gain from 24 or 31 workers.

| Workers | Mean tokens/s | Change vs 15 (reported 95% range) | CPU W | Runs |
|---:|---:|---:|---:|---:|
| 8 | 90.0 | −2.3% (−5.4 to +0.8%) | 133 | 1 |
| 14 | 90.4 | −1.9% (−3.5 to −0.2%) | 172 | 1 |
| **15** | **92.2** | Baseline | 174 | 3 |
| 16 | 92.0 | −0.2% (−1.9 to +1.5%) | 173 | 2 |
| 17 | 90.9 | −1.4% (−2.8 to +0.1%) | 174 | 1 |
| 32 | 87.8 | −4.8% (−6.5 to −2.9%) | 183 | 1 |

At 3,600 MT/s the trace attributed 35–63% of generation time to CPU expert waits. Tracing overhead was too small to measure. The wait share was not measured again at 6,000 MT/s.

## CPU placement

The Ryzen 9 9950X3D has two eight-core chiplets (CCDs). This test used shorter replies than the earlier benchmarks. Compare only within this table. Rates are geometric means across four workloads. Energy includes both GPUs and the CPU.

| Workers | Host thread | Tokens/s | Joules/token |
| --- | --- | ---: | ---: |
| A · 15 across both CCDs | Automatic | 85.7 | 6.00 |
| B · 8 on V-Cache | Automatic | 83.7 | 5.56 |
| C · 8 on frequency CCD | Automatic | 83.3 | 5.69 |
| D · 8 on V-Cache | Frequency CCD | 84.2 | 5.49 |
| E · 8 on frequency CCD | V-Cache | 84.2 | 5.62 |
| Control · 8 across both CCDs | Automatic | 83.6 | Unreported |

- Pinning workers gave no measurable advantage over the eight-worker control. Linux already kept the host on the opposite CCD 97% of the time in B and C. Separating the host thread changed throughput by +0.4% and +1.5%, both within noise. D used 8.5% less energy per token than A.
- The larger V-Cache showed no measurable speed advantage. A separate baseline check saw 93–94% L3 misses on V-Cache and 92–93% on the other CCD. The counter failed during the pinned runs. The measured V-Cache advantage was +0.9% with a 95% range of −1.0 to +2.8%. Both CCDs ran at 5.3–5.4 GHz.
- A ran first in a separate process with three warm passes. B–E rotated in one process with four warm passes each. The control had two. First-token times were 0.69–0.70 s. GPU utilization stayed near 56% and 46% at 145 W and 128 W. The post-test health and access checks passed after restoring default affinity.

## Time to first token

A 16K prompt improved from 5.5 to 5.0 s after the RAM change. A 1,500-token follow-up improved from 4.1 to 3.9 s. A separate test at 6,000 MT/s averaged two cached and two fresh requests per prompt size.

| New tokens | First token | Estimated data to GPUs |
| ---: | ---: | ---: |
| 32 | 0.36 s | 10 GB |
| 128 | 1.09 s | 32 GB |
| 512 | 2.44 s | 77 GB |
| 1,500 | 3.19 s | 115 GB |
| 8,192 | 4.22 s | 159 GB |

- Both GPUs ran at PCIe 5.0 x8 under load. At 57.7 GB/s combined, moving 115 GB takes at least about 2 s. The remaining delay is unexplained. Transfer estimates carry roughly 10% uncertainty.
- Keep long documents in the same conversation and send short follow-ups. The 197K test took 50 s to start and its follow-up began in 0.4 s.
- Every complete JSON object checked passed. Code replies reached the output cap, so their correctness was not verified.

## Mistral 5 Nano benchmarks

27–28 December 2026 · Basalt v0.11.0 · `Mistral-5-Nano-Preview-MXFP4.basalt` · [Complete measurements and methods](https://github.com/labonsky/basalt-cloud-lab#mistral-5-nano-benchmarks)

The [launcher](https://github.com/labonsky/basalt-cloud-lab#start) supports one active model at a time. Leave both stopped until requested. Both reuse the same API key, 1M context and temporary Tailscale Serve forward on port `18080`.

- Run `python3 basalt.py install mistral` if needed while stopped. The installer reuses an existing pack in the managed models directory. Start with `python3 basalt.py start mistral` for tensor mode, INT8 KV, speculation 4 and one text slot.
- To switch back, finish any requests, run `python3 basalt.py stop`, then `python3 basalt.py start deepseek`. Omitting the model still selects DeepSeek. The optional `--peer` switch applies only to DeepSeek.
- Only tensor is exposed for Mistral. The benchmark data below predates launcher integration. Live Mistral startup and Tailscale access through the new launcher remain unverified.

### Mode selection

All rows use `--kv int8 --spec 4 --max-context 1048576`. The first two rows use `basalt-bench`. The pool results come from a separate server test including queueing and overhead.

| Goal | GPU selection | Result |
|---|---|---|
| One text request | `--gpu 0,1 --gpu-mode tensor` | 502 conversation, 485 prose and 2,067 repetitive JSON tokens/s. No image support. |
| Long input with a short reply | `--gpu 0` | 14,871 and 16,062 prefill tokens/s for the 16K and 64K fixtures. |
| Aggregate throughput | `--gpu 0,1 --gpu-mode pool`, one slot per GPU | 635 tokens/s with two requests, 634 with four. Two-prompt prefill reached 22,980 tokens/s. |
| Lower first-token latency at four requests | Pool, two slots per GPU | Median wait fell from 1.51 to 0.44 s. Throughput fell to 557 tokens/s. |

- Tensor led the server test with one request at 491 tokens/s. At two requests, pool with one slot per GPU reached the first token in 0.17 s versus 1.02 s for tensor.
- Peer alone started with all 14,848 experts on GPU. The planner projects full residency through 712,704 tokens. Tensor started at 98.0% at the 1M limit, with 0.02% of conversation lookups handled by the CPU. Its projected residency at a full 1M is 85.6%. No mode spilled experts to NVMe.
- At a 1M limit, tensor conversation and prose rates were roughly 7× the earlier DeepSeek rates at 6,000 MT/s. Different scripts limit that comparison. Answer quality was not measured.

### Repeating the tests

- Use the same three configured limits (128K, 256K and 1M), 15 automatic workers, vision off and `--seed 1 -r 3` for single-request comparisons. The longest actual prompt was 59,331 tokens. A 1M limit does not establish full-window performance.
- Use the separate server test for concurrency. It measured four prompts of 1,000 output tokens each, with three repetitions per setting. Two slots per GPU reduced expert capacity and sometimes sent both requests to one GPU. Pool spreading remains untested.
- Run long tests in a detached session. An interrupted run failed to restore the prior service. Record the intended service state before testing and verify it afterwards.
