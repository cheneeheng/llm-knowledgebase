# Appendix B — December 2026 Update

*This appendix records what changed between October and 25 December 2026, after [Appendix A](appendix-a-september-2026-update.md). Every claim below was checked against a web source opened on 25 December 2026 and listed in B.8. Vendor numbers are labelled as vendor numbers. The headline changes: both open engines finished a consolidation (vLLM removed its old runner, SGLang shipped v1.0), speculative decoding and FP4 KV cache spread to more models, Rubin became a shipping serving target, and the measured price of a token fell about 80% over the year, mostly through caching and open weights rather than list-price cuts.*

## B.1 Engine updates (Chapter 5)

Release dates on GitHub show day and month only. The year 2026 is inferred from the page footer and, for SGLang v1.0.0, matches the dated LMSYS post.

**vLLM (v0.31–v0.35, 5 October to 8 December)**

- **Model Runner V1 is removed** (v0.34, 16 November). The release notes say "Model Runner V2 is now the only GPU runner." Appendix A.2 recorded V2 becoming the default; now there is no fallback.
- **The KV cache sizes itself.** v0.34 turns on an "extensible KV cache" by default, sized "from memory actually free after CUDA graph capture and warmup." The notes say that in most cases you should now remove `gpu_memory_utilization`. The opt-outs are `--gpu-memory-utilization 0.9` or `--no-enable-extensible-kv-cache`. The default `--block-size` also changed from 16 to 64.
- **Cold start (Chapter 14).** v0.31 added the `vllm preload` command, which launches the weight-cache daemon, and experimental engine snapshots (`vllm snapshot create/restore`) built on CRIU. v0.32 added `vllm download-kernels` and `vllm preload --preload-autotune`. v0.34 extended Fast Start restarts to online FP8/MXFP8 and to AWQ/GPTQ Marlin weights.
- **KV formats.** v0.32: "NVFP4 KV cache now runs on SM8x and SM12x" and "GLM-5.x defaults to an FP8 KV cache on SM100." v0.35 on AMD ROCm: an `mxfp4_mla` KV cache at "3.76x tokens per GiB vs BF16."
- **Hybrid-state prefix caching** (Appendix A.1) kept maturing: Mamba2 prefill checkpoints for NemotronH, Granite-4.0-H, Falcon-H1 and Zamba2 (v0.32), and a mid-block Mamba resume that "collapses 3 prefill forward passes into 1" (v0.35). v0.35 removed Mamba1 models and kernels.
- **Scheduling.** v0.34 added opt-in cache-aware admission (`--cache-aware-admission-window`) and scale-down of data-parallel and expert-parallel deployments through `POST /v1/fault_tolerance/apply`. v0.35 added a `/health_generate` readiness endpoint in both the Python and Rust frontends.
- **Removals to check before upgrading.** Python 3.10 support (v0.32). Marlin W4A8 and QuTLASS (v0.34). The `lm-format-enforcer` structured-output backend, which Chapter 9 users may still configure (v0.35). v0.35 moves the default to Python 3.14 and CUDA 13.2.1, and deprecates the legacy `grpc_server`, `api_server` and `run_batch` entry points for removal in v0.37.0.
- v0.33.0 (1 November) has no release notes on its tag page, so nothing is recorded for it here.

**SGLang (v0.5.21 to v1.0.1, 2 October to 22 December)**

