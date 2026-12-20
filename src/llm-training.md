# Survey LLM training and pretraining

Start with [nanochat](https://github.com/karpathy/nanochat) if you want to trace a complete training run. Read [pretrain-index](https://github.com/Sudhendra/pretrain-index) if you want to look up one technique and its sources. For a task-specific change to an existing model, start with [Unsloth](https://github.com/unslothai/unsloth) or [TRL](https://github.com/huggingface/trl) instead of training a base model from scratch.

This is a catalogue of public references selected from GitHub stars and nearby primary sources, not a benchmark or an adopted stack. The repositories below were reviewed as references; no training runs or hardware claims were reproduced for this page.

## The post that started this survey

[Sudhendra (@wthagi), December 19, 2026](https://x.com/wthagi/status/2134453677985280379) announced a Markdown-first index of foundation-model pretraining methods, including working assumptions and failure modes. In [the author’s repository reply](https://x.com/wthagi/status/2134454069771309514), they linked [pretrain-index](https://github.com/Sudhendra/pretrain-index). Browse the [hosted index](https://pretrain-index.pages.dev/) to find a technique, then follow its citations back to the paper, code or run logs. An index entry is not evidence that two techniques work together on your hardware.

Two related projects surfaced in the same thread:

- **Experiment harness:** [Byron Miller’s reply](https://x.com/byron_miller/status/2134515131761725812) links [Kybern Model Lab](https://github.com/supernovae/model-lab). Its YAML specs describe the model, data, training and evaluation, and its run records give a starting point for comparing a change against a baseline. It is independent of pretrain-index; the reply describes plans to try the techniques, not an integration or a reproduced result.
- **Inspiration, not a training engine:** [Sudhendra’s follow-up](https://x.com/wthagi/status/2134454758928732671) credits [Aleksey Smolenchuk’s inference notes](https://x.com/lxe/status/2130737266335351089). [The inference-optimization repository](https://github.com/lxe/inference-optimization) is the companion reference for serving-time kernels, caching and measurement. Put inference findings alongside [GPU-enabled inference](gpu-inference.md), not in the pretraining leaderboard.

## Which kind of training do you need?

| Goal | What changes | What to compare |
| --- | --- | --- |
| Pretrain from scratch | Initialize new weights and learn from a corpus, usually by predicting the next token for these text models. | Held-out loss, training throughput, token budget, checkpoint recovery and compute cost. |
| Continue pretraining | Start from an existing checkpoint and keep the language-model objective, usually on a different corpus. | In-domain improvement **and** regressions on general tasks; compare against the untouched checkpoint. |
| Post-train for a task | Teach specific behavior using examples (SFT), preferences (DPO), or rewards (for example GRPO with verifiable answers). Use adapters or update all weights as needed. | The same held-out tasks and prompt format for base vs. tuned, including failure cases and regressions. |
| Serve or retrieve | Keep the model fixed and change the runtime, prompt or retrieved context. | Latency, memory and answer quality with the same workload. See [local text generation](local-text-generation.md) and [native multimodal embeddings](native-multimodal-embeddings.md). |

LoRA is a way to choose **which parameters** to update, not a training objective. SFT is an objective that can use LoRA or full fine-tuning. QLoRA backpropagates through a frozen quantized base into adapters; it is not a claim that the full training state fits at the base model’s stored bit width.

## Learn or benchmark pretraining

| Reference | Read it for | Status and caveat |
| --- | --- | --- |
| [minGPT](https://github.com/karpathy/minGPT) and [nanoGPT](https://github.com/karpathy/nanoGPT) | An inspectable PyTorch GPT and the earlier compact training stack. | Historical teaching references; use nanochat to see the broader lifecycle. |
| [nanochat](https://github.com/karpathy/nanochat) and [its original walkthrough](https://github.com/karpathy/nanochat/discussions/1) | Follow tokenization, base training, evaluation, fine-tuning and serving in one repository. | End-to-end reference. The published time-to-GPT-2 numbers use the stated multi-GPU setup and a CORE-score target, not a single desktop GPU or all GPT-2 behaviors. |
| [llm.c](https://github.com/karpathy/llm.c) and [Modded-NanoGPT](https://github.com/KellerJordan/modded-nanogpt) | Read a small CPU C trainer against its CUDA counterpart, then see what changes when optimizing time to a fixed FineWeb validation loss. | Implementation and speedrun references. The FineWeb loss target is not nanochat’s CORE score. |
| [Parameter Golf](https://github.com/openai/parameter-golf) | See what wins when the submitted artifact has a 16 MB budget and the contest limits training time and hardware. | Benchmark reference. Its bits-per-byte score and artifact budget answer a different question than time to a fixed loss. |
| [autoresearch](https://github.com/karpathy/autoresearch) | Study the bounded experiment pattern: a fixed time budget, a small editable surface and a score used to keep or discard a change. | Experimental reference. Compare against a frozen baseline and untouched holdout; improving one repeatedly queried score is not proof of broad improvement. |
| [DUST](https://github.com/qlabs-eng/dust) and [research write-up](https://qlabs.sh/research/dust) | Read a research implementation of training using forward evaluations rather than conventional backpropagation. | Experimental; the small repository omits some optimizations from the full experiments. Not a drop-in replacement for standard training. |

## Read a production recipe without rerunning it

- **Ai2 OLMo:** [Original OLMo repository](https://github.com/allenai/OLMo), [Olmo-core](https://github.com/allenai/Olmo-core), and [OLMo 2 report](https://arxiv.org/abs/2501.00656). Follow the relationships among data mixtures, staged training code, checkpoints and evaluations. **Released reference.** Check that the recipe, data and weights all refer to the same release.
- **Hugging Face compact models:** [SmolLM pretraining configurations](https://github.com/huggingface/smollm/tree/main/text/pretraining), [SmolLM3 release write-up](https://huggingface.co/blog/smollm3), and [Nanotron](https://github.com/huggingface/nanotron). Use the configs to understand what a compact model actually took to train; use Nanotron to study distributed execution. **Released reference.** A model small enough to serve locally may still have a training run far outside desktop scale.
- **Pints:** [1.5-Pints scripts](https://github.com/Pints-AI/1.5-Pints) and [technical report](https://arxiv.org/abs/2408.03506). Compare a compact-model recipe that puts data selection at the center. **Author-reported case study.** Do not infer results for another corpus from parameter count alone.

## Data, tokenizers and evaluation

| Need | Sources | What to retain |
| --- | --- | --- |
| A tiny learning corpus | [TinyStories paper](https://arxiv.org/abs/2305.07759) and [dataset card](https://huggingface.co/datasets/roneneldan/TinyStories) | A tractable synthetic story task for testing the pipeline, not a proxy for broad chat capability. |
| Compare data preparation choices | [FineWeb paper](https://arxiv.org/abs/2406.17557), [DataComp-LM paper](https://arxiv.org/abs/2406.11794), [DCLM code](https://github.com/mlfoundations/dclm) | Data snapshot, license and provenance, filtering and dedup policy, and exactly how the evaluation split was kept out of training. |
| Tokenize the same corpus in Rust | [Hugging Face Tokenizers](https://github.com/huggingface/tokenizers) and [WordChipper](https://github.com/zspacelabs/wordchipper) | Pin the vocabulary, merges, normalization, special-token policy and fixtures. Check parity before comparing speed. |
| Compare compute budgets | [Chinchilla](https://arxiv.org/abs/2203.15556) | A starting point for thinking about model size versus tokens at a fixed training budget. Not a universal token ratio or a rule for what is cheapest to serve. |

Loss per token is sensitive to tokenization and evaluation setup. Bits per byte can help compare tokenizers when text, byte accounting and evaluation protocol match. Neither necessarily predicts instruction-following or tool-call quality.

## Adapt an existing model

| Reference | Best reason to read it | Status |
| --- | --- | --- |
| [Unsloth](https://github.com/unslothai/unsloth) and [notebooks](https://unsloth.ai/docs/get-started/unsloth-notebooks) | Find a practical baseline for adapter tuning with a specific model and hardware budget. Follow the model-specific docs; the project covers more than adapters. | Trial candidate; do not reuse vendor speed or memory numbers as local estimates. |
| [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) and [LLaMA-Factory](https://github.com/hiyouga/LlamaFactory) | Compare configurable training recipes across models rather than rebuilding your runner around one notebook. | Surveyed alternatives. Confirm architecture, data formatter, backend, adapter merge and export support for the exact configuration. |
| [TRL](https://github.com/huggingface/trl), [LoRA](https://arxiv.org/abs/2106.09685), [QLoRA](https://arxiv.org/abs/2305.14314), and [DPO](https://arxiv.org/abs/2305.18290) | Separate adapter structure and precision from preference-training objectives, then find implementations of post-training loops. | Papers and library reference. [Open-R1](https://github.com/huggingface/open-r1) is a historical recipe and artifact collection; its README directs new training work to TRL. |
| [Gorilla/Berkeley Function Calling Leaderboard](https://github.com/ShishirPatil/gorilla) | Find ideas for evaluating the **shape and selection** of tool calls if adapting a model for a typed shell. | Evaluation reference only. A valid tool-call shape is not permission to execute it; see [delegated authority](delegated-authority.md). |

## Rust references and a first experiment

[makemore-rs](https://github.com/shoestringinc/makemore-rs) and [nanoGPT.rs](https://github.com/unrenormalizable/nanoGPT.rs) are learning references for the Rust side; the latter advertises a noncommercial share-alike license, so inspect terms before reusing code. [Burn ONNX](https://github.com/tracel-ai/burn-onnx) is relevant when importing a supported model for Rust inference or further adaptation, not a substitute for a complete data and pretraining pipeline. See [Port Python ML to Rust](python-ml-to-rust.md) for how to establish parity before moving code.

For a first **pretraining** experiment, pick a tiny fixed corpus and one inspectable trainer. Prove it can resume from a checkpoint that preserves the training step, optimizer and data position. Freeze the evaluation input before trying one change. Record the source commit, data and tokenizer revisions, objective, precision, token count, global batch and sequence length, GPU model/count, wall time, peak VRAM, held-out score and seed. Keep the baseline logs and note what a resumed run does differently. If the actual goal is better behavior on an existing task, make a held-out fixture and compare a base model against one small adapter instead.
