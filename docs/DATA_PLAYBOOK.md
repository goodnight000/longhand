# Longhand — Clean-Room Data Acquisition & Curation Playbook

> **Goal:** Acquire, author, audit, and clean **100% legally clean, 100% human-authored target prose** for Longhand's **post-training dataset delta**, matched directly to our production contract (`Claim-Addressable Research Dossier → Living Human Piece` across `script`, `essay`, `report`, and `fiction`).

*(Honest scope note: "100% legally clean" applies to **Longhand's post-training dataset delta**. Upstream open-weights base models carry undisclosed pretraining corpora; `Olmo-3.1-32B-Instruct-SFT` is included in our bake-off as a disclosed-pretraining control.)*

---

## 0. Non-Negotiable Data Laws

1. **Strict Human-Target Law (Zero Loopholes):** Every token receiving positive SFT loss (`loss_weight > 0`) MUST be **human-authored**.
   - **No** frontier-LLM prose targets, **no** synthetic REER `<think>` plans in v1, and **no** synthetic chat replay (`tulu-3` synthetic slices, `smoltalk`, `Dolci` excluded from v1 targets).
   - For any revision/edit training example, **mask all copied AI text to `0.0x` loss**.
   - LLMs operate strictly on the **input side** (extracting dry dossiers from human texts) or generating **baseline/candidate drafts** for human/judge comparison.
2. **No Hallucination-Inducing Training Pairs (Critical Faithfulness Fix!):**
   - **Run the Faithfulness Checker over our own SFT training set BEFORE training.** Drop or trim any nonfiction `(Dossier → Human Piece)` pair whose target asserts checkable facts missing from its dossier—otherwise SFT literally trains the model to fabricate details!
   - **No "sparse briefs" for nonfiction** (`script`, `essay`, `report`): never pair a 3-bullet brief with a 3,000-word fact-dense piece. Short briefs must map only to short pieces (or `fiction` where invention is explicitly permitted).
3. **Two-Tier License Boundary:**
   - **Tier 1 (Zero Copyleft):** Jurisdiction-verified Public Domain, `CC0-1.0`, `CC-BY-3.0/4.0`, `Apache-2.0`, `MIT`.
   - **Tier 2 (`CC-BY-SA-3.0/4.0`, standard open-weights practice):** Wikisource editorial layer, *The Public Domain Review*, SCP Wiki (`rating >= +50`). Tagged `tier: 2` so strict zero-SA builds can filter `tier == 1`.
   - **Hard Banlist:** Anything `CC-BY-NC*`, `CC-BY-ND*`, non-commercial clickthrough terms, scraped copyrighted books/Substacks/screenplays, shadow libraries, or datasets lacking upstream author grants.
4. **Strict Split & Pool Hygiene:** Keep every **writer, source work, dossier, and derived revision** inside the same split (`train` / `dev` / `sealed_test`), and maintain **three separate human pools** (training-label pool, dev eval pool, sealed-release pool).

---

## 1. Clean-Room Human Sources (Contemporary First — No "1925 or NGO Blog" Trap)

### 1.1 Contemporary Scripts, Essays, Reporting & Fiction

| Source Bucket | License | Target Modes | Rules & Notes |
| :--- | :--- | :--- | :--- |
| **Fresh-From-Dossier Collective Originals** | `CC-BY-4.0` / `CC0-1.0` (contributor CLA) | **`script`**, **`essay`**, **`report`**, **`fiction`** | **Highest-signal core gold.** Written fresh from a real claim-addressable Research Dossier *without seeing an AI draft* (zero structural slop inheritance). Realistic target: **500–1,500 vetted pieces** (pilot with 15–20 people first). Commission **two independent human drafts** on a subset of identical fresh briefs to prove multiple valid structures! |
| **Contributors' Pre-Nov-2022 Archived Writing** | `CC-BY-4.0` / `CC0-1.0` (author grant) | `script`, `essay`, `report`, `fiction` | Essays, newsletters, explainer scripts, and stories with **verifiable pre-Nov-2022 archive timestamps** (Wayback / Git / blog history) = cryptographic proof of zero AI assistance. |
| **Opt-In Creator Explainer Scripts & Approved Interviews** | Direct creator `CC-BY` / `CC0` consent | **`script`**, `report` | Real YouTube/documentary scripts and speaker-approved edited transcripts donated by creators. |
| **Rights-Reverted Author Backlists** | Direct author `CC-BY` / `CC0` donation | `fiction`, `report`, `essay` | Published writers donating out-of-print / rights-reverted stories and longform pieces. |
| **1931–1963 Unrenewed US Public Domain (Pulp SF & Noir)** | US Public Domain *(verified unrenewed on Gutenberg)* | `fiction` | Fixes the pre-1930 era gap with punchy mid-century dialogue and pacing. Curate via **editor whitelist** only; tag `pd_scope: "us_only"`. |
| **US Government Public Domain (WPA, NASA, Appellate Opinions)** | US Public Domain (`17 U.S.C. § 105`) | `report`, `script`, `essay`, `fiction` | **WPA Federal Writers' Project life histories** & **NASA oral histories** deliver vivid American spoken cadence without noisy ASR; landmark **appellate opinions** deliver razor-sharp legal/analytical prose. |
| **Verified `CC0` / `CC-BY` Contemporary Essays** | **Gwern.net** (`CC0`), **Global Voices** (`CC-BY-3.0`), **EFF Deeplinks** (`CC-BY-4.0`), **Our World in Data** (`CC-BY-4.0`), **PLOS/eLife/Distill.pub** perspectives (`CC-BY-4.0`) | `essay`, `report` | Strip academic tables/methods boilerplate; keep narrative/synthesis essays only. |
| **Tier 2 Contemporary (`CC-BY-SA`)** | ***The Public Domain Review*** (`CC-BY-SA-3.0`), **SCP Wiki** (`rating >= +50`, `CC-BY-SA-3.0`), `wikimedia/wikisource` | `essay`, `fiction`, `report` | **NOTE:** We **exclude Wikipedia Featured Articles from voice targets**—encyclopedia neutrality is the exact "committee neutrality" our rubric rejects! |

### 1.2 Curated Public-Domain Literature & Stage Plays (Whitelist Only!)
- **Primary Source:** **Standard Ebooks** (`github.com/standardebooks`, `CC0-1.0` formatting + US PD texts; build scripts are GPLv3, text corpus is PD/CC0)—human-proofread XHTML, **#1 deduplication priority** over Gutenberg and `PleIAs/common_corpus`.
- **PD Stage Plays** (Chekhov, Ibsen, Shaw, Wilde, 1920s Eugene O'Neill, Susan Glaspell, Noël Coward) for dramatic dialogue subtext.
- **Safeguards:**
  - **Editor-curated works whitelist only** (no blind date buckets full of potboilers/slurs) and **NO 4× upsampling** (prevents verbatim memorization; run an automated **regurgitation probe** on every checkpoint).
  - **Strict Jurisdiction & Translator Audit:** Verify both US & EU/UK PD status *and* translator copyright explicitly (e.g., **exclude George Orwell** from US-hosted builds—still US-copyrighted until 2029–2045; verify translator PD dates on translated works like Kafka). Segregate `pd_scope: "global"` from `"us_only"` cleanly.

### 1.3 Explicit Banlist (Excluded Sources)
- **`SAA-Lab/LitBench-Train`** (MIT covers repo code, not Reddit users' story copyrights; takedown clause).
- **`PleIAs/YouTube-Commons`** (noisy ASR transcripts + unverifiable uploader CC-BY claims).
- **`institutional/institutional-books-1.0`** (Harvard IDI non-commercial Early-Access Terms).
- **`deepmind/pg19`** (`<DW>` token corruption + pre-1919 cutoff).
- **`Salesforce/wikitext`** (`<unk>` and broken `@-@` hyphens) & **Wikipedia Featured Articles** (neutral encyclopedia voice).
- **`LiteraryTaste`, `no_robots`, OpenStax, Doctorow/Watts ebooks** (`CC-BY-NC*`); ***Aeon*, *The Conversation*, *ProPublica*, *TED*** (`CC-BY-ND*`); ***Works in Progress*, IMSDB, Cornell Movie-Dialogs** (proprietary/copyrighted).

---

## 2. Production-Shaped Dossiers & Layer 2 Judge Data

### Pipeline A: Production-Shaped Reverse-Extracted Dossiers (Layer 1 SFT)
Reverse-extracted dossiers leak which facts mattered and their exact order if built naively. Make them **production-shaped**:
1. Extract structured **claim-addressable `Research Dossiers`** (`id`, `text`, `attribution`, `modality`, `priority`) using an open-weights model on the input side only, plus attach **1–2 real voice reference passages** from the same author/style bucket.
2. **Anti-Leakage & Realism Transforms:**
   - Reject >5% 4-gram overlap with target prose (excluding exact quotes/proper nouns).
   - **Shuffle claim order**, **omit pre-baked beat outlines in ~60–70% of examples**, and **inject 30–50% relevant unused `available` facts** (so Longhand learns **Selection & Proportion**, not blind encyclopedia dumping!).
   - **Run the Faithfulness Checker over every nonfiction pair** and drop/trim pairs with ungrounded target facts.
   - **Always evaluate fresh-from-dossier and reverse-extracted test pairs separately.**

### Pipeline B: Contributor Fresh-From-Dossier Sprints (Layer 1 Gold)
- Contributors write fresh in the **Dossier Writing Studio** (in-browser editor with **revision telemetry**, no blind paste) *without seeing an AI draft*.
- **~2% per-contributor token cap** so no single volunteer becomes the house voice; weight volunteer prose by **dev-pool blind reader ratings** (never sealed-release readers!).

### Pipeline C: Layer 2 Writing-Quality Judge Data *(Gated Experiment — ≤1,000 Tokens!)*
Only scale if the Phase-2 **human-editor check** (having a human editor pick the best of 4 accurate drafts beats draft #1 with cold readers) proves paragraph reranking is worth building:
- **Unit of text:** **≤1,000-token passages** (fits comfortably inside `ModernBERT-Large` with a mode tag + reference context—never truncating a 6,000-word piece!).
- **High-density label sources (10–20× more labels per session than whole-piece edits):**
  1. **Span-level revision telemetry** from the Dossier Writing Studio (early awkward paragraph → polished final paragraph by the same human writer).
  2. **~1,000 surgical expert paragraph edits** of *our own SFT model's* drafts across `script`, `essay`, `report`, and `fiction` (plus license-checked warm-start from Paper #1's released WQRM/LAMP if compatible).
  3. **Same-model, same-dossier passage pairs** + Arena *"got confused / stopped reading here"* highlights.
- **NO naive `10.0`-scored classic anchors** (teaching `10.0` classic vs. `5.0` AI creates an era/typography detector instead of a same-model craft ranker; use human anchors anonymously in blind comparisons instead).

---

## 3. Consistent Dataset Sizes (v0.1 & v1.0)

- **Pilot `dataset-v0.1` (Phase 2 — 500–1,000 examples, ~5M–10M train tokens @ ~5k tok/ex):**
  - 30% Fresh-from-dossier human originals (pilot 15–20 contributors, all 4 modes)
  - 70% Faithfulness-cleaned, production-shaped clean-room `Dossier → Prose`
  - Plus Burst #1 ablation (`0%` vs. `10%` strictly human `OpenAssistant/oasst2` + surgical edits for H7) and H1 Arm B (`+4,500` bulk clean-room examples).
- **Flagship `dataset-v1.0` (Phase 5 — 10,000–15,000 examples, ~100M–150M train tokens, 2 epochs):**
  - **500–1,500** top-rated Fresh-From-Dossier originals + pre-Nov-2022 contributor archives + donated backlists
  - **9,000–13,500** faithfulness-cleaned, production-shaped clean-room `Dossier → Prose` across all 4 modes
  - Optional `0%` or `10%` human-only replay (decided by H7). **No CPT in v1.**

---

## 4. Automated Intake & Filtering (`datatrove` + Audits)

1. **Mandatory Provenance Manifest (Parquet):** `{doc_id, sha256, author_or_origin, source_repo, license_spdx, tier, pub_year, author_death_year, translator_death_year, pd_scope, mode, voice_ref_id, style_coordinates, human_authorship_attestation}`.
2. **Heuristic Cleaning (`huggingface/datatrove`):** `LanguageFilter` (`en >= 0.85`), `GopherRepetitionFilter`, novel-adapted `GopherQualityFilter` (`min_doc_words=150`, `max_doc_words=250_000`). Route `FineWebQualityFilter` **only** to web essays (bypass on fiction/scripts/plays); **never** run `fineweb-edu-classifier` on fiction/scripts/plays.
3. **Priority-Ordered MinHash LSH Dedup:** `Standard Ebooks > Vetted Collective Originals > Curated Wikisource > Clean Gutenberg > PleIAs/common_corpus`.
4. **Diagnostic Slop Audit (Never a Hard Rejection Cutoff):** Use `slop-forensics` strictly as a manual-audit flag (`> 15` or abnormal cliché density) alongside in-browser revision telemetry.
5. **PII, Decontamination & Regurgitation:** Run `presidio` PII scrubbing strictly on web/chat slices (never NER person-name scrubbing on fiction/reporting). Exact 13-gram & 50-char decontamination against all Arena & sealed-holdout dossiers, plus automated **regurgitation probes** against whitelisted PD classics on every checkpoint.