- **v1.0.0 shipped on 4 December.** The LMSYS post says the release "does not center on a single new feature." It "consolidates the capabilities developed through the v0.5 series." Flags, option values and environment variables deprecated in 0.5.x are removed, and startup now fails with an error naming the replacement. Examples from the removal table: `--disable-cuda-graph` becomes `--disable-decode-cuda-graph --disable-prefill-cuda-graph`, and `--dp-size <N> --enable-dp-attention` becomes `--attn-dp-size <N>`. The `sgl-model-gateway` is removed in favour of `sgl-router`, which per the post "does not yet support some gateway features, including TLS termination and rate limiting."
- **v1.0 is not a stability promise yet.** The post says a "written compatibility policy is still to come," and that the Rust serving stack is "disabled by default and experimental in v1.0."
- **Admin endpoints need their own key.** From v1.0.0, weight updates, LoRA load and unload, and profiling "return 403 unless the server is started with `--admin-api-key`", and "`--api-key` alone no longer unlocks them."
- **Prefill/decode disaggregation (Chapter 4).** v0.5.21: "PD instances can switch between prefill and decode on the fly, no restart needed." v0.5.22 reports "up to 27% more throughput and half the p95 TTFT on long-prompt workloads." v1.0.0 reports "up to 59% more throughput per GPU for DeepSeek-V4.1-Flash PD on GB300" on agentic multi-turn traffic. These are the project's own benchmarks.
- **Prefix cache.** v0.5.21: "The prefix cache now runs on a Rust core by default." The separate sliding-window and Mamba radix caches were removed in favour of the unified one. v1.0.0 checkpoints hybrid Mamba state "only at fork points and request ends by default."
- **Models larger than the GPU.** v0.5.23 added opt-in "Paged Experts", which "runs MoE models larger than GPU memory on a single consumer GPU." The v1.0.0 notes give one data point: DeepSeek-V4-Flash, a 167 GB checkpoint, at about 14 tokens per second on one 16 GB RTX 5070 Ti with 62 GB of RAM. This is a new entry for the local playbook in Chapter 13: usable for single-user work, far from a serving throughput.
- **Platform reach.** AMD MI350X/MI355X for DeepSeek-V4.1 and Apple Silicon through the standard PyTorch backend (v0.5.22). Google TPU7x through SGLang-TorchTPU (v0.5.23). Initial Cambricon MLU support (v1.0.0). Python 3.11 is the minimum from v0.5.22. v1.0.1 requires PyTorch 2.15 for CUDA 13.4.

**Engine-choice guidance is unchanged.** What changed is upgrade risk. Both projects removed long-deprecated options in this quarter, so pin versions, read the breaking-change tables, and re-run your launch flags in staging before upgrading a fleet.

## B.2 Speculative decoding (Chapter 7)

Appendix A.3 introduced block-diffusion drafting (DFlash). Three months later it is ordinary engine plumbing, and the families multiplied:

- **vLLM.** Draft-model speculative decoding and async scheduling for DFlash on Model Runner V2 (v0.31). A GPU n-gram speculator with variable-length drafts, "adaptive block verification", and "fused multi-step draft decode" (v0.32). **Suffix decoding** on a GPU speculator, where "Arctic Inference is no longer needed", plus a `register_speculative_method` plugin API for custom speculators (v0.34). "DSpine speculative decoding" and "anchor-first DFlash/DFlash2" (v0.35).
- **SGLang.** "Support DFLASH for Kimi K3" and DSpark for LFM2-VL at "1.66x to 2.56x speedup at batch 1" (v0.5.21). Opt-in block verification, including for the DFlash family (v0.5.22). DMTP for Qwen4, described as "native MTP T1 + dual-anchor DFlash2" (v1.0.1).
- **Drafters ship with the model.** The Qwen4-35B-A3B model card counts "2B MTP" parameters beside the 35B model. Tencent's Hy4-flash card lists a DFly2 drafter among its components, and vLLM v0.35 supports "DFly speculative decoding" for Hy4.
- **One correctness warning.** SGLang v0.5.22 fixed a bug described as "resume from wrong mamba states when speculative decoding and structured output were used together." Hybrid state, speculation and constrained decoding (Chapter 9) interact. Test the combination you run, not each feature alone.

**Updated guidance for Chapter 7.4:** check first whether your model ships its own drafter or multi-token-prediction head, and use it. SGLang v1.0 also rejects a setting it used to adjust silently: `--speculative-num-steps` other than 1 with DFlash or DSpark now fails at startup.

## B.3 KV cache and quantization (Chapters 3, 6)

- **FP4 KV keeps spreading, still model by model.** Beyond the items in B.1, SGLang v1.0.1 added an `fp4_e4m3_block16` KV cache for Qwen4's sparse attention, and SGLang v0.5.21 added NVFP4 KV support on SM100 GPUs together with speculative decoding. Appendix A's rule stands: FP8 by default, FP4 where the model or the engine's support for that model provides it.
- **FP8 KV on a small model.** The SGLang v1.0.0 notes report that Gemma-4 on H200 with opt-in FP8 KV "holds twice as many tokens" with up to 25% more output throughput (project benchmark).
- **Online quantization moved rather than disappeared.** vLLM v0.32 added online re-quantization of linear layers (`--quantization-config.linear fp8_per_channel`). SGLang v1.0.1 made `--quantization nvfp4_online` work on dense models.
- **Multi-LoRA on quantized MoE (Chapter 9).** SGLang v0.5.23 added an opt-in LoRA engine to "serve LoRA adapters on quantized MoE models (FP8 and NVFP4)."

