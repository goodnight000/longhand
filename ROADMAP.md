# Longhand — Project Roadmap, GB300 Plan & Research Hypotheses

> **Mission:** Train an open-weights, craft-focused LLM that turns structured, claim-addressable **Research Dossiers** from an upstream frontier model into alive, faithful, human-voiced writing across **`script`**, **`essay`**, **`report`**, and **`fiction`**—using a **100% open-source stack** on borrowed **NVIDIA GB300** hardware.

---

## 1. Architecture: Frontier Researcher → Longhand Craft Writer

Instead of asking one fine-tuned model to do web research, hold 40 raw documents, *and* write like a great human, we split the job cleanly:
1. **Upstream Researcher / Synthesizer:** Reads sources, verifies facts, finds the tension/thesis, and outputs a **claim-addressable `Research Dossier`** (schema in [rubrics/WHAT_GOOD_MEANS.md](./rubrics/WHAT_GOOD_MEANS.md)).
2. **Longhand (Craft Writer):** Takes that verified dossier and handles **order of revelation, reader-state setup, selection/proportion, attribution, voice, and payoff**.

---

## 2. Three-Layer Method (With Clear v1 Commitments vs. Gated Experiments)

Grounded in the reading list (*AI-Slop to AI-Polish* `#1`, *Can Good Writing Be Generative?* `#2`, *Antislop* `#3`, *POLARIS* `#5`, *DARLING* `#7`, *Narrative Flattening* `#12`):

| Layer | Status | Exact Mechanism | Gate / Evidence Standard |
| :--- | :--- | :--- | :--- |
| **Layer 1: Core Craft Writer** | **Committed v1 Foundation** | **LoRA / QLoRA SFT** on faithfulness-cleaned `Research Dossier → Real Human Prose` (100% human target tokens, full pieces 1,000–6,000 words, voice conditioned on reference passages). | Must beat unmodified stock baselines on **cold held-out reader** win rate (*publish / record / finish reading*) **and** pass Dossier Faithfulness audits per mode. |
| **Layer 2: Per-Paragraph Verification + Local Edit Reranker** | **Gated v1 Experiment** *(NOT whole-draft 8K N=16!)* | **1)** Per-paragraph **Faithfulness Verifier** (deterministic quote/number check + semantic attribution/caveat check with `uncertain` + bounded paragraph repair).<br>**2)** Tiny **`ModernBERT-Large` (≤1,000-token paragraph judge)** trained on span-level expert edits + Arena *"lost interest / deadest line"* highlights + same-model pairs.<br>**3)** Test **Paper #1's actual local algorithm** (draft once → regenerate *only* weakest paragraphs with 4–8 local candidates above a margin, ~1.5–3× cost) vs. small nested **`N = 1, 2, 4`**. | **Pre-judge ceiling test first:** On 4 faithfulness-eligible drafts per fresh brief, check whether an *independent human editor* can pick a draft cold readers prefer over draft #1. Only ship the trained judge if it recovers a meaningful share of that human editor's gain on held-out readers. |
| **Layer 3a: Surgical FTPO** | **Optional v1.1 Touch-Up** | **FTPO** (`sam-paech/auto-antislop`) strictly on recurring phrases readers independently flag in a given mode (checking quotes & replacement clichés). | Only keep if cold readers prefer it and no replacement clichés appear. |
| **Layer 3b: Anchored Online RL (`POLARIS` GRPO)** | **v2 Only (Flipped Gate!)** | Online GRPO with **Human-Reference Injection** + proven judge + faithfulness hard-veto *(use `DARLING` semantic-diversity bonus **only** in `fiction`, never in `report`/`essay` where semantic divergence = factual drift!)*. | **Flipped RL Gate:** Do **NOT** start RL because Layer 2 plateaued (a plateau means your judge/data is weak, so RL will reward-hack). Start RL **only** if Layer 2 shows a **large human-verified gain** worth amortizing into 1-shot speed. |

---

## 3. Seven Falsifiable Research Hypotheses (H1–H7)

