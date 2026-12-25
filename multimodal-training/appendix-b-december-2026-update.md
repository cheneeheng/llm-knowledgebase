# Appendix B — December 2026 Update

*This appendix records what changed between October and 25 December 2026, after [Appendix A](appendix-a-september-2026-update.md). Every claim below was checked against a web source opened on 25 December 2026 and listed in B.8. Vendor benchmark claims are labelled as such. The headline changes: a second wave of open multimodal bases arrived from 2B to 816B parameters, the model cards show that "natively multimodal" often still means an encoder and a projector, small omni models reached the 2B class, and an independent leaderboard puts a number on the gap between open and closed models for detection and OCR.*

## B.1 A second wave of open multimodal bases

Appendix A.1 listed the frontier open releases that shipped with vision by September. Between October and December the list grew at every size:

| Model | Date | Size | Inputs | License | Source |
|---|---|---|---|---|---|
| Muse Spark Open (Meta) | 15 October | 816B total, 42B active | "natively multimodal" (no modality list on the post) | Muse Model License, "limited commercial terms" | Meta research blog |
| Nemotron 3.5 Super VL (NVIDIA) | 15 October | 120B | Images, webpages, PDFs, with OCR, tables and charts | "open weights, open datasets and training recipes" (license not named) | NVIDIA blog |
| LFM3 family (Liquid AI) | 27 October | six 2B-class models | Images, video, audio, by variant | "open-weight" (license not named) | Liquid AI blog |
| Hy4-flash (Tencent) | Not shown on the card | 220B total, 12B active | Text and image | Tencent Hy License | Hugging Face model card |
| Hy4 (Tencent) | Reported 5 November without weights, weights later | 770B total, 49B active | Text, images, video | Tencent Hy License | The Decoder; Neurohive (secondary) |
| WeMM-Video | 19 November | 2B, 4B, 9B, 35B-A3B | Text, image, audio, video | Not stated | arXiv:2611.26409 |
| Qwen4-35B-A3B (Alibaba) | December | 35B, 3B active | Image and video | Apache-2.0 | Hugging Face model card |

Hy4's first release shows how the feature set is defined now. The Decoder's report of 5 November says the model "can understand images for the first time" and "can also operate a computer for the first time." Vision and computer use arrived together, which fits Appendix A.2's point that multimodal models are being built for agents.

**What this changes for you.** The advice in Appendix A.1, to start from an already-multimodal open base, now has an Apache-2.0 option with image and video input and a 1M-token context (Qwen4-35B-A3B) and several custom-licensed ones. Read each license before building on it (cross-cutting Appendix C).

## B.2 "Natively multimodal" still often means encoder plus projector

Appendix A.1 said native multimodality became the default for frontier open models. The model cards opened for this appendix refine that statement. The marketing word is "native", and the documented architecture is frequently Chapter 2's:

- **Hy4-flash.** The card says the model "natively accepts text and image inputs", and then describes the mechanism: "A vision encoder (adapted from SigLIP2-So400m-Patch16-Res512) is connected to the backbone through an MLP projector." The encoder has 27 layers and 0.43B parameters, with 2×2 feature merging and interleaved MRoPE position encoding. Of the roughly 12B parameters active per token, 0.43B are vision.
- **Qwen4-35B-A3B.** The card's type line is "Causal Language Model with Vision Encoder." It gives no further detail on the vision side.
- **LFM3-VL-2B.** Liquid AI describes an in-house vision encoder of 164M parameters on the shared LFM3-1.7B base.
- **Muse Spark Open.** Meta's post says "natively multimodal" and gives no architecture. Whether it uses a separate perception encoder, as Muse Glimmer did (Appendix A.1), is not stated there.

**The practical reading.** "Native" in a 2026 release note usually means *the released checkpoint was trained with vision from the start of its main training*, not *early fusion over a unified token space* as Chapter 5 defines it. The two meanings lead to different work for you:

1. If the base has a SigLIP-class encoder and an MLP projector, everything in Chapters 2–4 applies to adapting it: you can swap resolution strategies, tune or freeze the encoder, and budget visual tokens as before.
2. The replay warning in Appendix A.1 holds either way. Text-only fine-tuning of these bases can erode vision whether the fusion is early or late.
3. Check the card for the encoder before assuming a capability. Hy4-flash takes images but not video or audio. Qwen4-35B-A3B's card shows image and video and no audio.

## B.3 Small and omni models (Chapters 7, 12)

