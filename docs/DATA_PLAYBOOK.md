# Longhand — Data Acquisition & Curation Playbook

> **Goal:** Acquire, clean, transform, and mix **100% legally clean, Apache-2.0-compatible, human-authored literary data** with zero synthetic target slop—built for a ~200-person open-source collective.

---

## 0. Governance Rules (Lock Before Ingesting a Single Byte)

1. **Two-Tier License Boundary:**
   - **Tier 1 (Zero Copyleft):** Public Domain (PD), `CC0-1.0`, `CC-BY-3.0/4.0`, `Apache-2.0`, `MIT`, `ODC-BY-1.0`. Zero commercial ambiguity.
   - **Tier 2 (ShareAlike-Permissive — Standard Open-Weights Practice):** `CC-BY-SA-3.0/4.0` (Wikipedia, Wikisource editorial layer, *The Public Domain Review*, SCP Wiki, `databricks-dolly-15k`). Included by most Apache-2.0 open-weight releases (OLMo, SmolLM, Pythia) with full attribution manifests; easily toggled off via `tier == 1` filtering if strict zero-SA policy is desired.
   - **Hard Banlist (Never Ingest):** Anything `CC-BY-NC*`, `CC-BY-ND*`, non-commercial clickthrough datasets, scraped copyrighted books/screenplays, or shadow libraries.
2. **The Cardinal Anti-Slop Law:** An LLM may **never** author final creative prose target tokens (`assistant` outputs). LLMs are restricted strictly to:
   - the **input side** (Instruction Backtranslation),
   - the **latent planning side** (REER search validated against human target perplexity), or
   - the **rejected side** (on-policy flat drafts handed to humans for De-Slop Surgery).

---

## 1. Clean-Room Human Corpora: Exact Sources, Traps & Filters

### 1.1 Public Domain & Historical Books

| Source / Exact Repo ID | Scale | License | Practical Gotchas & Filtering Rules |
| :--- | :--- | :--- | :--- |
| **Standard Ebooks** (`github.com/standardebooks` + `standardebooks/tools`) | ~1,000+ meticulously proofread works (~100M–150M pristine tokens) | **CC0-1.0** (editorial/formatting) + US PD texts *(note: build scripts are GPLv3; text corpus is PD/CC0)* | **#1 gold-standard literary seed & #1 dedup priority.** Semantic XHTML, modernized typography/quotes, human-proofread, zero OCR noise, zero Gutenberg boilerplate. Parse `.xhtml` + `content.opf` directly; strip `colophon`, `imprint`, `titlepage`, `uncopyright`, `endnotes`. |
| **`PleIAs/common_corpus`** (esp. `OpenCulture` & **`PleIAs/English-PD`**) | ~2.27T tokens total (`OpenCulture` ~886B–967B) | Public Domain + permissive open licenses (document-level provenance) | **Best bulk clean-room backbone.** Contains PD books, historical newspapers, and Wikisource. Heavy 19th-c. OCR noise mixed in—filter strictly by `language == 'en'`, OCR perplexity band-pass, and our Era/Register classifier to purge almanacs/sermons/legal treatises. |
| **Fresh Project Gutenberg** (`manu/project_gutenberg` or Gutenberg RDF mirror) | ~70,000+ books | Public Domain | Strip `*** START/END OF PROJECT GUTENBERG ***` boilerplate and deduplicate strictly *beneath* Standard Ebooks. |
| **TRAP — `deepmind/pg19`** | ~1.98B words | `Apache-2.0` + PD | **SKIP `pg19`.** Two fatal defects: (1) replaces Ofcom-flagged words with literal **`<DW>` tokens** (corrupting literary diction/dialogue), and (2) cuts off **pre-1919**, missing the entire 1920–1930 Modernist revolution. |
| **LEGAL TRAP — `institutional/institutional-books-1.0`** (Harvard IDI) | 983K volumes (~242B tokens) | Underlying texts PD & metadata `CC0-1.0`, **but IDI Early-Access Terms restrict use to non-commercial / research** | **DO NOT blindly ingest for Apache-2.0 commercial weights** unless Harvard IDI grants explicit written commercial clearance. Pull PD books from Standard Ebooks + Gutenberg + `PleIAs/English-PD` instead. |