| ID | Hypothesis | Exact Experiment | Decision Unlocked |
| :--- | :--- | :--- | :--- |
| **H1** | **Quality Beats Volume:** 500–1,000 ultra-curated human `Dossier → Prose` examples beat adding 4,500+ noisier bulk clean-room backtranslated examples. | Matched Burst #1 LoRAs: Arm A (500 curated gold) vs. Arm B (500 gold + 4,500 bulk clean-room), evaluated separately on fresh vs. reverse-extracted dossiers. | Tells 200 contributors whether to write more gold originals or scale bulk curation. |
| **H2** | **Size vs. Craft Under a Dossier:** Given an identical verified Research Dossier, does `GLM-5.3-Flash` (320B-A18B) decisively beat `Gemma 4 31B` (single-sample *and* matched-cost with local selection)? | Matched pilot bake-off on `dataset-v0.1`: `GLM-5.3-Flash` vs. `Gemma 4 31B` (`Base` vs. `-it`) vs. `Olmo-3.1-32B-Instruct-SFT`. | Locks the flagship base model empirically. |
| **H3** | **Fresh Drafts Beat Rewrites:** Human pieces written *fresh* from a Research Dossier (without seeing an AI draft) teach far better structure and payoff than human edits of AI drafts. | Token-matched SFT comparison: fresh-from-dossier originals vs. human-edited AI drafts. | Locks contributor sprint design before scaling to 200 people. |
| **H4** | **Compressing Forced `<think>` on `GLM-5.3-Flash`:** Empty `<think></think>` or a 2–3 bullet craft check beats stock analytical CoT on flow without increasing faithfulness errors. | 3-way A/B in Burst #1: empty `<think>` vs. 2–3 bullet craft check vs. stock `reasoning_effort: "low"`. | Resolves `GLM-5.3-Flash`'s forced-thinking quirk. |
| **H5** | **Selection Headroom & Paragraph Reranking:** Per-paragraph faithfulness repair + selective local paragraph reranking (or nested `N=2–4`) improves cold-reader preference over single-shot SFT without flattening voice. | Compare draft #1 vs. random eligible draft vs. paragraph-reranked pick vs. independent human editor's pick on identical candidate pools. | Proves whether Layer 2 earns its compute cost—and whether v2 RL amortization is ever justified. |
| **H6** | **Reference-Passage Voice Conditioning Prevents Mush:** Conditioning on 1–2 concrete human reference passages + mode/sliders beats untagged pooling on both reader win rate and distinct voice steerability. | Same Research Dossier prompted with two distinct voice reference passages; check blind preference + stylistic separation. | Validates our multi-voice conditioning architecture. |
| **H7** | **0% vs. 10% Human-Only Replay:** On an instruct backbone (`GLM-5.3-Flash`), 0% general chat replay keeps voice cleaner while preserving dossier obedience; raw Base models require human replay. | Burst #1 ablation (`0%` vs. `10%` human-only `oasst2` + surgical edits) on dossier constraint compliance + cold reader preference. | Keeps 100% of SFT targets human-authored. |

---

## 4. Realistic GB300 Training Hours (Corrected for ~5,000 Tokens/Example)

Full pieces (1,000–6,000 words) plus a structured Research Dossier average **~5,000 tokens/example** (not 2,500!). Every estimate below reflects **5,000 avg tokens/example × 2 epochs** on **`GLM-5.3-Flash` (320B / 18B active)** via Axolotl LoRA/QLoRA:

| Job | Total Train Tokens | **1× B300** *(DGX Station, 252GB HBM3e, QLoRA)* | **2× B300** *(Superchip, 576GB HBM3e, QLoRA)* | **4×–8× B300 Node** *(1.15–2.3TB HBM3e, BF16 FSDP2)* |
| :--- | :--- | :--- | :--- | :--- |
| **Pilot SFT (`v0.1`, 500–1k ex)** | ~5M – 10M | **~2 – 4 hrs / run** | **~1 – 2 hrs / run** | **~20 – 45 min / run** |
| **H1 Arm B (`5k` ex)** | ~50M | **~10 – 18 hrs** | **~4 – 7 hrs** | **~1 – 3 hrs** |
| **Flagship SFT (`v1.0`, 10k–15k ex)** | ~100M – 150M | **~20 – 36 hrs** *(longer if seqs spill to CPU RAM)* | **~8 – 14 hrs** | **~2.5 – 6 hrs** |
| **`ModernBERT-Large` WQRM (~395M)** | ~2M – 5M | **~15 – 30 min** | **~10 min** | **~5 min** |
| **Eval & Candidate Gen (vLLM)** | 1M – 6M out | **~30 min – 3 hrs** | **~15 min – 1.5 hrs** | **~10 – 40 min** |
| **`Gemma 4 31B` Control (BF16)** | Pilot / Flagship | **~1.5 hrs / ~10–16 hrs** | **~45 min / ~5–8 hrs** | **~20 min / ~2–3 hrs** |

