# Appendix C — December 2026 Update

*This series was compiled in early July 2026 and updated in September 2026 ([Appendix B](appendix-b-continual-learning-and-september-2026-update.md)). This appendix covers what changed in midtraining practice between late September and 25 December 2026, plus a few August and September results Appendix B missed. The chapters' guidance still holds, and no chapter statement had to be corrected. What moved: labs now document midtraining as a named stage, agent trajectories became long-context training data, and two studies refine the replay advice for continued pretraining. Every claim below cites a source opened on 25 December 2026. Where a figure was read only through an automated summary of a paper's body, the text says so.*

## C.1 Midtraining is now a named stage in lab reports

Chapter 1 argued that every 2026 pipeline has a stage between pretraining and post-training. Three reports this quarter name it and describe it.

- **Muse Glimmer 30B (Meta, arXiv:2610.24628)** has "a pre-training phase followed by two mid-training phases". The report defines the stage: "mid-training progressively introduces domain-specific capabilities and extends the effective context length."
  1. *Domain infusion.* Data is organic data "similar to that used in pre-training" plus synthetic data, "including reasoning traces and structured problem-solving demonstrations."
  2. *Agentic capabilities.* This phase "extends the context window from 32K to 128K tokens and enriches the model with agentic reasoning data", adds tool-use and agentic trajectory data, and uses a cross-entropy loss.

  Both phases run at a learning rate "lower than the peak pre-training learning rate". Midtraining starts from an average of the last pretraining checkpoint and three earlier ones. The report gives no token counts for either phase in the sections read.
- **Bienenelfe (Aleph Alpha, arXiv:2610.31945)** trains "on 24T tokens across pre-training, mid-training, and long-context extension", and its table of contents lists these as Stage 1, Stage 2, and Stage 3. Long-context extension is a separate stage after midtraining, as in Chapter 5.
- **Kimi K3.1 Pro (Moonshot)** mentions the stage in passing. Its blog says cyber-related content "was embedded within the general mid-training corpus" and was removed "from both training stages", meaning midtraining and RL.

**What this confirms.** The two Glimmer phases map onto Chapter 7 (reasoning and instruction priors first) and Chapter 5 (context extension), with agentic data introduced in the same phase as the longer context. The ordering matches Chapter 2 and Chapter 3 on learning rate: every midtraining phase runs below the pretraining peak. Glimmer extends context during midtraining and Bienenelfe after it, so the reports do not agree on where extension belongs.

## C.2 Long-context extension (Chapter 5)

**Published recipes for standard-attention models.** Appendix B.7 said that context growth dissolves into pretraining for efficient-attention models. For standard-attention models, two new reports follow Chapter 5's dedicated phase and give numbers.

- **Instella-MoE (AMD, arXiv:2609.00791, 1 September 2026)**, a 16B-total / 2.8B-active model pretrained on 7.1 trillion tokens at 4,096 context, extends "from 4K to 64K tokens" with YaRN RoPE scaling and document masking, with the RoPE base raised to 8×10^6. Its table gives two stages at sequence length 65,536: about 194B tokens at peak learning rate 2×10^-4, then about 20B tokens at 1×10^-4 on a STEM-targeted mix. The second stage exists to recover mathematics and code ability lost in the first. Read through an automated summary of the paper body: the recovery stage restored GSM8K and HumanEval+ scores but lowered long-context scores (RULER 83.9 to 79.4). Verify those numbers before quoting them.
- **Dory1.0-4B (NVIDIA, arXiv:2611.03998)** extends context to 256K over about 300B tokens after 6 trillion tokens of pretraining.

The Instella result is a direct example of the Chapter 12 failure mode: long-context extension degrades short-context skills, and repairing them costs some of the long-context gain. Budget a recovery stage, and evaluate both sides after it.

**Agent trajectories and code repositories as long-context data.** Chapter 5 covers how to construct long-context data. Two papers give new sources.

- **TrajLong (arXiv:2610.04973, 4 October 2026)** compiles agent trajectories "into long-context training tasks with dense supervision", targeting retrieval, cross-document aggregation, and state tracking. Midtraining is followed by SFT. The abstract reports "broad performance gains" on "six long-context and twelve agent benchmarks", including against raw and masked trajectory baselines. Read through an automated summary of the paper body: the midtraining mixture is about 40B tokens (30B background, 10B compiled trajectory data) at 256K context on Qwen3-14B-Base and Qwen3-30B-A3B-Base, and the SWE-Verified score rises from 42.13 to 54.40 on the 14B model against SFT without midtraining.
- **OctoLong (arXiv:2608.05141, August 2026, revised 13 October)** builds long contexts from code across repositories. On Qwen3 dense models from 600M to 14B parameters, extended "from 32K to 128K tokens", its abstract reports that "supplanting just 12% of conventional context-extension corpora with OctoLong data yields substantial gains" in long-range retrieval.

