# Longhand — Research Synthesis & Project Roadmap

> **Mission:** Train an open-weights LLM that writes with genuine human voice, rhythm, subtext, and originality—eliminating the predictable clichés, sycophancy, and flat cadence ("AI slop") of standard post-trained models.

---

## 1. Diagnosis: Why Standard LLMs Write Slop

Slop is **not** a pretraining knowledge deficit—base models retain rich human vocabulary and cadence. Slop is systematically manufactured during post-training:

1. **Typicality Bias & RLHF Mode Collapse:** Annotators systematically prefer fluent, low-friction, predictable prose over strange, risky, or stylistically idiosyncratic writing (*Verbalized Sampling*, Zhang et al., Oct 2025). Reward models sharpen those preferences into narrow probability ruts that survive high-temperature sampling.
2. **Reward Model Blindness to Literary Craft:** When length and grammar are controlled, standard scalar reward models drop to **~52.7% accuracy** (near-random) on subjective literary quality, whereas reasoning-based **Generative Reward Models** reach **~81.8%** (*WritingPreferenceBench*, late 2025). *LitBench* (Stanford / EACL 2026) similarly shows off-the-shelf judges plateau near ~73% human agreement.
3. **Length, Format & Sycophancy Hacking:** RLHF amplifies verbosity (over-explaining emotional beats instead of using subtext), moralizing wrap-ups, hedging, and rigid assistant signposting.
4. **Synthetic Data Inbreeding:** Training on frontier-model outputs truncates distribution tails. Paech et al. (*Antislop*, ICLR 2026; `slop-forensics`) measure LLM-specific phrasing appearing **>1,000× more often** than in human baselines, with cross-provider convergence driven by shared synthetic datasets.

---

## 2. Base Model Selection (Late 2026 Open-Weights Landscape)

### Two Structural Rules First
- **Prefer Dense over MoE for open-community fine-tuning.** Creative prose has far higher lexical entropy than code/math; MoE fine-tuning risks **router collapse** (repetitive looping, voice flattening). Moreover, 4-bit QLoRA severely degrades modern MoE/hybrid architectures, forcing bf16 LoRA across *all* parameters anyway (63–74GB VRAM even for "small active" 30B–35B MoEs).
- **Instruct vs. Base Checkpoint:**
  - **Start from Instruct** for v1 (<20k training examples) when we need prompt, outline, POV, and editorial steerability. Spend our pristine human dataset shifting *voice* and stripping slop via SFT + FTPO/KTO/SimPO rather than re-teaching basic instruction following.
  - **Start from Pure Base** in later phases if we build a pure text-continuation novelist checkpoint, **or** once we assemble 50k+ clean mixed examples and want zero corporate RLHF taint.

### Candidate Checkpoints by Tier

