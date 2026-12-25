# llm-knowledgebase

A complete, practitioner-oriented map of building large language models — and building with them — covering the full lifecycle from cluster procurement to a deployed, served, governed product and the applications on top. Seven layered report series, each written for someone who knows what a transformer is but has never done the thing.

## The lifecycle series

These four follow the training-to-serving lifecycle in order. Read them in sequence, or jump to the stage you're working on.

1. [Training an LLM From Scratch: The Complete Pretraining Playbook](pretraining-from-scratch/README.md) — cluster procurement to your first trillion tokens; everything up to (but not including) post-training.
2. [Midtraining and Continued Pretraining: The Missing Middle](midtraining-and-continued-pretraining/README.md) — the stage between a base model and a post-trained one: annealing, continued pretraining, domain adaptation, long-context extension, tokenizer surgery, reasoning injection.
3. [Post-Training an LLM: The Complete Playbook](post-training-from-scratch/README.md) — base model to assistant, reasoner, and agent: SFT, preference optimization, reward models, RLHF, RLVR, agentic RL, distillation, safety.
4. [Serving an LLM: The Complete Inference Playbook](inference-and-serving/README.md) — trained checkpoint to production endpoint: inference anatomy, KV cache, batching, serving engines, quantization, speculative decoding, reasoning-model serving, hardware, and economics.

## The cross-cutting series

These two cover concerns and model types that span multiple stages rather than living in one.

5. [Training a Multimodal Model: The Complete Playbook](multimodal-training/README.md) — text LLM to a model that sees, hears, and speaks: vision encoders, connectors, native fusion, image/audio/video data, omni models, multimodal post-training, and evaluation.
6. [Cross-Cutting Topics: The Concerns That Span the Whole Lifecycle](cross-cutting-topics/README.md) — model selection and licensing, small and on-device models, embeddings and retrieval, interpretability, production security, privacy and compliance, and the org/compute/improvement loop.

## The application series

This one sits on top of everything below it — for the far larger population that never trains a model at all.

7. [Building With LLMs: The Agentic and Application Playbook](agentic-and-application-development/README.md) — served model to working product: context engineering, tool design, agent architectures, memory, multi-agent systems, RAG systems, orchestration frameworks, application evaluation, and production reliability.

## How the series fit together

Pretraining produces a **base model**; midtraining refines it into a strong, long-context, RL-ready base; post-training turns it into an **assistant, reasoner, or agent**; inference serves it affordably at scale. The multimodal series runs parallel to all four (a model that sees/hears is trained and served with the same machinery plus modality-specific deltas), and the cross-cutting series wraps them with the constraints — legal, economic, security, organizational — that decide whether a good model becomes a shippable product. The application series then builds on the result: it takes a served model (yours or an API's) and turns it into a **compound AI system** — agents, RAG, tools, memory, orchestration — which is where most teams actually work.

The deepest recurring lesson across all seven: **everything downstream of data is a proxy for what you actually want, every proxy can be gamed, and the discipline that separates teams that ship from teams that thrash is keeping the proxies honest** — decontaminated data, audited rewards, red-teamed guardrails, verified agent trajectories, and held-out evals the training loop has never seen.

## September 2026 update

Each series has a September 2026 update appendix. Each one covers what changed between July and September 2026, plus topics the original compilation missed. Start with the appendix for the stage you work on:

- **Pretraining** — [Appendix B](pretraining-from-scratch/appendix-b-september-2026-update.md): hybrid linear attention at 2.8T scale (Kimi K3), learned residual paths, LatentMoE, 20T-token NVFP4 pretraining, Muon at trillion scale, Rubin/Helios.
- **Midtraining** — [Appendix B](midtraining-and-continued-pretraining/appendix-b-continual-learning-and-september-2026-update.md): continual learning and test-time training *(previously missing)*, and long-context extension moving into pretraining.
- **Post-training** — [Appendix A](post-training-from-scratch/appendix-a-september-2026-update.md): specialist RL plus consolidation, reasoning effort as a trained behavior *(previously missing)*, and cyber capability as a release gate.
- **Inference** — [Appendix A](inference-and-serving/appendix-a-september-2026-update.md): KV cache co-designed with the model, hybrid-state caching, block-diffusion speculative drafting *(previously missing)*, and serving 2T+ open models.
- **Multimodal** — [Appendix A](multimodal-training/appendix-a-september-2026-update.md): native multimodality as the open default, agentic omni models, and encoder-disaggregated serving *(previously missing)*.
- **Cross-cutting** — [Appendix C](cross-cutting-topics/appendix-c-september-2026-update.md): revenue-gated licenses, the EU AI Act in force, the US regulatory picture *(previously missing)*, and the agent supply chain.
- **Applications** — [Appendix A](agentic-and-application-development/appendix-a-september-2026-update.md): MCP 2026-07-28, A2A 1.0, and Agent Skills *(previously missing)*; plus [Appendix B](agentic-and-application-development/appendix-b-automatic-prompt-optimization.md): automatic prompt optimization with DSPy and GEPA *(previously missing)*.

## December 2026 update

Each series also has a December 2026 update appendix. Each one covers what changed between the September 2026 update and December 25, 2026:

- **Pretraining** — [Appendix C](pretraining-from-scratch/appendix-c-december-2026-update.md): sparse attention inside the linear-attention hybrids, logit distillation as a pretraining objective, the first comparative studies of FP4 pretraining, and the first Rubin-generation systems in MLPerf Training.
- **Midtraining** — [Appendix C](midtraining-and-continued-pretraining/appendix-c-december-2026-update.md): midtraining documented as a named stage in lab reports, agent trajectories as long-context training data, and two studies that refine the replay advice for continued pretraining.
- **Post-training** — [Appendix B](post-training-from-scratch/appendix-b-december-2026-update.md): experts plus multi-teacher on-policy distillation as the common open-lab recipe, "sharpening" as the named cost of RL, reward hacking measured in public, and open-weight release gating as written policy.
- **Inference** — [Appendix B](inference-and-serving/appendix-b-december-2026-update.md): vLLM and SGLang v1.0 finishing a consolidation, speculative decoding and FP4 KV cache on more models, Rubin as a shipping serving target, and a measured token price that fell about 80% over the year.
- **Multimodal** — [Appendix B](multimodal-training/appendix-b-december-2026-update.md): a second wave of open multimodal bases from 2B to 816B parameters, "natively multimodal" often still meaning an encoder and a projector, omni models in the 2B class, and a measured open-closed gap for detection and OCR.
- **Cross-cutting** — [Appendix D](cross-cutting-topics/appendix-d-december-2026-update.md): the revenue-gated license clause spreading to Western labs, the first formal requests under EU enforcement, and US states taking frontier developers to court.
- **Applications** — [Appendix C](agentic-and-application-development/appendix-c-december-2026-update.md): no new protocol revision, a fixed MCP release cycle, A2A and Agent Skills under one foundation, a wave of MCP server vulnerabilities, and evidence that simple memory holds up better than expected.

## How this repository is built

Compiled July 2026 and updated September 2026 and December 2026. Each series is grounded in primary technical reports and current tooling, with an essential-reading chapter and full references. Numbers reflect mid-2026 practice and are defaults to validate on your own workload, not constants.

Built using Claude Code on Fable 5 high with the following prompt (slight difference between consecutive sessions):  
*Today is July 5, 2026. I want you to compile a comprehensive report on how to train a LLM. Include everything from infra setup to data needs to which framework to use to thinking models to architecture to... I want to know absolutely everything. Assume only that i know basics and that i have yet to train a llm model before. Ask me any questions before you proceed.*