## B.4 Serving the newer open models

| Model | What the opened source says | Source |
|---|---|---|
| Qwen4-35B-A3B (Alibaba, December) | Apache-2.0. 35B with 3B active, "plus 20B n-gram embedding and 2B MTP". Hybrid of linear and sparse attention. Context 1,048,576. Card recommends SGLang, vLLM and TokenSpeed | Hugging Face model card |
| Hy4-flash (Tencent) | 220B total including 64B Engram parameters, 12B active. Hybrid sparse and sliding-window attention with MLA. 1M context. "Tencent Hy License" | Hugging Face model card |
| Hy4 (Tencent) | 770B total, 49B active. Weights public about two weeks after an API-only launch. FP8 build about 775 GB, roughly 97 GB per GPU on eight GPUs | Neurohive (secondary; the Hy4 card itself was not opened) |
| Muse Spark Open (Meta, 15 October) | 816B total, 42B active, 1M context, "Muse Model License with limited commercial terms" | Meta research blog |
| GLM-5.4 (Z.ai, repository commits 23 December) | 754B. License sets a $1 billion 12-month group-revenue threshold for model-as-a-service operators, above which a Z.AI security review is required | Forkast (secondary) |
| Mistral Large 4 | 1T total, 52B active, FP8 and NVFP4 | vLLM v0.34 notes |
| Inkling 2 Small (Thinking Machines) | 594B-A17B, 1M context | vLLM v0.35 notes |
| Kimi K3.1 Pro (Moonshot) | "fully servable across NVIDIA Blackwell and AMD MI355X" | vLLM v0.35 notes |

Three things follow for a serving plan:

1. **Count every parameter, not the headline.** Qwen4-35B-A3B is a 57B download on Hugging Face (35B + 20B + 2B), and Hy4-flash's 220B includes 64B of Engram parameters. Chapter 10's fit math must use the full figure.
2. **The self-hostable frontier-adjacent tier got wider.** Appendix A.4 named two models in the 300B–550B range. There are now open-weight options from about 35B to 1T with 1M-token contexts.
3. **Read the license each time.** Appendix A.4's warning generalises: Hy4, Muse Spark Open and GLM-5.4 all carry custom licenses. The licence terms of Kimi K3.1 Pro, and whether its weights are public, were not checked for this appendix.

## B.5 Hardware (Chapter 10)

- **Rubin is in the field.** Appendix A.5 said Rubin "began shipping from Q3 2026" and called it 2027 capacity for procurement. Epoch AI (updated 23 December) estimates NVIDIA sold roughly 200,000 Rubin GPUs in its fiscal quarter ending 25 October, and reports CoreWeave had Rubin NVL72 racks online by September. This is Epoch's estimate from revenue, not a figure NVIDIA disclosed.
- **Discount the headline speedup.** Epoch's Inference Performance Index "equates the Rubin to around 2.2 GB300s" and finds "only about 20% more IPI per dollar." The on-paper advantage depends on the number format: 3.5× a GB300 at 8-bit, 2.3× at 4-bit, and "just 1.6×" at 16-bit. Epoch also notes that the InferenceX benchmark shows larger inference gains than its index. Benchmark your own model and precision before paying a premium for Rubin capacity.
- **Engines are ready for it.** SGLang v1.0.1: "One NVIDIA image now runs on both Blackwell and Rubin." vLLM v0.35 lists Rubin (SM107) among the targets for Inkling 2.
- **AMD.** No sourced change to the Helios timeline in Appendix A.5 was found. On the software side, vLLM v0.34 ships ROCm 10.0-only images and v0.35 moves to ROCm 10.1, and v0.35 enables Kimi K3.1 Pro and Hy4 on MI355X. SGLang v0.5.22 runs DeepSeek-V4.1 on MI350X and MI355X.

## B.6 Economics (Chapter 12)

Two gateway studies published in December measured what customers actually paid per token. Both gateways sell or route model access, so treat them as interested parties:

