# Achyuthan Sivasankar

M.S. Computer Science student at New York University, graduating in May 2027. I work on **machine learning systems** and **world models**.

[Website](https://achyuthan-s.github.io) · [Email](mailto:as21154@nyu.edu) · [LinkedIn](https://www.linkedin.com/in/achyuthan-sivasankar-b0814b221)

**Now:** faster weight updates in DeepSpeed, and LiDAR world models. **So far:** 43 merged pull requests, two sole-author preprints.

I wrote most of DeepSpeed's layout-map specification and am the listed maintenance contact for most weight-transfer features. From September to December 2026, I had its fourth-most merged commits (29).

<p align="center">
<a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3AAchyuthan-S+org%3Adeepspeedai+org%3ANVIDIA+org%3ANVIDIA-NeMo+org%3Avllm-project&type=pullrequests">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/projects-v3-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/projects-v3-light.svg">
  <img alt="My code is merged into NVIDIA Megatron-LM and NeMo (gradient exchange), DeepSpeed (weight transfer) and vLLM (cache bug fix). Opens the live list on GitHub." src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/projects-v3-light.svg" width="378">
</picture>
</a>
</p>

## The question I work on

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/question-v3-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/question-v3-light.svg">
  <img alt="When is a learned decision worth its cost? The question leads to two sides. Systems: which way of moving weights is fastest, with nothing corrupted? Within 1.4% of the fastest way, picked by my cost model in all ten tests. World models: what must a model remember, and when does more computation help? 10 to 37% less error was possible, but my three trained routers missed it." src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/question-v3-light.svg" width="560">
</picture>
</p>

## What I'm doing now

- **Faster weight updates for reinforcement learning in DeepSpeed,** a training library. I lead [RFC #9026](https://github.com/deepspeedai/DeepSpeed/issues/9026), the proposal for this. Next: a cost model choosing how to send weights ([#9469](https://github.com/deepspeedai/DeepSpeed/pull/9469), open).
- **World models from unlabeled LiDAR:** predicting a scene's future from laser scans, with Dr. Haoran Zhu in Prof. Anna Choromanska's lab.

## What I'm good at

### Finding bugs that give no error

- **A check for silent corruption** ([RFC #9430](https://github.com/deepspeedai/DeepSpeed/issues/9430), [#9475](https://github.com/deepspeedai/DeepSpeed/pull/9475), open). Weights can silently turn wrong during training. In CPU tests, my check caught all 3,033 injected faults, and DeepSpeed committer Guokai Ma supports the direction.
- **A model that trained wrongly** ([#8928](https://github.com/deepspeedai/DeepSpeed/pull/8928)). DeepSpeed never added up GPTBigCode's shared gradient across GPUs. I found, reported and fixed it.
- **A corrupted cache in vLLM** ([#49226](https://github.com/vllm-project/vllm/pull/49226)). Offloading silently overwrote a compressed KV cache (a model's working memory). I fixed it.

### Making training and weight transfer faster

- **A relay between machines** ([#9446](https://github.com/deepspeedai/DeepSpeed/pull/9446)). Weights could cross the network once per GPU; with this relay, once per machine. Built on Dezhen Lu's two-stage design, it is 1.3 to 3.4 times faster between two four-A100 machines.
- **A cost model for transfers** ([#9145](https://github.com/deepspeedai/DeepSpeed/pull/9145)). The default plan was up to 76% slower than the fastest; my model's choice was within 1.4% in all ten tests. Its first time estimates were up to 62% off; in the next version ([#9406](https://github.com/deepspeedai/DeepSpeed/pull/9406)), 44 of 50 estimates on moves it wasn't fitted to were within 20%.
- **One less copy in NVIDIA Megatron-LM** ([#10156](https://github.com/NVIDIA/Megatron-LM/pull/10156)). Gradients go straight into the send buffer. I designed and implemented it; the maintainer refactored parts and reworked the tests.

### Building things other people use

- **A map of how a model is split** ([#8385](https://github.com/deepspeedai/DeepSpeed/pull/8385)). Nothing recorded where each piece sat, so some models couldn't change GPU count. I built that format on Guokai Ma's proposal ([#8230](https://github.com/deepspeedai/DeepSpeed/issues/8230)); others have merged 26 pull requests on top.

## Preprints and current paper

- **Does Depth Survive Composition, and Can a Router Use It? Adaptive Compute in Latent World Models.** Sole author. [arXiv:2607.10203](https://arxiv.org/abs/2607.10203)<br>
  On 3 of 9 control tasks, stopping early beat full depth on every seed. Choosing depth with hindsight cut error by 10 to 37%; none of my three trained routers captured that.
- **Learned Structure Shows Up Earlier in the Task's Own Basis: A Controlled Look at a Synchronisation Precursor in Grokking.** Sole author. [arXiv:2606.12966](https://arxiv.org/abs/2606.12966)<br>
  In all 60 networks, structure crossed a fixed threshold first in the task's own basis. That timing is only weakly related to when a model suddenly generalizes (ρ = 0.18).
- **World models from unlabeled LiDAR.** Co-first author, in preparation.<br>
  I found the training target had switched off nearly all of its 256 channels. With the moving-average target Prof. Choromanska suggested, the latent objective alone beats Occupancy-MAE on binary occupancy (which space is filled).

## Also

- **Hackathon** (AWS Trainium, October 2026): an AI agent went from 0 of 15 to 16 of 17 solved runs on a single-tile task after I changed only the checker's feedback.
- **Internship** (IISc, summer 2024): graph neural network routing on mesh networks of over 1,000 nodes.
- **Teaching:** graduate Introduction to Java assistant, NYU.
- **Reviewing:** NeurIPS 2026 workshops NeurReps and World Models in Physical AI.

<details>
<summary><b>All 43 merged pull requests</b> (DeepSpeed 30, NVIDIA 10, vLLM 3)</summary>

Newest first within each project; all merged in 2026.

### DeepSpeed (30)

A *shard* is the part of a model that one GPU holds. A *layout map* records where each shard's pieces sit. *ZeRO* is DeepSpeed's way of splitting training state across GPUs; ZeRO-3 splits the weights too. *ZenFlow* is a DeepSpeed mode that updates selected weights first.

- [#9446](https://github.com/deepspeedai/DeepSpeed/pull/9446) (Dec 31). Sends shared weights to each machine once, then spreads them inside it; built on Dezhen Lu's two-stage design.
- [#9431](https://github.com/deepspeedai/DeepSpeed/pull/9431) (Dec 31). Adds settings for weight updates: a staging-memory cap, an optional corruption check, and measured link speeds.
- [#9458](https://github.com/deepspeedai/DeepSpeed/pull/9458) (Dec 30). Refuses ZenFlow's transposed weights in layout maps, which had described them in the wrong order without an error.
- [#9203](https://github.com/deepspeedai/DeepSpeed/pull/9203) (Dec 30). Adds a public way to restart ZeRO-3's record of when weights are fetched, replacing a private call.
- [#9407](https://github.com/deepspeedai/DeepSpeed/pull/9407) (Dec 29). Maps where ZeRO keeps the full-precision weights and optimizer states of mixture-of-experts layers.
- [#9406](https://github.com/deepspeedai/DeepSpeed/pull/9406) (Dec 28). Extends the cost model to price how a transfer runs, not only what it moves.
- [#9304](https://github.com/deepspeedai/DeepSpeed/pull/9304) (Dec 28). Updates an inference copy of a training model's weights in one call; built on Runguo Li's #9045.
- [#9395](https://github.com/deepspeedai/DeepSpeed/pull/9395) (Dec 27). Corrects three points in the layout-map specification, found by Robert Joseph, and checks two functions' inputs.
- [#9394](https://github.com/deepspeedai/DeepSpeed/pull/9394) (Dec 26). Fixes a ZenFlow crash when a new selection changes how many rows a GPU holds.
- [#9367](https://github.com/deepspeedai/DeepSpeed/pull/9367) (Dec 26). Makes a failed multi-process test report its failure instead of hanging forever.
- [#9393](https://github.com/deepspeedai/DeepSpeed/pull/9393) (Dec 26). Fixes ZenFlow writing updates to the wrong weights when some weights have no selected gradient.
- [#9176](https://github.com/deepspeedai/DeepSpeed/pull/9176) (Dec 24). Fixes ZeRO-3's agreement check between GPUs, which compared process-wide numbers that could differ for the same model.
- [#9365](https://github.com/deepspeedai/DeepSpeed/pull/9365) (Dec 23). Lets transfers read small weights from the copy each GPU already holds, as Youzhi Jin proposed.
- [#9326](https://github.com/deepspeedai/DeepSpeed/pull/9326) (Dec 22). Fixes a gradient norm that counted only the first GPU's share, 12% to 20% too small in a small test.
- [#9339](https://github.com/deepspeedai/DeepSpeed/pull/9339) (Dec 21). Builds ZeRO-3's weight buffer on the GPU; start-up for Qwen3-4B on four A100s fell from 6.0 to 4.6 seconds.
- [#9330](https://github.com/deepspeedai/DeepSpeed/pull/9330) (Dec 21). Chooses which GPU sends each block by estimated finishing time, then keeps the cheapest plan.
- [#9145](https://github.com/deepspeedai/DeepSpeed/pull/9145) (Nov 23). Adds the first cost model, which estimates transfer times to rank plans before running them.
- [#9052](https://github.com/deepspeedai/DeepSpeed/pull/9052) (Nov 23). Merges several layouts of one weight into a single map, so a transfer can read from any of them.
- [#9069](https://github.com/deepspeedai/DeepSpeed/pull/9069) (Nov 17). Fixes resuming a split model under ZeRO-3 from a checkpoint that was saved without splitting.
- [#8975](https://github.com/deepspeedai/DeepSpeed/pull/8975) (Nov 5). Checks every conversion, so none of 2,334 randomly damaged maps converts to a wrong tensor silently; before, 671 did.
- [#8928](https://github.com/deepspeedai/DeepSpeed/pull/8928) (Oct 30). Adds up GPTBigCode's shared gradient across GPUs; without this, the model trained wrongly with no error.
- [#8922](https://github.com/deepspeedai/DeepSpeed/pull/8922) (Oct 29). Catches two pieces writing to the same columns of a shard, which earlier checks missed.
- [#8857](https://github.com/deepspeedai/DeepSpeed/pull/8857) (Oct 21). Fixes a crash when splitting Yuan models with an output bias, and keeps that bias whole on every GPU.
- [#8706](https://github.com/deepspeedai/DeepSpeed/pull/8706) (Oct 16). Describes CodeGen's mixed attention layout, so its checkpoints can be converted instead of refused.
- [#8622](https://github.com/deepspeedai/DeepSpeed/pull/8622) (Sep 29). Restores each GPU's shard from the same map used for conversion, so the two can't disagree.
- [#8575](https://github.com/deepspeedai/DeepSpeed/pull/8575) (Sep 20). Describes the shared attention layouts of GPTBigCode and Yuan, so their checkpoints can be converted.
- [#8519](https://github.com/deepspeedai/DeepSpeed/pull/8519) (Sep 16). Makes DeepSpeed's automatically split layers publish their own layout maps, which the checkpoint converter reads.
- [#8477](https://github.com/deepspeedai/DeepSpeed/pull/8477) (Sep 11). Moves a scaling factor to the copied weights that need it, not the split ones; follows #8385.
- [#8385](https://github.com/deepspeedai/DeepSpeed/pull/8385) (Sep 10). Adds the layout-map format and teaches the checkpoint converter to read it; built on Guokai Ma's proposal.
- [#8078](https://github.com/deepspeedai/DeepSpeed/pull/8078) (Jun 29). Stops importing DeepSpeed from starting the GPU driver early, which broke programs that fork new processes.

### NVIDIA Megatron-LM (4)

- [#10156](https://github.com/NVIDIA/Megatron-LM/pull/10156) (Dec 7). Writes gradients straight into the send buffer, removing one copy per microbatch; the maintainer refactored parts and reworked tests.
- [#6973](https://github.com/NVIDIA/Megatron-LM/pull/6973) (Nov 1). Overlaps two gradient exchanges so that one need not wait for the other; most commits are Jingyue Wu's.
- [#5972](https://github.com/NVIDIA/Megatron-LM/pull/5972) (Aug 15). Extends #5743 by also splitting the optimizer across the outer groups of GPUs; co-authored with Jingyue Wu.
- [#5743](https://github.com/NVIDIA/Megatron-LM/pull/5743) (Jul 20). Delays the gradient exchange between outer groups of GPUs until a step's last microbatch.

### NVIDIA NeMo Automodel (5)

*Tied embeddings* means that a model uses one table for both its input and its output words.

- [#2998](https://github.com/NVIDIA-NeMo/Automodel/pull/2998) (Jul 16). Replaces two tied-embedding checks with one declaration per model class, following an agreed design.
- [#2896](https://github.com/NVIDIA-NeMo/Automodel/pull/2896) (Jul 8). Completes the tied-embedding checks for more model families, including Gemma 4 mixture-of-experts.
- [#2805](https://github.com/NVIDIA-NeMo/Automodel/pull/2805) (Jul 1). Raises a clear error when a model that needs separate embeddings is asked to tie them.
- [#2732](https://github.com/NVIDIA-NeMo/Automodel/pull/2732) (Jun 25). Reads the tied-embedding setting from the same place Hugging Face does, so the two agree.
- [#2601](https://github.com/NVIDIA-NeMo/Automodel/pull/2601) (Jun 22). Reconnects Gemma 4's output layer to the embedding table in use; it had pointed at an old one.

### NVIDIA Megatron-Bridge (1)

- [#4601](https://github.com/NVIDIA-NeMo/Megatron-Bridge/pull/4601) (Jul 6). Fixes resumed fine-tuning, which skipped the start of the dataset and replayed only its end every epoch.

### vLLM (3)

- [#49226](https://github.com/vllm-project/vllm/pull/49226) (Jul 26). Stops offloading from overwriting entries in a quantized KV cache, by storing each layer separately.
- [#47062](https://github.com/vllm-project/vllm/pull/47062) (Jul 1). Returns the model's raw output when its reply can't be parsed, instead of silently returning nothing.
- [#44795](https://github.com/vllm-project/vllm/pull/44795) (Jun 14). Fixes nightly Docker images that crashed at start-up because a stale build cache kept an old package.

</details>

<details>
<summary><b>4 co-authored pull requests</b>, opened by others</summary>

- [DeepSpeed #9120](https://github.com/deepspeedai/DeepSpeed/pull/9120) (Dec 25), opened by Youzhi Jin. Gives a training engine with a different model split its own communication groups.
- [DeepSpeed #9045](https://github.com/deepspeedai/DeepSpeed/pull/9045) (Dec 18), opened by Runguo Li. Copies weights from training storage straight into an inference copy that is split across GPUs.
- [DeepSpeed #8966](https://github.com/deepspeedai/DeepSpeed/pull/8966) (Nov 17), opened by Youzhi Jin. Measures link speeds between GPUs, as input for choosing a transfer plan.
- [vLLM #47379](https://github.com/vllm-project/vllm/pull/47379) (Jul 4), opened by Yifan Zong. Recovers the unparsed end of a reply in vLLM's Responses API.

</details>

<details>
<summary><b>Where the work sits in the LLM stack</b></summary>

This graphic counts 44: the 43 above plus the co-authored vLLM #47379.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/stack-v14-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/stack-v14-light.svg">
  <img alt="Merged pull requests by layer of the LLM stack: inference serving and KV cache 3, weight tying and model loading 5, checkpoint shard geometry 21, distributed training 11, data loading and resume 1, build and runtime 3." src="https://raw.githubusercontent.com/Achyuthan-S/Achyuthan-S/main/assets/stack-v14-light.svg" width="100%">
</picture>

</details>

<details>
<summary><b>Tools and languages</b></summary>

Python, PyTorch, C++, Go, Hugging Face, Docker, FastAPI, AWS.

</details>