**Practical call.** Raw long documents are no longer the only extension corpus. If the target product is agentic, compile your own logged trajectories into retrieval and state-tracking tasks, and include cross-repository code even for non-code targets, as a minority share of the extension mixture. TrajLong's ablation is the reason to compile trajectories into tasks and not to train on them raw.

## C.3 Continued pretraining and replay (Chapters 3 and 8)

**Time-sliced CPT on web data forgets little in aggregate.** *Time-Incremental Continued Pretraining of LLMs* (arXiv:2609.23916, 20 September 2026) continues six open models (OLMo2 1B and 7B, Llama 3.2 1B and 3B, Llama 3.1 8B, Gemma 3 1B) on FineWeb-Edu data from after each model's knowledge cutoff. This is one cycle of the refresh protocol in Appendix B.2. From the abstract:

- "five of six models also improve on pre-cutoff factual recall", and the average over a thirteen-task suite "stays within 0.01 of the base for every model".
- "a curated 6B-token slice matches a broader 40B one".
- "the optima for knowledge acquisition and general capability are separated by roughly an order of magnitude in learning rate".
- "LoRA at sufficient rank matches full CPT", and "CPT gains transfer through SFT, while DPO's effect is family-dependent".

Three caveats from the paper body keep this from overturning Chapter 8. The paper used no explicit replay, but notes that recrawled URLs in the web dumps "implicitly replay" older content. It says "Forgetting is real at the sample level": 9 to 16% of previously correct pre-cutoff true/false answers flip, even though the net score holds. And it studies a single cycle on models up to 8B. The result applies to broad web refreshes. It does not apply to narrow-domain CPT, where the new data shares little with the old.

**Replay ratio as a learned schedule.** *Replay on Demand* (arXiv:2609.40089, 30 September 2026) replaces the fixed replay ratio of Chapter 8.3 with selection during training. Per the abstract, it "jointly prioritizes adaptation samples by their remaining learning potential" and replay samples "by their observed forgetting", and the two compete for one batch budget. Read through an automated summary of the paper body: the replay share rises from near zero early in training to roughly 19 to 32% late, and on a 12B model with legal data it reaches the same adaptation loss as fixed 10% replay with lower forgetting (0.071 against 0.125). On one German run with a 9B model, fixed replay forgot less. Results are single-seed. Code is at https://github.com/bethgelab/replay-on-demand.

**What this changes.** Chapter 8's ranking stands: replay first. Two refinements are worth testing on your own harness. First, for a web-data refresh, a small curated slice with a learning rate tuned for knowledge acquisition may do the work of a much larger one, and the best learning rate for new knowledge differs from the best one for retained capability by about ten times, so sweep it against both evals. Second, the shape of the Replay on Demand schedule suggests back-loading replay: little early, more late. A fixed ratio remains the safe default until the on-demand result is replicated with more than one seed.

## C.4 Base reuse now includes changing the architecture

Appendix B.7 recorded that labs keep a base across generations and gain from post-training. Two more cases this quarter:

- **Kimi K3.1 Pro** is, per its model card, "Post-trained from Kimi K3 with large-scale joint reinforcement learning across hundreds of downstream domains". The same card says the 24 full-attention Gated MLA layers of K3 were replaced with Gated DeepSeek Sparse Attention layers. So the attention mechanism in a quarter of the layers changed while the model stayed in the K3 lineage. Neither the card nor the blog says how the replaced layers were trained, so the method is unknown here.
- **DeepSeek-V4.1-Flash-1214** is described by its card as "an upgraded release building on DeepSeek-V4.1-Flash and DeepSeek-V4.1-Flash-1017". It is the second refresh of one model within three months.

**Why it matters for this series.** Appendix B.7 summarized the rule as: re-train the base only when the architecture changes. Kimi K3.1 Pro suggests that even some architecture changes no longer force a new base. If this becomes documented practice, "architecture surgery" joins tokenizer surgery (Chapter 6) as a midtraining operation. Until a lab publishes the method, do not plan around it.

## C.5 Continual and test-time learning (Appendix B.4 to B.6)

The research activity Appendix B described has grown, and the conclusion has not changed.

- **Cached per-document adapters.** *Microfitting* (arXiv:2611.20258, 15 November 2026) trains a small adapter per document once, offline, on synthetic questions aimed at the base model's weaknesses, and reuses it when that document is queried. On an enterprise open-book question-answering benchmark it reports a "38.2% relative improvement over base-model performance." This is the parameter-isolation approach of Appendix B.3 applied per document, and the closest of these results to something deployable, because the base stays frozen and removing an adapter is the rollback.
- **Test-time updates without labels or rewards.** *Continual Test-Time Learning with Evolution Strategies* (arXiv:2610.24137) perturbs an anchor policy in parameter space and reports accuracy gains "by up to 31.7% relative to the base model" with reduced forgetting across tasks. *Can Language Models Learn from Failures Alone at Test Time?* (arXiv:2612.15433) studies test-time training when the only signal is that an attempt failed.
- **A dedicated venue.** NeurIPS 2026 hosted a Workshop on Towards Test-Time Continual Learning Agents on 13 December 2026. Its page argues that frontier models are "frozen at deployment" and that agents "erase prior skills when updated naively."

