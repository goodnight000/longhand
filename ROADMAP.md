# Longhand — Project Roadmap, GB300 Training Plan & Research Hypotheses

> **Mission:** Train an open-weights, craft-focused LLM that takes verified **Research Dossiers** from an upstream frontier researcher and turns them into effortless, pleasant, human-voiced writing across **`script`**, **`essay`**, **`report`**, and **`fiction`**—using a **100% open-source stack** on borrowed **NVIDIA GB300** hardware.

---

## 1. Diagnosis & Two-Stage Architecture

### Why Standard LLMs Write Slop
Pretrained base models already contain rich human syntax and cadence. Slop is induced during post-training:
- **Typicality bias & mode collapse:** RLHF annotators favor smooth, low-friction, predictable phrasing over specific or risky craft (*Verbalized Sampling*, Oct 2025).
- **Scalar RM blindness:** Controlling for length and grammar, scalar reward models drop to ~52.7% accuracy (near-random) on subjective craft (*WritingPreferenceBench*).
- **Synthetic inbreeding:** Frontier-distilled phrasing appears >1,000× more often than in human baselines (*Antislop*, ICLR 2026).

### Our Architectural Split: Frontier Researcher → Longhand Craft Writer
Instead of asking one fine-tuned model to hold encyclopedic world knowledge, verify 40 raw documents, *and* write like a great human, we split the job cleanly:
1. **Upstream Frontier Model (Researcher / Synthesizer):** Reads sources, fact-checks dates/quotes, finds the surprising paradox or arguable thesis, steelmans objections, and outputs a structured **`Research Dossier`** (schema in [rubrics/WHAT_GOOD_MEANS.md](./rubrics/WHAT_GOOD_MEANS.md)).
2. **Longhand (Trained Craft Writer):** Takes that dry, verified Research Dossier and weaves it into alive, pleasant, zero-slop writing matching the requested `mode` and `style_coordinates`—with strict **Dossier Faithfulness** (zero invented facts, zero dropped caveats).

---

## 2. Base Model Direction (No Local-VRAM Constraint, 100% Open-Source Stack)

We do **not** require Longhand to fit on a 24GB home GPU, and we do **not** use closed fine-tuning SaaS platforms (no Tinker). Every training and serving step runs on open-source software (**Axolotl + PyTorch + FSDP2 + Cut Cross Entropy + vLLM/SGLang**).