| | Requesty (6 December) | OpenRouter, *State of AI 2026* |
|---|---|---|
| Start | $1.89 per million tokens, December 2025 | $0.88, first full week of January 2026 |
| End | $0.35, November 2026 | $0.14, week of 23 November 2026 |
| Fall | 81% | 84% |
| Largest driver | Caching, 55% of the change | Prompt caching, 33 points |
| Second driver | Shift to open weights, 25% | Migration to open-weight models, 28 points |
| Newer, cheaper models | 23% | 3 points |

- **List prices barely moved for the same model.** Requesty finds the same exact model version down 2% at list price, against 81% for all traffic at billed price. The fall is a change in *how* tokens are bought: OpenRouter reports the cached share of paid input rising from 28% to 85%.
- **Top-tier list prices did step down in November.** A Straitly study (press release, 21 December) reads Claude Fable 5.2 and GPT-6.2 Astra at $8/$40 per million input/output tokens, down from $10/$50 for their predecessors, while mid-tier prices held. Google's own post prices Gemini 4 Carbon at $2/$10 during an introductory period that ended 30 November, and $4/$20 after.
- **GPU rental did not fall with token prices.** Requesty cites a GPU Economy H100 index up 24% over the twelve months to November 2026.
- **Agent traffic is input-heavy.** OpenRouter reports "input tokens made up 99% of agentic usage in October."

**What this means for Chapter 12.** Prefix caching (Chapter 3) is now the largest single cost lever on real traffic, ahead of model choice. If you self-host, your cache hit rate is a first-order term in cost per token. If you buy, compare *billed* prices with your real cache share, not list prices. With rental prices flat or rising while billed API prices fall, the build-vs-buy break-even in 12.7 has moved toward buying for low-utilisation fleets. Re-run it with current numbers.

## B.7 Decisions

1. **Plan the engine upgrade as a migration.** vLLM v0.34 and SGLang v1.0 remove old flags and runners. Remove `gpu_memory_utilization` on vLLM unless you have a reason to keep it.
2. **Use the drafter that ships with the model** before training or borrowing one, and test speculation together with structured output on hybrid models.
3. **Keep FP8 KV as the default**, and adopt FP4 KV only on the model and engine pairs that support it.
4. **Size memory from the full parameter count** on the model card, including embedding tables and drafters.
5. **Benchmark Rubin on your model and precision.** Independent estimates put the gain per dollar far below the headline.
6. **Measure and raise your cache hit rate**, then re-run build-vs-buy with billed prices.

## B.8 Sources

All opened on 25 December 2026.

- vLLM releases v0.31.0, v0.32.0, v0.33.0, v0.34.0, v0.35.0 — https://github.com/vllm-project/vllm/releases
- SGLang releases v0.5.21, v0.5.22, v0.5.23, v1.0.0, v1.0.1 — https://github.com/sgl-project/sglang/releases
- LMSYS, SGLang v1.0 post, 4 December 2026 — https://www.lmsys.org/blog/2026-12-04-sglang-v1
- Qwen4-35B-A3B model card — https://huggingface.co/Qwen/Qwen4-35B-A3B
- Tencent Hy4-flash model card — https://huggingface.co/tencent/Hy4-flash
- Neurohive, *Hy4: Tencent Releases Open Weights of Its 770B-Parameter Flagship Model*, updated 4 December 2026 — https://neurohive.io/en/news/hy4-tencent-open-weights-770b/
- Meta, Muse Spark Open weights post, 15 October 2026 — https://research.meta.ai/blog/muse-spark-open-weights
- Forkast, *GLM-5.4 weights and the license's $1B MaaS threshold*, 24 December 2026 — https://forkast.news/glm-5-4-weights-and-the-licenses-1b-maas-threshold/
- Epoch AI, *Will Nvidia's Rubin accelerate the AI compute buildout?*, updated 23 December 2026 — https://epoch.ai/latest/nvidia-rubin-ai-compute-buildout
- Requesty, *The Falling Price of Tokens*, 6 December 2026 — https://www.requesty.ai/blog/falling-price-of-tokens-2026
- OpenRouter, *State of AI 2026*, December 2026 — https://openrouter.ai/state-of-ai/2026
- Straitly via AB Newswire, *LLM API Prices November 2026*, 21 December 2026 — https://markets.financialcontent.com/bpas/article/abnewswire-2026-12-21-llm-api-prices-november-2026-what-changed-and-which-models-got-cheaper
- Google, *Gemini 4 Carbon is now available*, 10 November 2026 — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/
