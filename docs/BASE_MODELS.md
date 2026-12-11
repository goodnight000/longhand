# Longhand — Base Model Evaluation (Cloud / GB300, 100% Open-Source Stack)

> **Context:** Longhand does **not** need to run on a 24GB home GPU, and we do **not** use closed fine-tuning SaaS (no Tinker). Training and batch eval run on a borrowed **NVIDIA GB300** via **100% open-source Axolotl + vLLM/SGLang**, acting as the **Craft Writer** downstream of a frontier researcher (`Research Dossier → Living Human Piece`).

---

## 1. Primary Candidate: `zai-org/GLM-5.3-Flash` (320B-A18B, MIT)

| Attribute | Verified Spec |
| :--- | :--- |
| **Hugging Face IDs** | `zai-org/GLM-5.3-Flash` / **`zai-org/GLM-5.3-Flash-BF16`** *(must load `-BF16` for Axolotl QLoRA/LoRA)* |
| **Architecture** | **320B total / 18B active** MoE (`model_type: glm5_next`), hybrid DeepSeek Sparse Attention (DSA) + Kimi Linear Attention (KDA) + vision tower |
| **Context Window** | **1M native** |
| **License** | **MIT** (fully permissive for open weights & commercial use) |
| **Open-Source Training** | **Official Axolotl support** (`src/axolotl/model_support/glm5_next`) with LoRA/QLoRA + FSDP2 + Cut Cross Entropy (CCE) |
| **Serving Reality Check** | Official **vLLM recipe** (`recipes.vllm.ai/zai-org/GLM-5.3-Flash`) includes a **4×GB300 fast path that disables runtime LoRA**—so Phase 3 **must** verify our exact **train → merge/export → reload → serve** path on the friend's actual GB300 tier before committing! |

### Axolotl `glm5_next` Guardrails & Open Tests
1. **Forced Thinking (`low` / `high` / `max`):** Z.ai's stock API rejects `thinking: disabled`. In Burst #1, explicitly A/B **(a) empty `<think></think>`** vs. **(b) terse 2–3 bullet craft check** vs. **(c) stock `reasoning_effort: "low"`** (Hypothesis H4).
2. **Explicit `lora_target_modules` Only:** Load `-BF16` (native FP8 cannot be quantized via `bitsandbytes`). **Never** set `lora_target_linear: true` or broad `gate_proj/up_proj/down_proj` wildcards (they catch and corrupt the vision tower and DSA indexer). Target DSA (`q_a_proj`, `q_b_proj`, `kv_a_proj_with_mqa`, `kv_b_proj`), KDA (`q_proj`, `k_proj`, `v_proj`), and `o_proj`, plus verified language-only MoE linear projections after a trainable-module audit.
3. **Attention & Memory:** Set `attn_implementation: sdpa`, install `flash-linear-attention` for sample packing, enable **Cut Cross Entropy (CCE)**, and smoke-test LR/grad-norm on a tiny slice before running Burst #1.

---

## 2. GB300 Hardware Fit Matrix

| GB300 Tier | Fast GPU HBM3e | Unified Memory | Practical Open-Source Axolotl & vLLM Reality |
| :--- | :--- | :--- | :--- |
| **DGX Station GB300** *(1× B300)* | **252 GB** | 748 GB (+496 GB LPDDR5X) | **`GLM-5.3-Flash` 4-bit QLoRA** sits tight inside HBM3e (~160–190 GB weights + quantization metadata + CCE activations); measure actual fit at 8K seq length before launching. **31B–36B dense** fits pure BF16 LoRA effortlessly (~62 GB weights). |
| **GB300 Superchip** *(2× B300)* | **576 GB** | ~1 TB | **`GLM-5.3-Flash` 4-bit QLoRA** fits with generous headroom; BF16 LoRA needs mild CPU offload. |
| **Multi-GPU GB300 Node** *(4×–8× B300)* | **1.15 – 2.3 TB** | 2–4+ TB | **`GLM-5.3-Flash` pure BF16 LoRA (FSDP2)** + official 4×GB300 vLLM merged-model serving path fly cleanly. |

---

## 3. Cloud / GB300 Contender Matrix

We crown the flagship **empirically in Phase 4** on identical fresh `Research Dossier` tests:

