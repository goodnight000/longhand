# Contributing to Longhand

Welcome! You do **not** need to know Git or machine learning to make a huge impact here—our highest-leverage contributions come from writers, video creators, editors, journalists, fact-checkers, and cold readers.

---

## Ways to Contribute (Strictly Separated Roles)

To keep our evaluations honest and non-circular, contributors pick **either** a **Production/Editorial lane** *or* an **Independent Eval lane** (never both on the same release cycle):

### 1. Cold Readers & Evaluators *(Zero Technical Setup — Kept Strictly Separate From Authors!)*
- You do **not** write training data, do **not** take the editor quiz, and do **not** see the Research Dossier (so you can spot missing context and undefined jargon like a real audience member!).
- In the **Blind Arena**, read two unlabeled drafts (or listen once via fixed TTS for **`script`**) and choose **`A / B / Tie / Neither`** on: **"For this audience and purpose, which piece would you actually publish, record, or finish reading?"**
- Mark exact places where you got confused or stopped wanting to read.

### 2. Faithfulness Auditors *(Fact-Checkers & Researchers)*
- Compare drafts against the claim-addressable **Research Dossier** to catch invented numbers/quotes, `alleged → verified` drift, hedge weakening, denominator swaps, and dropped `must_include` caveats.
- Help build seeded-distortion test cases to calibrate our automated faithfulness verifier.

### 3. Writers, Scriptwriters & Editors *(Editorial & Taste Pod)*
- **Fresh-From-Dossier Writing:** Pick a claim-addressable Research Dossier in the **Dossier Writing Studio** (in-browser editor with revision telemetry) and write the `script`, `essay`, `report`, or `fiction` **fresh without seeing an AI draft**.
- **Pre-Nov-2022 Archives & Backlists:** Donate your own essays, explainer scripts, or stories published before November 2022 (with archive links/timestamps) or rights-reverted backlist works under `CC-BY-4.0` / `CC0-1.0`.
- **Span-Level Paragraph Edits & Trusted Editor Review:** Pass the **40+ item craft calibration** (with ongoing gold checks) to curate our Public Domain works whitelist and perform targeted paragraph edits for our Layer 2 judge experiment.

### 4. Engineers & Researchers *(Data, Training & Eval Pods)*
- Build and maintain the **100% open-source** data & eval pipelines (`datatrove`, MinHash dedup, faithfulness pre-cleaning, provenance validator, regurgitation probes).
- Maintain reproducible Docker images, **Axolotl** `glm5_next` / `gemma4` / `olmo` LoRA configs, `ModernBERT-Large` paragraph judge scripts, and **vLLM/SGLang** serving on borrowed **NVIDIA GB300** hardware.

---

## Non-Negotiable Data & Copyright Rules

Every token in Longhand's **post-training dataset delta** must be **100% legally clean** and **100% human-authored on target outputs**:

1. **Zero AI-generated or AI-polished target text.** Do not submit prose drafted, expanded, or "lightly smoothed" by any LLM. Submissions through the Dossier Writing Studio log in-browser revision telemetry; suspiciously pasted or flagged drafts undergo manual audit.
2. **Zero unauthorized copyrighted material.** Never upload scraped novels, paywalled Substacks/articles, Hollywood screenplays, shadow-library files, or `CC-BY-NC` / `CC-BY-ND` works. Only contribute:
   - Your own original writing / pre-Nov-2022 archives / rights-reverted works (`CC-BY-4.0` or `CC0-1.0`),
   - Whitelisted, jurisdiction-verified Public Domain works (including verified translator PD status), or
   - Verified `CC0` / `CC-BY` (Tier 1) or approved `CC-BY-SA` (Tier 2) sources.
3. **2% Per-Contributor Cap.** Individual contributor prose is capped at ~2% of the human-originals bucket and weighted by dev-pool blind reader ratings.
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
     "voice_ref_id": "ref-passage-id",
     "style_coordinates": {
       "density": "spare",
       "distance": "warm",
       "register": "spoken",
       "pacing": "propulsive"
     },
     "human_authorship_attestation": true
   }
   ```

---

## Governance & Workflow

- **Core Maintainer Ring (5–7 leads):** Owns dataset snapshot merges, eval gates, and GB300 burst scheduling.
- **Pilot First:** All workflows and the Blind Arena are dogfooded with **15–20 contributors** (plus the Phase-1 zero-GPU rubric sanity check) before opening to all 200.
- **Run Proposals:** Every GB300 burst requires a short PR in `rfcs/` naming the hypothesis (`H1`–`H7`), pinned `git_sha` + `hf_dataset_sha`, exact Axolotl config, estimated GPU-hours, and blind-eval ship gate.
- **Code License:** All code contributions are licensed under [Apache-2.0](./LICENSE).