**Status in December 2026.** None of the papers read here reports a durable weight update running in a deployed product, and all are preprints with results on research benchmarks. Appendix B.6's decisions stand, including "Don't design a product around test-time weight updates yet." If you need per-document or per-customer adaptation now, cached adapters over a frozen base are the option with a rollback path.

## C.6 A caution on recipe shelf life

*The Shelf Life of LLM Findings* (arXiv:2612.14811, 9 December 2026) re-tests 50 published findings across 20 models released between July 2024 and September 2026. Of the 50, 22 expired, 17 weakened, 8 persist, and 3 strengthened, and "All nine reasoning findings have expired or weakened." The abstract estimates the time from publication to expiry at "about 14.7 months" for the expired findings.

The study is about model behavior findings, not training recipes. The lesson still transfers to this series: a midtraining result measured on a 2024 base may not hold on a 2026 base. Re-run the before-and-after harness of Chapter 10 on your own base model before adopting any ratio or schedule from a paper, including the ones in this appendix.

## C.7 Decisions

1. **Plan midtraining as explicit phases** with their own data, learning rate (below the pretraining peak), and evals. Published examples now exist to compare against.
2. **Budget a recovery stage after long-context extension**, and evaluate short-context skills and long-context skills after it. Expect to trade some of one for the other.
3. **Build extension data from agent trajectories and cross-repository code**, compiled into tasks, as a share of the long-context mixture.
4. **Keep replay as the first anti-forgetting tool.** For web-data refreshes, test a small curated slice and sweep learning rate against both the knowledge eval and the general eval. Treat on-demand replay as an experiment until replicated.
5. **Do not assume net-zero forgetting means no forgetting.** Track per-sample flips, not only aggregate scores.
6. **Keep test-time weight updates out of product designs.** Use cached adapters over a frozen base where per-document adaptation is needed.
7. **Re-validate every borrowed recipe on your own base.**

## C.8 Sources

All opened on 25 December 2026.

- Muse Glimmer team (Meta Superintelligence Labs), *Muse Glimmer 30B: An On-Device Agentic Model*, 2026 — https://arxiv.org/abs/2610.24628
- Aleph Alpha, *Bienenelfe: A Sovereign European Model on the Pareto Frontier*, 2026 — https://arxiv.org/abs/2610.31945
- Moonshot AI, Kimi K3.1 Pro model card — https://huggingface.co/moonshotai/Kimi-K3.1-Pro; tech blog — https://www.kimi.ai/blog/kimi-k3-1-pro
- DeepSeek-AI, DeepSeek-V4.1-Flash-1214 model card — https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
- Liu et al. (AMD), *Instella-MoE Technical Report*, 2026 — https://arxiv.org/abs/2609.00791
- Fishman, Sun, Acharya et al., *Dory1.0-4B: A Looped Normalized-GPT*, 2026 — https://arxiv.org/abs/2611.03998
- Peng et al., *TrajLong: Co-Designing Agentic and Long-Context Supervision for Mid-Training*, 2026 — https://arxiv.org/abs/2610.04973
- Paul, Helm, Glavaš, Gurevych, *OctoLong: Mid-Training On Cross-Repository Code Contexts Enhances Long-Context Modeling*, 2026 — https://arxiv.org/abs/2608.05141
- Öncel, Ali, Ravanelli, Subakan, Yıldız, *Time-Incremental Continued Pretraining of LLMs: Knowledge Updates Without Catastrophic Forgetting*, 2026 — https://arxiv.org/abs/2609.23916
- Thede, Chen, Winzeck, Bethge, Akata, Schwarz, *Replay on Demand: An Emergent Curriculum for Balancing Adaptation and Forgetting in Continued Pretraining*, 2026 — https://arxiv.org/abs/2609.40089
- Ryan, Devine, Sirb, Sansford, Chiocchi, *Microfitting: Continual Learning via Cached Test-Time Training*, 2026 — https://arxiv.org/abs/2611.20258
- Hao et al., *Continual Test-Time Learning with Evolution Strategies*, 2026 — https://arxiv.org/abs/2610.24137
- Wang, Pham, Ye, *Can Language Models Learn from Failures Alone at Test Time?*, 2026 — https://arxiv.org/abs/2612.15433
- NeurIPS 2026, Workshop on Towards Test-Time Continual Learning Agents, 13 December 2026 — https://neurips.cc/virtual/2026/loc/atlanta/workshop/137567
- Queen, Zou, *The Shelf Life of LLM Findings*, 2026 — https://arxiv.org/abs/2612.14811

*Provenance note: all arXiv items are preprints, and vendor model cards and blogs state the vendors' own claims. For most papers the abstract and the first part of the full text were read directly, and later sections only through an automated summary. Figures that rest on such a summary are marked in the text and should be checked against the paper before you rely on them.*
