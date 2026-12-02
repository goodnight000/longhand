# Longhand

**An open-source collective training a craft-focused LLM that turns dense research and notes into pleasant, alive, human-voiced writing—not generic AI slop.**

Modern LLMs don't write poorly because they lack vocabulary. They write poorly because post-training collapses their distributions into safe, sycophantic, statistically predictable ruts (*typicality bias*, reward-model blindness to craft, and synthetic data inbreeding).

**Longhand** separates **research/synthesis** from **voice/craft**—just like a real magazine, documentary team, or YouTube channel:
1. **Upstream Frontier Researcher** reads sources, verifies facts, finds the angle/paradox, and hands off a structured **`Research Dossier`**.
2. **Longhand (Craft Writer)** weaves that dossier into effortless, pleasant, zero-slop writing across four explicit modes—**`script`**, **`essay`**, **`report`**, and **`fiction`**—without inventing facts or flattening nuance.

We build **100% open source end-to-end** (MIT / Apache-2.0 weights, open audited post-training datasets, open-source **Axolotl + vLLM** training/serving on borrowed **NVIDIA GB300** hardware—zero proprietary fine-tuning SaaS).

---

## Read the Full Blueprint
- **[rubrics/WHAT_GOOD_MEANS.md](./rubrics/WHAT_GOOD_MEANS.md)** — The 8 universal craft parameters, 4 mode-specific laws (`script`, `essay`, `report`, `fiction`), style coordinates, `Research Dossier` handoff schema, and Blind Arena eval card.
- **[ROADMAP.md](./ROADMAP.md)** — End-to-end training outline on GB300 (0 → release), realistic GPU-hour math, our **7 falsifiable research hypotheses (H1–H7)**, and the 200-person operating model.
- **[docs/BASE_MODELS.md](./docs/BASE_MODELS.md)** — Cloud/GB300 base-model evaluation led by **`zai-org/GLM-5.3-Flash`** (320B-A18B, MIT) plus matched bake-off controls (`Gemma 4 31B`, `Olmo-3.1-32B-Instruct-SFT`, `DeepSeek-V4.1-Flash`, `GLM-5.3`) and Axolotl `glm5_next` configs.
- **[docs/DATA_PLAYBOOK.md](./docs/DATA_PLAYBOOK.md)** — Clean-room post-training data acquisition, curated whitelists, fresh-from-dossier contributor workflows, legal traps we exclude, and automated `datatrove` / `slop-forensics` gates.
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** — How to join one of the four working pods, clean-room copyright/provenance rules, and Day-1 ways to help (no Git experience required for writers & readers).

---

## Core Principles

1. **100% human-written target tokens.** Every supervised output token in our post-training mix is human-authored—never frontier-LLM prose, synthetic `<think>` blocks, or synthetic chat replay. LLMs operate *only* on the input side (extracting dry Research Dossiers) or generating rejected/baseline drafts.
2. **Clean-room post-training data (stated honestly).** Our *post-training dataset delta* uses only legally clean sources: original contributor writing (`CC-BY-4.0` / `CC0`), contributors' pre-Nov-2022 archived writing, rights-reverted author backlists, editor-curated Public Domain whitelists (including 1931–1963 unrenewed US PD pulp/noir and WPA/NASA oral histories), and verified `CC0`/`CC-BY` essays. *(Note: upstream base models carry undisclosed pretraining corpora; we include `Olmo-3.1-32B-Instruct-SFT` in our bake-off as a disclosed-pretraining control.)*
3. **100% open-source stack.** No closed fine-tuning platforms. Training runs on **Axolotl + PyTorch + FSDP2 + Cut Cross Entropy**; serving runs on **vLLM / SGLang**; data & anti-slop tooling uses **`datatrove`**, **`slop-forensics`**, and **`auto-antislop`**.
4. **Empirical bake-offs, not dogma.** We never crown a base model, replay ratio, or preference algorithm on paper—every major bet is framed as one of 7 falsifiable hypotheses judged by **held-out blind human readers** on *"Which draft would you keep working on?"* + **Dossier Faithfulness**.
5. **Preserve distinct voices—no committee mush.** Every dossier and training sample carries explicit `mode` + `style_coordinates` so 200 distinct tastes expand stylistic range instead of averaging into bland house prose.

---

## How the Collective Is Organized

| Pod | Focus | Who Fits Here |
| :--- | :--- | :--- |
| **Editorial & Taste** | `WHAT_GOOD_MEANS.md`, curated works whitelist, fresh-from-dossier human writing, editorial critiques | Writers, editors, creators, journalists |
| **Data & Provenance** | Dossier extraction, `datatrove` + MinHash dedup, `slop-forensics` audits, provenance/license manifests, HF snapshots | Data engineers, Python devs |
| **Training & Infra** | Docker/Axolotl `glm5_next` configs, GB300 training bursts, vLLM/SGLang serving, MLflow/Trackio logging | ML & infra engineers |
| **Eval & Red-Teaming** | Held-out reader pool (separated from writers), 300+ rotating dossiers, Dossier Faithfulness audits, regurgitation probes | Mixed (readers, fact-checkers, engineers) |

---

## Licensing
- **Code:** [Apache-2.0](./LICENSE)
- **Model Weights:** Inherits base license (**MIT** for `GLM-5.3-Flash` / `DeepSeek-V4.1-Flash`, **Apache-2.0** for `Gemma 4` / `Olmo 3.1`)
- **Contributed Datasets:** `CC-BY-4.0` / `CC0` (tracked per-shard via mandatory provenance manifests; see [CONTRIBUTING.md](./CONTRIBUTING.md))
