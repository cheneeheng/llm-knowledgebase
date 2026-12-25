# Appendix C — December 2026 Update

*This series was compiled in early July 2026 and updated in September 2026 ([Appendix B](appendix-b-september-2026-update.md)). This appendix covers what changed between late September and 25 December 2026. The chapters' guidance still holds, and no chapter statement had to be corrected. What moved: sparse attention entered the linear-attention hybrids, logit distillation appeared as a pretraining objective, FP4 pretraining got its first comparative studies, and the first Rubin-generation systems appeared in MLPerf Training. Every claim below cites a source opened on 25 December 2026. Where only secondary coverage could be read, the text says so.*

## C.1 Open releases since September

Appendix B.1 gave three reference designs. The quarter added several more open-weight models. The table lists those whose model card, vendor blog, or technical report was read directly.

| | Muse Spark Open (Meta, 15 Oct 2026) | Kimi K3.1 Pro (Moonshot, Oct–Nov 2026) | Qwen4-35B-A3B (Alibaba, Dec 2026) | Bienenelfe (Aleph Alpha, Oct 2026) |
|---|---|---|---|---|
| Scale | 816B total / 42B active | 2.8T / 104B | 35B / 3B active, plus a 20B n-gram embedding table and a 2B MTP module | 78.1B / 3.46B active |
| Layers | 62, hidden size 8192 | 93 (69 KDA + 24 Gated DSA) | 40: ten repeats of three Gated DeltaNet layers and one Qwen Sparse Attention layer | Hybrid sliding-window attention |
| Sequence mixer | GQA (128 query / 16 key-value heads); three sliding-window layers (2,048 tokens) per full-attention layer | Linear attention plus sparse attention | Linear attention plus sparse attention | Sliding-window plus global attention |
| Experts | 8 of 256, with a "Latent MoE" squeeze from 8192 to 4096 | Not restated on the card | 8 routed of 256, plus 1 shared | Not read |
| Context | 1M | 1,048,576 | 1,048,576 native | Not read |
| Weights | BF16 and NVFP4 | MXFP4 weights, MXFP8 activations (QAT) | BF16, FP8, and others | Open weights |
| License | Muse Model License (custom) | Kimi K3.1 Pro License (custom) | Apache 2.0 | Apache 2.0 |

Sources for the table: the Muse Spark Open model card and Hugging Face blog for scale, layers, heads, experts, context, formats, and license, and the vLLM launch post for the sliding-window layout and the Latent MoE squeeze. The Kimi K3.1 Pro model card. The Qwen4-35B-A3B model card and Hugging Face blog. The Bienenelfe arXiv abstract and table of contents.

Notes on the table:

- **Kimi K3.1 Pro is not a new pretraining run.** Its model card says it is "post-trained from Kimi K3", and the Moonshot blog calls it "a post-trained version of Kimi K3, with substantially larger post-training compute". One architectural change came with it, covered in C.2. The blog said the weights would be released by 4 November 2026. A model timeline lists the API release on 23 October.
- **Bienenelfe and "Kolibri-1" appear to be the same model, but this link is unverified.** A December roundup calls Aleph Alpha's October model Kolibri-1 with the same 78B / 3.46B figures, its technical-report link redirects to the Bienenelfe arXiv paper, and a model timeline lists "Bienenelfe 1" under the slug `kolibri-1`. The paper itself does not use the name Kolibri.
- **Bienenelfe reports its token budget across stages:** "24T tokens across pre-training, mid-training, and long-context extension", with German above 20% of the data mix by bytes. That is a large budget for a 78B-total model, and a public example of the three-stage split this series and the midtraining series describe.
- **DeepSeek shipped two refreshes of V4.1-Flash** (checkpoints 1017 and 1214). The 1214 model card describes "an upgraded release building on DeepSeek-V4.1-Flash and DeepSeek-V4.1-Flash-1017". It does not describe a new pretraining run. The Hugging Face metadata for the 1214 checkpoint shows 763B parameters, while Appendix B.1 gives a 552B backbone for V4.1-Flash. The card does not explain the difference, so it is left open here.

**Secondary coverage only.** A 1 December roundup (Analytics Vidhya) lists further October open-weight releases that were not checked against their primary sources: Mistral Large 4 (roughly a trillion parameters, MLA combined with a modified DeepSeek Sparse Attention), Reflection Beam (about 501B / 23.4B active), InclusionAI Ling-3.1-flash (560B / 25B active, seven KDA layers per gated-MLA layer), MiniMax-M3.1-Flash (about 428B / 23B active, "MiniMax Sparse Attention" throughout), NVIDIA Nemotron 3.5 Super VL (120B / about 12B active, Mamba-2 plus Transformer), Recursive Flint (about 39.8B / 2.5B active), and Liquid AI LFM3-1.7B (convolution plus attention). Treat those figures as unverified.

