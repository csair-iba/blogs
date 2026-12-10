---
layout: post
math: true
title: "PiSSM: Distributed CPU Inference Across Small Edge Devices"
date: "2026-12-10"
author: syed-taha
category: "Machine Learning Systems"
tags: ["Distributed Systems", "SSM", "Mamba", "Transformers", "Quantization", "C++", "Raspberry Pi"]
excerpt: "Running state space models and transformers across CPU-only Raspberry Pi 5 boards: pipeline parallelism, 8-bit and 4-bit SIMD kernels, prefix caching, and measured cluster results."
---

* TOC
{:toc}
Large language models usually assume a GPU with enough memory to hold every weight in one place, or a hosted API that does the same on someone else's machine. Small computers on a local network look very different: a few CPU cores, a few gigabytes of RAM, a narrow memory bus, and no GPU. A model that does not fit in RAM cannot run at all.

[PiSSM](https://github.com/syedtaha22/PiSSM) is a distributed CPU inference system built for clusters of small Linux devices such as the Raspberry Pi 5. It splits a language model by layer across multiple CPU-only boards, runs quantized 8-bit or 4-bit weights on native NEON or AVX2 kernels in C++17, and serves the whole cluster behind one OpenAI-compatible HTTP API. It runs both state space models (`mamba`, `falcon_mamba`) and transformers (`llama`, `mistral`, `qwen2`), with no PyTorch required on any worker.

## The memory wall

Memory capacity is the first limit on edge hardware. Speed matters only after the model fits.

Running a language model needs three things at once: all model weights resident in RAM, working memory for each active conversation, and fast reads from memory on every generated token. A single 4 GB Raspberry Pi 5 leaves about 3 GB of usable memory after the operating system. Qwen2.5-3B-Instruct [^1], a 3B-parameter model with a 6.2 GB float16 checkpoint, still needs about 3,433 MB in 8-bit quantization with four 2,048-token sessions. That exceeds a single board.

The second limit is memory bandwidth. Generating one token at batch size 1 reads every weight of the model once for roughly two floating-point operations per weight. Under the Roofline performance model [^2], that low arithmetic intensity places single-token decoding well inside the memory-bandwidth regime rather than the compute regime [^3]:

$$
\text{tokens/s} \approx \frac{\text{effective memory bandwidth}}{\text{weight bytes read per token}}
$$

The standalone engine numbers on a four-thread Raspberry Pi 5 follow this ceiling across a 15x range in weight size: Mamba-130M in `q8` (145 MB) decodes at 67 tokens/s (9.7 GB/s), Mamba-130M in `q4` (103 MB) reaches 95 tokens/s (9.8 GB/s), and Mamba-1.4B in `q8` (1,545 MB) runs at 6.8 tokens/s (10.5 GB/s). Every model sits at roughly 9.5 to 10.5 GB/s of sustained weight-read bandwidth, regardless of idle arithmetic units.

Prefill behaves differently. Reading a prompt processes many tokens against each weight loaded from RAM, raising arithmetic intensity until compute throughput becomes the bottleneck [^3]. An edge inference engine has to attack both limits: fewer bytes per weight for decoding, and parallel integer arithmetic with weight reuse for prefill.

## Pipeline parallelism on small devices

Several small devices can pool their RAM to hold one model that none of them can fit alone. A language model is a stack of sequential layers, so cutting between two layers is a clean boundary for pipeline parallelism across machines [^4].

### A two-board split in practice

Take Qwen2.5-3B-Instruct [^1] in `q8` on two 4 GB Raspberry Pi 5 boards. Each board leaves about 3 GB of usable RAM, while the 36-layer model with four 2,048-token sessions needs 3,433 MB. Neither board can load it alone. Splitting the model into layers 0 to 17 on Worker 1 and layers 18 to 35 on Worker 2 brings measured peak memory down to 1.8 GB per board, leaving headroom on both machines for session state and scratch buffers.

For a single request, the two boards still execute sequentially. On this two-board setup, Qwen2.5-3B decodes one request at 3.54 tokens/s, or 282 ms per token end to end: roughly 141 ms on Worker 1, a sub-millisecond gRPC transfer carrying an 8 KB activation tensor ($d_{\text{model}} = 2048$ in `f32`), and roughly 141 ms on Worker 2. Adding the second board doubled the usable memory pool, not single-request decode speed.

When multiple pieces of work are in flight, both boards compute at the same time:

![Sequence diagram of two-board pipeline overlap on Qwen2.5-3B in q8 across Orchestrator, Worker 1 (layers 0 to 17), and Worker 2 (layers 18 to 35): Request A runs on Worker 1 from 0 to 141 ms while Worker 2 waits, then Request A moves to Worker 2 as Request B starts on Worker 1 from 141 to 282 ms, and Request C starts on Worker 1 as Request B moves to Worker 2 from 282 to 423 ms while sampled tokens return](/blogs/images/pissm-two-board-sequence.webp)

Once the pipeline fills, both boards run concurrently instead of taking turns. The same overlap applies inside a single long prompt when it is split into 64-token chunks: Worker 2 processes chunk 1 while Worker 1 starts chunk 2. Combined with per-worker weight-read batching, four concurrent streams on this two-board cluster reach 11.0 tokens/s in aggregate, more than triple the single-request rate of 3.54 tokens/s.

### Cluster layout

PiSSM divides responsibilities between one orchestrator and any number of worker nodes. The orchestrator maintains a live registry of worker heartbeats, plans layer splits from each node's free memory, and exposes the HTTP API (`/infer`, `/v1/completions`, `/v1/chat/completions`, health probes, and Prometheus metrics). Workers load their assigned slice of layers into a native C++17 shard and communicate with each other over gRPC.

![Architecture of PiSSM splitting a 36-layer model across three workers under one orchestrator: the orchestrator sends a request to Worker 1, activations flow forward from Worker 1 through Worker 2 to Worker 3, Worker 3 samples the token id and returns it directly to Worker 1, and Worker 1 streams tokens back to the orchestrator](/blogs/images/pissm-pipeline.webp)

Two design choices keep per-token overhead low. First, the worker owning the first shard runs the token loop itself and streams tokens back to the orchestrator, so the orchestrator stays off the per-token critical path. Second, the last worker owns the final normalization, language model head, and sampler. It sends back a single sampled token ID rather than a full vocabulary logit vector. When a model fits on a single board, the dispatcher puts every layer on that board and avoids network hops between tokens altogether.

## Cluster benchmarks

### Test setup

Cluster measurements ran on four Raspberry Pi 5 boards connected through a gigabit Ethernet switch. Each board has four Arm Cortex-A76 cores at 2.4 GHz, 4 GB of RAM (about 3 GB usable), the `ondemand` CPU frequency governor, and an SD card for checkpoint and cache storage. One board ran the orchestrator. Three boards ran worker processes with four engine threads each. Every cluster measurement went through the orchestrator's HTTP API.

| Hardware parameter | Per board |
|:---|:---|
| CPU | 4 x Arm Cortex-A76 at 2.4 GHz (NEON `sdot`) |
| Memory | 4 GB total (about 3 GB usable) |
| Network | Gigabit Ethernet switch |
| Storage | SD card |

Models tested on the cluster were SmolLM2-135M [^6], TinyLlama-1.1B [^7], and Qwen2.5-3B-Instruct [^1] (transformers), along with Mamba-130M, Mamba-370M, and Mamba-1.4B [^8] (state space models). Weights were stored in `q8` unless noted. Where multiple worker counts were compared for models that fit on one board, `--memory-budget-mb` forced the exact stage count.

> During the Raspberry Pi 5 runs, `vcgencmd get_throttled` returned `0xf0000` (all four latching history flags set since boot: under-voltage, ARM frequency capping, throttling, and soft temperature limit [^5]), and the SoC reached 79 °C. Boards with an adequate power supply and active cooling may reach higher throughput than the numbers below.

### Models larger than one board

Qwen2.5-3B-Instruct (36 layers, 6.2 GB checkpoint) cannot fit on a single 4 GB Pi 5 in `q8` with four 2,048-token sessions (3,433 MB required against about 3 GB usable). The orchestrator refuses single-board placement and splits the 36 layers evenly across two boards without manual configuration.

| Weights | Boards | Layers per board | Decode (tokens/s) | Peak memory per board |
|:---|---:|:---|---:|---:|
| `q8` | 2 | 18, 18 | 3.54 | 1.8 GB |
| `q8` | 3 | 12, 12, 12 | 3.34 | 1.0 to 1.3 GB |
| `f16` | 3 | 12, 12, 12 | 1.66 | 1.8 to 2.4 GB |
| `q4` | 1 | 36 | 5.66 | 1.9 GB |

For the 3-board `q8` row, `--memory-budget-mb 1800` forced the third stage. In `f16`, three boards hold the 6.2 GB model at 1.8 to 2.4 GB per board and decode at 1.66 tokens/s. In `q4`, the same 3B model shrinks to 1.9 GB peak and fits on one board at 5.66 tokens/s.

Adding a third board to Qwen2.5-3B in `q8` trims peak RAM per board from 1.8 GB down to 1.0 to 1.3 GB and cuts long-prompt wait times by roughly a third:

| Prompt length (tokens) | TTFT on 2 boards | TTFT on 3 boards |
|---:|---:|---:|
| 15 | 0.91 s | 0.85 s |
| 116 | 5.29 s | 4.39 s |
| 465 | 19.92 s | 13.63 s |
| 927 | 40.09 s | 28.83 s |

Scaling linearly from the 3B memory measurements gives rough upper bounds for a 3-worker cluster of 4 GB boards: about 8B parameters in `q8` (versus 2.6B on one board) and about 14B parameters in `q4` (versus 4.7B on one board). Nothing larger than 3B was run in these tests, so those ceilings are estimates.

### Time to first token and decode speed

Across all five smaller models on the Raspberry Pi 5 cluster, adding boards cuts time to first token (TTFT) on long prompts and slightly slows single-request decoding.

![Grouped bar charts comparing 1, 2, and 3 Raspberry Pi 5 boards across Mamba 130M, Mamba 370M, Mamba 1.4B, SmolLM2, and TinyLlama in q8: time to first token drops to 39 to 47 percent of single-board latency on three boards, while decode speed stays flat or falls to 72 to 97 percent](/blogs/images/pissm-cluster-scaling.webp)

Every row below uses `q8` weights, greedy decoding of 64 new tokens, and a 367-token prompt (441 tokens for TinyLlama). "Saved state" is the second turn of a conversation served from the prefix cache. "4 streams" is aggregate throughput across four simultaneous 32-token requests.

| Model | Workers | Decode (tokens/s) | Cold TTFT | Saved state TTFT | 4 streams (tokens/s) |
|:---|---:|---:|---:|---:|---:|
| Mamba-130M | 1 | 68.9 | 1,154 ms | 24 ms | 178 |
| Mamba-130M | 2 | 57.4 | 722 ms | 27 ms | 165 |
| Mamba-130M | 3 | 51.4 | 546 ms | 28 ms | 184 |
| Mamba-370M | 1 | 21.4 | 4,499 ms | 73 ms | 57 |
| Mamba-370M | 2 | 22.8 | 2,313 ms | 70 ms | 81 |
| Mamba-370M | 3 | 19.3 | 1,795 ms | 73 ms | 79 |
| Mamba-1.4B | 1 | 6.95 | 16,680 ms | 250 ms | 18 |
| Mamba-1.4B | 2 | 6.54 | 8,746 ms | 216 ms | 26 |
| Mamba-1.4B | 3 | 6.46 | 6,517 ms | 217 ms | 32 |
| SmolLM2-135M | 1 | 75.8 | 1,375 ms | 34 ms | 215 |
| SmolLM2-135M | 2 | 62.5 | 799 ms | 36 ms | 191 |
| SmolLM2-135M | 3 | 54.3 | 632 ms | 36 ms | 191 |
| TinyLlama-1.1B | 1 | 9.32 | 12,083 ms | 400 ms | 29 |
| TinyLlama-1.1B | 2 | 9.57 | 6,627 ms | 349 ms | 38 |
| TinyLlama-1.1B | 3 | 9.07 | 4,976 ms | 354 ms | 45 |

The numbers follow the two-board pipeline model closely. On Mamba-1.4B, moving from 1 worker to 3 cuts cold TTFT from 16.68 s to 6.52 s (a 2.56x speedup) because chunks of the prompt run concurrently across boards. Single-request decode drops from 6.95 to 6.46 tokens/s because each added stage pays one network hop per token. On the smaller 130M and 135M models, compute per token is only 13 to 15 ms, so two extra network hops take a larger share and pull decode down by 25 to 28 percent.

### Concurrency, prefix caching, and drafting

Three runtime optimizations lift throughput and responsiveness without changing the model weights or outputs.

**Concurrent batching.** Serving four streams at once on a single Pi 5 raises aggregate throughput by 2.6x to 3.1x over one stream: SmolLM2-135M climbs from 75.8 to 215 tokens/s, Mamba-130M from 68.9 to 178 tokens/s, and TinyLlama-1.1B from 9.32 to 29 tokens/s. On two boards running Qwen2.5-3B in `q8`, four concurrent streams reach 11.0 tokens/s versus 3.54 tokens/s for one stream, and 40 sequential batches of 4 concurrent 32-token requests all completed at 10.4 tokens/s. Because decode is memory-bandwidth bound, reading each weight once to advance multiple active sessions turns wasted CPU cycles into extra tokens.

**Prefix caching.** Chat clients resend the full conversation history on every turn. Restoring the cached session state cuts second-turn TTFT by 30x to 62x on one board: TinyLlama-1.1B drops from 12.08 s to 0.40 s (30x), SmolLM2-135M from 1.38 s to 0.034 s (41x), and Mamba-370M from 4.50 s to 0.073 s (62x). On two boards running Qwen2.5-3B in `q8`, a 367-token prompt drops from 15.8 s cold to 0.4 s on the second turn.

**N-gram speculative decoding.** When a prompt or reply contains repeated text such as code, drafting candidate continuations from earlier n-grams and verifying them in one forward pass raises decode speed by 1.4x to 1.8x with identical output tokens (48 new tokens on the Pi 5 cluster, `q8`):

| Model | Workers | Code prompt: plain -> drafting | Prose prompt: plain -> drafting |
|:---|---:|---:|---:|
| Mamba-130M | 1 | 55.3 -> 89.1 tok/s | 67.3 -> 79.7 tok/s |
| Mamba-130M | 3 | 45.7 -> 78.6 tok/s | 52.0 -> 57.9 tok/s |
| SmolLM2-135M | 1 | 73.9 -> 104.8 tok/s | 74.4 -> 113.9 tok/s |
| SmolLM2-135M | 3 | 54.3 -> 82.1 tok/s | 56.6 -> 78.9 tok/s |
| TinyLlama-1.1B | 1 | 9.1 -> 14.6 tok/s | 8.8 -> 8.8 tok/s |
| TinyLlama-1.1B | 3 | 9.1 -> 16.1 tok/s | 9.2 -> 9.2 tok/s |
| Qwen2.5-3B | 2 | 3.5 -> 4.9 tok/s | no gain |

On non-repetitive prose, TinyLlama-1.1B and Qwen2.5-3B see no speedup and no measurable slowdown, because the drafter backs off after repeated misses.

### Failover

Killing a worker mid-generation does not drop the request. On the Pi 5 cluster, killing a worker during a 400-token generation triggered a replan across the remaining boards, and the client received all 400 tokens. Killing one worker during a 150-token Qwen2.5-3B generation with a cold standby third board (no warm weight cache on disk) completed all 150 tokens in 237 s, including quantization and reload on the standby board. On a warm weight cache, reloading Qwen2.5-3B takes about 35 s instead of 142 s cold.

### Quantization quality

Weight quantization was checked against PyTorch `f32` reference implementations by scoring 300 tokens of English text token by token and measuring the increase in mean negative log-likelihood (NLL; 0.000 means no measured loss):

| Model | `f16` delta NLL | `q8` delta NLL | `q4` delta NLL |
|:---|---:|---:|---:|
| SmolLM2-135M (transformer) | 0.0000 | -0.0005 | +0.142 |
| Mamba-130M (state space) | 0.0000 | +0.048 | +0.695 |

With `f32` weights, greedy decoding matches PyTorch across all 24 checked tokens on both models. In `q8`, the transformer shows no measured loss, while Mamba-130M is more sensitive (+0.048 NLL). Keeping activations in float roughly halves Mamba's `q8` delta (+0.022), and storing the tied embedding and head in `f16` instead of `q8` lowers it further to +0.011. That trade-off adds 36 MB of weight reads per token and slows Mamba-130M decoding by 27 percent, so PiSSM keeps them in `q8` by default. In `q4`, Mamba's loss (+0.695) is large enough that `q8` or `f16` is the better choice whenever memory allows.

> This quality check uses 300 tokens of English text. On Qwen2.5-3B across eight 32-token greedy prompts compared with `f16`, `q8` matched `f16` verbatim on 3 of 8 prompts (59 percent mean shared prefix) and `q4` matched verbatim on 0 of 8 (24 percent). These are small diagnostic checks of drift, not full downstream benchmarks.

## Inside the engine

The cluster results come from four parts working together: a native C++17 quantization and SIMD engine, distinct state representations for SSMs and transformers, pipelined gRPC execution, and memory-aware orchestration.

### Weight quantization and SIMD kernels

PiSSM stores large projection matrices in blocks of 32 weights, each paired with a single 16-bit floating-point scale factor $d$:

- **`q8` (1.0625 bytes/weight):** one 2-byte `f16` scale $d = \max_i \lvert w_i \rvert / 127$ followed by 32 signed 8-bit integers ($34\text{ bytes} / 32 = 1.0625$).
- **`q4` (0.5625 bytes/weight):** one 2-byte `f16` scale followed by 16 bytes holding 32 packed 4-bit unsigned nibbles ($18\text{ bytes} / 32 = 0.5625$).

Small, sensitive tensors stay at higher precision. RMSNorm weights, biases, the Mamba $A$ and $D$ parameters, and the 1D convolution kernel stay in `f32`. In `q4` mode, the embedding, language model head, Mamba `x_proj`, and transformer key/value projections stay in `q8`, while the Mamba time-step projection stays in `f32`. When a node owns both a tied embedding and the language model head, the matrix is stored once.

![Bar chart of Mamba 130M single-thread decode speed by weight format on x86: f32 at 517 MB decodes at 19 tokens per second, q8 at 145 MB reaches 55 tokens per second, and q4 at 103 MB reaches 60 tokens per second](/blogs/images/pissm-decode-quantization.webp)

The chart above shows the bandwidth effect directly on one core of an Intel Core i5-1035G1 (AVX2): cutting Mamba-130M weights from 517 MB (`f32`) to 145 MB (`q8`) raises single-thread decode from 19 to 55 tokens/s (a 2.9x jump), and `q4` (103 MB) reaches 60 tokens/s. On a Raspberry Pi 5 with four threads, the same model reaches 67 tokens/s in `q8` and 95 tokens/s in `q4` inside the standalone engine benchmark.

At run time, input activations are quantized to `q8` per 32-value block. Each matrix-vector product then runs as an integer dot product over 32-element blocks with a single floating-point scale multiply per block:

- **x86-64 (AVX2):** `maddubs` and `madd` integer dot products.
- **Arm64 (aarch64):** NEON `sdot` when the CPU advertises the Armv8.2-A dot-product extension (implemented on the Pi 5's Cortex-A76 [^9]), falling back to widening multiplies otherwise. Every NEON kernel is verified against the portable C++ reference via an intrinsics emulation layer in `engine/tests/`.
- **Prefill weight reuse:** during prefill, each weight block is loaded and unpacked once and applied to four activation rows. Single-row decode accumulates in the exact same order, so a token's numerical result does not depend on batch size.
- **Thread pool and vector math:** a persistent thread pool splits matrix rows across cores. Idle workers spin for 60 µs before sleeping, avoiding OS wake-up latency between back-to-back matrix products inside a token step while using zero CPU when idle. Exponential, softplus, and SiLU activations use vectorized polynomial approximations with relative error near $10^{-7}$.

Checkpoints load from `safetensors` files via `mmap`, quantizing one tensor at a time so peak loading RAM stays near one quantized shard rather than two full copies. After the first load, quantized matrices are written per layer to `~/.cache/pissm/weights` with a CRC-32 per matrix. Later loads `mmap` the cache files read-only directly into the engine, cutting Mamba-130M reload time from 0.48 s to 0.07 s (and Qwen2.5-3B on Pi 5 SD cards from 142 s to 35 s) while letting the Linux kernel evict clean weight pages under memory pressure instead of swapping.

### State space layers and transformers

Both model families run through the same pipeline interface, but their per-session memory scales completely differently with sequence length.

A Mamba layer [^8] carries two fixed buffers per session: a short causal convolution window of width $d_{\text{conv}} - 1$ and a recurrent hidden state of size $d_{\text{state}}$ per inner channel $d_{\text{inner}}$. Total session state across $L$ layers in `f32` is constant in sequence length:

$$
M_{\text{SSM}} = L \cdot (d_{\text{conv}} - 1 + d_{\text{state}}) \cdot d_{\text{inner}} \cdot 4 \text{ bytes}
$$

For Mamba-1.4B ($L = 48$, $d_{\text{conv}} = 4$, $d_{\text{state}} = 16$, $d_{\text{inner}} = 4096$), one session takes $48 \times 19 \times 4096 \times 4 = 14.25\text{ MiB}$, whether the conversation is 50 tokens long or 50,000 tokens long.

A transformer layer stores a key and value cache in `f16` (2 bytes per element) up to the session's `max_context` bound $C$, shared across query heads via grouped-query attention [^10] with $H_{\text{kv}}$ key/value heads of width $d_{\text{head}}$:

$$
M_{\text{KV}} = 2 \cdot L \cdot H_{\text{kv}} \cdot C \cdot d_{\text{head}} \cdot 2 \text{ bytes}
$$

For TinyLlama-1.1B ($L = 22$, $H_{\text{kv}} = 4$, $d_{\text{head}} = 64$), one session at $C = 2048$ takes $2 \times 22 \times 4 \times 2048 \times 64 \times 2 = 44.0\text{ MiB}$. At $C = 8192$, that grows to 176.0 MiB per session. Even with 8:1 grouped-query attention, a 2,048-token transformer session takes three times the state memory of a larger 1.4B state space model.

### Pipelined prefill and worker-driven decoding

Long prompts are split into 64-token chunks. On a single board, chunking bounds scratch memory so a 2,000-token prompt uses the same temporary buffers as a 64-token prompt. Across multiple boards, chunking unlocks pipeline parallelism during prefill.

![Timeline of four 64-token chunks moving across three workers: Worker 1 runs chunks 1 through 4 in slots t1 to t4, Worker 2 runs chunks 1 through 4 in t2 to t5, and Worker 3 runs chunks 1 through 4 in t3 to t6, sampling only after chunk 4](/blogs/images/pissm-pipelined-prefill.svg)

As soon as Worker 1 finishes Chunk 1, it sends the activations to Worker 2 over gRPC and starts Chunk 2. During time slots $t_3$ and $t_4$, all three boards compute in parallel on different parts of the same prompt. Worker 3 skips the final normalization and language model head on every chunk except the last, where it runs the head on the final token only and samples the first output token. Total prefill time becomes roughly one worker's full prompt time plus one chunk time per extra stage, instead of the sum of all stages in series.

During decoding, activations for one token are small: $d_{\text{model}} \times 4$ bytes in `f32` (8 KB for a 3B model with $d_{\text{model}} = 2048$), or half that with `wire_dtype: f16`. Each tensor carries a CRC-32 checksum over a persistent gRPC channel with keepalive. On localhost between two Python processes, a small unary gRPC call has a median latency of 0.36 ms over 1,000 calls (about 0.4 ms per hop against tens of milliseconds of CPU compute). To avoid doubling hops on every token, Worker 1 owns the `Generate` RPC loop and receives each sampled token ID directly from the last worker through a callback service.

When multiple requests arrive concurrently on a worker, decode steps from up to 16 sessions are merged into one forward call over the weights. If another session has just finished a step and is likely to submit the next one, the scheduler waits up to 4 ms (`--batch-window-ms`) so active streams stay batched together. A lone active session never waits.

### Prefix cache, n-gram drafting, and recovery

**Prefix cache.** Reusing cached prefix states across turns and shared system prompts avoids recomputing the prefill of text already processed [^11]. When a generation ends, every worker snapshots its local session state into an LRU cache (64 MB budget and at most 8 snapshots by default), and Worker 1 records the token sequence covered by that snapshot. On a new request, Worker 1 matches the prompt against cached token sequences and instructs every worker to restore the matching snapshot before processing only the suffix. Because a Mamba state encodes only the final position, it requires the entire saved sequence to be a prefix of the new prompt. A transformer's KV cache keeps every position, so it can also reuse any shared prefix of at least 8 tokens across branching chats or shared system prompts. Saved snapshots are evicted first if a new shard needs memory.

**N-gram speculative decoding.** Standard speculative decoding uses a smaller draft model to propose tokens that the target model verifies in one parallel pass [^12]. Instead of loading a second model, PiSSM follows draft-free n-gram verification [^13] and indexes 2-gram and 3-gram suffixes seen in the prompt and output so far (`NGramDrafter`). Whenever the current suffix matches an earlier occurrence, it proposes up to $k$ following tokens (default 4, configurable up to 8) and verifies them alongside the last confirmed token in one forward pass. Because decode is memory-bandwidth bound, checking five tokens in one pass costs nearly the same time as one token. Each position is sampled with the caller's exact sampler (greedy or seeded temperature/top-k/top-p/min-p), and drafts are accepted strictly while they match the sampled token. On a rejection, transformers rewind their KV cache position and Mamba layers restore the per-token recurrent and convolution state recorded during the pass, guaranteeing bit-identical output to plain decoding. Drafting disables itself when a repetition penalty is active and backs off after three consecutive misses.

**Memory-aware dispatch and failover.** The orchestrator plans placement from `config.json` alone before touching any weight file, estimating each shard as:

$$
M_{\text{shard}} = M_{\text{weights}} + N_{\text{sessions}} \cdot M_{\text{state}} + M_{\text{scratch}}
$$

The weight term matches the engine's exact byte allocation, verified by the test suite for every architecture and quantization. The dispatcher targets 80 percent of each worker's reported free memory (`USABLE_FRACTION = 0.80`) and picks the fewest workers that fit. Each worker enforces its own admission check before loading so no shard pushes a board into swap. Because quantizing a large shard on an SD card can starve I/O long enough to delay heartbeats, the orchestrator tolerates 120 s of silence while a shard is loading. If a worker dies mid-generation, the orchestrator detects the failure, builds a fresh dispatch plan across the surviving nodes, reloads the affected layers (reusing per-layer weight cache files when present), replays the prompt plus already-emitted tokens, and streams the rest of the reply.

## Limitations and when to use it

PiSSM makes clear trade-offs, and a few boundaries matter before deploying it:

- **Trusted networks only.** There is no authentication, authorization, or TLS encryption between clients, the orchestrator, and workers. Run it only on a private LAN you control.
- **When one board wins.** If a model fits comfortably on one device and prompts are short, run it on one device. Extra stages add a network hop per token and slow single-request decoding.
- **When adding boards wins.** Add devices when a model exceeds one board's RAM (such as Qwen2.5-3B in `q8` or `f16` on 4 GB boards), when long prompts dominate latency and pipelined prefill cuts TTFT by 2x to 3x, or when concurrent requests keep multiple stages busy together.
- **Measurement boundaries.** All Raspberry Pi 5 numbers were collected under thermal and under-voltage throttling (`0xf0000`, 79 °C), the quantization NLL check covers 300 tokens, and the 8B (`q8`) and 14B (`q4`) cluster capacity figures are linear projections from the 3B model rather than direct runs.

[^1]: Qwen Team. Qwen2.5-3B-Instruct model release. Hugging Face. [huggingface.co/Qwen/Qwen2.5-3B-Instruct](https://huggingface.co/Qwen/Qwen2.5-3B-Instruct)
[^2]: S. Williams, A. Waterman, and D. Patterson. Roofline: An Insightful Visual Performance Model for Multicore Architectures. *Communications of the ACM*, 52(4), 65-76, 2009. [doi:10.1145/1498765.1498785](https://doi.org/10.1145/1498765.1498785)
[^3]: R. Pope, S. Douglas, A. Chowdhery, J. Devlin, J. Bradbury, J. Heek, K. Xiao, S. Agrawal, and J. Dean. Efficiently Scaling Transformer Inference. *Proceedings of Machine Learning and Systems (MLSys)*, Vol. 5, 2023. [proceedings.mlsys.org](https://proceedings.mlsys.org/paper_files/paper/2023/hash/c4be71ab8d24cdfb45e3d06dbfca2780-Abstract-mlsys2023.html)
[^4]: Y. Huang, Y. Cheng, A. Bapna, O. Firat, D. Chen, M. Chen, H. Lee, J. Ngiam, Q. V. Le, Y. Wu, and Z. Chen. GPipe: Efficient Training of Giant Neural Networks using Pipeline Parallelism. *Advances in Neural Information Processing Systems (NeurIPS)*, Vol. 32, 2019. [proceedings.neurips.cc](https://proceedings.neurips.cc/paper/2019/hash/093f65e080a295f8076b1c5722a46aa2-Abstract.html)
[^5]: Raspberry Pi Ltd. Raspberry Pi OS Documentation: `vcgencmd` (`get_throttled` bitmask). [raspberrypi.com/documentation/computers/os.html#vcgencmd](https://www.raspberrypi.com/documentation/computers/os.html#vcgencmd)
[^6]: L. Ben Allal et al. SmolLM2: When Smol Goes Big: Data-Centric Training of a Fully Open Small Language Model. *Conference on Language Modeling (COLM)*, 2025. [openreview.net/forum?id=3JiCl2A14H](https://openreview.net/forum?id=3JiCl2A14H)
[^7]: P. Zhang, G. Zeng, T. Wang, and W. Lu. TinyLlama-1.1B-Chat-v1.0 model release. Hugging Face. [huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)
[^8]: A. Gu and T. Dao. Mamba: Linear-Time Sequence Modeling with Selective State Spaces. *Conference on Language Modeling (COLM)*, 2024. [openreview.net/forum?id=tEYskw1VY2](https://openreview.net/forum?id=tEYskw1VY2)
[^9]: Arm Ltd. Arm Cortex-A76 Core Technical Reference Manual (Document ID 100798). [developer.arm.com/documentation/100798/latest/](https://developer.arm.com/documentation/100798/latest/)
[^10]: J. Ainslie, J. Lee-Thorp, M. de Jong, Y. Zemlyanskiy, F. Lebrón, and S. Sanghai. GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints. *Proceedings of EMNLP*, 4895-4901, 2023. [doi:10.18653/v1/2023.emnlp-main.298](https://doi.org/10.18653/v1/2023.emnlp-main.298)
[^11]: L. Zheng, L. Yin, Z. Xie, et al. SGLang: Efficient Execution of Structured Language Model Programs. *Advances in Neural Information Processing Systems (NeurIPS)*, Vol. 37, 2024. [openreview.net/forum?id=cRjy6K21NW](https://openreview.net/forum?id=cRjy6K21NW)
[^12]: Y. Leviathan, M. Kalman, and Y. Matias. Fast Inference from Transformers via Speculative Decoding. *Proceedings of ICML*, PMLR 202, 19274-19286, 2023. [proceedings.mlr.press/v202/leviathan23a.html](https://proceedings.mlr.press/v202/leviathan23a.html)
[^13]: Y. Fu, P. Bailis, I. Stoica, and H. Zhang. Break the Sequential Dependency of LLM Inference Using Lookahead Decoding. *Proceedings of ICML*, PMLR 235, 14060-14079, 2024. [proceedings.mlr.press/v235/fu24a.html](https://proceedings.mlr.press/v235/fu24a.html)
