# Longhand — Deep Base Model Evaluation (Late 2026)

> **Purpose:** Rigorous engineering comparison of late-2026 open-weights base models—including **Qwen 3.8**, **Inkling / Inkling 2** (Thinking Machines Lab), **Amazon Ergo** (AWS re:Invent, Dec 1, 2026), **Gemma 4**, **Mistral Small 3.1/3.2/4**, **Seed-OSS-36B-Base-woSyn**, **GLM-5.x**, and **DeepSeek-V4**—evaluated specifically for fine-tuning a soulful, non-slop creative writing LLM by an open-source collective.

---

## 1. Deep Dive on the Three New Late-2026 Releases

### A. Qwen 3.8 (Alibaba — Aug 2026)
Alibaba released three checkpoints (`Qwen/Qwen3.8-27B`, `Qwen/Qwen3.8-Flash-Next`, `Qwen/Qwen3.8-2.4T-A95B`)—**none of them are raw pretrained `-Base` checkpoints** (all ship post-trained with hybrid/forced reasoning):

- **`Qwen/Qwen3.8-27B` (27.78B Dense, Apache 2.0, 262K native / 1M YaRN):**
  - *Pros:* Proven fine-tuneable for crisp human communication (e.g., `Hemmingway-1` is built on `Qwen3.8-27B`, though its creators kept the dataset closed, noted weaker long-form fiction, and later restricted weights to `CC BY-NC 4.0`). Strong instruction/lore tracking and mild refusals.
  - *Hidden Traps:*
    1. **No pure `-Base` checkpoint:** You start by fighting a coding/STEM hybrid-thinking prior and overactive `<think>` tokens.
    2. **Brittle 3:1 Gated DeltaNet fine-tuning:** 48 of 64 layers are linear-attention Gated DeltaNet blocks, only 16 are full attention. Unsloth warns against 4-bit QLoRA on DeltaNet (forcing BF16 LoRA on 80GB GPUs), legacy LoRA `target_modules` **silently skip 75% of the model** (the DeltaNet layers), and `sample_packing` in Axolotl requires brittle `flash-linear-attention` pins.
    3. **Tokenizer allocation:** Upgraded to `248,320` BPE (up from 152K), but a large share goes to CJK multilingual tokens and code indentation rather than English literary fertility.
- **`Qwen/Qwen3.8-Flash-Next` (~176–180B total / ~6B active, Qwen Community License 1.0):** Exotic `qwen4_exp` preview with a 51B N-gram Engram table (`mmap` RAM overhead), custom non-Apache license, and a 6B active prose ceiling. **Skip.**
- **`Qwen/Qwen3.8-2.4T-A95B` (2.4T / 95B active, custom license, forced `<think>`):** ~1.2 TB VRAM at 4-bit; mandatory `<think>` destroys prose flow and inflates output cost. **Skip.**

### B. Inkling / Inkling 2 (Thinking Machines Lab — 2026)
All four releases (`Inkling` 975B-A41B, `Inkling-Small` 276B-A12B, `Inkling-2-Small` 594B-A17B, `Inkling-2-Mini` 26.4B-A3.4B) are **Apache 2.0 + Model AUP**, 1M native context, `201,024` vocab (`tml-renderers`). **None ship as raw pre-RLHF `-Base` checkpoints**—they are unified-RL / distilled customizable reasoning bases with a strong SWE/coding prior.

- **`thinkingmachines/Inkling-2-Small` (594B total / 17B active MoE, Nov 2026):**
  - *Pros:* **Remarkably cheap to train on Tinker** (~$1.50/M train tokens at 64K, $3.00 at 256K; $0.30/$1.00 inference with 80% cache discount), AND Tinker allows full open-weight export via `training_client.save_weights_external()` → standard HF PEFT LoRA.
  - *Dealbreaker for local open-weights:* **172 GB+ GGUF / ~600 GB MXFP8** makes community self-hosting unfeasible. Also requires heavy de-coding/anti-verbosity tuning. Viable *only* as a secondary hosted-API track.
- **`thinkingmachines/Inkling-2-Mini` (26.4B physical / 3.4B unique active Looped MoE, Nov 2026):**
  - *Pros:* Easy 22–24GB Unsloth QLoRA (~20GB native NVFP4/MXFP8); middle 12 layers loop 3× (~5.4B effective active).
  - *Dealbreaker for literary prose:* **3.4B unique active FFN parameters** hits a hard literal-mindedness ceiling. Weight-looping boosts algorithmic reasoning (math/code), *not* vocabulary richness, idiomatic voice, or subtle characterization.