## C.2 Sparse attention moved inside the hybrids

Appendix B.2 described two branches: linear-attention hybrids that keep some full-attention layers for exact global retrieval (Kimi K3, Qwen3.8), and DeepSeek's sparse, compressed softmax attention. In the fourth quarter the branches merged.

- **Kimi K3.1 Pro** keeps K3's 69 KDA layers and swaps the other 24. Its model card says: "we replace the full-attention Gated MLA layers with Gated DeepSeek Sparse Attention (Gated DSA) layers for more efficient long-context modeling."
- **Qwen4-35B-A3B** uses the same 3:1 pattern with its own sparse layer: three Gated DeltaNet layers, then one Qwen Sparse Attention layer, repeated ten times. The sparse layer's indexer has a budget of "512 blocks or 2048 tokens" per query.

So in two of the model families Appendix B tracked, no layer runs full attention over the whole context any more. The exact-retrieval path that B.2 called essential is now itself top-*k* sparse.

A second group stays with plain softmax attention and makes most layers local. Muse Spark Open runs three sliding-window layers (2,048 tokens) for each full-attention layer, and Dory1.0-4B (C.4) uses the same 3:1 pattern.

**What this changes.** Appendix B.2's advice stands: adopt hybrids from open reference implementations, and ablate on long-context retrieval and multi-turn agentic tasks, not perplexity. The new point is that the retrieval layer is a design choice with three validated options (full, sliding-window plus periodic full, top-*k* sparse). None of the sources read here publishes a controlled comparison between them, so treat the choice as an ablation, not a settled result.

## C.3 LatentMoE spread beyond NVIDIA and Moonshot

Appendix B.4 described LatentMoE in Nemotron 3 and Kimi K3. Muse Spark Open now uses the same idea. The vLLM launch post describes a section headed "Latent MoE": "A shared squeeze halves each token from 8192 to 4096 before the experts and an expand restores 8192 after." The Hugging Face blog confirms that each expert "projects from 8192 to 4096 dimensions and back to 8192" and that experts hold about 97% of the parameters. Three labs now ship the design, which supports B.4's call to consider it for a second-generation MoE.

Qwen4-35B-A3B adds a different parameter-heavy component: a per-layer n-gram embedding table of about 20.5B parameters (10,000,000 bigram and trigram entries, read at layer 2), next to a 35B model with 3B active parameters. Alibaba's card and blog describe what it is but give no ablation, so it is a design to watch, not one to copy yet.

## C.4 New pretraining recipes

**Logit distillation as the pretraining objective.** Meta's Muse Glimmer 30B report (arXiv:2610.24628) describes a dense 30B model whose base "is trained by logit distillation from Muse Spark". Three details matter for anyone planning a small model next to a large one:

1. The teacher signal was recorded during the teacher's own run: "We employ co-distillation, logging the top 256 logits from Muse Spark during its pre-training." No separate teacher inference pass is needed.
2. The loss is KL divergence only for the first 95% of pretraining. For the final 5% it switches to cross-entropy on the true targets, "to address the truncation bias inherent to top-k logit distillation."
3. Pretraining ends with checkpoint averaging: the last checkpoint is averaged uniformly with three earlier ones spaced 600 steps apart, and the result initializes midtraining.

The report does not state the token count, optimizer, or precision in the sections read. The practical consequence for Chapter 2 scoping: if you will train a family of sizes, decide before the large run whether to log its top-*k* logits, because that cannot be added afterwards without re-running the teacher.

**A looped model at 6T tokens.** NVIDIA's Dory1.0-4B (arXiv:2611.03998) is a 4B-parameter looped model on a normalized-Transformer (nGPT) backbone. It has a 16-layer input block, a 40-layer shared block that runs one to four times, and a 16-layer output block, so "a single checkpoint serves different inference compute budgets." It was pretrained on 6 trillion tokens with Megatron-LM, using Adam with no weight decay and no warmup. This is a research-scale data point for the alternative architectures in [Appendix A](appendix-a-alternative-architectures.md), not a change to the Chapter 5 baseline.

## C.5 FP4 pretraining: comparative studies arrive

Appendix B.5 recorded one shipped recipe (Nemotron 3 Ultra, 20T tokens in NVFP4). Since then:

