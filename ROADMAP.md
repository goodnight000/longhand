# Longhand — Project Roadmap, GB300 Plan & Research Hypotheses

> **Mission:** Train an open-weights, craft-focused LLM that turns structured, claim-addressable **Research Dossiers** from an upstream frontier model into alive, faithful, human-voiced writing across **`script`**, **`essay`**, **`report`**, and **`fiction`**—using a **100% open-source stack** on borrowed **NVIDIA GB300** hardware.

---

## 1. Architecture: How the researcher briefs the writer

Instead of asking one fine-tuned model to do web research, hold 40 raw documents, *and* write like a great human, we split the job cleanly:
1. **Upstream Researcher / Synthesizer:** Reads sources, verifies facts, finds the tension/thesis, and outputs a **claim-addressable `Research Dossier`** (schema in [rubrics/WHAT_GOOD_MEANS.md](./rubrics/WHAT_GOOD_MEANS.md)).
2. **Longhand (Craft Writer):** Takes that verified dossier and handles **order of revelation, reader-state setup, selection/proportion, attribution, voice, and payoff**.

---

## 2. The 3-Layer Method (What Each Layer Is & What Its Purpose Is)

Both **Layer 1** and **Layer 2** directly improve writing quality—Layer 1 trains the writer itself, and Layer 2 acts as an automated editor that spots clunky paragraphs and rewrites them before showing you the draft. Grounded in the reading list (*AI-Slop to AI-Polish* `#1`, *Can Good Writing Be Generative?* `#2`, *Antislop* `#3`, *POLARIS* `#5`, *DARLING* `#7`, *Narrative Flattening* `#12`):

| Layer & Method Name | Status | What It Literally Does & Its Purpose | When We Ship / Use It |
| :--- | :--- | :--- | :--- |
| **Layer 1: LoRA / QLoRA Supervised Fine-Tuning (SFT)** on 100% human writing | **Committed v1 Foundation** | **Method:** Fine-tune the model on research dossiers paired with finished human writing checked against the evidence (full pieces 1,000–6,000 words, plus short style reference passages).<br>**Purpose:** Teaches the model how real humans turn facts into writing—how to order ideas, introduce unfamiliar terms before using them, cut boring filler, vary sentence rhythm, and match a style sample instead of defaulting to generic AI phrasing. | Must beat unmodified stock models with **cold held-out readers** (*publish / record / finish reading*) **and** pass per-mode fact-checks. |
| **Layer 2: Test-Time Paragraph Reranking** with a tiny **Writing Quality Reward Model (`ModernBERT`)** + **Fact-Check Guard** | **Gated v1 Experiment** *(NOT whole-draft 8K N=16!)* | **Method:** Train a tiny **~395M `ModernBERT-Large` Writing Quality Judge** on ~1,000 examples of human editors fixing bad paragraphs (≤1,000 tokens each). When generating a draft: **(1)** fact-check each paragraph against the dossier first and repair any invented number or dropped caveat (so the judge can never pick a smooth-sounding hallucination); **(2)** let the judge score every paragraph and rewrite **only** the clunky ones (4–8 local candidates, keeping the winner only if it beats the original by a clear margin, ~1.5–3× cost).<br>**Purpose:** Improves the finished draft's writing quality *and* protects factual accuracy—catching weak paragraphs on a bad roll without changing the main model's weights. | **Human-editor test first:** Generate 4 accurate drafts per brief and let an independent human editor pick the best one. Only build and ship the trained judge if cold readers actually prefer the editor's pick over draft #1—and the judge recovers a meaningful share of that gain. |
| **Layer 3a: Targeted Anti-Slop (`FTPO`)** | **Optional v1.1 Cleanup** | **Method:** Final Token Preference Optimization (`sam-paech/auto-antislop`).<br>**Purpose:** If human readers notice our model *still* repeats a specific annoying AI catchphrase, FTPO surgically lowers the probability of **just that phrase** without flattening the rest of the model's writing (unlike normal DPO/RLHF). | Only keep if cold readers prefer it and no new replacement clichés appear. |
| **Layer 3b: Human-Anchored Online RL (`POLARIS` GRPO)** | **v2 Only** *(Only if Layer 2 proves strong!)* | **Method:** Online GRPO with a real human piece anchored in every training group + our proven Layer 2 judge + hard fact-check veto *(use `DARLING` semantic-diversity bonus **only** in `fiction`, never in `report`/`essay` where changing meaning = factual drift)*.<br>**Purpose:** Layer 2's rewrite step takes extra time at runtime. RL teaches the main model to write that well **on the very first try** so you don't have to wait for rewrites. | **Never start RL because Layer 2 stopped improving**—a plateau means your judge or data is weak, so RL will just exploit the judge. Only start RL if Layer 2 produces a **large human-verified quality gain** worth baking into first-try speed. |

