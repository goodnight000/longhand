# Longhand

**An open-source collective training a craft-focused LLM that turns structured, claim-addressable Research Dossiers into alive, faithful, human-voiced writing—not generic AI slop.**

Modern LLMs don't write poorly because they lack vocabulary. They write poorly because post-training collapses their distributions into safe, sycophantic, statistically predictable ruts (*typicality bias*, reward-model blindness to craft, and synthetic data inbreeding).

**Longhand** separates **research/synthesis** from **voice/craft**—just like a real magazine, documentary team, or YouTube channel:
1. **Upstream Frontier Researcher** reads sources, verifies facts, finds the tension/thesis, and hands off a **claim-addressable `Research Dossier`**.
2. **Longhand (Craft Writer)** handles **order of revelation, reader-state setup, selection/proportion, attribution, voice, and payoff** across four explicit modes—**`script`**, **`essay`**, **`report`**, and **`fiction`**.

We build **100% open source end-to-end** (MIT / Apache-2.0 weights, open audited post-training datasets, open-source **Axolotl + vLLM** training/serving on borrowed **NVIDIA GB300** hardware—zero closed fine-tuning SaaS).

---

## Read the Full Blueprint
- **[docs/longhand-training-visual-guide.html](./docs/longhand-training-visual-guide.html)** — Interactive 6-tab visual explainer of the full pipeline, worked example of writing a script from a dossier, animated GPU/LoRA simulator, Layer 2 polish demo, Paper #1 judge chart, and plain-English glossary (open locally in any browser).
- **[rubrics/WHAT_GOOD_MEANS.md](./rubrics/WHAT_GOOD_MEANS.md)** — Reader-outcome definition of good writing, 8 diagnostic craft questions (including Reader-State Tracking & Selection/Proportion), 4 mode laws (`script`, `essay`, `report`, `fiction`), claim-addressable `Research Dossier` schema, reference-passage voice conditioning, and Cold-Reader Blind Arena card.
- **[ROADMAP.md](./ROADMAP.md)** — Plain-English breakdown of our **3-layer method** (Layer 1: LoRA SFT on human writing · Layer 2: test-time paragraph reranking with a tiny `ModernBERT` writing-quality judge + fact-check guard · Layer 3: targeted `FTPO` catchphrase removal + optional v2 RL), **7 testable hypotheses (H1 through H7)**, realistic **GB300 GPU-hour math**, and the 7-phase execution plan.
- **[docs/BASE_MODELS.md](./docs/BASE_MODELS.md)** — Cloud/GB300 base-model evaluation led by **`zai-org/GLM-5.3-Flash`** (320B-A18B, MIT) plus matched Phase-4 bake-off controls (`Gemma 4 31B Base/-it` + matched-cost selection arm, `Olmo-3.1-32B-Instruct-SFT`), Axolotl `glm5_next` rules, and vLLM serve verification.
- **[docs/DATA_PLAYBOOK.md](./docs/DATA_PLAYBOOK.md)** — Faithfulness-cleaned post-training data pipeline, contemporary clean-room sources (fresh-from-dossier originals, pre-Nov-2022 archives, creator scripts, 1931–1963 unrenewed US PD, WPA/NASA oral histories, curated PD whitelists), explicit legal banlist, and automated `datatrove` / regurgitation gates.
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** — Strictly separated lanes (Cold Readers vs. Faithfulness Auditors vs. Writers/Editors vs. Engineers), clean-room rules, and mandatory provenance manifest.

---

## Core Principles

1. **100% human-written target tokens.** Every supervised output token in our post-training mix is human-authored—never frontier-LLM prose, synthetic `<think>` blocks, or synthetic chat replay.
2. **Clean-room post-training data (stated honestly).** Our *post-training dataset delta* uses only legally clean, jurisdiction-verified sources. *(Upstream base models carry undisclosed pretraining corpora; we include `Olmo-3.1-32B-Instruct-SFT` in our bake-off as a disclosed-pretraining control.)*
3. **100% open-source stack.** No closed fine-tuning platforms. Training runs on **Axolotl + PyTorch + FSDP2 + Cut Cross Entropy**; serving runs on **vLLM / SGLang**; data & anti-slop tooling uses **`datatrove`**, **`slop-forensics`**, and **`auto-antislop`**.
4. **Prove every step before building the next one.** We prove Layer 1 SFT first, verify with a real human editor that reranking actually beats draft #1 before building the Layer 2 judge, keep Cold Readers strictly separate from Fact-Checkers and training authors, and test our rubric before touching a GPU.
5. **Preserve distinct voices—no committee mush.** Condition voice on real human **reference passages** alongside coarse style sliders so 200 distinct tastes expand stylistic range instead of averaging into bland house prose.

---

## Licensing
- **Code:** [Apache-2.0](./LICENSE)
- **Model Weights:** Inherits base license (**MIT** for `GLM-5.3-Flash` / `DeepSeek-V4.1-Flash`, **Apache-2.0** for `Gemma 4` / `Olmo 3.1`)
- **Contributed Datasets:** `CC-BY-4.0` / `CC0` (tracked per-shard via mandatory provenance manifests; see [CONTRIBUTING.md](./CONTRIBUTING.md))