| Model (HF ID) | Params (Total / Active) | License | True Raw `-Base`? | Strengths for Dossier → Prose | Caveats / Role |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`zai-org/GLM-5.3-Flash`** | **320B / 18B** MoE | **MIT** | No (post-trained) | **Primary Favorite.** MIT license, 1M ctx, strong structure, official Axolotl `glm5_next` support. | Forced thinking in stock release; verify single-box fit & merged vLLM serve in Phase 3. |
| **`google/gemma-4-31B-it` & `google/gemma-4-31B`** | **30.7B Dense** | **Apache 2.0** | **YES** (`-pt` + `-it`) | **Best 31B Bake-Off Control.** `262K` English-friendly SentencePiece tokenizer; fits pure BF16 on 1× B300; tests both **Base vs. `-it`** (after verifying chat-token embeddings on Base) AND **matched-cost `31B + local selection` vs. `320B single-sample`**. | 50 of 60 layers use 1,024-tok sliding window (test multi-section dossier continuity explicitly). |
| **`allenai/Olmo-3.1-32B-Instruct-SFT`** | **32B Dense** | **Apache 2.0** | **Pre-DPO/RLVR SFT** *(disclosed pretrain!)* | **Best Scientific Control.** Published *after* instruction SFT and *before* DPO/RLVR—directly tests when assistant slop enters, and is the only contender with fully disclosed pretraining data. | Lower raw parameter ceiling than 320B MoE; include in Phase-4 bake-off. |
| **`deepseek-ai/DeepSeek-V4.1-Flash`** | **552B MoE + 196B Engram** (8B prefill / **16B decode**) | **MIT** | No (`V4-Flash-Base` exists) | Pure MIT, crisp constraint obedience, huge Engram factual memory (`report` & `essay`), fast fluid dialogue. | Heavy total footprint on 1× B300; custom Engram trainer verification needed; dry stock voice. |
| **`zai-org/GLM-5.3`** | **753B / ~40B** MoE | Free (<$10B MaaS) | No (`GLM-5` base exists) | Top open-weight prose/subtext ceiling (~40B active). | ~1.5 TB BF16 / ~420 GB 4-bit—only practical on 2×–8× B300 nodes. |
| **`ByteDance-Seed/Seed-OSS-36B-Base-woSyn`** | **36B Dense** | **Apache 2.0** | **YES** (zero synthetic instruct) | Purest dense base + true 512K full GQA attention. | Flatter starting English voice; fallback if long dossiers expose Gemma 4's SWA limit. |
| **`Qwen/Qwen3.8-27B`** | **27.8B Dense** (DeltaNet) | **Apache 2.0** | No (hybrid-think) | Toggleable thinking; proven tunable (`Hemmingway-1`). | Brittle DeltaNet LoRA/packing ergonomics; keep in cheap Phase-1 stock baseline only. |
| **`Inkling-2-Small` / `Mini`** | 594B-A17B / 26.4B-A3.4B | Apache 2.0 + AUP | No (RL/distilled) | 1M ctx, strong factual parsing. | Dry SWE prior; AUP restrictions; `Mini` can't fully disable reasoning; `Small` loses its edge without Tinker SaaS. |
| **`Kimi K2.6` / `K3`** | 1T–2.8T MoE | Mod-MIT / Custom | No | Flowing atmospheric stock prose. | Impractical to train/serve on a borrowed GB300 box. |
| **`Amazon-FMR/Ergo`** | **1.1T / 55B** MoE | **Custom + AUP** | No (SWE-only) | — | **Hard pass:** SWE-agent only, custom license + AUP, 626 GB MXFP4 / 2.22 TB BF16. |

---

## 4. Phase-4 Pilot Bake-Off Design

Run matched **Layer 1 LoRA SFT** on `dataset-v0.1` (~5M–10M tokens) during **GB300 Burst #1**—and evaluate both **stock** and **SFT** versions of every arm:
1. **`GLM-5.3-Flash`** (empty `<think>` vs. 2–3 bullet craft check vs. stock `low`)
2. **`Gemma 4 31B-it`** vs. **`Gemma 4 31B` (Base)** — *plus* a **matched-cost arm**: `Gemma 4 31B` with local selection vs. `GLM-5.3-Flash` single-sample
3. **`Olmo-3.1-32B-Instruct-SFT`**
4. *(If 4×–8× B300 available):* **`DeepSeek-V4.1-Flash`** or **`GLM-5.3`**

**Decision rule:** Whichever checkpoint wins on **cold held-out readers** (*publish / record / finish reading*) across all 4 modes **while meeting our per-mode Faithfulness bar at verified serving precision** locks in as **Longhand v1.0 Flagship**.
