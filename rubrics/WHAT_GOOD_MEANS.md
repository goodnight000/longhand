# Longhand — What "Good Writing" Means

> **Purpose:** Operational, falsifiable parameters for "good writing" across Longhand's training data, editorial review, and Blind Arena evaluation. Vague praise like *"evocative"* or *"soulful"* trains purple-prose AI slop—this spec replaces vibes with observable craft checks.

---

## Architecture: Three Separate Layers

To support multiple genres *and* prevent a 200-person collective from averaging distinct tastes into "committee mush," we separate "good" into three distinct layers:

1. **Layer 1 — Universal Craft Parameters** *(what makes ANY piece feel alive and human)*
2. **Layer 2 — Mode-Specific Laws** *(what makes a video script work vs. an investigative report vs. an essay vs. fiction)*
3. **Layer 3 — Style Coordinates** *(deliberate taste sliders—not good vs. bad)*

---

## Layer 1: The 8 Universal Parameters of Good Human Writing

If a draft fails these, it reads like slop or dead copy in **every** mode:

| # | Parameter | What "Good" Looks Like | Failure Mode (Slop or Dead Copy) | Fast Human Litmus Test |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Aliveness & Non-Predictability** | Sentences earn their keep with an unexpected verb, angle, detail, or logical turn—without sacrificing clarity. | Statistically inevitable next clauses, clichés, *"not just X, but Y"* crutches, moralizing wrap-up bows. | Can you guess the second half of every sentence from the first half? |
| **2** | **Specificity & Concreteness** | Anchored in observable particulars—a weird artifact, exact mechanism, physical gesture, specific number—moving deliberately up/down the ladder of abstraction. | Fuzzy nouns (*"profound impact," "complex interplay"*), stock sensory props (*"smell of ozone"*). | Swap the subject name: could this paragraph describe almost anything else? |
| **3** | **Rhythm & Ear (Prosody)** | Deliberate variation in sentence length and clause shape. Short punches after long builds. Sounds natural read aloud. | Monotonous 18-word cadence, compulsive rule-of-three lists (*"fast, clear, and transformative"*), throat-clearing. | Read two paragraphs aloud—where do you stumble, zone out, or hear the same beat 3×? |
| **4** | **Vantage Point & Voice** | Sounds like a specific human mind with stakes, curiosity, and taste—consistent from first word to last. | Committee neutrality, sycophantic hedging (*"While there are many valid views..."*), fake pep (*"Buckle up!"*). | Does the writer commit to a perspective instead of hovering nowhere? |
| **5** | **Compression & Trusting the Reader** | Zero preamble, zero meta-signposting (*"In this essay I will..."*), zero explaining the joke or naming the emotion you already showed. | Summary recaps, spelling out subtext (*"She felt a wave of betrayal"*), repeating the thesis 3×. | Delete the first and last paragraphs—does the piece get *stronger*? |
| **6** | **Structural Momentum** | Each paragraph creates a question, complication, or turn that earns the next. Sequenced for *discovery*, not encyclopedia dump. | Flat listicle stacking (*"Here are 5 reasons..."*), saggy middle, Hallmark-neat ending. | Does each section *complicate* the prior one, or just stack parallel bullets? |
| **7** | **Intellectual & Emotional Honesty** | Refuses fake certainty, strawmen, therapy-speak, and unearned sentimentality. Names uncertainty plainly; lets motives stay messy. | Cherry-picked arguments, fake profundity, characters talking like HR/therapists. | Does any moment feel emotionally manipulated or intellectually slippery? |
| **8** | **Restraint & Fit to Medium** | Knows when to leave a plain sentence alone. Never puts lyrical poetry into an investigative timeline or academic prose into a YouTube script. | Purple prose ("literary-flavored slop"), over-polishing away rough human edges. | **North-star bar:** *If this landed in my draft folder, would I keep working on it or scrap it?* |

---

## Layer 2: Mode-Specific Laws (4 Explicit Modes)

Every dataset row, Research Dossier, and Blind Arena comparison is tagged with one explicit `mode`—and evaluated **per mode** so strong performance in one genre cannot hide weakness in another:

| Mode Tag | Primary Job | Mode-Specific Parameters of "Good" | Classic LLM Failure Mode |
| :--- | :--- | :--- | :--- |
| **`script`** *(explainer & documentary video scripts)* | Hold *spoken attention* and build visual-mental models in real time | **Ear-first syntax** (spoken contractions, breathable clauses, zero tongue-twisters), **15-second tension hook** (curiosity gap without clickbait), **information-gap pacing** (every answer opens the next question), **visual-verbal split** (never narrate what's already on screen; write *for* the cut), **clean callback payoff**. | Sounds like a blog post read aloud, corny YouTuber clichés (*"Buckle up!"*), info-dumping before viewers care, ignoring visuals. |
| **`essay`** *(analytical synthesis, criticism, Substack-style)* | Produce *genuine new clarity* by colliding ideas and evidence | **Non-obvious, arguable thesis** (a smart reader could disagree), **conceptual compression** (naming a crisp mechanism/frame), **steelmanning the strongest objection**, **original examples** (not a book report). | *"On one hand / on the other hand"* mush, summarizing sources without a take, *"double-edged sword"* endings. |
| **`report`** *(investigative & narrative journalism)* | Establish *what happened, how we know, and why it matters* | **Evidence-to-claim discipline** (clear attribution, verified vs. alleged), **chronological/scene reconstruction from documents**, **real right-of-reply / steelmanning**, **zero editorializing adverbs**. | Faux true-crime hype, vague *"experts say"*, smoothing over contradictions, invented color or quotes. |
| **`fiction`** *(short stories, scenes, novels)* | Make the reader inhabit a consciousness, moment, and tension | **Subtext** (what's unsaid > said), **distinct character voices** (recognizable without dialogue tags), **scene vs. summary control**, **psychic distance**, **un-neat endings**. | Therapy-speak dialogue, telling emotions, cliché props, tidy thematic wrap-ups. |

---

## Layer 3: Style Coordinates (Taste Sliders — NOT Good vs. Bad)

Instead of arguing whether Hemingway is "better" than Nabokov, treat voice as explicit coordinates tagged on every Research Dossier:

- **Density:** `spare` (minimalist, clean) ↔ `layered` (rich, textured)
- **Distance:** `cool` (deadpan, analytical, ironic) ↔ `warm` (intimate, conversational, lyrical)
- **Register:** `spoken` (colloquial, direct) ↔ `formal` (essayistic, literary)
- **Pacing:** `propulsive` (tight hooks, fast cuts) ↔ `lingering` (atmospheric, meditative)

Good writing is **landing cleanly on the requested coordinates while scoring high on Layer 1 + Layer 2.**

---

## The Handoff Contract: `Research Dossier` → `Longhand Writer`

Because Longhand operates as the **Craft Writer** downstream of a frontier **Researcher / Synthesizer**, every training example and production call uses one standard input schema:

```yaml
mode: script | essay | report | fiction
style_coordinates:
  density: spare | balanced | layered
  distance: cool | balanced | warm
  register: spoken | balanced | formal
  pacing: propulsive | balanced | lingering
target_length_words: 1200
core_tension_or_thesis: >
  The central paradox, arguable thesis, or dramatic turn (plus caveats / counterpoints).
verified_facts_and_quotes:
  - "Specific verified fact, date, number, or verbatim quote [attribution]."
  - "Explicit uncertainty or steelmanned counterargument that MUST NOT be smoothed away."
beats_and_visuals: # optional structural sequence (and visual cues for `script`)
  - "Beat 1: ..."
```

### Mandatory 9th Check (Production Gate): **Dossier Faithfulness**
A pleasant-sounding draft that invents a statistic, mangles a quote, or smooths over a real caveat from the dossier is a **hard fail**. Every `script`, `essay`, and `report` eval explicitly audits:
1. **Zero invented claims, numbers, dates, or quotes** absent from `verified_facts_and_quotes`.
2. **Preserved nuance/caveats:** real uncertainties and counterarguments from the dossier survive intact rather than being flattened into smooth certainty.

---

## Operational Blind Arena Eval Card

Every Blind Arena matchup (run by **held-out readers** who did not author the training data) uses three concrete steps:

1. **Auto-Fail Checks:** Prompt refusal/preachiness, ignored mode/constraints, unmistakable AI template slop, or (in `script`/`essay`/`report`) hallucinated facts/dropped caveats.
2. **5 Observable Craft Checks:** *Aliveness/Surprise*, *Specificity*, *Ear/Rhythm*, *Compression/Subtext*, and *Mode Execution*.
3. **The North-Star Human Decision:**
   - Choice: **`Draft A`** / **`Draft B`** / **`Tie`** / **`Neither is usable`**
   - Prompt: **"Which draft would you actually keep working on (or keep reading/watching)?"**
   - Required markup: highlight the **single sharpest line** and the **single deadest / most-AI line** in the pair.