| Tier | Model (Hugging Face ID) | License | Strengths | Watch-Outs |
| :--- | :--- | :--- | :--- | :--- |
| **Sweet Spot (Best ROI): 24B–36B Dense** | **`google/gemma-4-31B-it`** (or base `google/gemma-4-31B`) | Apache 2.0 | **#1 native prose ceiling.** Best atmosphere, cadence, voice persistence, 256K ctx. | Explicitly strip/control `<think>` tokens; tone down default agreeableness/positivity bias. |
| **Sweet Spot (Lowest Friction)** | **`mistralai/Mistral-Small-3.2-24B-Instruct-2506`** (or `Mistral-Small-3.1-24B-Base-2503`) | Apache 2.0 | Easiest, most forgiving dense fine-tune; punchy dialogue; fits 1× 24GB GPU at Q4–Q6. | Slightly less raw literary depth than Gemma 4 31B. |
| **Sweet Spot (Cleanest Base / Long Context)** | **`ByteDance-Seed/Seed-OSS-36B-Base-woSyn`** / **`NousResearch/Hermes-4.3-36B`** | Apache 2.0 | **`-woSyn` was pre-trained without synthetic instruction data** (zero pre-baked slop) + massive 512K ctx for novel bibles. | Pure base requires mixing general instruction data if we want chat steerability. |
| **Sweet Spot (Plot & Lore Heavy)** | **`Qwen/Qwen3.5-27B`** / **`Qwen/Qwen3-32B`** | Apache 2.0 | Elite plotting, story-bible tracking, and constraint adherence. | Stock prose is dry/mechanical with stronger refusals; avoid 4-bit QLoRA on Qwen3.5 (use bf16 LoRA). |
| **Fast Iteration / Sanity Sandbox (8B–14B)** | **`Gemma 4 12B`**, `Mistral-NeMo-12B`, `Qwen/Qwen3-14B-Base` | Apache 2.0 | Cheap ($10–$30/run) to debug data pipelines and eval harnesses. | Sub-14B models hit a ceiling on subtext and multi-character voice separation. |
| **Heavyweight / Frontier (70B+)** | **`Llama-3.3-70B`** (Dense); `zai-org/GLM-5`, `moonshotai/Kimi-K2`, `DeepSeek-V3.2` (Mega-MoEs) | Llama Comm. / MIT / Mod-MIT | `Llama-3.3-70B` beats Llama 4 for long-form dense FT. Mega-MoEs excel as *planners/critics*. | Skip Llama 4 for prose. Mega-MoEs are impractical to full-FT—and never distill their raw prose as SFT targets. |

---

## 3. Data Strategy: Instilling Human Soul

### Golden Rule: 100% Human-Written Loss Targets
Never compute SFT loss on frontier-LLM-generated prose—even 10–20% synthetic contamination measurably shifts cadence toward slop. Audit *every* external dataset and intake batch with `slop-forensics` and MinHash deduplication.

### High-Leverage Dataset Construction Techniques
1. **Instruction Backtranslation (*Humpback* paradigm):** Start with elite human essays, short fiction, journalism, or memoirs ($y$). Use an LLM *backward* to infer realistic briefs, constraints, outlines, or character notes ($x$). Mask loss on $x$ and compute SFT loss **strictly on human $y$**.
2. **Reverse-Engineered Reasoning (REER):** Reconstruct step-by-step craft/structural planning traces (`<think>`) backward from great human passages (*DeepWriter-8B*, Wang et al., Sept 2025) so the model learns *why* a scene works before drafting. Audit `<think>` blocks to ensure no slop leaks into target prose.
3. **Human "De-Slop Surgery" Pairs (Collective Superpower):** Generate flat drafts from vanilla LLMs, then have human contributors (a) mark clichés, (b) write concise editorial critiques, and (c) surgically rewrite them into real human prose. Produces legally clean SFT *and* contrastive preference pairs simultaneously.
4. **Multi-Turn Editorial Trajectories:** Train `Prompt → Draft → Specific Critique ("dialogue lacks subtext in para 3") → Surgical Edit`. Single-shot SFT misses pacing and causes destructive full rewrites during editing.
5. **On-Policy Contrastive Pairs (for Anti-Slop / Preference Tuning):** Generate completions from *our own* SFT checkpoint (`Rejected`) paired against original human continuations or antislop-backtracked alternatives (`Chosen`).

### How Much Data Do We Actually Need?

| Stage | Target Volume | Notes |
| :--- | :--- | :--- |
| **SFT (LIMA Regime)** | **500 – 2,000 ultra-curated examples** (+ 10–20% clean general instruction replay) | Quality crushes quantity. 1,500 hand-picked, diverse human examples beat 50k noisy chapters and prevent catastrophic forgetting of prompt adherence. |
| **Preference / Anti-Slop** | **1,000 – 5,000 blind pairs** (SimPO/IPO/KTO) + automated FTPO trigger traces | KTO works on *unpaired* binary good/bad flags; a 200-person collective can easily generate 5,000+ high-signal blind human ratings. |
| **CPT / Mid-Training *(Optional v2)*** | **10M–100M tokens** (narrow voice) or **1B–6B tokens** (broad literary prior) + ≥10% general replay | Skip for v1 if starting from a strong Instruct model. If using Project Gutenberg, era-filter (e.g., 1910s–1930s modernists) or blend contemporary prose to avoid Victorian/archaic cadence. |

