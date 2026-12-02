# Contributing to Longhand

Welcome! You do **not** need to know Git or machine learning to make a massive impact here—some of our highest-leverage contributions come from writers, video creators, editors, journalists, and careful readers.

---

## Ways to Contribute (Pick Your Lane)

### 1. Held-Out Readers & Evaluators *(Zero Technical Setup)*
> **Important:** To keep our evaluation honest and non-circular, **Held-Out Readers** stay strictly separate from training authors and editors—you do *not* take the editor quiz and do *not* write training samples.
- Blind-rate pairs of drafts generated from the same Research Dossier in the **Blind Arena** (`A / B / Tie / Neither`).
- Answer our north-star question: **"Which draft would you actually keep working on (or keep reading/watching)?"** and highlight the single sharpest line and single deadest/most-AI line.
- Flag invented facts or dropped caveats (Dossier Faithfulness) and red-team checkpoints to expose clichés or sycophancy.

### 2. Writers, Scriptwriters & Editors *(Editorial & Taste Pod)*
- **Fresh-From-Dossier Writing:** Pick a real **Research Dossier** in the **Dossier Writing Studio** (in-browser editor with revision telemetry) and write the `script`, `essay`, `report`, or `fiction` **fresh from the dossier** without looking at an AI draft.
- **Pre-Nov-2022 Archives & Backlists:** Donate your own essays, explainer scripts, or stories published before November 2022 (with archive links/timestamps) or rights-reverted backlist works under `CC-BY-4.0` / `CC0`.
- **Trusted Editor Review:** Complete the **40+ item craft calibration check** (with ongoing gold audits) to curate our Public Domain works whitelist and peer-review incoming submissions.

### 3. Engineers & Researchers *(Data, Training & Eval Pods)*
- Build and maintain the **100% open-source** data & eval pipelines (`datatrove`, MinHash dedup, provenance validator, `slop-forensics` diagnostics, regurgitation probes, Dossier extraction scripts).
- Maintain reproducible Docker images, **Axolotl** `glm5_next` / `gemma4` / `olmo` LoRA configs, and **vLLM/SGLang** batch inference scripts for our borrowed **NVIDIA GB300** bursts.
- Build and maintain the open-source **Blind Arena + Dossier Writing Studio** web app.

---

## Non-Negotiable Data & Copyright Rules

Every token in Longhand's **post-training dataset delta** must be **100% legally clean** and **100% human-authored on target outputs**:

1. **Zero AI-generated or AI-polished target text.** Do not submit prose drafted, expanded, or "lightly smoothed" by any LLM. Submissions through the Dossier Writing Studio record in-browser revision telemetry; suspiciously pasted or flagged drafts undergo manual audit.
2. **Zero unauthorized copyrighted material.** Never upload scraped novels, paywalled Substacks/articles, Hollywood screenplays, shadow-library files, or `CC-BY-NC` / `CC-BY-ND` works. Only contribute:
   - Your own original writing / pre-Nov-2022 archives / rights-reverted works (licensed under `CC-BY-4.0` or `CC0-1.0`),
   - Whitelisted, jurisdiction-verified Public Domain works (including verified translator PD status), or
   - Verified `CC0` / `CC-BY` (Tier 1) or approved `CC-BY-SA` (Tier 2) sources.
3. **2% Per-Contributor Cap.** To prevent any single volunteer's voice from dominating the model, individual contributor prose is capped at ~2% of the human-originals bucket and weighted by blind reader ratings.
4. **Mandatory Provenance Manifest.** Every dataset shard or submission must include:
   ```json
   {
     "doc_id": "unique-id",
     "author_or_origin": "contributor handle or verified public source",
     "source_repo": "collective_studio | standard_ebooks | gwern | ...",
     "license_spdx": "CC-BY-4.0 | CC0-1.0 | Public-Domain | CC-BY-SA-4.0",
     "tier": 1,
     "pub_year": 2026,
     "author_death_year": null,
     "translator_death_year": null,
     "pd_scope": "not_applicable | global | us_only",
     "mode": "script | essay | report | fiction",
     "style_coordinates": {
       "density": "spare",
       "distance": "warm",
       "register": "spoken",
       "pacing": "propulsive"
     },
     "human_authorship_attestation": true
   }
   ```
   Submissions missing provenance fields or failing automated deduplication / split-hygiene checks cannot merge into a training snapshot.

---

## Governance & Workflow

- **Core Maintainer Ring (5–7 leads):** Owns dataset snapshot merges, eval gates, and GB300 run scheduling so a 200-person collective stays fast and coherent.
- **Pilot First:** New workflows and intake tooling are dogfooded with **15–20 contributors** for 1–2 weeks before opening to all 200.
- **Run Proposals:** Every GB300 training burst requires a short PR in `rfcs/` naming the hypothesis (`H1`–`H7`), pinned `git_sha` + `hf_dataset_sha`, exact Axolotl config, estimated GPU-hours, and blind-eval ship gate.
- **Code License:** All code contributions are licensed under [Apache-2.0](./LICENSE).
