# Longhand — Base Model Evaluation (Cloud / GB300, 100% Open-Source Stack)

> **Context:** Longhand is **not** constrained to running on a 24GB consumer GPU, and we do **not** use closed fine-tuning SaaS (no Tinker). Our flagship trains on a borrowed **NVIDIA GB300** via **100% open-source Axolotl + vLLM/SGLang**, acting as the **Craft Writer** downstream of a frontier researcher (`Research Dossier → Pleasant Human Prose`).

---

## 1. Primary Candidate: `zai-org/GLM-5.3-Flash` (320B-A18B, MIT)

| Attribute | Verified Spec |
| :--- | :--- |
| **Hugging Face ID** | `zai-org/GLM-5.3-Flash` *(load the `-BF16` checkpoint for Axolotl QLoRA/LoRA)* |
| **Architecture** | **320B total / 18B active** MoE (`model_type: glm5_next`), hybrid DeepSeek Sparse Attention (DSA) + Kimi Linear Attention (KDA) + vision tower |
| **Context Window** | **1M native** |
| **License** | **MIT** (fully open for commercial and community weights) |
| **Open-Source Training Support** | **Official Axolotl support** (`glm5_next`) with LoRA/QLoRA + FSDP2 + Cut Cross Entropy (CCE) |
| **Serving** | Open-source **vLLM / SGLang** |

### Why It Fits Our 4-Mode Dossier → Prose Role
1. **Frontier capacity without cluster-crushing active cost:** 320B total parameters gives deep stylistic nuance and reliable synthesis-to-prose fidelity across `script`, `essay`, `report`, and `fiction`, while 18B active params keeps training and inference fast on Blackwell Ultra.
2. **Clean MIT license:** Zero MaaS caps, zero AUP clauses—100% clean for a 200-person open-source release.
3. **Strong structural & length adherence:** Handles dense multi-part Research Dossiers cleanly without dropping caveats or losing pacing.

### Key Architectural Quirk & Exact Axolotl Guardrails
1. **Forced Thinking (`low` / `high` / `max`):** Z.ai's stock API rejects `thinking: disabled`, and stock tone can lean structured/academic. During Burst #1 on GB300, **explicitly A/B test (a) tiny 2–3 bullet craft `<think>` vs. (b) empty `<think></think>`** during LoRA SFT (Hypothesis H4) and let held-out readers judge both pleasantness and dossier faithfulness.
2. **Exact Axolotl `glm5_next` Configuration Rules:**
   - **Load from `-BF16`** (native FP8 cannot be quantized directly with `bitsandbytes`).
   - **Never set `lora_target_linear: true` or broad `gate_proj/up_proj/down_proj` wildcards**—they accidentally catch and corrupt the vision tower and DSA indexer. Explicitly target DSA (`q_a_proj`, `q_b_proj`, `kv_a_proj_with_mqa`, `kv_b_proj`), KDA (`q_proj`, `k_proj`, `v_proj`), and `o_proj` (plus language-only MoE projections after a trainable-module audit).
   - Set `attn_implementation: sdpa`, install `flash-linear-attention` for sample packing, and enable **Cut Cross Entropy (CCE)** to slash activation VRAM.
   - Smoke-test learning rate and gradient norms on a small subset before launching the full run.

---

## 2. GB300 Hardware Fit Matrix

| GB300 Configuration | Fast GPU HBM3e | Unified Memory | What Fits Cleanly in Open-Source Axolotl |
| :--- | :--- | :--- | :--- |
| **DGX Station GB300** *(1× B300)* | **252 GB** | 748 GB (+496 GB LPDDR5X) | **`GLM-5.3-Flash` 4-bit QLoRA** (~185 GB weights + ~40 GB activations w/ CCE) fits inside HBM3e; pure BF16 (~640 GB) spills to CPU RAM. **31B–36B dense** fits pure BF16 LoRA effortlessly. |
| **GB300 Superchip** *(2× B300)* | **576 GB** | ~1 TB | **`GLM-5.3-Flash` 4-bit QLoRA** flies with massive headroom; BF16 LoRA fits with mild CPU offload. |
| **Multi-GPU GB300 Node** *(4×–8× B300)* | **1.15 – 2.3 TB** | 2–4+ TB | **`GLM-5.3-Flash` pure BF16 LoRA (FSDP2)** flies with zero quantization compromise; also unlocks `DeepSeek-V4.1-Flash` / `GLM-5.3` full experiments. |

---

## 3. Complete Cloud / GB300 Contender Evaluation

We settle the final base model **empirically via our Phase-4 Matched Pilot Bake-Off** rather than on paper. Here is how every serious late-2026 open-weights candidate stacks up when local 24GB VRAM is off the table:

| Model (HF ID) | Params (Total / Active) | License | True Raw `-Base`? | Strengths for Dossier → Pleasant Prose | Caveats / Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`zai-org/GLM-5.3-Flash`** | **320B / 18B** MoE | **MIT** | No (post-trained) | **Primary Favorite.** Best balance of smarts, MIT license, 1M ctx, and Axolotl support on GB300. | Forced thinking in stock release; verify `<think>` suppression in Burst #1. |
| **`zai-org/GLM-5.3`** | **753B / ~40B** MoE | Free (<$10B MaaS) | No (`GLM-5` has base) | Top open-weight EQ-Bench CW v3 voice/subtext ceiling (~40B active). | ~1.5 TB BF16 / ~420 GB 4-bit—only practical on 2×–8× B300 nodes. |
| **`deepseek-ai/DeepSeek-V4.1-Flash`** | **552B MoE + 196B Engram** (8B prefill / **16B decode**) | **MIT** | No (`V4-Flash-Base` exists) | Pure MIT, crisp constraint obedience, huge Engram factual memory (great for `report` & `essay`), fast fluid dialogue. | Stock voice leans slightly utilitarian/dry; Engram architecture requires custom Axolotl/Megatron verification; heavy total footprint on 1× B300. |
| **`google/gemma-4-31B-it` & `google/gemma-4-31B`** | **30.7B Dense** | **Apache 2.0** | **YES** (`-pt` base + `-it`) | **Best 31B Bake-Off Control.** Best English literary tokenizer (`262K`), fits pure BF16 on 1× B300, lets us test both `Base` vs. `-it` AND H2 (31B vs. 320B). | 50 of 60 layers use a 1,024-token sliding window (verify multi-section dossier continuity empirically); base checkpoint requires verifying chat-token embeddings before LoRA. |
| **`allenai/Olmo-3.1-32B-Instruct-SFT`** | **32B Dense** | **Apache 2.0** | **Pre-DPO/RLVR SFT** *(+ disclosed pretrain!)* | **Unique Scientific Control.** Published *after* instruction SFT and *before* DPO/RLVR—tests our thesis on when assistant slop enters, and is the only contender with fully disclosed pretraining data. | Lower raw baseline capacity than 320B MoEs; test in Phase-4 bake-off. |
| **`ByteDance-Seed/Seed-OSS-36B-Base-woSyn`** | **36B Dense** | **Apache 2.0** | **YES** (zero synthetic instruct data) | Purest dense base + true 512K full GQA attention (no sliding-window blinders). | Flatter starting English prose; keep as optional dense fallback if long dossiers choke Gemma 4. |
| **`Qwen/Qwen3.8-27B`** | **27.8B Dense** (3:1 Gated DeltaNet) | **Apache 2.0** | No (hybrid-think) | Toggleable thinking; proven tunable (`Hemmingway-1`). | Brittle DeltaNet LoRA/packing ergonomics; keep in cheap Phase-1 baseline only unless it surprises readers. |
| **`thinkingmachines/Inkling-2-Small`** / **`Mini`** | **594B-A17B** / **26.4B-A3.4B** | **Apache 2.0 + AUP** | No (RL/distilled) | 1M context, strong factual parsing. | Dry/verbose SWE prior; Apache + AUP isn't plain Apache; `Mini` can't fully disable reasoning; `Small` loses its main edge once Tinker SaaS is ruled out. |
| **`Kimi K2.6` / `K3`** | **1T–2.8T MoE** | Mod-MIT / Custom | No | Naturally flowing atmospheric stock prose. | Impractical to fine-tune/host on a single borrowed GB300 box. |
| **`Amazon-FMR/Ergo`** | **1.1T / 55B** MoE | **Custom + AUP** | No (always-on SWE) | — | **Hard pass:** SWE-agent only, custom license + AUP, 626 GB MXFP4 / 2.22 TB BF16. |

---

## 4. Phase-4 Pilot Bake-Off Design (Empirical Decision Rule)

Before committing 200 contributors to `v1.0`, run a matched **LoRA SFT bake-off** on `dataset-v0.1` (~3M–5M tokens) during **GB300 Burst #1**:

1. **`GLM-5.3-Flash`** (empty `<think></think>` vs. 2–3 bullet craft `<think>`) — tests H4 & primary flagship viability.
2. **`Gemma 4 31B-it`** vs. **`Gemma 4 31B` (Base)** — resolves Base vs. Instruct empirically (verifying chat-token embedding behavior on Base) and tests H2 (31B vs. 320B on Dossier → Prose).
3. **`Olmo-3.1-32B-Instruct-SFT`** — tests pre-RLHF instruction SFT cleanly.
4. *(If 4×–8× B300 available):* **`DeepSeek-V4.1-Flash`** or **`GLM-5.3`**.

**Winner rule:** Whichever checkpoint wins decisively with **held-out blind readers** on *"Which draft would you keep working on?"* across `script`, `essay`, `report`, and `fiction` **while passing the Dossier Faithfulness audit** becomes the locked **Longhand v1.0 Flagship**.