### Clean-Room Legal & Copyright Posture (Open-Weights Release)
Under *Bartz v. Anthropic* (2025 ruling / $1.5B settlement 2026) and EU AI Act Art. 53 transparency requirements, an open-source multi-contributor release must stay **100% legally clean**:
- **Allowed sources only:**
  1. **Original contributor writing, critiques, and rewrites** (submitted under `CC-BY-4.0` or `CC0` with human-authorship attestation).
  2. **Human surgical rewrites of our own model drafts.**
  3. **Verified Public Domain** (era-filtered Project Gutenberg, Pleias Common Corpus, Harvard Institutional Books 1.0).
  4. **Verified CC0 / CC-BY contemporary writing** (open literary magazines, explicitly licensed blogs/essays).
- **Strictly prohibited:** Scraped copyrighted books, paywalled Substacks/articles without license, shadow libraries (LibGen/torrents), or fine-tuning to clone a single living independent author's voice.

---

## 4. Training Pipeline & Tooling

### Recommended End-to-End Recipe
1. **Stage 0 — Eval Harness & Baseline First:** Benchmark unmodified baselines before running a single training job.
2. **Stage 1 — Optional CPT / Mid-Training *(v2)*:** Only if starting from a pure Base checkpoint (`Seed-OSS-36B-Base-woSyn`, `gemma-4-31B`, `Mistral-Small-Base`) to build deep lexical/rhythmic priors.
3. **Stage 2 — Voice & Craft SFT (All-Layer LoRA / rsLoRA / DoRA):**
   - Per Thinking Machines' *"LoRA Without Regret"*, apply LoRA to **all linear layers** (attention + MLP), scale LR ~10× higher than FullFT, and use `r=32–128` (rsLoRA for higher ranks).
   - **Critical prose settings:** **1–3 epochs max** (prose memorizes fast); **4k–16k+ sequence length**; **sample packing WITH cross-document attention masking & position-ID resets** (prevents Story A bleeding into Story B); optional **NEFTune** ($\alpha \approx 5\text{–}15$) for small datasets.
4. **Stage 3 — Surgical Anti-Slop & Preference Alignment:**
   - **Avoid heavy vanilla DPO** (causes length bloat and lexical collapse).
   - **Primary weapon: FTPO** (*Antislop*, Paech et al., ICLR 2026; MIT `sam-paech/auto-antislop`) — applies logit-space preference updates *only* at exact slop trigger tokens, cutting slop **~90%** while keeping general benchmarks intact.
   - **Secondary alignment:** **SimPO** (reference-free, length-normalized), **KTO** (unpaired good/bad human tags), or **IPO** (bounded loss preserving diversity).
5. **Stage 4 *(Optional v2)* — Rubric-Based RL:**
   - Replace scalar RMs with **Rubrics as Rewards (RaR)** / **Writing-Zero (BRPO)** / **Generative Reward Models** (critique-before-score).
   - Enforce entropy/diversity regularization + Slop Score guardrails to prevent GRPO mode collapse.
6. **Stage 5 — Decode-Time Stack:**
   - Pair fine-tuned weights with **Min-P** (`0.05–0.10`, $T \approx 0.8\text{–}1.2$) + **DRY** (anti-n-gram repetition) + optional **Antislop backtracking sampler** (`antislop-vllm`).

