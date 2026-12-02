# Longhand — Clean-Room Data Acquisition & Curation Playbook

> **Goal:** Acquire, author, audit, and mix **100% legally clean, 100% human-authored target prose** for our post-training dataset delta—aligned directly to Longhand's production task (**`Research Dossier → Living Human Piece`** across `script`, `essay`, `report`, and `fiction`).

*(Honest scope note: "100% legally clean" governs **Longhand's post-training dataset delta**. Upstream open-weights base models carry undisclosed pretraining corpora; we include `Olmo-3.1-32B-Instruct-SFT` in our bake-off as a disclosed-pretraining control.)*

---

## 0. Non-Negotiable Data Laws

1. **The Strict Human-Target Law (Zero Loopholes):** Every token receiving positive SFT loss (`loss_weight > 0`) in our post-training mix MUST be **human-authored**.
   - **No** frontier-LLM prose targets.
   - **No** synthetic REER `<think>` plans in v1 (cut from v1 because positive loss on synthetic plans breaks this rule and injects schematic prose).
   - **No** synthetic chat replay datasets (`personahub_ifdata`, `smol-constraints`, `systemchats`, `Dolci` are excluded from v1 targets; we test `0%` vs. `10%` strictly human-only replay instead).
   - LLMs are allowed **only** on the *input side* (extracting dry, unstyled Research Dossiers from human texts) or generating *baseline/rejected* drafts for blind comparison.
2. **Two-Tier License Boundary:**
   - **Tier 1 (Zero Copyleft):** Verified Public Domain (with explicit jurisdiction tag), `CC0-1.0`, `CC-BY-3.0/4.0`, `Apache-2.0`, `MIT`.
   - **Tier 2 (`CC-BY-SA-3.0/4.0`, standard open-weights practice):** Wikipedia Featured/Good articles, Wikisource editorial layer, *The Public Domain Review*, SCP Wiki. Tagged `tier: 2` so strict zero-SA builds can filter `tier == 1` in one line.
   - **Hard Banlist (Never Ingest):** Anything `CC-BY-NC*`, `CC-BY-ND*`, non-commercial clickthrough terms, scraped copyrighted books/Substacks/screenplays, shadow libraries, or datasets whose upstream content lacks a license grant from the authors.
3. **Strict Split Hygiene:** Keep every **writer, source work, and all derived artifacts** strictly inside the same split (`train` vs. `val` vs. `sealed_test`) so nothing leaks across evaluation boundaries.

---

## 1. Clean-Room Human Data Sources (With Legal & Quality Traps Removed)

### 1.1 Contemporary Fiction, Essays, Reporting & Spoken Scripts (Solving the "1925 or NGO Blog" Problem)

| Source Bucket | License | Target Modes | Why It's Gold & Exact Rules |
| :--- | :--- | :--- | :--- |
| **Fresh-From-Dossier Collective Originals** *(Contributors writing fresh from Research Dossiers)* | `CC-BY-4.0` / `CC0-1.0` (contributor CLA) | **`script`**, **`essay`**, **`report`**, **`fiction`** | **Highest-leverage contemporary source.** Directly matches production `Dossier → Prose`, covers modern spoken explainer scripts and modern fiction, and has zero copyright ambiguity. Realistic season target: **500–1,500 vetted pieces** (pilot with 15–20 people first). |
| **Contributors' Pre-Nov-2022 Archived Writing** | `CC-BY-4.0` / `CC0-1.0` (author grant) | `essay`, `script`, `fiction`, `report` | Published blog posts, video scripts, newsletters, and stories with **verifiable pre-Nov-2022 timestamps** (Wayback Machine / Git / blog archives) = cryptographic proof of zero LLM assistance! |
| **Rights-Reverted Author Backlists** | Direct author `CC-BY` / `CC0` donation | `fiction`, `report`, `essay` | Published authors donating out-of-print or rights-reverted stories/articles under clean open licenses. |
| **1931–1963 Unrenewed US Public Domain (Pulp SF, Noir & Mid-Century Fiction)** | US Public Domain *(verified unrenewed on Gutenberg)* | `fiction` | Fixes the pre-1930 era gap with punchy, mid-century modern dialogue, pacing, and genre fiction. Tag `pd_scope: "us_only"` and curate by **editor whitelist** (not bulk scrape). |
| **US Government Public Domain (WPA, NASA, Appellate Opinions)** | US Public Domain (`17 U.S.C. § 105`) | `report`, `script`, `essay`, `fiction` | **WPA Federal Writers' Project life histories** & **NASA oral histories** deliver real, vivid American spoken voice and narrative testimony without ASR transcript noise; landmark **appellate opinions** deliver razor-sharp analytical argument & synthesis. |
| **Opt-In Approved Interviews & Creator Scripts** | Direct creator `CC-BY` / `CC0` consent | `script`, `report` | Real YouTube/documentary explainer scripts and speaker-approved edited interview transcripts donated by creators in/around the collective. |
| **Verified `CC0` / `CC-BY` Contemporary Essays** | **Gwern.net** (`CC0`), **Global Voices** (`CC-BY-3.0`), **EFF Deeplinks** (`CC-BY-4.0`), **Our World in Data** (`CC-BY-4.0`), **PLOS / eLife / Distill.pub** perspectives (`CC-BY-4.0`) | `essay`, `report` | Clean contemporary analytical prose. Strip academic methods/tables; keep narrative/synthesis essays only. |
| **Tier 2 Contemporary (`CC-BY-SA`)** | **Wikipedia Featured (~6.7k) & Good (~40k) Articles** (raw `wikimedia/wikipedia` dump), ***The Public Domain Review*** (`CC-BY-SA-3.0`), **SCP Wiki** (`rating >= +50`, `CC-BY-SA-3.0`) | `report`, `essay`, `fiction` | High-craft contemporary essays, crisp neutral exposition, and modern weird/sci-fi/epistolary fiction. *(Skip `Salesforce/wikitext`—contains `<unk>` and broken `@-@` hyphenation.)* |

### 1.2 Curated Public-Domain Literature & Stage Plays (Whitelist Only—No Blind Era Buckets!)

- **Primary Source: Standard Ebooks** (`github.com/standardebooks`, `CC0-1.0` formatting + US PD texts; *note: build code is GPLv3, text corpus is PD/CC0*). Human-proofread semantic XHTML, zero OCR noise, **#1 deduplication priority** over Gutenberg and `PleIAs/common_corpus`.
- **Stage Plays for Dialogue Subtext:** Curated PD plays via Standard Ebooks / `wikimedia/wikisource` (Chekhov, Ibsen, Shaw, Wilde, 1920s Eugene O'Neill, Susan Glaspell, Noël Coward).
- **Two Crucial Safeguards (Fixing Bulk PD Traps):**
  1. **Editor-Curated Works Whitelist (No Blind Date Quotas):** A blind 1900–1930 date bucket fills with forgotten potboilers and period slurs. Curate an explicit whitelist of high-craft modernists, noir, essays, and plays—and **do NOT 4× upsample** canonical books (4× upsampling over 2–3 epochs causes verbatim regurgitation of *The Great Gatsby*; run an automated regurgitation probe on every checkpoint!).
  2. **Strict Jurisdiction & Translator Audit:** Never infer global PD solely from author death year:
     - Example: **George Orwell** (d. 1950) is PD in the EU/UK, **but still under US copyright until 2029–2045** → exclude from US-hosted builds!
     - Example: **Franz Kafka** in English often carries **translator copyright** (Edwin & Willa Muir) → verify translator PD status explicitly before whitelisting.
     - Tag every PD work `{pub_year, author_death_year, translator_death_year, pd_scope: "global" | "us_only"}` and maintain a single clear policy: **public global dataset snapshots (`v1.0`) include `pd_scope == "global"` (or explicitly segregated US-only shards with legal notice).**

### 1.3 Explicit Legal & Quality Banlist (Sources We Deliberately EXCLUDE)

| Excluded Source | Exact Reason Excluded |
| :--- | :--- |
| **`SAA-Lab/LitBench-Train`** | HF repo's MIT label covers code/metadata, **not** Reddit users' story copyrights (card explicitly offers author takedowns). Hold out of public training shards. |
| **`PleIAs/YouTube-Commons`** | Mostly noisy ASR transcripts (not written dialogue), and an uploader's CC-BY click cannot clear guests reading copyrighted books/articles. Replaced by PD plays + WPA/NASA oral histories + opt-in creator transcripts. |
| **`institutional/institutional-books-1.0`** *(Harvard IDI)* | Early-Access Terms restrict use to **non-commercial/research** unless Harvard IDI grants written commercial clearance. |
| **`deepmind/pg19`** | Replaces Ofcom-flagged words with literal **`<DW>` tokens** and cuts off pre-1919. |
| **`LiteraryTaste` / `no_robots` / OpenStax / Doctorow & Watts ebooks** | `CC-BY-NC*` (NonCommercial). |
| ***Aeon*, *The Conversation*, *ProPublica*, *TED*** | `CC-BY-ND*` (No Derivatives) or `CC-BY-NC-ND`. |
| ***Works in Progress*, IMSDB, Cornell Movie-Dialogs** | Proprietary copyrighted works / Hollywood screenplays. |

---

## 2. Turning Raw Human Writing Into `Research Dossier → Prose` Training Pairs

Because Longhand's production job is **taking a verified Research Dossier from an upstream frontier model and writing it up**, reverse-engineering dossiers from great human prose matches production 1-to-1:

### Pipeline A: Dry Dossier Extraction (Input-Side Only)
1. Split whitelisted long works strictly on scene/section boundaries (**600–2,500 words** for scenes; full essays/scripts/short stories up to **6,000 words**).
2. Use an open-weights model (`Qwen3-32B` / `GLM-5.3-Flash`) strictly on the **input side** to extract a **dry, unstyled `Research Dossier`** matching [rubrics/WHAT_GOOD_MEANS.md](./rubrics/WHAT_GOOD_MEANS.md): `mode`, `style_coordinates`, `verified_facts_and_quotes`, `core_tension_or_thesis`, `caveats`, and optional `beats_and_visuals`.
3. **Anti-Leakage & Variety Rules:**
   - **Zero phrasing leakage:** Reject any extracted dossier with **>5% 4-gram overlap** with the human target (excluding exact attributed quotes and proper nouns).
   - **Vary dossier density:** Mix **60% full Research Dossiers** (matching production handoff), **25% sparse/thin briefs** (3–5 bullets, so the model doesn't collapse on shorter user briefs), and **15% localized surgical-edit pairs** (*"Revise paragraph 4 to cut the throat-clearing without changing the rest"*).
   - **Compute SFT loss strictly on the human target (`1.0x`), masking the entire dossier input to `0.0x`.**

### Pipeline B: Contributor "Fresh-From-Dossier" Sprints (Zero Structural Slop!)
We explicitly **do NOT** ask contributors to rewrite AI drafts as our primary SFT data—rewriting an AI draft inherits the AI's underlying beat-sheet skeleton and tidy ending. Instead:
1. Give **1–2 contributors** a real **Research Dossier** inside the **Dossier Writing Studio** (in-browser editor with revision telemetry—no blind paste!).
2. Contributors write the finished `script`, `essay`, `report`, or `fiction` **fresh from the dossier without seeing any AI draft**. *(Optional: separately collect an editor's brief critique of a model draft strictly for evaluation diagnostics and rejected-side pairs.)*
3. **Anti-Domination & Quality Weighting:**
   - Enforce a **~2% per-contributor token cap** so no single prolific volunteer becomes the house voice.
   - Do **not** blindly upsample volunteer prose 2–3×; weight volunteer pieces by **blind reader ratings** from held-out readers so genuinely strong writing rises to the top while workshop-grade drafts stay out of Gold.

### Pipeline C: General Replay Policy (Testing 0% vs. 10% Strictly Human Replay)
- To keep our **100% human-target law** unbroken, we exclude synthetic replay datasets (`tulu-3` synthetic slices, `smoltalk`, `Dolci`).
- On `GLM-5.3-Flash` (already strongly instruction-tuned), our default hypothesis (**H7**) is **0% general chat replay** (100% pure human `Dossier → Prose` + human surgical edits), tested in Burst #1 against **10% strictly human-written replay** (`OpenAssistant/oasst2` high-quality English turns + human editorial revisions).

---

## 3. Consistent Target Mixes (No Contradictory Numbers)

- **Pilot `dataset-v0.1` (Phase 2 — 500–1,000 examples, ~3M–5M train tokens):**
  - 30% Fresh-from-dossier human originals (pilot 15–20 contributors, across all 4 modes)
  - 60% Curated clean-room Dossier → Human Prose (balanced across `script`, `essay`, `report`, `fiction`)
  - 10% Human surgical-edit trajectories (or `0%` vs `10%` `oasst2` replay ablation for H7)
- **Flagship `dataset-v1.0` (Phase 5 — 10,000–20,000 examples, ~50M–100M train tokens, 2 epochs):**
  - **500–1,500** top-rated Fresh-From-Dossier human originals + contributor pre-Nov-2022 archives + donated backlists
  - **8,000–18,000** curated clean-room Dossier → Human Prose across `essay`, `report`, `script`, and curated `fiction` (including 1931–1963 unrenewed PD + WPA/NASA + Standard Ebooks whitelist)
  - Optional `0%` or `10%` human-only replay (determined by H7 bake-off result)
  - **No CPT in v1.**
- **Optional Preference Stage (Phase 6 — ONLY if blind held-out readers beat SFT alone!):**
  - **2,000–5,000 length-matched, on-policy model-vs-model pairs** ranked by held-out Blind Arena readers (never auto-declaring human rewrites as "Chosen", which teaches superficial length/typography shortcuts!).

---

## 4. Automated Filtering & Intake Pipeline (`datatrove` + Audits)

1. **Mandatory Provenance Manifest (Parquet):** Every record carries `{doc_id, sha256, author_or_origin, source_repo, license_spdx, tier, pub_year, author_death_year, translator_death_year, pd_scope, mode, style_coordinates, human_authorship_attestation}`. Missing fields = auto-rejected.
2. **Heuristic Cleaning (`huggingface/datatrove`):**
   - `LanguageFilter` (`fasttext` `lid.176.bin`, `en >= 0.85`), `GopherRepetitionFilter`, novel-adapted `GopherQualityFilter` (`min_doc_words=150`, `max_doc_words=250_000`).
   - **Route `FineWebQualityFilter` ONLY to web essays**—bypass on fiction, scripts, and plays (terse dialogue breaks `short_lines_ratio`).
   - **NEVER run `fineweb-edu-classifier` on fiction, scripts, or plays** (scores novels `0–1`).
3. **Priority-Ordered Deduplication (`datatrove` MinHash LSH, 5-gram, ~0.75–0.80 Jaccard):**
   `Standard Ebooks > Vetted Collective Originals > Curated Wikisource > Clean Gutenberg > PleIAs/common_corpus`
4. **Diagnostic Slop Audit (Not a Hard Rejection Cutoff!):**
   - Natural human writing averages ~10.4 on `slop-score` with wide variance—so we do **not** auto-reject human prose at `< 10`.
   - Use `slop-forensics` strictly as a **diagnostic audit flag** (trigger manual editor review if `slop_score > 15` or abnormal cliché/contrast density) alongside in-browser revision telemetry.
5. **PII, Eval Decontamination & Regurgitation Checks:**
   - Restrict `microsoft/presidio` / `datatrove` PII scrubbing strictly to contemporary web/chat slices (**never** run NER person-name scrubbing on fiction/history/reporting).
   - Exact **13-gram** and **50-char** decontamination against all 300+ Arena dossiers, the sealed holdout set, and `m-a-p/Writing-Preference-Bench` (held-out eval only).
   - Run an automated **regurgitation probe** on every checkpoint against whitelisted PD classics to verify zero memorization.