- **A second multi-trillion-token NVFP4 run.** Dory1.0-4B trained its first stage in NVFP4 with Transformer Engine's block-scaling recipe: "The NVFP4 stage ends at iteration 720,750, after approximately 4.535T tokens", followed by about 1.465T tokens in BF16. The paper reports "an end-to-end training speedup of approximately 20% over BF16" for the NVFP4 recipe. The text read does not say why the run finished in BF16.
- **A recipe comparison at 1T tokens.** *What Matters for NVFP4 Training?* (arXiv:2610.24343) studies "dense 8B and 30B-A3B MoE models trained for up to 1T tokens". Its abstract reports that "selective high-precision layers are necessary for recovering accuracy at scale" and that "not all tensors in the backward pass benefit equally from de-biasing." The abstract gives no numeric loss gap.
- **Two simpler-recipe proposals from Graphcore authors**, both dated early September and missed by Appendix B. *UE5M3 FP4 Block Scaling* (arXiv:2609.02846) pretrains a Nemotron-H 8B model for "nearly 190 billion tokens" and reports a lower final training loss than the Transformer Engine NVFP4 recipe. *Format-Aware Fusion* (arXiv:2610.00053) reports, on a Llama-3-family 8B model through 160 billion tokens, that a Transformer Engine recipe with four final BF16 blocks "ends 0.87% above bfloat16".

**Updated reading.** B.5's ladder is unchanged: BF16 first, FP8 next, FP4 only by copying a published recipe and checking it against a BF16 branch. Two things are firmer than in September. Keeping some layers in high precision is a requirement, not a precaution, according to the 1T-token study. And the measured benefit is about 20% end-to-end speed in the one report that states it, which is the figure to weigh against the validation cost.

## C.6 Optimizer

No new frontier-scale optimizer result was found for this quarter. *MeqMuon* (arXiv:2609.35701, 28 September 2026) proposes a Muon variant that balances row and column magnitudes, and its abstract claims "better convergence performance than AdamW, Muon, and other baselines" with lower optimizer-state memory. The abstract does not state the model scales tested, so the result is not evidence about large runs. Chapter 8 and Appendix B.6 stand: AdamW for the first run, Muon as the first optimizer ablation.

## C.7 Hardware and benchmarks (Chapter 3)

- **MLPerf Training v6.1** was published on 16 November 2026: 24 submitting organizations, 153 systems, 250 results. MLCommons says systems included "for the first time NVIDIA Rubin-generation GPUs and the Google TPUv7 (Ironwood)." Twelve systems used 1,000 or more accelerators, the largest used 10,240, and 37% of systems were cloud-based, up from 29% in v6.0.
- **The suite shifted toward post-training.** v6.1 adds two benchmarks: DLRMv4-HSTU, a recommender that replaces DLRM-dcnv2, and Qwen3.5-397B, "a large-scale LLM post-training workload" using GRPO. The pretraining benchmarks Appendix B.8 recommended for vendor comparison (DeepSeek v3 and GPT-OSS 20B) remain in the suite. The MLCommons benchmark table lists Llama 3.1 405B pretraining with v6.0 as its latest version, so it is not part of v6.1. Per-benchmark time-to-train figures for v6.1 could not be read in this session. Take them from the MLCommons results page.
- **Rubin is shipping in volume.** Supermicro announced on 23 September 2026 that it was shipping Vera Rubin NVL72 racks, each with 72 Rubin GPUs, 36 Vera CPUs, and 20.7 TB of HBM4. ASUS said on 18 November that it "is ramping up volume shipments of NVIDIA Vera Rubin NVL72 in Q4". A December market release, read partly through an automated summary, attributes to NVIDIA's 17 November results the statement that this is its fastest product ramp and names CoreWeave, Google Cloud, Microsoft Azure, Oracle Cloud Infrastructure, and Nebius as running racks. That last sentence is secondary and unverified against NVIDIA's own release.
- **Helios reached OEM channels.** On 2 December 2026 HPE and AMD announced that HPE becomes "one of the first OEMs to ship" the Helios rack. This comes from secondary coverage, because the HPE press release did not load in this session, and no ship date was found.

**The first-timer recommendation is unchanged.** Appendix B.8 said Rubin and Helios matter for procurement decisions for 2027 runs. The change since September is that Rubin now has public MLPerf Training entries and several rack vendors shipping, so it can be evaluated on benchmark results and not only on vendor specifications.

## C.8 Decisions