### Practical Tooling & Cost Estimates
- **Trainers:** **Unsloth** (1–4 GPU LoRA/GRPO), **Axolotl** (multi-GPU YAML CPT/SFT/KTO/SimPO with cross-doc packing), **`veRL`** (cluster RL). *(Skip Torchtune—entered maintenance mode mid-2025.)*
- **Compute:** **RunPod** ($2–$4/hr H100), **Modal** (per-second serverless H100/B200), **Lambda Labs** (8× H100 nodes), **Prime Intellect**, or **Tinker / Together / Fireworks** for managed LoRA APIs. As an Apache-2.0 open-source project, we can also apply for open-source compute grants.
- **Budget Tiers:**
  - **v0.1 / v1 Indie Collective Run ($100 – $500):** 12B–31B dense bf16 LoRA SFT + KTO/SimPO + FTPO + eval loops (~25–75 H100-hrs + judge APIs). Enough for a dramatic leap in voice and 80–90% slop reduction.
  - **v2 Serious Lab-Grade Run ($2,500 – $15,000):** 31B–70B dense CPT/mid-training + multi-stage SFT + FTPO + 500–1,500 steps of Rubric-GRPO.

---

## 5. Evaluation: Defeating the "Judge Prefers Slop" Trap

Off-the-shelf LLM judges suffer from length bias, self-preference, and aesthetic blindness (rewarding purple prose). Every checkpoint must clear a **3-pillar gate**:

1. **Automated Craft & Slop Telemetry (Zero Judge Bias):**
   - **Slop Score** (`eqbench` / `slop-forensics`): Tracks slop words (60%), *"not-X-but-Y"* syntax (25%), and slop trigrams (15%). Human baseline ≈ 10.4.
   - **MTLD:** Length-invariant lexical diversity.
   - **Gzip Compression Ratio:** Flags repetitive sentence templates/fluff.
   - **Cross-Rollout Diversity (Distinct-$n$ / embedding similarity across $K$ runs):** Catches mode collapse immediately.
2. **Debiased Pairwise Judge & Open Benchmarks:**
   - Bidirectional A/B (`(A,B)` + `(B,A)`), length-capped, cross-family critic (or *LitBench*-tuned RM) with explicit anti-cliché negative rubric items.
   - Run **EQ-Bench Creative Writing v3** (`creative-writing-bench`) + **Longform Writing** (multi-turn degradation check) and **WritingBench** (constraint adherence).
3. **Private Blind Human Gold Set (The Ultimate Ground Truth):**
   - 30–50 held-out prompts (kept private to prevent data leakage) covering dialogue subtext, spare minimalism, humor/irony, weirdness, dark conflict, and multi-scene continuity.
   - Blind A/B rated by calibrated contributors via our Blind Arena (Glicko/Bradley-Terry Elo).

---

## 6. Open-Source Operating Model (Coordinating ~200 Contributors)

Open code, open weights, and open audited datasets—paired with **tightly gated governance** so the project moves fast without dissolving into bikeshedding, slop smuggling, or "committee mush."

### A. Repo Split: GitHub + Hugging Face
- **GitHub Organization** → Code, pinned training configs, data/eval scripts, editorial rubrics, RFCs, CI gates. *(Never commit large datasets or weights.)*
- **Hugging Face Organization** → Versioned datasets with immutable revision SHAs, checkpoints, and a browser-based Blind Arena Space:
  - `org/raw-intake` *(private)* — Unvetted submissions until they pass copyright + anti-slop audits.
  - `org/sft-dataset` & `org/preference-dataset` *(public audited snapshots: `v0.1`, `v0.2`...)*
  - `org/private-eval-gold` *(strictly private)* — Held-out evaluation prompts.
  - `org/checkpoints-dev` *(private)* & `org/model-releases` *(public weights + GGUF/FP8 quants + contributor credits)*.
  - `org/blind-arena` *(HF Space / Argilla)* — Browser UI so non-technical writers/editors can rate A/B outputs, highlight slop inline, and submit rewrites without touching Git.
- **Experiment Tracking & Comms:** Weights & Biases Team (logging `git_sha` + `hf_dataset_sha` + `base_model_sha` + eval metrics) + Discord (one channel per pod + `#blind-evals` + `#run-log`).

