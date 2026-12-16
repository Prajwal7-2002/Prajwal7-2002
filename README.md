<div align="center">

# Prajwal Pujari

### `AI/ML Systems & High-Performance Inference Engineer`

Building continuous-batching LLM runtimes, Paged KV-cache memory allocators, sub-byte bit-packers, and empirical serving benchmarks from first principles.

[![HuggingFace Profile](https://img.shields.io/badge/🤗_HuggingFace-prajwalpujari16-yellow?style=flat-square)](https://huggingface.co/prajwalpujari16)
[![PyPI Profile](https://img.shields.io/badge/PyPI-Prajwal2002PI-3775A9?style=flat-square&logo=pypi&logoColor=white)](https://pypi.org/user/Prajwal2002PI/)
[![Portfolio](https://img.shields.io/badge/Workstation-Live_Portfolio-06b6d4?style=flat-square&logo=vercel&logoColor=white)](https://prajwal-pujari.vercel.app)
[![Engineering Notes](https://img.shields.io/badge/Notes-Deep_Dives-10b981?style=flat-square&logo=readme&logoColor=white)](https://prajwal-pujari.vercel.app/blog/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prajwal-pujari-mn9964)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Direct_Chat-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://wa.me/916360012214?text=Hi%20Prajwal,%20I%20saw%20your%20GitHub%20profile.)
[![Email](https://img.shields.io/badge/Email-prajwalpujari16@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:prajwalpujari16@gmail.com)

<br/>

> **Hardware-Measured Runtimes · Honest Benchmarks · Client-Side Interactive Studios**  
> Empirical roofline modeling, zero-copy physical block gathering, and verified cryptographic provenance.  
> **Portfolio Health: 586 tests passed across latest Linux/Windows CI runs of 9 core repositories.**

</div>

---

### 🌐 Live Hugging Face Interactive Studios (0ms Cold Start, 100% Client-Side)

All studios are deployed as permanent, zero-cold-start static web applications on Hugging Face Spaces (`sdk: static`) with interactive client-side execution:

| Studio | Space Link | Interactive Capabilities |
|:---|:---|:---|
| **`streamspec`** | [**prajwalpujari16/streamspec**](https://huggingface.co/spaces/prajwalpujari16/streamspec) | **Speculative Layer-Streaming Studio**: Live memory bus Gantt simulator (AirLLM 1-token crawl vs StreamSpec batched GEMM), double-buffered prefetch pipeline inspector, and Williams Roofline capacity CAD. |
| **`token-atlas`** | [**prajwalpujari16/token-atlas**](https://huggingface.co/spaces/prajwalpujari16/token-atlas) | **Multilingual Token Inflation Tax Explorer**: 52-language FLORES-200 inflation matrix & token fertility multipliers (published benchmark: GPT-4 and GPT-4o), multi-domain benchmarks, and cost router. |
| **`infersize`** | [**prajwalpujari16/infersize**](https://huggingface.co/spaces/prajwalpujari16/infersize) | **LLM Capacity Planning CAD**: Pre-flight analytical VRAM sizing, multi-GPU comparison matrix, speculative decoding latency sizer, and optional cost calculation when `--rate` is provided. |
| **`quantbench`** | [**prajwalpujari16/quantbench**](https://huggingface.co/spaces/prajwalpujari16/quantbench) | **Sub-Byte Quantization Studio**: measured quality-vs-compression Pareto frontier (Qwen2.5-0.5B, RTX 3050), live BitNet 1.58b / INT4 / 2:4 sparsity bit-packing registers, and measured per-layer sensitivity. |
| **`sched-sim`** | [**prajwalpujari16/sched-sim**](https://huggingface.co/spaces/prajwalpujari16/sched-sim) | **Discrete-Event Serving Scheduler**: Animated Gantt player demonstrating Head-of-Line prefill blocking vs. Sarathi Chunked Prefill ($C=512$), SJF, and Disaggregated serving. |
| **`mini-infer`** | [**prajwalpujari16/mini-infer**](https://huggingface.co/spaces/prajwalpujari16/mini-infer) | **PagedAttention GPU Memory Pool**: Interactive virtual block table allocator, copy-on-write radix prefix caching simulator, and speculative decoding acceptance verifier. |
| **`runsonmine`** | [**prajwalpujari16/runsonmine**](https://huggingface.co/spaces/prajwalpujari16/runsonmine) | **Measured Consumer Silicon LLM Registry**: 8 validated result files (24 concurrency rows) on Dual Tesla T4 & RTX 3050 Laptop, M3 *Will it run?* lookup, M4 prediction accuracy tracking, and contributor PR/issue workflows. |

---

### 📦 Hugging Face Benchmark Datasets

| Dataset | Hub Link | Verified Contents |
|:---|:---|:---|
| **`token-atlas-benchmark`** | [prajwalpujari16/token-atlas-benchmark](https://huggingface.co/datasets/prajwalpujari16/token-atlas-benchmark) | 52-language FLORES-200 benchmark & token inflation metrics for GPT-4 and GPT-4o. |
| **`quantbench-pareto`** | [prajwalpujari16/quantbench-pareto](https://huggingface.co/datasets/prajwalpujari16/quantbench-pareto) | 7 configurations measured on Qwen2.5-0.5B (RTX 3050): SQNR, size, VRAM, perplexity and decode speed, plus 28 per-layer sensitivity rows. |
| **`llm-serving-traces`** | [prajwalpujari16/llm-serving-traces](https://huggingface.co/datasets/prajwalpujari16/llm-serving-traces) | 165 workload traces (synthetic + hand-written samples), 15 simulated scheduler comparisons, and 15 real-vs-simulated validation rows (RTX 3050). |
| **`consumer-silicon-benchmarks`** | [prajwalpujari16/consumer-silicon-benchmarks](https://huggingface.co/datasets/prajwalpujari16/consumer-silicon-benchmarks) | 8 validated result files (24 concurrency rows) on Dual Tesla T4 & RTX 3050 Laptop. |

---

### ⚡ 1-Line Quick Verification

```bash
# 1. Profile local server capacity (Ollama, vLLM, llama.cpp) with automated roofline tuning
pip install servebench && servebench quick

# 2. Pre-flight analytical capacity planning & multi-GPU matrix (no GPU needed)
pip install infersize && infersize compare --model qwen2.5-7b --quant fp16

# 3. Continuous-batching inference runtime with Paged KV-cache (pure PyTorch, zero C++ build steps)
pip install mini-infer

# 4. Discrete-event serving simulator with Radix prefix caching & chunked prefill
pip install sched-sim && sched-sim run --scheduler chunked --token-budget 512

# 5. From-scratch quantization engine & Pareto evaluation benchmark (INT4/INT8/FP8/BitNet 1.58b)
pip install quantbench-engine && quantbench pack-inspect --format int4

# 6. Multilingual token inflation tax analyzer across 52 languages
pip install token-atlas-engine && token-atlas compare --text "Hello world"

# 7. Asynchronous Speculative Layer-Streaming for 70B & DeepSeek-R1 on consumer VRAM
pip install streamspec && streamspec demo
```

---

### 📌 Systems Engineering Flagship Matrix

| Flagship | Core Architecture | Empirical Silicon Numbers | Release & Provenance |
|:---|:---|:---|:---:|
| **[streamspec](https://github.com/Prajwal7-2002/streamspec)** | Asynchronous Speculative Layer-Streaming engine for 70B & DeepSeek-R1 models on consumer VRAM (8–16 GB). Fast in-memory draft scout (0.5B), double-buffered async prefetcher (>90% bus overlap), zero-extra-sweep round optimization, online dynamic adaptive K controller, single-pass batched GEMM sweeps, Multi-Head Latent Attention (MLA) latent KV compression, and exact Leviathan distribution verification. | • **1.85x** fewer weight sweeps (Qwen2.5 1.5B + 0.5B draft, measured)<br>• **93.9%** prefetch overlap (measured, CUDA)<br>• **~7x** MLA KV reduction (test config)<br>• **14/14** tests pass (100%) | [![PyPI](https://img.shields.io/pypi/v/streamspec.svg?color=blue)](https://pypi.org/project/streamspec/)<br>[![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/streamspec)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prajwal7-2002/streamspec/blob/main/notebooks/streamspec_70b_benchmark.ipynb)<br>[![CI](https://github.com/Prajwal7-2002/streamspec/actions/workflows/ci.yml/badge.svg)](https://github.com/Prajwal7-2002/streamspec/actions) |
| **[mini-infer](https://github.com/Prajwal7-2002/mini-infer)** | Continuous-batching LLM runtime in pure PyTorch (`v0.3.0`). Iteration-level scheduler, Paged KV-cache with vectorized decode and `int8`/`int4`/`fp8` KV compression, radix prefix caching, speculative decoding, OpenAI-compatible HTTP server (tool calling, `/v1/completions` FIM), and workspace `mini-infer code` CLI. | • **26.4 tok/s** at `c=4` vs **8.5 tok/s** at `c=1` (**3.1×** speedup, RTX 3050, Qwen2.5-0.5B bf16, 24 req/level)<br>• **2.2×–7.0×** prefix-cache TTFT speedup (~935–3,040 tok, median of 5)<br>• Tool calls (`3.802 s`) & FIM (`1.067 s`) pass on 1.5B; multi-step agent edits `0/3` at 1.5B<br>• **112/112** tests pass | [![PyPI](https://img.shields.io/pypi/v/mini-infer.svg?color=blue)](https://pypi.org/project/mini-infer/)<br>[![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/mini-infer)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/mini-infer/) |
| **[servebench](https://github.com/Prajwal7-2002/servebench)** | LLM serving capacity load-tester, auto-tuning harness (`servebench tune`), reproducible reruns, and RunsOnMine result collector (`servebench submit`). Multi-trial repeats with 95% CIs and synchronized NVML GPU telemetry. | • Warns when p99 rests on <100 samples<br>• MBU roofline profiling<br>• Slot/Queue/Bandwidth diagnostics<br>• **172/172** tests pass | [![PyPI](https://img.shields.io/pypi/v/servebench.svg?color=blue)](https://pypi.org/project/servebench/)<br>[![Sigstore](https://img.shields.io/badge/Sigstore-Verified_Provenance-success)](https://pypi.org/project/servebench/#security)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/servebench/) |
| **[quantbench](https://github.com/Prajwal7-2002/quantbench)** | Unified from-scratch quantization engine (INT4/INT8/FP8/BitNet 1.58b), vectorized sub-byte packing, Ampere 2:4 structured sparsity, dynamic `QuantLinear` layers, and dual-metric Pareto evaluation benchmark. | • INT4: **2.08x** smaller on Qwen2.5-0.5B (+21% perplexity, measured)<br>• **3.5x** INT4 per layer (theoretical)<br>• **53/53** tests pass | [![PyPI](https://img.shields.io/pypi/v/quantbench-engine.svg?color=blue)](https://pypi.org/project/quantbench-engine/)<br>[![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/quantbench)<br>[![HF Dataset](https://img.shields.io/badge/🤗_HF_Dataset-Pareto-yellow)](https://huggingface.co/datasets/prajwalpujari16/quantbench-pareto)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/quantbench/) |
| **[sched-sim](https://github.com/Prajwal7-2002/sched-sim)** | Discrete-event LLM serving simulator with first-principles roofline latency models, SGLang-style Radix prefix caching, Sarathi chunked prefill, and Perfetto trace visualizer. | • Held-out validation on Ollama & `mini-infer` runs: TPOT within **±12%** in **7/11** rows (`6/7` Ollama, `1/4` `mini-infer`)<br>• TTFT still diverges on larger models ([results](https://github.com/Prajwal7-2002/sched-sim/blob/main/benchmarks/RESULTS.md))<br>• **45/45** tests pass | [![PyPI](https://img.shields.io/pypi/v/sched-sim.svg?color=blue)](https://pypi.org/project/sched-sim/)<br>[![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/sched-sim)<br>[![HF Dataset](https://img.shields.io/badge/🤗_HF_Dataset-Traces-yellow)](https://huggingface.co/datasets/prajwalpujari16/llm-serving-traces)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/sched-sim/) |
| **[infersize](https://github.com/Prajwal7-2002/infersize)** | Pre-flight analytical performance modeling, multi-GPU comparison matrix, speculative decoding sizer, and optional unit cost with explicit `--rate` input. Interactive Web Studio, NVML hardware fit verifier, and dynamic Hugging Face Hub ingestion. | • **~10–20 ms** per comparison on a laptop CPU<br>• Leave-one-out error **< 15%** on 3 RTX 3050 Ollama models<br>• **60/60** tests pass (89% cov)<br>• **No GPU** required | [![PyPI](https://img.shields.io/pypi/v/infersize.svg?color=blue)](https://pypi.org/project/infersize/)<br>[![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/infersize)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/infersize/) |
| **[token-atlas](https://github.com/Prajwal7-2002/token-atlas)** | Universal multilingual tokenizer efficiency benchmark & global linguistic inflation atlas. Analyzes 52 languages, multi-domain benchmarks (Code, Indentation, Tool Schemas), cost router, and prompt minifier. | • **52** languages analyzed<br>• GPT-4 & GPT-4o in published benchmark<br>• **43/43** tests pass (94% cov)<br>• **0ms** interactive playground | [![PyPI](https://img.shields.io/pypi/v/token-atlas-engine.svg?color=blue)](https://pypi.org/project/token-atlas-engine/)<br>[![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/token-atlas)<br>[![HF Dataset](https://img.shields.io/badge/🤗_HF_Dataset-Benchmark-yellow)](https://huggingface.co/datasets/prajwalpujari16/token-atlas-benchmark)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/token-atlas/) |
| **[runsonmine](https://github.com/Prajwal7-2002/runsonmine)** | Community database of measured (not estimated) LLM inference speeds on real consumer silicon (laptops, desktops, Macs), M3 *Will it run?* lookup, M4 prediction accuracy tracking, and contributor PR/issue workflows. | • **8** result files (**24** concurrency rows) across 2 GPUs<br>• **36/36** tests pass | [![HF Space](https://img.shields.io/badge/🤗_HF_Space-Studio-blue)](https://huggingface.co/spaces/prajwalpujari16/runsonmine)<br>[![HF Dataset](https://img.shields.io/badge/🤗_HF_Dataset-Benchmarks-yellow)](https://huggingface.co/datasets/prajwalpujari16/consumer-silicon-benchmarks)<br>[![GitHub](https://img.shields.io/badge/GitHub-runsonmine-black?logo=github)](https://github.com/Prajwal7-2002/runsonmine) |
| **[EdgeSLM](https://github.com/Prajwal7-2002/EdgeSLM)** | Air-gapped document sensitivity classifier and Tier-1 DLP secret scanner for edge CPU inference. | • **26** HF downloads (v3, all-time)<br>• **6.7×** dynamic batching<br>• **51/51** tests pass (100%) | [![HF Model](https://img.shields.io/badge/🤗_HuggingFace-EdgeSLM--0.5b--v3-yellow)](https://huggingface.co/prajwalpujari16/EdgeSLM-qwen0.5b-v3)<br>[![Docs](https://img.shields.io/badge/docs-GitHub_Pages-teal)](https://prajwal7-2002.github.io/EdgeSLM/) |

---

### 🧩 Upstream Contributions (Merged)

Production bugfixes and architectural patches merged into leading LLM SDKs, inference engines, serving simulators, and quantization runtimes:

* **[ModelCloud/GPTQModel](https://github.com/ModelCloud/GPTQModel)**:
  * [**#5175**](https://github.com/ModelCloud/GPTQModel/pull/5175) — Bounded token-row activation capture and streaming reservoir for AWQ & ParoQuant, eliminating linear host RAM explosion during calibration ([#5137](https://github.com/ModelCloud/GPTQModel/issues/5137)).
  * [**#4399**](https://github.com/ModelCloud/GPTQModel/pull/4399) — Omitted forced `offload_state_dict` to prevent unintended `TMPDIR` disk copies during model loading ([#4385](https://github.com/ModelCloud/GPTQModel/issues/4385)).
  * [**#4145**](https://github.com/ModelCloud/GPTQModel/pull/4145) — Preserved Bloom AWQ module forward replay inputs (`residual`, `alibi`, `mask`) and reject unsafe norm folds.
  * [**#4142**](https://github.com/ModelCloud/GPTQModel/pull/4142) — Scoped deterministic PyTorch algorithms in GPU weighted k-means (VPTQ).
  * [**#4096**](https://github.com/ModelCloud/GPTQModel/pull/4096) — Repaired `hf_repack_layer` and `hf_pack_layer` GPTQ v1 qzero bit-packing alignment.
  * [**#4029**](https://github.com/ModelCloud/GPTQModel/pull/4029) — Standardized multi-EOS stop lists, tokenizer output unpacking, and OpenAI/vLLM request parsing.
* **[mozilla-ai/any-llm](https://github.com/mozilla-ai/any-llm)**:
  * [**#1740**](https://github.com/mozilla-ai/any-llm/pull/1740) — Offloaded `self._client_for_timeout(...)` via `asyncio.to_thread` in `BedrockProvider._amessages` so boto3 timeout client construction and service-model loading do not block the asyncio event loop ([#1739](https://github.com/mozilla-ai/any-llm/issues/1739)).
  * [**#1738**](https://github.com/mozilla-ai/any-llm/pull/1738) — Guarded `extract_reasoning_from_response` in `src/any_llm/providers/fireworks/utils.py` against non-text content items (such as `ResponseOutputRefusal`) lacking `.text`, preventing `AttributeError` in `FireworksProvider._aresponses` ([#1737](https://github.com/mozilla-ai/any-llm/issues/1737)).
  * [**#1650**](https://github.com/mozilla-ai/any-llm/pull/1650) — Replaced `@abstractmethod` completion/embedding converter stubs on `AnyLLM` with non-abstract `NotImplementedError` defaults, eliminating boilerplate stubs across capability-restricted providers ([#1486](https://github.com/mozilla-ai/any-llm/issues/1486)).
* **[InferMatrixLab/vllm-rlt](https://github.com/InferMatrixLab/vllm-rlt)**:
  * [**#270**](https://github.com/InferMatrixLab/vllm-rlt/pull/270) — Added `new_step_starts()`, `take_new_block_ids()`, and `take_kv_cache_block_copies()` handling in `LoopScheduler` (`vllm_rlt/core/scheduler.py`) with retained CoW block cleanup in `update_from_output()` / `shutdown()` so Mamba partial hits emit copies and block zeroing without stalls ([#269](https://github.com/InferMatrixLab/vllm-rlt/issues/269)).
* **[NetX-lab/Frontier](https://github.com/NetX-lab/Frontier)**:
  * [**#75**](https://github.com/NetX-lab/Frontier/pull/75) — Omitted the `"type"` kwarg when configuring `BooleanOptionalAction` flags in `create_from_cli_args()` (`frontier/config/flat_dataclass.py`), fixing Python 3.14 `--help` and CLI parsing crashes ([#74](https://github.com/NetX-lab/Frontier/issues/74)).
  * [**#69**](https://github.com/NetX-lab/Frontier/pull/69) — Added `if request is None: break` guards to the `duration` and `num_requests` loops in `SyntheticRequestGenerator._generate_requests()` (`frontier/request_generator/synthetic_request_generator.py`) so trace exhaustion exits cleanly without `AttributeError` ([#68](https://github.com/NetX-lab/Frontier/issues/68)).
* **[casys-kaist/llmservingsim](https://github.com/casys-kaist/llmservingsim)**:
  * [**#108**](https://github.com/casys-kaist/llmservingsim/pull/108) — Updated `TieredKVCacheManager.get_computed_blocks()` (`serving/core/kv_cache_manager.py`) to recompute only the last token on full-prompt CPU/CXL prefix-cache hits while recalling all storage chunks, preventing `Scheduler._schedule_waiting` stalls ([#107](https://github.com/casys-kaist/llmservingsim/issues/107)).
  * [**#106**](https://github.com/casys-kaist/llmservingsim/pull/106) — Fixed P/D `Scheduler.add_done()`, `Scheduler._build_batch()`, and `_partition_pd_finished_reqs()` (`serving/__main__.py`) to count prefill's first output token in `gen_t` and finish 1-output-token requests on the prefill instance without KV transfer or an empty decode step ([#105](https://github.com/casys-kaist/llmservingsim/issues/105)).
  * [**#104**](https://github.com/casys-kaist/llmservingsim/pull/104) — Fixed `Scheduler.add_decode()` KV reservation around `self.kv.allocate_slots()` so decode-side prefix-cache hits are not added on top of prefilled `req.num_computed_tokens`, avoiding 2x KV block over-reservation and false admission failures ([#103](https://github.com/casys-kaist/llmservingsim/issues/103)).
  * [**#101**](https://github.com/casys-kaist/llmservingsim/pull/101) — Fixed `Scheduler._build_batch()` so `Batch.pd_kv_send_tokens` includes `req.prefix_cache_hit` when `computed_before == req.prefix_cache_hit`, ensuring P/D KV transfer accounting includes prefix-cache hits without double-counting later chunked steps ([#100](https://github.com/casys-kaist/llmservingsim/issues/100)).
  * [**#92**](https://github.com/casys-kaist/llmservingsim/pull/92) — Snapshotted per-batch post-step computed token counts in `Scheduler._build_batch()` for `Scheduler.add_done()` (with speculative-token rollback), preventing premature TTFT recording, early finish, KV free, and prefix caching under `pp_size > 1` chunked prefill ([#91](https://github.com/casys-kaist/llmservingsim/issues/91)).

---

### 🔬 Engineering Approach & Systems Insights

I believe that engineering credibility is built by documenting trade-offs, architectural failures, and hardware bounds alongside performance gains:

* **Naive KV-Allocation Fails Under Dynamic Lengths**:  
  Pre-allocating contiguous buffers for a 2,048-token worst case reserves **24 MB** of KV cache per request on Qwen2.5-0.5B (bf16), even for a 48-token reply. Fixed 16-token physical block pools with virtual-to-physical block tables in pure PyTorch allocate memory as sequences grow: about **0.56 MB** for that reply, 97.7% less (calculated from tensor sizes).
* **Unbatched Iteration Bottlenecks on DRAM Memory Bandwidth**:  
  Stepping concurrent sequences through serial model calls forced the GPU to stream model weights from DRAM separate times per step (capping single-stream decode on Qwen2.5-0.5B bf16 at 8.5 tok/s on an RTX 3050). Switching to zero-copy physical block gathering streams weights **once per step across active sequences**, reaching **26.4 tok/s at c=4 (3.1×)** and **1.77 Tok/Joule** (`14.9 W`).
* **Head-of-Line Prefill Starvation Under Continuous Batching**:  
  In FCFS continuous batching, a long prompt's prefill takes over whole steps, so active decoding streams stall. In a `sched-sim` simulation (A100 preset, RAG workload), Sarathi-style **Chunked Prefill ($C=512$)** cut worst-case decode latency (TPOT p99) from **131.7 ms to 51.7 ms** versus FCFS, while the median rose from 39.2 to 49.6 ms: smoother decoding, not faster decoding (simulated, not measured).
* **Memory Savings Are Not Speed Savings Without Fused Kernels**:  
  On Qwen2.5-0.5B (RTX 3050), `quantbench` INT4 shrank the model from **958 MB to 461 MB** but raised perplexity **+21%** and ran at **0.18x** bf16 speed, because the reference runtime dequantizes full weights every forward pass. Post-hoc ternary quantization destroyed the model entirely. Bandwidth savings need fused dequant-matmul kernels.
* **No Cherry-Picked Latency Metrics**:  
  Single-run p99 latency spikes are statistically deceptive without sufficient sample size. `servebench` warns when a p99 rests on fewer than 100 requests (it then approximates the sample maximum), and reports 95% confidence intervals across multi-trial repeats.

---

### 📝 Engineering Notes & Deep Dives

* **[The Hidden Token Tax: Why Multilingual LLM APIs Cost Up to 4.5× More](https://prajwal-pujari.vercel.app/blog/posts/token-inflation-multilingual-tax.html)** (`2026-11-13`)  
  *Why non-English prompts face extreme Byte-Pair Encoding fragmentation, how 4-space Python and JSON tool schemas add 2.6× token bloat, and how modern tokenizers (Qwen, Tekken, DeepSeek) rebalance API economics across 52 languages.*
* **[Roofline Benchmarking & Auto-Tuning LLM Serving: How We Pushed Pure PyTorch to 27 tok/s](https://prajwal-pujari.vercel.app/blog/posts/roofline-serving-benchmarks.html)** (`2026-10-23`)  
  *Measuring empirical Memory Bandwidth Utilization (MBU), saturation knees, and multi-stream batching to eliminate TTFT degradation on consumer laptop GPUs.*
* **[Why Naive KV-Caches Waste >60% VRAM (And How Paged Memory Fixes It)](https://prajwal-pujari.vercel.app/blog/posts/paged-kv-cache-vram.html)** (`2026-10-22`)  
  *How replacing contiguous memory allocations with 16-token physical blocks and virtual table mapping brings production PagedAttention to pure PyTorch.*

---

### 🛠️ Technical Competencies & Systems Stack

```
Runtime Systems   : Paged KV-Cache Allocators · Continuous Batching · Radix Prefix Caching · Speculative Decoding · Discrete-Event Simulation
Silicon Profiling : Roofline MBU Modeling · NVML Telemetry · Saturation Knee Detection · TTFT / ITL / TPOT Analysis
Core Stack        : PyTorch (SDPA, Tensor Gathers) · Python 3.10+ · CUDA / NVML · ONNX Runtime INT4 · Hugging Face
Quantization      : Symmetric AbsMax · INT4 Blockwise · BitNet 1.58b Ternary · Ampere 2:4 Structured Sparsity · SmoothQuant · AWQ / GPTQ
Serving & Infra   : FastAPI · Asyncio / Aiohttp · SSE Streaming · vLLM · Ollama · Docker · GitHub Actions CI/CD
Security & Trust  : PyPI Trusted Publishers (OIDC) · Sigstore Cryptographic Attestation · Zero-Secret Airgap DLP
```

---

### 📫 Connect & Collaborate

* **Portfolio Website:** [prajwal-pujari.vercel.app](https://prajwal-pujari.vercel.app)
* **Hugging Face Hub:** [huggingface.co/prajwalpujari16](https://huggingface.co/prajwalpujari16)
* **PyPI Packages:** [pypi.org/user/Prajwal2002PI](https://pypi.org/user/Prajwal2002PI/)
* **LinkedIn:** [linkedin.com/in/prajwal-pujari-mn9964](https://www.linkedin.com/in/prajwal-pujari-mn9964)
* **Email:** [prajwalpujari16@gmail.com](mailto:prajwalpujari16@gmail.com)
