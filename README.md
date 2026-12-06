# Abhineeth Duddela

Distributed systems and ML infrastructure, implemented from the primary
literature. I like the parts where a claim can be checked, so most of these
repos ship a report whose every number came out of a run rather than out of a
sentence.

**[Portfolio](https://abho7.github.io/portfolio-site/)** ·
USACO Gold Division ·
Peer-reviewed NLP paper published in NHSJS 2025

**Research:** HNSW connectivity paper accepted at IEEE ICCE 2027 ·
CP-SAT degree-planning paper accepted at AAI 2026 ·
[all papers and their status](https://abho7.github.io/portfolio-site/#papers)

<div align="center">

<img src="./stats.svg" width="620" alt="Contributions in the last year"/>

</div>

<img src="./hd-running.svg" width="620" alt="running"/>

| | what it is | the number that matters |
|---|---|---|
| **[llm-inference-webgpu](https://github.com/abho7/llm-inference-webgpu)** | Qwen2.5-0.5B end to end on WebGPU: safetensors loader, BPE tokenizer, attention kernels, simulated int8/int4 quantization. No PyTorch, no `transformers`, no tokenizer library | Still loses to ONNX Runtime at prefill, **4.2–4.5x** in the same session; decode now beats it, **53 ms vs 73–83 ms per step**, on named hardware |
| **[tensor-compiler-webgpu](https://github.com/abho7/tensor-compiler-webgpu)** | A tensor compiler from scratch: static-shape IR, reverse-mode autodiff as a graph transform, a float64 reference, every op lowered to WGSL | The GPU matches the float64 reference in **252 of 252** direct per-op tests and **5,318 of 5,318** fuzz runs, and caught **7 of 7** injected kernel bugs |
| **[browser-transformer](https://github.com/abho7/browser-transformer)** · [live demo](https://abho7.github.io/browser-transformer/) | A 1,025,355-parameter character-level transformer trained in the browser on WebGPU with my own tensor compiler, no ML library, each stage checked against a float64 reference | Test loss **1.560 vs 2.414** for a bigram baseline (nats per character); a small model on one book, so the generated text is still rough |
| **[toy-compiler](https://github.com/abho7/toy-compiler)** | minic, compiled: lexer, parser, type checker, SSA IR, four optimization passes, linear-scan register allocation and a bytecode VM, no dependencies | **100,000 random programs, 0 disagreements** with the reference interpreter |
| **[fluid-sim](https://github.com/abho7/fluid-sim)** | Incompressible Navier-Stokes on WebGPU compute shaders, MAC staggered grid, five pressure solvers | Numerical viscosity measured at **ν_num = 5.79e-4**, 2.9% of the physical ν |
| **[ml-infra-platform](https://github.com/abho7/ml-infra-platform)** | A Raft engine, an HNSW index and a training framework composed into one platform, driven from outside as read-only dependencies | First cross-layer bug: **both components correct, every replica crashed** |
| **[distributed-training-framework](https://github.com/abho7/distributed-training-framework)** | Data-parallel SGD, ring all-reduce and parameter server, six invariants checked every step | **1,960 checked steps**, 22 workers killed mid-step, worst gradient error **8.9e-16** |
| **[raft-chaos-testing](https://github.com/abho7/raft-chaos-testing)** | Per-link drop and delay injection against a real Raft implementation | **4 properties checked every tick** (3 Raft safety properties plus read consistency): **6 fault scenarios, 0 violations** in 2,173 ticks |
| **[vectordb-hnsw](https://github.com/abho7/vectordb-hnsw)** | HNSW from the Malkov & Yashunin paper, in NumPy. No FAISS, no hnswlib | **recall@10 = 1.000** at n = 8,000; **3.3x** faster than a vectorized NumPy scan (19x vs a Python loop) |
| **[mcp-memory-server](https://github.com/abho7/mcp-memory-server)** | Local-first persistent memory for Claude, HNSW over on-device ONNX embeddings | **Zero network calls** after the model is cached once |

Also: [raft-kv-store](https://github.com/abho7/raft-kv-store) (Raft from the
paper, tested by killing the leader over real TCP sockets),
[mcts-code-reasoner](https://github.com/abho7/mcts-code-reasoner) (test-time
tree search with a budget-discounted UCB1 and an RLIMIT sandbox),
[crisis-nlp-demo](https://github.com/abho7/crisis-nlp-demo) (attributions in
closed form, so they are exact rather than sampled), and
[flightpath-scheduler](https://github.com/abho7/flightpath-scheduler) (course
scheduling as an NP-hard CSP, CP-SAT plus a dependency-free fallback).

<img src="./hd-how-its-built.svg" width="620" alt="how it's built"/>

**From scratch means from scratch.** The consensus protocol, the HNSW graph,
the FFT, the multigrid V-cycle and the all-reduce are written here, not
imported. Where a library would have done it, the repo says so and explains
what implementing it taught.

**The measuring code gets tested too.** Three of the four bugs written up on
fluid-sim's report were in the validators rather than the solver. A check that
has never been observed to fail proves nothing, so the validators get
deliberately broken to confirm they catch what they claim to.

**Negative and partial results get published.** fluid-sim's enstrophy cascade
comes out at -4.529 against a theoretical -3, and the report says so and
diagnoses why. Four of the six findings on distributed-training-framework's
report are defects in its own harness, two of which would have produced a
confidently wrong result. They are on the report rather than quietly fixed.

**Python · Java · JavaScript · R · SQL · NumPy · WebGPU · asyncio**

<img src="./hd-stats.svg" width="620" alt="stats"/>

<div align="center">

<img src="./langs.svg" width="620" alt="Top languages by bytes and by repo"/>

<img src="./year.svg" width="620" alt="The last year, one character per day"/>

</div>

<img src="./hd-about-this-page.svg" width="620" alt="about this page"/>

Every graphic on this page is drawn by [a scheduled action](.github/workflows/stats.yml)
in this repository, straight from the GitHub GraphQL API, once a week, committing
only what changed. Nothing loads from a third-party server, so nothing here can
rate-limit or go dark. The SVGs animate with SMIL, since GitHub strips scripts,
and carry an inlined [JetBrains Mono](scripts/fonts) subset, since it also strips
CSS. Language totals cover public, non-archived repositories only. Adapted from
[andriidrok1](https://github.com/andriidrok1/andriidrok1).
