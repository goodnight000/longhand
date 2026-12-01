# Longhand

**An open-source effort to train an LLM that writes with human voice, rhythm, and subtext—not generic AI slop.**

Modern LLMs don't write poorly because they lack vocabulary. They write poorly because post-training crushes their probability distributions into safe, sycophantic, repetitive ruts (*typicality bias*, reward-model blindness to literary craft, and synthetic data inbreeding).

**Longhand** is a coordinated open-source collective of writers, editors, and ML engineers working together to fix that—with 100% human-written training targets, surgical anti-slop post-training, and blind human evaluation.

---

## Read the Full Plan
- **[ROADMAP.md](./ROADMAP.md)** — High-level plan, training pipeline (LoRA SFT, FTPO anti-slop, SimPO/KTO, Rubric-RL), evaluation harness, 200-person operating model, and phased timeline.
- **[docs/BASE_MODELS.md](./docs/BASE_MODELS.md)** — Deep late-2026 base model evaluation (`Gemma 4 31B` Base, `Qwen 3.8`, `Inkling / Inkling 2`, `Amazon Ergo`, `Seed-OSS-36B-Base-woSyn`, `Mistral Small`, `GLM-5.x`, `DeepSeek-V4`), tokenizer fertility, fine-tuning traps, and local VRAM realities.
- **[docs/DATA_PLAYBOOK.md](./docs/DATA_PLAYBOOK.md)** — Exact clean-room corpora & legal traps, 1900–1930 Modernist PD filtering, Backtranslation & REER recipes, the 3-for-1 De-Slop Surgery pipeline, de-slopped 15% instruction replay, and `datatrove` / `slop-forensics` thresholds.
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** — How to join one of the four working pods, clean-room copyright/provenance rules, and Day-1 ways to help (no Git experience required for writers & readers).

---

## Core Principles

1. **100% human-written target tokens.** Never train SFT loss on frontier-LLM prose. Use LLMs only on the *input* side (backtranslation, outlines, deliberate "AI-flattening" to create de-slop pairs).
2. **Clean-room open data only.** Original contributor writing (`CC-BY-4.0` / `CC0`), human surgical rewrites of AI drafts, era-filtered public domain, and verified CC0/CC-BY prose. Zero scraped copyrighted books, zero shadow libraries.
3. **Dense, Apache 2.0 foundations first.** Start in the 24B–36B dense sweet spot (`Gemma 4 31B`, `Mistral Small 3.2 24B`, or `Seed-OSS-36B-Base-woSyn`) where stylistic fine-tuning is clean and local inference stays accessible.
4. **Measure craft without falling for "judge prefers slop."** Pair automated telemetry (`slop-score`, MTLD lexical diversity, gzip compression, cross-rollout diversity) with debiased bidirectional judges and **blind human A/B ratings**.
5. **Preserve distinct voices—no committee mush.** Tag prose by explicit voice/register rather than averaging diverse contributors into a single bland house style.

---

## How the Collective Is Organized

| Pod | Focus | Who Fits Here |
| :--- | :--- | :--- |
| **Editorial & Taste** | Style guide, voice taxonomy, original prose, editorial critiques & surgical rewrites, blind A/B ratings | Writers, editors, avid readers |
| **Data & Provenance** | Backtranslation, de-slop pairs, `slop-forensics` intake gates, dedup, license audits, HF dataset releases | Data engineers, Python devs |
| **Training & Infra** | Axolotl/Unsloth/FTPO/RL configs, shared cloud GPU runs, W&B tracking, quantization, arena serving | ML & infra engineers |
| **Eval & Red-Teaming** | Private held-out gold prompts, automated slop/diversity gates, EQ-Bench CW v3, breaking models into slop | Mixed (writers + engineers) |

---

## Day-1 Quests (Getting Started)

- **Readers & Everyone:** Run blind A/B ratings comparing stock baselines against human prose and take the 10-item *"Spot the Slop"* calibration check.
- **Writers & Editors:** Take flat AI drafts, mark the exact clichés/tells, write brief craft critiques, and surgically rewrite them into authentic human prose.
- **Engineers:** Stand up the `slop-forensics` + provenance CI gate, backtranslation pipeline, and the initial `12B` sanity-run config.

---

## Licensing
- **Code & Model Weights:** [Apache-2.0](./LICENSE)
- **Contributed Datasets:** `CC-BY-4.0` / `CC0` (tracked per-shard via mandatory provenance manifests; see [CONTRIBUTING.md](./CONTRIBUTING.md))
