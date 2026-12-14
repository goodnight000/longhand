# Longhand — What "Good Writing" Means

> **Core Definition:** A good piece does the job its brief promises for its intended audience, honors the evidence or fictional world it relies on, and earns its effect across the whole piece—so a cold reader gets something they did not have, without being lost or bored, from a writer whose choices feel deliberate.

This document defines what our **Craft Writer** is evaluated on across our four modes (`script`, `essay`, `report`, `fiction`). Rather than treating "good" as the mere absence of AI clichés—which breeds *second-order AI slop* (thesaurus verbs, forced quirky props, mandatory trailing-image endings)—we anchor on **reader outcomes**, **reader-state clarity**, **factual faithfulness**, and **mode-specific craft**.

---

## 1. Diagnostic Craft Questions (Not Rigid Universal Laws)

Great writing can earn its effect through surprise *or* plain exposition, tight compression *or* deliberate repetition, an open ending *or* a devastatingly tidy one. Treat these **8 diagnostic dimensions** as questions editors and auditors ask—never mechanical rules:

| # | Dimension | What Good Looks Like | First-Order & Second-Order Failure Modes | Concrete Check |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Reader-State Tracking** | Every term, person, concept, and referent is set up *before* the reader needs it. | **Over-compression:** assuming context a cold reader lacks; dropping undefined jargon or unintroduced names. *(Critical in spoken `script`, where listeners cannot re-read.)* | Have a cold reader (who has *not* seen the dossier) mark every sentence that leans on missing context. |
| **2** | **Selection & Proportion** | Space matches importance; peripheral dossier facts are cut rather than stuffed in. | Encyclopedia dumping every dossier bullet, or burying the main finding in paragraph 14. | Do the `must_include` claims carry the structural weight, while `available` facts serve them cleanly? |
| **3** | **Specificity & Grounding** | Ideas and scenes rest on concrete, dossier-supported particulars—moving cleanly between concrete and abstract. | Vague abstractions (*"profound impact"*) **or** second-order slop (one forced "quirky" prop per paragraph; invented specifics). | Swap the subject name: could this paragraph describe almost anything else? |
| **4** | **Two-Sided Compression** | Nothing the reader does not need; *everything* the reader does need (including necessary setup, transitions, or methods paragraphs). | Padding/throat-clearing on one side; breathless, cryptic over-compression on the other. | Does every paragraph earn its place for the *intended audience*? |
| **5** | **Rhythm & Syntax in Service of Sense** | Syntax follows meaning and sounds natural aloud; cadence never draws attention to itself. | Monotonous template cadence, compulsive rule-of-three lists, **or** a predictable pattern of long buildups followed by short punchlines. | Read two minutes aloud: where do you stumble, zone out, or hear a mechanical tic? |
| **6** | **Structural Momentum & Payoff** | Order of revelation builds cleanly; the ending pays off what the opening set up. | Sagging middle, stacked parallel bullets with no progression, or an unearned/evasive ending. | Does each section complicate or advance the prior one? Does a cold reader's 1-sentence takeaway match the piece's core point? |
| **7** | **Calibrated Honesty (Not Hedging)** | Uncertainty with a stated ground is **calibration** (keep it); uncertainty without a ground is a **hedge** (cut it). No implication beyond evidence. | Sycophantic *"on one hand / on the other"* mush, **or** false certainty that strips real caveats from the dossier. | Do the piece's certainty levels match the dossier's `modality` tags? |
| **8** | **Voice, Humor & Human Presence** | Visible, consistent authorial judgment matching the reference voice—including room for dry wit, irony, and play where appropriate. | Committee neutrality, fake pep (*"Buckle up!"*), faked roughness, or coined-term Substack slop (*"the X Trap"*). | Does it sound like a specific mind made deliberate choices from start to finish? |

---

## 2. What the Writer Owns, Per Mode (4 Explicit Modes)

Upstream research owns discovering facts, steelmanning arguments, and conducting right-of-reply. **Longhand** owns **ordering, selection, setup, voice, attribution, and payoff**. Every sample and eval is tagged and scored **per mode**:

| Mode | What the Writer Owns | Mode-Specific Outcome Test |
| :--- | :--- | :--- |
| **`script`** *(explainer & documentary videos)* | Setup order, defining concepts before use, concrete-before-abstract analogies (flagged as analogies, not facts), breath-length spoken clauses, syncing verbal beats to available visuals *(naming what is on screen is fine when helpful; a 15-sec hook is a format choice, not a law)*. | **Listen once in a fixed TTS voice** (never grade scripts silently as essays!). Answer 2 cold comprehension questions and mark exact timestamps where you got confused or tuned out. |
| **`essay`** *(analytical synthesis, criticism, personal/exploratory)* | Argument sequence, conceptual clarity, meeting the strongest objection where the reader naturally thinks of it *(argumentative essays test inference against contrary evidence; exploratory essays can shift understanding without a formal rebuttal)*. | Cold reader states **(1)** what they now understand, **(2)** which passage earned it, and **(3)** the strongest objection addressed. |
| **`report`** *(investigative & narrative journalism)* | Per-claim attribution, strict verified-vs-alleged separation, chronological/document-backed order of revelation, describing right-of-reply *only* when documented in the dossier. | Reader's *"proven vs. alleged vs. uncertain"* list matches the dossier; a fact-checker can trace every consequential claim back to a `claim_id`. |
| **`fiction`** *(short stories, scenes)* | How the ending pays off the opening, continuity of character knowledge, POV/tense discipline, subtext, and distinct character voices. *(Telling emotions is not automatically bad; stock clichés are.)* | Did you finish? Do you want the next page? Check character-knowledge continuity and what the ending did with the opening's promise. |