- **LFM3 (Liquid AI, 27 October)** is six 2B-class models branched from one base, LFM3-1.7B-Base: a text model, LFM3-VL-2B, LFM3-Audio-2B, LFM3-Omni-2B, and two decision models. The base is a hybrid of short convolutions, sliding-window attention and global attention, pre-trained on 22T tokens. This is Chapter 12's small playbook as a product line: one base, one branch per modality.
  - **Streaming speech.** LFM3-Audio-2B takes text or audio and returns "text, speech, or both." Its audio encoder is "fully causal," which is what Chapter 7.4 requires for streaming. Liquid AI claims "time to the first token as low as 50 ms" (vendor figure).
  - **Speech tokens.** The codec "compresses each 80 ms of speech into 12 discrete tokens," and the model predicts those tokens "iteratively in parallel" rather than one after another. Compare this with the Thinker–Talker split in Chapter 7: the same goal, low-latency speech out, reached with parallel codec-token prediction in one small model.
  - **Video.** Liquid AI says "for the first time, an LFM vision model takes video as input."
  - The post gives no training details for the VL, Audio and Omni variants beyond the shared base.
- **WeMM-Video (arXiv:2611.26409, 19 November)** is "a family of Chinese-English bilingual omni-modal foundation models spanning 2B, 4B, 9B, and 35B-A3B variants." The authors say they "publicly release the WeMM-Video family along with our evaluation and reproduction pipeline." The abstract gives no scores, architecture or license. A secondary report (Let's Data Science, 20 November) relays the paper's own claims that the 35B-A3B variant sets an open-source state of the art on omni-modal video evaluation while still trailing Gemini-3.0-Flash, with about 1.2T tokens of multimodal training data and more than 120 benchmarks. These claims are self-reported and unverified here.
- **Nemotron 3.5 Bolt (NVIDIA, 15 October)** adds a different small-model route: the Bolt 74B-A9B 24GB variant uses "a native 2-bit quantization to fit in 24GB of memory." NVIDIA announced a Bolt E4B 4GB variant for conversational and voice agents as "coming Oct. 23"; its release was not checked for this appendix.

## B.4 Multimodal retrieval: an open, on-device embedder

Appendix A.5 covered Gemini Embedding 2, a hosted model. **EmbeddingGemma 2** is the open counterpart (Apache 2.0, paper cited on the card as arXiv:2610.37364):

- **Size and structure.** "The model has 740M total parameters, combining a 270M parameter text model with modular vision (170M) and audio (300M) encoders." The encoders are modular, so a text-and-image deployment is 440M and text-and-audio is 570M.
- **Inputs.** Text, images, video and audio, interleaved in one call, in a shared 8,192-token window. An image costs 280 tokens, a video frame 140, and a second of audio 25. That is about 29 images, 58 frames or 327 seconds of audio per call.
- **Output.** 768 dimensions, with Matryoshka truncation to 512, 256 and 128. The card warns that "128 dimensions degrades multimodal quality substantially."
- **Reported quality (Google's own numbers).** MTEB multilingual v2 61.36, MTEB code 78.68, MMEB v2 image 57.28, MMEB v2 video 50.67.

**What this changes.** Appendix A's sixth decision, a unified multimodal embedder for multimodal RAG, no longer requires a hosted API. The token costs above are also a compact worked example of Chapter 2's token-budget problem: the modality you index decides how much fits in one embedding call.

## B.5 Evaluation: the open-closed gap on perception (Chapter 10)

Chapter 10 says image-QA benchmarks are saturated and the informative axes have moved. **Roboflow Vision Evals** (last updated 23 December 2026) is an independent data point on two of those axes, object detection and OCR, scored as the equal-weight mean of the two tasks:

| Rank | Model | Overall |
|---|---|---|
| 1 | Claude Opus 5.6 | 80.1% |
| 2 | GPT-6.3 Astra | 78.5% |
| 3 | GPT-6.2 Astra | 78.0% |
| 3 | Gemini 4 Carbon | 78.0% |
| 5 | Claude Sonnet 5.6 | 77.8% |
| — | Qwen4-35B-A3B (best open-weight) | 59.1% |

- **The gap is about 21 points**, and it is larger on detection than on OCR: Qwen4-35B-A3B scores 50.9 on detection and 67.3 on OCR. The per-task leaders are GPT-6.3 Astra on detection (72.1%) and Claude Opus 5.6 on OCR (89.5%).
- **Caveats.** The comparison is a 35B open model against closed frontier models, the closed models were run at low reasoning effort, and larger open models such as Hy4 or Muse Spark Open do not appear in the result read here. Treat it as a floor for the open side, not a verdict.
- **Use for your own project.** Grounding and detection (Chapter 6's grounding data, Chapter 9's post-training) remain the place where a fine-tune on your own domain data has the most room to improve an open base. Put a detection or grounding task in your evaluation set even if your product is document QA.

Google's launch post for Gemini 4 Carbon (10 November) also cites a "Multimodal Knowledge Agent (MKA) benchmark", on which it says Carbon "ranks #2." That is a vendor claim, and the benchmark itself was not opened for this appendix. It is one more sign that frontier labs now report multimodal ability through agent benchmarks rather than image-QA scores.

## B.6 Serving notes for multimodal models

Appendix A.4 covered encoder/prefill/decode disaggregation. The engine releases since then (inference series [Appendix B](../inference-and-serving/appendix-b-december-2026-update.md)) added multimodal items worth knowing before you ship a model you trained:

- **Encoders get the same optimisations as the LLM.** vLLM added encoder CUDA graphs for Pixtral and Mistral3 (v0.34) and for the Qwen3-Omni and Qwen3-ASR audio tower (v0.35), and moved input normalisation onto the device for Qwen3-VL-family models (v0.32).
- **Preprocessing parameters are a trust boundary.** From vLLM v0.31, per-request multimodal kwargs are gated behind `--trust-request-mm-kwargs`. If your model depends on callers setting resolution or frame-rate options per request, plan for this flag.
- **Video sampling details matter at serving time too.** vLLM v0.31 fixed Qwen2.5-VL so that the video fps is "honored for temporal M-RoPE." A mismatch between the frame rate assumed in training (Chapter 8) and the one the server applies is a silent quality bug.
- **Speculative decoding reaches VLMs.** SGLang v0.5.21 reports DSpark on LFM2-VL at "1.66x to 2.56x speedup at batch 1" (project benchmark).
- **Omni embedders and small omni models are servable in the main engines.** vLLM v0.32 added EmbeddingGemma 2, and v0.34 and v0.35 added LFM3-VL, LFM3-Audio and LFM3-Omni.

## B.7 Decisions

1. **Shortlist the new open bases by license and inputs first**: Qwen4-35B-A3B for Apache-2.0 with image and video, the LFM3 branches for 2B-class audio or omni work, and the custom-licensed large models only after reading their terms.
2. **Read the model card for the actual vision architecture.** If it is an encoder and a projector, use Chapters 2–4 to adapt it.
3. **Keep multimodal replay and multimodal evals** in any fine-tune of these bases, as in Appendix A.
4. **For on-device speech, evaluate parallel codec-token prediction** (LFM3-Audio-class) alongside Thinker–Talker designs, and require a causal audio encoder for streaming.
5. **Use an open multimodal embedder** such as EmbeddingGemma 2 where a hosted embedding API is not acceptable, and budget tokens per modality.
6. **Add a detection or grounding task to your evaluation set.** It is where open models trail most and where domain fine-tuning has the most room.

## B.8 Sources

All opened on 25 December 2026.

- Meta, Muse Spark Open weights post, 15 October 2026 — https://research.meta.ai/blog/muse-spark-open-weights
- NVIDIA, *Open From Data Center to Desktop: NVIDIA Expands Nemotron Family With Highest Efficiency Super VL and Bolt Models*, 15 October 2026 — https://blogs.nvidia.com/blog/nemotron
- Liquid AI, *Introducing LFM3: Every Modality for Specialized Intelligence*, 27 October 2026 — https://www.liquid.ai/blog/lfm3
- Tencent Hy4-flash model card — https://huggingface.co/tencent/Hy4-flash
- The Decoder, Tencent Hy4 release report, 5 November 2026 — https://the-decoder.com/tencent-releases-hy4-with-vision-and-computer-use-claims-second-place-among-chinese-ai-models/
- Neurohive, *Hy4: Tencent Releases Open Weights of Its 770B-Parameter Flagship Model*, updated 4 December 2026 — https://neurohive.io/en/news/hy4-tencent-open-weights-770b/
- *WeMM-Video: Pushing the Frontiers of Open-Source Omni-Modal Video Understanding*, 19 November 2026 — https://arxiv.org/abs/2611.26409; Let's Data Science report, 20 November 2026 — https://letsdatascience.com/news/wemm-video-releases-open-omni-modal-models-from-2b-to-35b-a3-b572e4c8
- Qwen4-35B-A3B model card — https://huggingface.co/Qwen/Qwen4-35B-A3B
- Google, EmbeddingGemma 2 model card — https://gemma.ai/models/embeddinggemma/model-card-v2/
- Roboflow Vision Evals, last updated 23 December 2026 — https://playground.roboflow.com/evals
- Google, *Gemini 4 Carbon is now available*, 10 November 2026 — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/
- vLLM releases v0.31.0–v0.35.0 — https://github.com/vllm-project/vllm/releases; SGLang release v0.5.21 — https://github.com/sgl-project/sglang/releases