1. **Treat the retrieval layer in a hybrid as an ablation axis.** Full attention, sliding-window plus periodic full attention, and top-*k* sparse attention all ship at scale. No controlled comparison was found.
2. **LatentMoE is the common routed-expert design** across three labs. Keep it on the list for a second-generation MoE.
3. **If you plan a model family, decide before the large run whether to log its top-*k* logits** for distilling the smaller models, and plan the final cross-entropy phase.
4. **FP4 pretraining still needs a copied recipe and a BF16 comparison branch.** Keep selected layers in high precision. Expect about a 20% speedup, per the one report that states a figure.
5. **Keep AdamW first and Muon as the first ablation.** Nothing at large scale changed this quarter.
6. **Use MLPerf Training v6.1 for vendor comparison** on the DeepSeek v3 and GPT-OSS 20B pretraining benchmarks. Rubin and TPUv7 are in the results for the first time.

## C.9 Sources

All opened on 25 December 2026.

- Meta, Muse Spark Open model card — https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B
- Hugging Face, *Welcome Muse Spark Open*, 15 October 2026 — https://huggingface.co/blog/meta-muse-spark-open
- vLLM project, Muse Spark Open launch post, 15 October 2026 — https://vllm-project.github.io/2026/10/15/muse-spark-open.html
- Muse Glimmer team (Meta Superintelligence Labs), *Muse Glimmer 30B: An On-Device Agentic Model*, 2026 — https://arxiv.org/abs/2610.24628
- Moonshot AI, Kimi K3.1 Pro model card — https://huggingface.co/moonshotai/Kimi-K3.1-Pro; tech blog — https://www.kimi.ai/blog/kimi-k3-1-pro
- Qwen Team, Qwen4-35B-A3B model card — https://huggingface.co/Qwen/Qwen4-35B-A3B; Hugging Face blog, 4 December 2026 — https://huggingface.co/blog/qwen4
- Aleph Alpha, *Bienenelfe: A Sovereign European Model on the Pareto Frontier*, 2026 — https://arxiv.org/abs/2610.31945
- DeepSeek-AI, DeepSeek-V4.1-Flash-1214 model card — https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- Analytics Vidhya, open-weight LLM architectures roundup, 1 December 2026 (secondary) — https://www.analyticsvidhya.com/blog/2026/12/open-weight-llm-architectures/
- LLM Gateway, 2026 model release timeline (secondary, for dates) — https://llmgateway.io/timeline/2026
- Fishman, Sun, Acharya et al., *Dory1.0-4B: A Looped Normalized-GPT*, 2026 — https://arxiv.org/abs/2611.03998
- Agrusa, Panferov, Wei et al., *What Matters for NVFP4 Training? A Comparative Study of Low-Precision Pretraining Recipes*, 2026 — https://arxiv.org/abs/2610.24343
- Hu, Luschi, Balanca, *UE5M3 FP4 Block Scaling for Stable Language Model Pretraining*, 2026 — https://arxiv.org/abs/2609.02846
- Hu, *Format-Aware Fusion for Fast FP4 Pretraining*, 2026 — https://arxiv.org/abs/2610.00053
- Shi, Wang, Li, *MeqMuon: Matrix-Equilibrating Muon for LLM Pretraining*, 2026 — https://arxiv.org/abs/2609.35701
- MLCommons, *MLPerf Training v6.1 Results*, 16 November 2026 — https://mlcommons.org/2026/11/mlperf-training-v6-1-results/; benchmark table — https://mlcommons.org/benchmarks/training/
- Supermicro Vera Rubin NVL72 shipping, 23 September 2026 (Investing.com) — https://www.investing.com/news/company-news/supermicro-begins-shipping-nvidia-vera-rubin-nvl72-racks-93CH-4913155
- ASUS press release, 18 November 2026 — https://press.asus.com/news/press-releases/asus-ramps-up-nvidia-vera-rubin-nvl72-shipments-sc26/
- Market Updates via PR Newswire, 16 December 2026 (secondary) — https://www.prnewswire.com/news-releases/inside-a-115-8-billion-quarter-the-vera-rubin-ramp-and-the-partners-building-around-it-302969668.html
- AMD and HPE Helios announcement coverage, 2 December 2026 (secondary) — https://newsforagent.com/news/2026-12-02/amd-hpe-helios-ai-rack-expansion

*Provenance note: figures from model cards and vendor posts are the vendors' own and had no independent replication when read. arXiv items are preprints. For most papers only the abstract and the first part of the full text were read, so a detail missing here may still be in the paper. Items marked secondary or unverified should be checked against the primary source before you rely on them. Not readable in this session, and therefore left out: AMD's MLPerf Training v6.1 blog, the HPE Helios press release, the MLPerf v6.1 supplemental PDF, and the Nemotron 3.5 technical report.*