---

## 3. Voice Conditioning: Reference Passages + Coarse Sliders

Four coarse sliders alone cannot define a human voice (two writers with identical sliders sound nothing alike, and `balanced` collapses into mush). Instead:
- **Primary voice control:** Attach **1–2 short reference passages** (from real contributors or whitelisted authors) illustrating the target ear and sensibility.
- **Secondary coarse sliders:** `density` (`spare` | `layered`), `distance` (`cool` | `warm`), `register` (`spoken` | `formal`), `pacing` (`propulsive` | `lingering`).

---

## 4. Claim-Addressable `Research Dossier` Schema

Free-text bullet lists make faithfulness impossible to audit. Every nonfiction dossier uses structured, claim-addressable entries:

```yaml
mode: script | essay | report | fiction
audience: "Smart general viewer with zero prior domain jargon"
purpose: "Explain why X failed and what actually caused Y"
medium_constraints:
  target_length_words: 1800
  runtime_minutes: 10            # script only
  available_visuals: [...]       # script only
voice_reference_passages:
  - "Short human reference excerpt showing target ear/cadence"
style_coordinates:
  density: spare | layered
  distance: cool | warm
  register: spoken | formal
  pacing: propulsive | lingering
core_tension_or_thesis: >
  The central question, arguable thesis, or dramatic premise.
claims:                          # nonfiction (`script`, `essay`, `report`)
  - id: C1
    text: "Exact factual claim, statistic, or verbatim quote"
    attribution: "Named source / filing / speaker"
    source_span: "Pointer to upstream evidence"
    modality: verified | alleged | uncertain
    priority: must_include | available
  - id: C2
    text: "Key caveat or strongest contrary evidence"
    attribution: "..."
    modality: verified | uncertain
    priority: must_include
allowed_analogies:               # optional flagged non-fact explanatory bridges
  - "Structural analogy allowed if clearly framed as an analogy, not a fact"
fiction_canon:                   # fiction only
  setting_and_rules: "..."
  character_knowledge: "..."     # who knows what, and when
  may_invent: "Minor sensory details and dialogue consistent with canon"
```

### Faithfulness Audit Rules (Separate From Cold Reading!)
Checked by dedicated **Faithfulness Auditors** + deterministic/semantic verifiers *before* craft ranking:
1. **Hard errors (disqualify or trigger paragraph repair):** Invented numbers/dates/quotes, misattributed claims, `alleged` turned into `verified`, dropped `must_include` caveats.
2. **Subtle distortion audit (tested on seeded distortion sets):** Overstating certainty (changing *"may correlate"* to *"drives"*), broadening scope (changing *"one study"* to *"studies show"*), denominator swaps, and insinuation by juxtaposition.
3. **Permitted creative freedom:** Supported synthesis, marked inference, and clearly framed explanatory analogies (`script`/`essay`). Writers are explicitly **expected to omit** unnecessary `available` claims for proportion.

---

## 5. Blind Arena Evaluation Card (Cold Readers Only)

**Critical separation:** Arena readers **never** see the full `Research Dossier` (seeing it makes them blind to missing-context / reader-state errors!). Faithfulness is audited separately before or alongside the Arena.

1. **Context Shown:** Only `mode`, `audience`, `purpose`, and `medium_constraints` (plus fixed-TTS audio playback for `script`).
2. **Primary Holistic Choice FIRST (Before Any Sub-Checks to Prevent Anchoring):**
   - **`Draft A`** / **`Draft B`** / **`Tie`** / **`Neither is usable`**
   - **Reader Question (Primary Ship Metric):** *"For this audience and purpose, which piece would you actually **publish, record, or finish reading**?"*
   - *(Editor salvageability—"which would you keep working on?"—is logged only as a separate optional editor label, never merged into the reader win rate.)*
3. **Lightweight Diagnostic Markup:**
   - Mark **where you got confused, lost context, or stopped wanting to read** (replaces *"sharpest line"*, which rewards aphorism/zinger density).
   - Optional: note the **decisive passage or structural choice** that won or lost the matchup.
4. **Built-In Calibration & Integrity Controls:**
   - **Hidden human anchors:** Real human drafts written from the *same* dossiers appear anonymously in the Arena so we measure absolute progress (and `Neither` rate), not just model-vs-model Elo.
   - **Attention checks:** Occasional pairings of a draft against an intentionally degraded copy.
   - **Phase-1 Zero-GPU Rubric Sanity Check:** Before any training, verify that cold Arena readers cleanly rank **known-great published pieces > competent content-mill pieces > frontier-default LLM outputs** with solid inter-rater agreement. If the card cannot separate those three, fix the card first.
