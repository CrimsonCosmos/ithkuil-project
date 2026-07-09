---
name: verbose-english-paraphrase
description: >
  Generate a maximally explicit, verbose English paraphrase of a concept,
  sentence, or Ithkuil formative — one that spells out in full prose every
  grammatical nuance (semantic role, evidentiality/how-you-know, aspect and
  goal-orientation, reality status, degree of certainty, etc.) that a normal
  English sentence would leave implicit or compress away. Use this skill
  whenever the user asks for the "verbose," "unpacked," "fully explicit," or
  "long-form" English version of something, or asks how many words/how much
  English it would take to state something as precisely as Ithkuil (or any
  other high-precision constructed language) does in one word. This is the
  inverse operation of Ithkuil's compression: pairs with the
  english-to-ithkuil and ithkuil-to-english skills to measure the actual
  brevity/precision tradeoff between English and Ithkuil on a given passage.
---

# Verbose English Paraphrase Generator

## Purpose
Ithkuil packs many grammatical dimensions (semantic role, evidentiality,
aspect, reality-status, degree/comparison, etc.) into a single word via case,
validation, version, and other categories. Ordinary English either drops
this information or expresses it in scattered, easy-to-miss ways ("maybe,"
tense, word choice). This skill's job is to make the *English* side of that
comparison fair: given a concept, sentence, or an Ithkuil gloss, produce the
English text that states everything as explicitly and completely as
possible, with nothing left implicit — even though the result reads
awkwardly verbose. The verbosity itself is the useful data point: it shows
what English has to spend in words to match Ithkuil's per-word precision.

## When this gets used
1. **Standalone**: user gives you a sentence/concept and wants the fully
   explicit version, no compression project involved.
2. **As part of the round-trip project**: user (or the ithkuil-to-english
   skill) hands you a morpheme-by-morpheme gloss of an Ithkuil formative, and
   wants the "verbose English" that states every category it encoded, so it
   can be compared word-count-for-word-count against the compact Ithkuil form.

## Workflow

### Step 1: Read the reference
Read `references/core-categories.md` for the category list — even when
working purely in English, this is the checklist of dimensions to make
explicit (don't rely on memory for what the full category list is).

### Step 2: Identify what's implicit in the input
Go through the input and list, dimension by dimension, what is currently
left unstated or bundled into word choice rather than stated outright:
- **Evidential status**: How does the speaker know this? Direct observation,
  inference, memory, hearsay (trusted or not, verifiable or not),
  speculation? Plain English usually leaves this to context or a single
  hedge word ("apparently," "I heard").
- **Aspect/goal-orientation**: Is the action ongoing, completed, attempted
  and failed, habitual, a one-off? English tense often conflates several of
  these.
- **Semantic role**: What is the actual causal/semantic relationship of each
  participant to the event — agent, force, instrument, patient, experiencer,
  stimulus? English surface grammar (subject/object) often obscures this
  (e.g. "the door opened" hides whether it opened itself, was opened by
  wind, or by a person).
- **Reality/certainty status**: Is this asserted as real, hypothetical,
  contrary-to-fact, one possibility among several?
- **Configuration/plurality nuance**: Is this one instance, a class/generic
  reference, a collective, a recurring pattern? Plain nouns/plurals in
  English usually collapse these distinctions.
- **Degree/comparison basis**: If a comparison is implied, what exactly is
  being compared to what, along which parameter, relative to what standard?

### Step 3: Write the verbose paraphrase
Expand the original into full explicit prose, one clause or parenthetical
per category made explicit. Prefer explicit stated clauses over hedge-words
where possible, e.g.:
- Instead of: "She's apparently moving to Denver."
- Write: "Based on information I received secondhand from a source I have
  some reason to trust, but which I have not personally verified, she is in
  the process of relocating to Denver, and this relocation appears to be
  intentional and in-progress rather than completed or merely being
  considered."

Keep a matching **compressed original** alongside it so the user can see the
delta directly.

### Step 4: Report the word/token comparison
Give a rough word count (or token count if relevant) for the compressed
original vs. the verbose paraphrase, and name which specific categories
accounted for the expansion. This is the actual quantitative signal for the
brevity-vs-precision comparison — don't skip it even if the user didn't
explicitly ask for numbers.

### Step 5 (if paired with Ithkuil skills): align to the Ithkuil gloss
If the input is an Ithkuil formative's gloss (from the ithkuil-to-english
skill), make sure every category that gloss identified gets an explicit
clause here — the verbose English should be traceable category-for-category
against the Ithkuil breakdown, so the user can directly judge whether
Ithkuil's one word is doing genuinely more work than English can do
concisely, or whether the "precision" was inflated by the parse.

## Output format
Always show, in this order: (1) the original/compressed input, (2) the
verbose paraphrase, (3) a short list of which specific dimensions were made
explicit and roughly how many words each cost. Don't just hand back a wall
of verbose prose with no breakdown — the breakdown is the point.

## Common pitfalls to avoid
- Don't pad with generic wordiness (throat-clearing, redundant synonyms) —
  every added word should be doing real disambiguating work tied to a
  specific category from Step 2, not just verbosity for its own sake.
- Don't invent certainty/evidential status that wasn't in the original or
  the Ithkuil gloss — if the source is genuinely ambiguous on a dimension,
  say so rather than picking one arbitrarily to sound more explicit.
- Don't silently drop a category because expressing it in English is
  awkward — awkwardness is expected and is exactly what's being measured.