- **Burst #1 (Pilot Bake-Off + `<think>` A/B + Eval Gen):** **~12–24 GPU-hours** on 1× B300 (a weekend) or **~4–8 hrs** on 2×–8× B300. *(Keep H1 Arm B capped at 5k examples so it fits cleanly!)*
- **Burst #2 (Flagship `v1.0` SFT + Layer 2 `ModernBERT` WQRM + Final Eval):** **~25–45 GPU-hours** on 1× B300 (2–3 days) or **~6–16 hrs** on 2×–8× B300.
- **Pre-download buffer:** Pulling the **~640 GB BF16 checkpoint** + verifying container & vLLM reload/serve takes **~4–8 hours** before your first real run. **No CPT in v1.**

---

## 5. Non-Circular Evaluation & Pool Separation

Create **three strictly separated human pools**—never reuse sealed-release readers for training labels or data weighting:
1. **Training-Label & Editorial Pool:** Writes fresh-from-dossier originals, produces span-level edits, curates the PD whitelist (40+ item calibration with ongoing gold checks).
2. **Development Eval Pool:** Guides iteration on rotating dossiers (`300+` pool), reports win rate by mode, uncertainty clustered by dossier, `Tie` and `Neither` rates.
3. **Sealed Final-Release Pool:** Cold readers who **never** write training data, **never** take the editor quiz, and **never** see the Research Dossier—grading the **exact shipped quantization & default inference stack** on our sealed holdout dossiers (with hidden human drafts as absolute anchors + separate Faithfulness Auditors).

---

## 6. Phased Execution Plan

- **Phase 0 (Week 1 — Zero GPU):** Confirm exact GB300 spec & vLLM serve path; lock `WHAT_GOOD_MEANS.md`, claim-addressable `Research Dossier` schema, and 5–7 Core Maintainer Ring.
- **Phase 1 (Week 2 — Zero GPU Sanity Gate):** Launch open-source **Blind Arena + Dossier Writing Studio** (in-browser revision telemetry + fixed TTS playback for `script`). Run the **zero-GPU rubric sanity check** (*great published > content-mill > frontier default*) and build 300+ test dossiers using the real upstream researcher pipeline.
- **Phase 2 (Weeks 2–3 — Pilot With 15–20 Contributors):** Assemble faithfulness-cleaned `dataset-v0.1` (**500–1,000 examples, ~5M–10M tokens**); run Astra's **pre-judge ceiling test** (can an independent editor beat draft #1 on 4 faithful drafts?).
- **Phase 3 (Week 4 — Cheap $2 GPU Dry-Run):** Build Docker image (Axolotl + `flash-linear-attention` + Cut Cross Entropy + vLLM); verify exact `glm5_next` trainable modules, loss masking, and **train → export → reload → serve** end-to-end before borrowing the GB300.
- **Phase 4 (GB300 Burst #1 — Weekend, ~12–24 hrs):** Run matched Layer 1 LoRA SFT pilot bake-off (`GLM-5.3-Flash` `<think>` A/B vs. `Gemma 4 31B Base/-it` vs. `Olmo-3.1-32B-Instruct-SFT`); test H1–H4, H6–H7; cold readers pick the flagship winner.
- **Phase 5 (Weeks 5–7 — Scale to 200 Contributors):** Expand to `dataset-v1.0` (**10,000–15,000 clean examples**, including **500–1,500 fresh-from-dossier human originals** with 2% per-contributor caps) + ~1,000 span-level paragraph edits across our 4 modes if the Phase-2 ceiling test justified Layer 2.
- **Phase 6 (GB300 Burst #2 — 2–3 Days, ~25–45 hrs):** Train flagship `v1.0` Layer 1 SFT; run the gated **Layer 2 experiment** (per-paragraph faithfulness verifier/repair + ≤1,000-token `ModernBERT-Large` WQRM local rewrite vs. nested `N=2–4`); optionally test targeted **FTPO** on reader-flagged tics.
- **Phase 7 (Release):** Run sealed final eval at shipped precision/defaults across all 4 modes; publish weights + adapters + audited `dataset-v1.0` + full eval card crediting all contributors under MIT / Apache 2.0.