#### Defeating Victorian Archaism: The 1900–1930 Modernist Window
19th-century prose teaches bloated clauses, omniscient moralizing, and *"pray tell"* dialogue. **1900–1930** is the birth of lean, psychological modern prose: spare syntax, hardboiled dialogue, interiority, and subtext.
- **US Public Domain Day 2026 (Jan 1, 2026):** All works published **≤ 1930** are US Public Domain—unlocking Hemingway (*The Sun Also Rises* 1926, *A Farewell to Arms* 1929), Fitzgerald (*The Great Gatsby* 1925), Woolf (*Mrs Dalloway* 1925, *To the Lighthouse* 1927), Joyce (*Dubliners* 1914, *Ulysses* 1922), Faulkner (*The Sound and the Fury* 1929, *As I Lay Dying* 1930), Dashiell Hammett (*The Maltese Falcon* 1930), Nella Larsen (*Passing* 1929), Agatha Christie (*The Murder at the Vicarage* 1930), Evelyn Waugh (*Vile Bodies* 1930), John Dos Passos (*The 42nd Parallel* 1930), Langston Hughes (*Not Without Laughter* 1930), Katherine Mansfield, Kafka, and Chekhov.
- **Global vs. US-Only PD Tagging:** In 2026, EU/UK life+70 PD covers authors deceased **≤ 1955** (Woolf, Joyce, Fitzgerald, Orwell, Mansfield, Kafka, Wharton = `pd_scope: "global"`). Authors deceased after 1955 with ≤ 1930 works (Hemingway, Faulkner, Hammett, Christie) are tagged `pd_scope: "us_only"`. Tag every record with `{pub_year, author_death_year, pd_scope}` from `content.opf` / Gutenberg RDF + Wikidata.
- **Sampling Quotas:** Upsample **1900–1930 prose 4×**, cap **1850–1899** at **≤ 15%** of book tokens, and drop pre-1830 archaic spelling unless explicitly tagged as historical register.

### 1.2 Contemporary Essays, Dialogue & Spoken Cadence