- **Primary Flagship Candidate:** **`zai-org/GLM-5.3-Flash`** (**320B total / 18B active MoE**, **MIT License**, 1M context, native Axolotl `glm5_next` support). Strong structural adherence, smart enough to weave complex dossiers cleanly, cheap active-param footprint, pure MIT license. *(Key quirk to test empirically: forced thinking `low`/`high`/`max` in stock release.)*
- **Matched Phase-4 Pilot Bake-Off Controls** (don't crown a base on paper—test on the exact same `dataset-v0.1` dossiers):
  1. **`zai-org/GLM-5.3-Flash`** (320B-A18B, MIT) — testing minimal 2–3 bullet craft `<think>` vs. empty `<think></think>`.
  2. **`google/gemma-4-31B-it` vs. `google/gemma-4-31B` (Base)** (30.7B Dense, Apache 2.0) — empirically measures both `Base` vs. `-it` AND how much 320B MoE actually beats 31B Dense once research happens upstream.
  3. **`allenai/Olmo-3.1-32B-Instruct-SFT`** (32B Dense, Apache 2.0, disclosed pretraining, **pre-DPO/pre-RLVR**) — tests whether pre-RLHF instruction SFT gives clean dossier fidelity without assistant slop.
  4. *(Optional if multi-GPU GB300 node is available):* **`deepseek-ai/DeepSeek-V4.1-Flash`** (MIT, Engram factual memory) or **`zai-org/GLM-5.3`** (753B-A40B).

See [docs/BASE_MODELS.md](./docs/BASE_MODELS.md) for full hardware specs, Axolotl `glm5_next` module rules, and comparison tables.

---

## 3. Seven Falsifiable Research Hypotheses (H1–H7)

Every training run is anchored to a testable hypothesis so the collective learns real science rather than guessing:

| ID | Hypothesis | Exact Experiment | Decision Unlocked |
| :--- | :--- | :--- | :--- |
| **H1** | **Quality Beats Volume:** 500–2,000 ultra-curated human `Dossier → Prose` examples beat 20,000+ noisier bulk backtranslated examples on blind preference. | Matched `GLM-5.3-Flash` LoRAs: Arm A (1k hand-curated gold) vs. Arm B (1k gold + 20k bulk clean-room backtranslated). | Tells 200 contributors whether to craft 500 more masterpieces or scale bulk curation. |
| **H2** | **Brain + Voice Separation Collapses Size Gap:** Given an identical verified Research Dossier, a tuned 31B dense model closes most of the gap with a 320B MoE—or 320B still wins on flow & subtlety. | Identical `dataset-v0.1` + identical test dossiers on `Gemma 4 31B` vs. `GLM-5.3-Flash`; blind A/B on craft + faithfulness. | Proves empirically whether we truly need a 320B MoE flagship or if 31B matches it. |
| **H3** | **Fresh Drafts Beat Rewrites:** Human pieces written *fresh* from a dossier (without seeing an AI draft) teach far better pacing/endings than human rewrites of AI drafts (which inherit AI skeletons). | Token-matched SFT comparison: fresh-from-dossier human drafts vs. human-edited AI drafts. | Locks the contributor sprint format before scaling to 200 people. |
| **H4** | **Compressing Forced `<think>` Improves Pleasantness:** On `GLM-5.3-Flash`, empty `<think></think>` or a 2–3 bullet craft check beats long analytical CoT on warmth/flow *without* hurting factual fidelity. | 3-way A/B in Burst #1: empty `<think>` vs. 2–3 bullet craft `<think>` vs. stock `reasoning_effort: "low"`. | Resolves `GLM-5.3-Flash`'s single biggest architectural quirk. |
| **H5** | **Pure Human SFT vs. Preference Tuning:** Pure human-target LoRA SFT gets most of the gain without mode collapse; SimPO/KTO should only be kept if held-out readers prefer it *without* hurting diversity (MTLD). | Blind A/B of `SFT-only` vs. `SFT + SimPO/KTO` vs. `SFT + SimPO/KTO + targeted FTPO`. | Prevents RLHF-style diversity collapse and Goodharting. |
| **H6** | **Explicit Mode + Style Coordinates Beat One Bucket:** Conditioning on explicit `mode` + `style_coordinates` prevents "committee mush" and yields higher win rates + real steerability. | Train with vs. without mode/style metadata; prompt the *same* dossier at opposite coordinates (*spare/deadpan* vs. *warm/spoken*). | Validates our multi-genre, multi-voice conditioning design. |
| **H7** | **0% vs. 10% Human-Only Replay:** On a strong instruct base (`GLM-5.3-Flash`), 0% general chat replay keeps voice cleaner while preserving dossier obedience; raw Base models require replay. | Burst #1 ablation: `0%` vs. `10%` human-only `oasst2`/edit replay on constraint adherence + slop telemetry. | Keeps training targets 100% human-written and eliminates synthetic replay bleed. |

---

## 4. Realistic GB300 Training Hours & Hardware Math

Actual GPU wall-clock training time on Blackwell Ultra is measured in **hours, not weeks**—human data prep and blind evaluation are 90% of the calendar time.

**`GLM-5.3-Flash` (320B total / 18B active)** via Axolotl LoRA/QLoRA (~2,500 avg tokens/example, 2 epochs):

| Job | Total Training Tokens | **1× B300** *(DGX Station, 252GB HBM3e, 4-bit QLoRA)* | **2× B300** *(Superchip, 576GB HBM3e, QLoRA)* | **4×–8× B300 Node** *(1.15–2.3TB HBM3e, BF16 LoRA FSDP2)* |
| :--- | :--- | :--- | :--- | :--- |
| **Pilot SFT (`v0.1`)** *(500–1k examples, 2 ep)* | ~3M – 5M | **~1 – 2 hrs / run** | **~30 – 60 min / run** | **~10 – 20 min / run** |
| **Flagship SFT (`v1.0`)** *(10k–20k examples, 2 ep)* | ~50M – 100M | **~10 – 18 hrs** *(slower if seqs spill to CPU RAM)* | **~4 – 7 hrs** | **~1 – 3 hrs** |
| **SimPO / KTO Pass** *(2k–5k pairs, 1–2 ep)* | ~10M – 25M *(2× fwd/bwd)* | **~3 – 8 hrs** | **~1.5 – 3 hrs** | **~30 – 90 min** |
| **Eval & Rollout Gen** *(400–4k drafts, vLLM)* | 600K – 6M out | **~15 min – 2 hrs** | **~10 min – 1 hr** | **~5 – 30 min** |
| **`Gemma 4 31B` Control** *(fits BF16 on 1× B300)* | Pilot / Flagship | **~45 min / ~4–8 hrs** | **~25 min / ~2–4 hrs** | **~10 min / ~1 hr** |

- **Burst #1 (Pilot Bake-Off + `<think>` A/B + Eval Gen):** **~6–15 GPU-hours** on 1× B300 (~2–5 hrs on 2×–8× B300) — fits in a **single weekend**.
- **Burst #2 (Flagship `v1.0` SFT + On-Policy Rollouts + SimPO/KTO + Final Eval):** **~20–40 GPU-hours** on 1× B300 (~5–15 hrs on 2×–8× B300) — fits in **2–3 days**.
- **Buffer:** Pre-download the **~640 GB BF16 checkpoint** and build your Docker container *before* your borrowed clock starts (~4–8 hrs setup).
- **No CPT in v1:** Multi-billion-token Continued Pretraining would take hundreds of GPU-hours on 1× B300 and is out of scope for v1.

---

## 5. Evaluation & Anti-Circularity Rigor

Off-the-shelf LLM judges suffer from length bias and prefer glossy AI slop. Every release clears a **4-part gate** evaluated at the **exact shipped quantization and default samplers** (no hidden antislop sampler crutches):

1. **Held-Out Blind Human Arena (Primary Ship Gate):**
   - **Strict role separation:** Held-out readers *never* write training data and *never* take the editor calibration quiz (eliminates circular taste!).
   - **300+ rotating test dossiers** across all 4 modes + a **sealed final holdout set** (`org/private-eval-gold`).
   - North-star prompt: **`A / B / Tie / Neither`** on **"Which draft would you actually keep working on?"** + highlight sharpest/deadest line. Report Elo & uncertainty **per mode**.
2. **Dossier Faithfulness Audit (Hard Gate for `script`, `essay`, `report`):**
   - Zero invented stats, dates, quotes, or claims absent from the dossier; key caveats/uncertainties preserved intact.
3. **Diagnostic Telemetry (Not Optimization Targets):**
   - Slop Score (diagnostic flag only—never train directly on the Slop Score list to avoid Goodharting), **MTLD** (lexical diversity), **gzip compression ratio**, **cross-rollout diversity**, and a **verbatim regurgitation probe**.
4. **Editor Calibration (For Data QA Only):**
   - **40+ calibration items** with ongoing hidden gold checks (a 10-item quiz is passable by guessing ~1 in 6 times).

---

## 6. Open-Source Operating Model (~200 Contributors)

- **GitHub Org** (code, Axolotl YAMLs, data/eval scripts, rubrics, RFCs, CI gates) + **Hugging Face Org** (versioned datasets with immutable revision SHAs, checkpoints, private sealed evals) + **Open-Source Blind Arena / Writing Studio** (Gradio/FastAPI/Argilla with in-browser revision telemetry—writers never need Git) + **MLflow / Trackio** (immutable `git_sha` + `hf_dataset_sha` + `base_model_sha` lineage).
- **5–7 Person Core Maintainer Ring** holds merge rights and GB300 run approvals across 4 pods (**Editorial & Taste**, **Data & Provenance**, **Training & Infra**, **Eval & Red-Teaming**).
- **Dogfood with 15–20 people for 1–2 weeks FIRST** before opening the doors to all 200.

---

## 7. End-to-End Phased Execution Plan

- **Phase 0 (Week 1 — Zero GPU):** Confirm GB300 spec; lock `WHAT_GOOD_MEANS.md`, `Research Dossier` schema, and 5–7 Core Ring; create GitHub + HF Orgs.
- **Phase 1 (Week 2 — Cheap/CPU):** Launch open-source **Blind Arena + Dossier Writing Studio** (with revision telemetry); build 300+ test dossiers + sealed holdout; run unmodified baselines (`GLM-5.3-Flash`, `DeepSeek-V4.1-Flash`, `Gemma 4 31B-it`, `Olmo-3.1-32B-Instruct-SFT`) for 15–20 pilot readers.
- **Phase 2 (Weeks 2–3 — Pilot With 15–20 Contributors):** Assemble `dataset-v0.1` (**500–1,000 examples, ~3M–5M tokens**) mixing fresh-from-dossier human writing + curated clean-room reverse-engineered dossiers; enforce writer/work split grouping, provenance manifests, and `datatrove` dedup.
- **Phase 3 (Week 4 — Cheap $2 GPU Dry-Run):** Build reproducible Docker image (Axolotl + `flash-linear-attention` + Cut Cross Entropy + vLLM); smoke-test exact `glm5_next` target modules, loss masking (`0.0` on dossier, `1.0` on human output), and eval scripts end-to-end on a tiny model *before* touching the GB300.
- **Phase 4 (GB300 Burst #1 — Weekend, ~6–15 hrs):** Run matched LoRA SFT pilot bake-off (`GLM-5.3-Flash` `<think>` A/B vs. `Gemma 4 31B Base/-it` vs. `Olmo-3.1-32B-Instruct-SFT`); test H1–H4 and H6–H7; batch-generate eval drafts with vLLM; let held-out readers pick the winner.
- **Phase 5 (Weeks 5–7 — Open to All 200 Contributors):** Scale to `dataset-v1.0` (**10,000–20,000 total examples**, including **500–1,500 fresh-from-dossier human gold pieces** with 2% per-contributor caps and blind peer quality weighting), focusing effort on whichever modes lagged in Phase 4.
- **Phase 6 (GB300 Burst #2 — 2–3 Days, ~20–40 hrs):** Run flagship `v1.0` LoRA SFT on the bake-off winner; generate on-policy rollouts for blind Arena ranking; test **one** preference pass (**SimPO** or **KTO**, keeping it *only* if held-out readers beat SFT alone) + optional surgical **FTPO** touch-up for reader-flagged tics. *(Defer Rubric-RL to v2 until an RM reliably predicts held-out human votes.)*
- **Phase 7 (Release):** Run sealed final eval at shipped precision/default samplers across all 4 modes; publish merged weights + PEFT adapters + quants + audited `dataset-v1.0` + full eval report + contributor credits on Hugging Face and GitHub.