---

## 3. Seven Falsifiable Research Hypotheses (H1 through H7)

| ID | Hypothesis | Exact Experiment | Decision Unlocked |
| :--- | :--- | :--- | :--- |
| **H1** | **Quality Beats Volume:** 500–1,000 carefully selected dossiers paired with human writing beat adding 4,500+ noisier bulk clean-room backtranslated examples. | Matched Burst #1 LoRAs: Arm A (500 curated gold) vs. Arm B (500 gold + 4,500 bulk clean-room), evaluated separately on fresh vs. reverse-extracted dossiers. | Tells 200 contributors whether to write more gold originals or scale bulk curation. |
| **H2** | **Size vs. Craft Under a Dossier:** Given an identical verified Research Dossier, does `GLM-5.3-Flash` (320B-A18B) decisively beat `Gemma 4 31B` (single-sample *and* matched-cost with local selection)? | Matched pilot bake-off on `dataset-v0.1`: `GLM-5.3-Flash` vs. `Gemma 4 31B` (`Base` vs. `-it`) vs. `Olmo-3.1-32B-Instruct-SFT`. | Locks the flagship base model empirically. |
| **H3** | **Fresh Drafts Beat Rewrites:** Human pieces written *fresh* from a Research Dossier (without seeing an AI draft) teach far better structure and payoff than human edits of AI drafts. | Token-matched SFT comparison: fresh-from-dossier originals vs. human-edited AI drafts. | Locks contributor sprint design before scaling to 200 people. |
| **H4** | **Compressing Forced `<think>` on `GLM-5.3-Flash`:** Empty `<think></think>` or a 2–3 bullet craft check beats stock analytical CoT on flow without increasing faithfulness errors. | 3-way A/B in Burst #1: empty `<think>` vs. 2–3 bullet craft check vs. stock `reasoning_effort: "low"`. | Resolves `GLM-5.3-Flash`'s forced-thinking quirk. |
| **H5** | **Does Paragraph Reranking Actually Help?** Fact-checking each paragraph first, then letting a small writing-quality judge rewrite only weak paragraphs (or picking the best of 2–4 drafts), beats single-shot SFT with cold readers. | Compare draft #1 vs. random accurate draft vs. paragraph-reranked pick vs. an independent human editor's pick on the same candidate pool. | Proves whether Layer 2 improves writing enough to earn its compute cost—and whether v2 RL is ever worth doing. |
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
- **Phase 2 (Weeks 2–3 — Pilot With 15–20 Contributors):** Assemble faithfulness-cleaned `dataset-v0.1` (**500–1,000 examples, ~5M–10M tokens**); run the **human-editor reranking check** (if an independent human editor picks the best of 4 accurate drafts, do cold readers prefer it over draft #1?).
- **Phase 3 (Week 4 — Cheap $2 GPU Dry-Run):** Build Docker image (Axolotl + `flash-linear-attention` + Cut Cross Entropy + vLLM); verify the trainable `glm5_next` modules and loss masking, then train, export, reload, and serve the model before borrowing the GB300.
- **Phase 4 (GB300 Burst #1 — Weekend, ~12–24 hrs):** Run matched Layer 1 LoRA SFT pilot bake-off (`GLM-5.3-Flash` `<think>` A/B vs. `Gemma 4 31B Base/-it` vs. `Olmo-3.1-32B-Instruct-SFT`); test H1–H4, H6–H7; cold readers pick the flagship winner.
- **Phase 5 (Weeks 5–7 — Scale to 200 Contributors):** Expand to `dataset-v1.0` (**10,000–15,000 clean examples**, including **500–1,500 fresh-from-dossier human originals** with 2% per-contributor caps) + ~1,000 human paragraph edits across our 4 modes if the Phase-2 editor check proved reranking helps.
- **Phase 6 (GB300 Burst #2 — 2–3 Days, ~25–45 hrs):** Train flagship `v1.0` Layer 1 SFT; run the gated **Layer 2 experiment** (fact-check guard + tiny `ModernBERT-Large` writing-quality judge rewriting only weak paragraphs); optionally test targeted **FTPO** on leftover AI catchphrases readers flag.
- **Phase 7 (Release):** Run sealed final eval at shipped precision/defaults across all 4 modes; publish weights + adapters + audited `dataset-v1.0` + full eval card crediting all contributors under MIT / Apache 2.0.