### B. Core Maintainer Ring & Four Working Pods
A **5–7 person Core Ring** holds merge rights and budget sign-off (Project Lead, 1–2 Editorial Leads, Data/Provenance Lead, 1–2 Training/Infra Leads, Eval Lead). All contributors work across four pods:
1. **Editorial & Taste Council** (writers, editors, readers) — Style guide, voice taxonomy, original prose, de-slop rewrites, multi-turn critiques, blind A/B ratings.
2. **Data & Provenance** (data engineers) — Backtranslation, `slop-forensics` CI gates, dedup, license audits, HF dataset releases.
3. **Training & Infra** (ML engineers) — Axolotl/Unsloth/FTPO/RL configs, shared cloud GPU runs, W&B tracking, arena serving.
4. **Eval & Red-Teaming** (mixed) — Private held-out prompts, automated slop/diversity gates, EQ-Bench CW v3, actively trying to break checkpoints into slop.

### C. Four Non-Negotiable Guardrails
1. **Mandatory Provenance Manifest:** Every row/shard carries `source_id`, `license`, `provenance_tier`, `year`, `human_authorship_attestation`, and `slop_score`. Missing provenance = auto-rejected.
2. **Two-Stage Intake Gate:** Automated `slop-forensics` + MinHash dedup + review by **Trusted Editors** (selected via a 10-item *"Spot the Slop"* calibration quiz).
3. **No "Committee Mush":** Tag prose by explicit voice/register (*spare/minimalist*, *lyrical*, *sardonic*, *journalistic*, *sharp dialogue*, etc.) rather than averaging 200 tastes into bland consensus.
4. **Immutable Lineage & Run Proposals:** Every checkpoint links `git_sha` + `hf_dataset_rev` + `base_model_rev` → `wandb_run`. Small sanity runs stay self-serve; flagship runs require a 10-line Run Proposal PR.

---

## 7. Phased Roadmap

- **Phase 0 (Week 1): Core Team, Baseline Arena & Day-1 Quests**
  - Lock in the 5–7 person Core Ring, GitHub Org, Hugging Face Org, and Discord.
  - Launch the **Blind Baseline Arena** (3 stock models vs. human baselines) + 10-item *"Spot the Slop"* calibration quiz to seat Trusted Editors.
  - Build the private 30–50 prompt gold set + automated Slop/MTLD/compression harness.
- **Phase 1 (Weeks 2–3): Clean-Room Dataset `v0.1` Sprint**
  - Run **"De-Slop Surgery" sprints** (writers critiquing + rewriting flat AI drafts) alongside original human submissions and era-filtered public-domain curation.
  - Run backtranslation + `slop-forensics` + MinHash dedup to publish audited `v0.1` (`500–1,500` pristine SFT examples + 15% general replay + initial preference pairs).
- **Phase 2 (Week 4): Public `v0.1` Sanity Checkpoint ($20–$50)**
  - Validate the full Axolotl/Unsloth all-layer LoRA + cross-doc packing + eval pipeline on `Gemma 4 12B` (or `Mistral-NeMo-12B`) and release `v0.1` publicly with full contributor credits to lock in community momentum.
- **Phase 3 (Weeks 5–6): Flagship `v1.0` SFT + Surgical FTPO ($150–$400)**
  - Train flagship Tier 2 dense model (`Gemma 4 31B`, `Mistral Small 3.2 24B`, or `Seed-OSS-36B-Base-woSyn`) with bf16 all-layer rsLoRA SFT (1–3 epochs).
  - Profile residual tics with `slop-forensics`, apply **FTPO** (`auto-antislop`) + light **KTO/SimPO** using collective blind preference data.
  - Run full 3-pillar eval (Slop Score + EQ-Bench CW v3 + Blind Arena) and ship `v1.0` weights + GGUF/FP8 quants.
- **Phase 4 (Weeks 7–10, Optional `v2.0`): Deep Voice & Rubric-RL**
  - Explore CPT/mid-training from a pure Base checkpoint (`Seed-OSS-36B-Base-woSyn` or `gemma-4-31B`) and/or **Rubric-GRPO / Writing-Zero** with a debiased GenRM + entropy regularization.