### C. Amazon Ergo (`Amazon-FMR/Ergo` — AWS re:Invent, Dec 1, 2026)
- **Single size only:** **1.1T total / 55B active MoE** (64L: 1 dense + 63 MoE, 256 experts top-8 + 1 shared; GQA 48 local SWA + 16 global; 1M context, 128K output). No smaller sizes and **no raw `-Base` checkpoint**.
- **License:** Custom `Amazon Ergo Open-Weights License` (Amazon AUP + >$20M/yr MaaS agreement clause + no training-data reconstruction).
- **Hardware & Domain Mismatch:** **626 GB MXFP4 / 1.17 TB MXFP8 / 2.22 TB BF16**—requires 8×H200/B200 or AWS Trainium3 clusters. Purpose-built for autonomous SWE/coding agents with always-on reasoning effort. **Hard pass for creative writing.**

---

## 2. Master Engineering Comparison Matrix

| Contender | True Raw `-Base`? | Arch & Params | License | Vocab & Literary Fertility | Context (Advertised / Reality) | Local Consumer GPU Fit (Q4 / Q6) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`google/gemma-4-31B`** | **YES** (`-pt` base) | **30.7B Dense** (50 SWA + 10 Global, K=V, QK-Norm) | **Apache 2.0** | **262,144** SentencePiece (**best EN lit fertility ~1.2–1.3 tok/word**) | 256K / **50/60L have 1,024-tok SWA** (subtle continuity softens past ~32–64K) | **~18–20 GB (Q4 — fits 24GB!)** / **~24–27 GB (Q6 — fits 32GB!)** |
| **`google/gemma-4-12B`** | **YES** (`-pt` base) | **12B Dense** | **Apache 2.0** | **262,144** SentencePiece | 256K / 5:1 SWA | **~7.5 GB (Q4)** / **~10 GB (Q6 — fits 16GB!)** |
| **`Seed-OSS-36B-Base-woSyn`** | **YES — PUREST** (zero synthetic instruct data) | **36B Dense** Full GQA (64L) | **Apache 2.0** | 155,136 i18n BPE (higher EN splitting) | **512K true full attention** (no SWA / no linear compression) | **~21.5–23 GB (Q4 — overflows 24GB w/ KV!)** / ~29–31 GB (Q6) |
| **`Mistral-Small-3.1-24B-Base-2503`** | **YES** *(Small 3.2 & Small 4 are Instruct/MoE only)* | **24B Dense** Full GQA | **Apache 2.0** | 131,072 Tekken BPE | 128K full GQA *(Mar 2025 pretrain—older)* | **~14.5 GB (Q4)** / **~20 GB (Q6)** |
| **`Qwen/Qwen3.8-27B`** | **NO** (post-trained hybrid-think) | **27.8B Dense** (48 Gated DeltaNet + 16 Full) | **Apache 2.0** | 248,320 BPE (CJK/code-heavy) | 262K (1M YaRN) / recurrent compression | ~17–18 GB (Q4) / ~23–25 GB (Q6) *(BF16 LoRA required!)* |
| **`Gemma 4 26B-A4B`** | **YES** | 25.2B / **4B active MoE** | **Apache 2.0** | 262,144 SentencePiece | 256K / 5:1 SWA | ~15–16 GB (Q4) *(4-bit QLoRA breaks routing; 4B active caps prose)* |
| **`Inkling-2-Mini`** | **NO** (distilled RL) | 26.4B / **3.4B active Looped MoE** | **Apache 2.0** (+ AUP) | 201,024 (`tml-renderers`) | 1M native | ~20 GB native NVFP4/MXFP8 *(3.4B active caps subtext)* |
| **`Inkling-2-Small`** | **NO** (unified RL) | **594B / 17B active MoE** | **Apache 2.0** (+ AUP) | 201,024 (`tml-renderers`) | 1M native | Cloud only (~172–600 GB) *(cheap Tinker LoRA: $1.50/M)* |
| **`Mistral-Small-4-119B-2603`** | **NO** (unified MoE) | **119B / 6.5B active MoE** | **Apache 2.0** | 131,072 Tekken | 256K | ~65–75 GB (Q4 — won't fit 32GB!) |
| **`DeepSeek-V4-Flash-Base`** | **YES** | **284B / 13B active MoE** | **MIT** | 129,280 (custom encoder) | **1M CSA/HCA sparse attn** | Multi-GPU / Tinker (`V4.1-Flash` API $0.15/$0.60) |
| **`GLM-5` / `GLM-5.3`** | `GLM-5`: **YES**; `5.3`: Post-trained | **744B / 40B active MoE** | **MIT** | 154,880 | 200K–1M IndexShare | Cloud / Tinker (`5.3` leads open-weight EQ-Bench CW v3) |
| **`Amazon-FMR/Ergo`** | **NO** (always-on SWE) | **1.1T / 55B active MoE** | **Custom + AUP** | 262,144 | 1M / 128K out | Unrunnable locally (626 GB MXFP4 / 2.22 TB BF16) |

---

## 3. Final Recommendations & Engineering Traps

### Track A — Primary Local Open-Weights Flagship: **`google/gemma-4-31B` (Pure Base, Apache 2.0)** + **`google/gemma-4-12B` Companion**
- **Why it wins decisively for Longhand:**
  1. **True pre-RLHF Base (`-pt`)**: Zero baked-in assistant voice, moralizing wrap-ups, or `<|think|>` interference—critical when a 200-person collective can supply clean human prose + 15% de-slopped general replay.
  2. **Best English literary tokenizer (`262K` SentencePiece):** Preserves exact dialogue whitespace, em-dashes, and rare literary words without awkward subword fragmentation.
  3. **30.7B Dense capacity:** Clean 4-bit QLoRA (~20–25GB VRAM) & BF16 LoRA in Unsloth/Axolotl with zero MoE router collapse, and dramatically deeper voice/subtext than 3.4B–6.5B active MoEs.
  4. **Community hardware fit:** Q4_K_M fits a single **24GB RTX 3090/4090** (thanks to 5:1 SWA KV savings); Q6_K fits **32GB RTX 5090 / Apple Silicon**; companion `12B` fits **16GB laptops**.
- **Required Training Guardrails for Gemma 4 31B:**
  - Pin tight gradient clipping (`max_grad_norm: 0.1`) and conservative LR (`~5e-5` LoRA / `1e-5–2e-5` CPT) to prevent QK-RMSNorm spikes.
  - Enable `gemma4_hybrid_attn_impl: true` / `flex_attention` in Axolotl (standard FA2 chokes on global head dims).
  - For book-length continuity past ~32K–64K tokens, pair with a lightweight chapter-summary / lorebook harness (since 50/60 layers have a 1,024-token sliding window).

### Track B — Pure-Base Long-Context Alternative: **`ByteDance-Seed/Seed-OSS-36B-Base-woSyn` (Apache 2.0)**
Choose this over `Gemma 4 31B` *only* if true 64K–256K full-attention novel coherence is a hard requirement, you plan a large English literary CPT stage (to warm up its flatter ZH/STEM-tilted base), and you are comfortable setting **32GB+ VRAM** as the minimum local floor.

### Track C — Optional Cloud / Tinker Frontier Track
If the collective also wants a frontier-scale hosted model alongside the local 31B release:
- **Zero-Ops Managed LoRA (Tinker):** **`GLM-5.3`** (strongest native open-weight literary voice on EQ-Bench CW v3) or **`DeepSeek-V4.1-Flash` (284B-A13B)** (expressive, non-sanitized prior, 1M context, cheap inference). Keep `Inkling-2-Small` as a secondary experiment if Tinker training economics dominate, knowing you must strip its coding/reasoning tone.
- **Multi-GPU Frontier Pure Base:** **`DeepSeek-V4-Flash-Base`** (MIT, 284B-A13B, 1M CSA/HCA).

### Six Engineering Traps to Avoid
1. **Never choose a 3.4B–6.5B active MoE (`Inkling-2-Mini`, `Gemma 4 26B-A4B`, `Mistral Small 4`) as your flagship literary model**—small active FFN capacity starves subtext and idiom, and 4-bit QLoRA degrades fine-grained MoE routing.
2. **Never run legacy LoRA configs on `Qwen3.8-27B`**—standard attention target lists silently miss 75% of the network (the Gated DeltaNet layers), and 4-bit QLoRA breaks DeltaNet.
3. **Never touch `Amazon Ergo` for creative prose**—wrong domain prior (SWE agents), custom AUP license, no base checkpoint, 626GB–2.2TB footprint.
4. **Never train on `gemma-4-31B-it` when `google/gemma-4-31B` pure base exists**—fine-tuning `-it` leaves RLHF assistant cadence and `<|think|>` artifacts buried in the weights.
5. **Never confuse `Llama 3.3 70B` with a base model**—no 3.3 base exists (forces a July 2024 `Llama-3.1-70B` base under a non-Apache license that misses 16–32GB consumer GPUs).
6. **Never rely on unassisted 256K context in Gemma 4 for multi-chapter continuity** without testing past 32K or adding a chapter-summary/lorebook layer.
