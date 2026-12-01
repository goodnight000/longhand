# Contributing to Longhand

Welcome! You don't need to know Git or machine learning to make a huge impact here—some of our highest-leverage contributions come from writers, editors, and careful readers.

---

## Ways to Contribute

### 1. Readers & Evaluators (Zero Setup)
- Rate blind A/B model outputs in the Blind Arena (coming in Phase 0).
- Complete the 10-item **"Spot the Slop"** calibration check to qualify as a Trusted Editor/Reviewer.
- Red-team checkpoints by finding prompts that trigger clichés, sycophancy, moralizing, or voice collapse.

### 2. Writers & Editors (Editorial & Taste Pod)
- **De-Slop Surgery:** Take flat LLM drafts, annotate the specific AI tells, write a short craft critique, and surgically rewrite the passage into authentic human prose.
- **Original Human Prose:** Contribute original short fiction, essays, dialogue scenes, or editorial revisions tagged by voice/register (*spare/minimalist*, *lyrical*, *sardonic*, *journalistic*, *dramatic dialogue*, etc.).
- **Editorial Review:** Help vet incoming prose submissions for craft, voice specificity, and zero synthetic bleed.

### 3. Engineers & Researchers (Data, Training, & Eval Pods)
- Build and maintain the data pipeline (`slop-forensics` intake gate, MinHash deduplication, backtranslation, provenance validators).
- Maintain pinned Axolotl/Unsloth/FTPO configs and reproducible cloud launch scripts.
- Run automated evaluations (Slop Score, MTLD, gzip compression, cross-rollout diversity, EQ-Bench CW v3).

---

## Non-Negotiable Data & Copyright Rules

Because Longhand ships **public open-weights models and open datasets**, every data contribution must be **100% legally clean** and **100% human-written on target tokens**:

1. **Zero AI-generated target text.** Do not submit prose drafted or "lightly polished" by ChatGPT, Claude, Gemini, or any other LLM as human target text.
2. **Zero unauthorized copyrighted material.** Do not upload scraped novels, paywalled articles/Substacks, or files from shadow libraries. Only submit:
   - Your own original writing / rewrites / critiques (licensed under `CC-BY-4.0` or `CC0`),
   - Verified Public Domain works, or
   - Verified `CC0` / `CC-BY` works with explicit source links.
3. **Mandatory Provenance Manifest.** Every dataset shard or intake submission must include:
   ```json
   {
     "source_id": "unique-id",
     "author_or_origin": "contributor handle or public-domain source",
     "license": "CC-BY-4.0 | CC0 | Public-Domain",
     "provenance_tier": "original_contributor | human_rewrite | public_domain | cc_by",
     "year": 2026,
     "voice_tags": ["spare", "dry-humor"],
     "human_authorship_attestation": true,
     "slop_score": null
   }
   ```
   Submissions missing provenance fields or failing automated `slop-forensics` / deduplication checks will not be merged into training snapshots.

---

## Governance & Workflow

- **Core Maintainer Ring (5–7 leads):** Owns dataset snapshot merges, eval gates, and flagship GPU budget approval so decisions stay fast and coherent.
- **Small Sanity Runs:** Self-serve on `12B` sandbox checkpoints—log every run with its `git_sha`, `hf_dataset_rev`, and `base_model_rev`.
- **Flagship Runs:** Open a short Run Proposal PR in `rfcs/` stating your hypothesis, pinned dataset revision, estimated GPU cost, and target eval gate.
- **Code License:** All code contributions are licensed under [Apache-2.0](./LICENSE).