**Verified Clean Sources:**
- **Tier 1 (`CC0` / `CC-BY` / PD):**
  - **Gwern.net** (`CC0-1.0`) — Long-form analytical, literary, and cultural essays with distinct human voice.
  - **Global Voices** (`CC-BY-3.0`) — International narrative journalism and human-interest essays across diverse voices.
  - **EFF Deeplinks** (`CC-BY-4.0`) — Sharp contemporary argumentative essays.
  - **Our World in Data** (`CC-BY-4.0`) — High-clarity explanatory non-fiction (strip data-table boilerplate).
  - **PLOS / eLife / Distill.pub** (`CC-BY-4.0` via OpenAlex / `common_corpus` OpenScience) — Filter strictly to essays/perspectives/introductions, never methods/stats tables.
  - **`PleIAs/YouTube-Commons`** (`CC-BY-4.0`, ~30B–45B words, ~71% English) — **Secret weapon for natural spoken dialogue & cadence** (interruptions, rhythm, humor, oral storytelling). Filter strictly to `original_language == 'en'`, drop auto-translated captions, keep interviews/storytelling podcasts/panels via quality classifier, and apply lightweight punctuation restoration without rewriting words.
  - **PD Stage Plays** (Standard Ebooks + `wikimedia/wikisource` PD subset: Chekhov, Ibsen, Shaw, Wilde, 1920s Eugene O'Neill, Susan Glaspell, Noël Coward) — Pure dramatic subtext and rhythm.
- **Tier 2 (`CC-BY-SA` — if approved under standard open-weights SA policy):**
  - **Wikipedia Featured & Good Articles** (raw **`wikimedia/wikipedia`** dump, ~6.7k Featured + ~40k Good articles). *Trap:* Never use tokenized `Salesforce/wikitext` (`<unk>` tokens & broken `@-@` hyphenation).
  - **`wikimedia/wikisource`** — Historical essays, letters, memoirs, speeches, and plays.
  - **The Public Domain Review** (`CC-BY-SA-3.0`) — High-craft contemporary cultural/historical essays.
  - **SCP Wiki** (`CC-BY-SA-3.0`) — Contemporary weird fiction, horror, sci-fi, interviews, epistolary tales (filter to community rating `>= +50`).

**Explicit Legal Traps (DO NOT Ingest):**
- *Aeon* & *The Conversation* (`CC-BY-ND` — No Derivatives)
- *Works in Progress* (Stripe Press — proprietary copyright)
- *OpenStax* (`CC-BY-NC-SA-4.0` — NonCommercial)
- *ProPublica*, *The Markup*, *TED* (`CC-BY-NC-ND`)
- Cornell Movie-Dialogs / IMSDB / ScriptBase (copyrighted Hollywood screenplays)
- Free ebooks by Cory Doctorow / Peter Watts / Brandon Sanderson (`CC-BY-NC-*`)

### 1.3 Open Literary Preference & Eval Datasets

| Repo ID | Size | License | Role |
| :--- | :--- | :--- | :--- |
| **`SAA-Lab/LitBench-Train`** | 43,827 human pairs (`r/WritingPrompts`) | `MIT` | Auxiliary RM/DPO only (filter upvote margin `>= 3x`, chosen length `>= 400` words, `slop_score < 12`). Never use for SFT. Hold out `LitBench-Test` strictly for eval. |
| **`m-a-p/Writing-Preference-Bench`** | 1,800 pairs (1,200 EN / 600 ZH; 8 genres) | `Apache-2.0` on HF card | **Held-out eval & RM validation ONLY.** Do not train on it. |
| **`m-a-p/DeepWriting-20K`** | 20,000 REER trajectories | Audit upstream provenance | Use as algorithmic blueprint; run REER ourselves on our own clean-room human corpus. |
| **`LiteraryTaste`** | Reader preference pairs | `CC-BY-NC-SA-4.0` | **EXCLUDE from training** (NonCommercial). |

---

## 2. Manufacturing SFT & Preference Data Without Synthetic Target Slop

### 2.1 Pipeline A: Clean-Room Instruction Backtranslation
Turn 50k–150k human scenes, short stories, essays, and plays ($y$) into `(instruction x, human target y)` pairs using an **open-weights Apache-2.0 model locally** (`Qwen/Qwen3-32B`, `Qwen/Qwen3.8-27B`, or `allenai/Olmo-3-32B` via vLLM) so even input-side generation stays ToS-clean.

1. **Scene-Boundary Chunking:** Split novels on `<section>` / scene breaks (`* * *`) into **600–2,500-word scenes** (and full short stories/essays up to 6,000 words). Never chop mid-paragraph.
2. **6-Archetype Prompt Taxonomy:**
   - `brief` (25%): High-level premise + conflict + tone (2–4 sentences).
   - `outline_to_scene` (20%): 4–6 structural beat bullets → full scene.
   - `voice_and_constraint` (20%): Explicit POV, tense, pacing, or negative constraints.
   - `continuation_steering` (15%): Prior 400–800 human words + steering note for the next beat.
   - `essay_argument` (10%): Thesis, audience, counterargument, rhetorical stance.
   - `dialogue_drama` (10%): Two-character subtext brief + setting + emotional turn.
3. **Anti-Leakage & Alignment Filtering (Mandatory):**
   - **Lexical Leakage Cut:** Reject any recovered prompt $x$ with **>5% 4-gram overlap** against target $y$ (excluding character names in `outline_to_scene`/`continuation_steering`).
   - **Fulfillment Judge:** Score `(x, y)` 1–5 on *Prompt Naturalness*, *Constraint Satisfaction*, and *Non-Spoiling Spec*. Keep only pairs scoring **≥ 4/5 on all three** (~55–65% yield).

### 2.2 Pipeline B: REER (Reverse-Engineered Reasoning) Without Slop Bleed
Instead of distilling synthetic reasoning + synthetic prose from frontier teachers, search for the terse dramaturgical plan $z^*$ that minimizes the teacher-forced perplexity of our **ground-truth human text $y$** under our own base/mid-trained model:

$$z^* = \arg\min_{z} \text{PPL}_{M_{\text{base}}}(y \mid x, z)$$

**Four Anti-Slop Bleed Guardrails:**
1. **Telegraph Notes Only:** Hard-cap `<think>` traces at **≤ 250 tokens** of blunt editorial shorthand (*"Stay tight on her hands; don't name the grief. Break cadence with a 4-word line before the door opens."*). Ban essayistic CoT.
2. **Slop Filter on `<think>` Itself:** Run `slop-forensics` on $z^*$; reject any trace containing meta-slop (`evoke`, `tapestry`, `delve`, `poignant`, `palpable`, `juxtapose`, `nuanced`, `testament`).
3. **Information-Gain Gate:** Keep only plans that cut conditional target PPL by **≥ 10%** while keeping 5-gram overlap with $y$ **≤ 2%**.
4. **Loss Weighting & Split:** Weight `<think>` tokens at **`0.25x–0.35x`** and human prose at **`1.0x`**; train **35% `<think>` / 65% direct-prose** so the model writes cleanly even with thinking turned off.

### 2.3 Pipeline C: The "De-Slop Surgery" 3-for-1 Pipeline (200 Contributors)
**Throughput math:** 200 contributors × 4 surgeries/week × 12 weeks = **9,600 surgeries → 28,800 elite on-policy artifacts**.

1. **Generate On-Policy Flawed Draft ($y_{\text{slop}}$):** Sample a prompt $x$ and generate $y_{\text{slop}}$ from *our own current checkpoint* (on-policy kills our model's exact tics).
2. **Human Contributor Writes Two Boxes:**
   - **Box A — Surgical Craft Critique ($c$, 100–250 words):** Specific line-level diagnosis (telling-not-showing, *"not X, but Y"* crutch, generic sensory clichés, flat interchangeable dialogue, unearned lyrical wrap-up).
   - **Box B — Complete Human Rewrite ($y_{\text{human}}$):** Rewritten from the bone up to fulfill $x$ with authentic voice and surprise.
3. **Automated 3-for-1 Artifact Emission:**
   - **Artifact 1 (`sft_gold`):** `(User: x → Assistant: y_human)` at `1.0x` loss (+ 25% formatted as direct draft-rewrite tasks).
   - **Artifact 2 (`sft_editorial` multi-turn):**
     - Turn 1: `User(x) → Assistant(y_slop)` — **CRITICAL: mask Turn-1 loss to `0.0`!**
     - Turn 2: `User("Give a blunt craft critique.") → Assistant(c)` — loss `1.0`.
     - Turn 3: `User("Rewrite it, fixing every issue you flagged.") → Assistant(y_human)` — loss `1.0`.
   - **Artifact 3 (`dpo_surgery`):** `{prompt: x, chosen: y_human, rejected: y_slop}` for SimPO/DPO/KTO and RM training.
4. **QA Gate:** Clickwrap `CC0-1.0`/`CC-BY-4.0` CLA, `slop_score < 10`, UI edit-time sanity check, and double-blind peer review by 2 calibrated Trusted Editors (mean ≥ 4.0/5, zero "reads AI-assisted" flags).

---

## 3. Clean General Instruction Replay Mix (15% SFT Replay Without Slop Bleed)

Training purely on fiction/essays causes catastrophic forgetting of instruction adherence. Keep **15% general replay**, cherry-picking *structural/constraint* subsets and banning synthetic chat prose:

| Repo ID | License | KEEP (Surgical Subsets) | DROP (Legal Trap or Slop Bleed) |
| :--- | :--- | :--- | :--- |
| **`allenai/tulu-3-sft-mixture`** | `ODC-BY-1.0` *(audit `source`!)* | `personahub_ifdata_manual_seed_v3_29980` (IFEval constraints), `flan_v2_converted`, `oasst1_converted`, `tulu_v3.9_table_gpt_5k`, `tulu_v3.9_sciriff_10k`, `coconot_converted` (non-preachy refusals) | **DROP `no_robots_converted` (`CC-BY-NC-4.0`!)**, `tulu_hard_coded_repeated_10`, raw `wildchat_100k` |
| **`allenai/Dolci-Instruct-SFT-No-Tools`** | `ODC-BY-1.0` | Only verifiable constraints, short factual QA, structured formatting | Drop all open-ended writing, essays, brainstorming, verbose GPT chat |
| **`HuggingFaceTB/smoltalk` / `smoltalk2`** | `Apache-2.0` | `smol-constraints` (36.2k), `systemchats-30k`, `longalign` (3.7k), `table_gpt_no_think` | Drop `smol-magpie-ultra`, `everyday-conversations`, `openhermes-100k`, `smol-rewrite` |
| **`OpenAssistant/oasst2`** | `Apache-2.0` | 100% human (`lang == 'en'`, `rank == 0`, `review_result == True`, `quality >= 0.75`) | Drop unreviewed/low-rank branches |
| **`databricks/databricks-dolly-15k`** | `CC-BY-SA-3.0` *(Tier 2)* | Human `closed_qa`, `information_extraction`, `classification`, `summarization` | Drop `creative_writing` slice; omit if strict Tier-1-only |

**Mandatory 5-Stage Replay De-Slopping Gate:**
1. Drop **100%** of replay examples classified as fiction, poetry, essays, or roleplay (replay must never teach prose voice).
2. Strip chatty openers (`Certainly!`, `Great question!`, `Let's delve`), preachy disclaimers (`As an AI`), rigid bold-numbered listicles, and wrap-up clichés (`In conclusion`, `serves as a testament`).
3. Reject if `slop_score > 12` or `"not-X-but-Y"` density `> 1` per 500 words.
4. Cap non-constrained QA completions at **≤ 900 tokens**.
5. Never prepend `"You are a helpful AI assistant"` to literary SFT samples.

---

## 4. Target Stage-by-Stage Mixes

- **Stage 1 — Optional Mid-Training / CPT (10B–30B tokens, if starting from Base):** 35% Modernist PD (1900–1930, 4×) · 15% 1850–1899 classics (capped) · 20% contemporary clean essays · 15% filtered `YouTube-Commons` + PD stage plays · 15% high-quality `common_corpus` general replay.
- **Stage 2 — High-Craft SFT (500–2k for `v0.1` sanity; 50k–150k for `v1.0+`, 1–3 epochs):** 45% Backtranslated human scenes/essays · 20% REER trajectories (`<think>` weighted `0.3x`) · 20% Human De-Slop Surgery (`sft_gold` + `sft_editorial` with Turn-1 masked `0.0x`, upsampled 2–3×) · 15% De-slopped general replay.
- **Stage 3 — Alignment & Anti-Slop (SimPO/KTO/DPO + FTPO):** 60% on-policy Human De-Slop Surgery pairs · 25% filtered `LitBench-Train` + collective blind A/B pairs · 15% verifiable constraint pairs → followed by **FTPO (`sam-paech/auto-antislop` + `antislop-vllm`)** targeting the checkpoint's top-200 residual slop triggers.

---

## 5. Automated Filtering Pipeline & Exact Thresholds

Run stages strictly cheap-to-expensive:
1. **Structural Parsing & Manifest:** `lxml` / `trafilatura` → Apache Parquet with `{doc_id, sha256, source_repo, license_spdx, tier, pub_year, author_death_year, pd_scope, genre_bucket}`.
2. **Heuristic Cleaning (`huggingface/datatrove`):**
   - `LanguageFilter` (`fasttext` `lid.176.bin`): `en >= 0.85`.
   - `GopherRepetitionFilter`: standard n-gram caps (`dup_line_frac <= 0.30`, `dup_para_frac <= 0.30`).
   - `GopherQualityFilter` (adapted for novels): `min_doc_words=150`, `max_doc_words=250_000`, `avg_word_len` 3.2–9.0.
   - `FineWebQualityFilter`: **Apply ONLY to web essays/transcripts; BYPASS on fiction/plays/poetry** (terse Hemingway dialogue fails `short_lines_ratio`!).
3. **Priority-Ordered Deduplication (`datatrove` MinHash LSH):** `n_grams=5`, `num_buckets=14`, `hashes_per_bucket=8`, 64-bit hash (~0.75–0.80 Jaccard). Tie-breaker priority: `Standard Ebooks > Human Collective > Curated Wikisource > Clean Gutenberg > PleIAs/English-PD > PleIAs/common_corpus`.
4. **Perplexity Band-Pass & Neural Classifiers:**
   - **Band-pass:** Drop OCR garble (`KenLM PPL > 800` / base-LM PPL `> 65`) and repetitive boilerplate (`base-LM PPL < 4.5`).
   - **`nvidia/quality-classifier-deberta`:** Keep `"High"` on web essays & transcripts.
   - **`HuggingFaceFW/fineweb-edu-classifier`:** **NEVER run on fiction, plays, or dialogue** (scores great novels `0–1`!). Use `>= 3.0` *strictly* on expository/science/general replay.
   - **Custom ModernBERT Era/Register Classifier:** Tag `{pre-1850, 1850-1899, 1900-1930, contemporary}` × `{literary-fiction, genre-fiction, essay, drama-dialogue, spoken-transcript, bureaucratic}` to enforce quotas.
5. **Slop Forensics Gate (`sam-paech/slop-forensics` / `slop-score`):** Human prose baselines at `2–8`. Gates: Replay `<= 12`, REER `<think>` `<= 10`, Human submissions flagged for audit if `> 10`.
6. **PII, Eval Decontamination & Copyright Canaries:**
   - Run `datatrove` `PIIFormatter` / `microsoft/presidio` **ONLY on contemporary web/chat/transcripts** (never run NER person-name scrubbing on novels!).
   - Exact **13-gram** & **50-char** decontamination against all held-out eval sets (`LitBench-Test`, `Writing-Preference-Bench`, EQ-Bench CW prompts, IFEval).
   - 13-gram **copyright canary audit** on `YouTube-Commons` & contributor uploads (catches pirated audiobooks or plagiarized drafts before training).
