---
name: ithkuil-to-english
description: Translate text written in an Ithkuil-derived optimized encoding back into English, including full morpheme-by-morpheme grammatical parsing. Useful standing on its own whenever someone hands you such text and wants to know what it says — no corpus or round-trip test required. Also use it as "Decode" in a round-trip translation-loss check, or for a back-translation request. Always use this skill rather than a from-memory reading — the underlying combinatorial morphology (case, validation, version, configuration, etc.) is too easy to misparse without checking the source grammar. When used specifically as "Decode" in a round-trip evaluation, must parse blind from the encoded text alone, without seeing the original English, or the test is invalidated — this rule doesn't apply to ordinary standalone decoding. Pairs with english-to-ithkuil for the forward direction and translation-loss-judge for scoring. Requires ithkuil-lexicon for root identification.
---

# Ithkuil → English Back-Translation

## Purpose
This skill decodes text written in an **Ithkuil-derived optimized
encoding** back into English. The encoding starts from Quijada's grammar but
may deliberately deviate from it where a translation has adapted a
category — so parse what the text actually does, using the official
grammar and the `ithkuil-lexicon` glossary as your primary reference
points, not as a rigid spec the input must obey.

**This skill is meant to be useful standing on its own** — if someone
hands you Ithkuil-derived text and wants to know what it says, that's a
complete, ordinary use of this skill with no round-trip test involved at
all. It doubles as the "Decode" half of **round-trip translation-loss
testing** when someone specifically wants that: translate English into the
encoding via `english-to-ithkuil`, then use this skill to translate the
result back, and compare via `translation-loss-judge`. Differences there
reveal either (a) genuine redundancy/ambiguity the encoding stripped out (a
real efficiency win), or (b) a mistranslation somewhere in the pipeline (a
real error to fix) — but that's a specific, optional use case, not the only
reason to reach for this skill.

**Critical for valid evaluation — only when this skill is specifically
being used as "Decode" in a round-trip test:** it must not see the original
English source. Parse only from the encoded text itself. If the original is
visible in context and you notice yourself leaning on it to fill in a parse
rather than deriving it from the encoded form, that's invalidating the
test — flag it rather than silently producing a suspiciously accurate-
looking decode. (This rule doesn't apply to ordinary standalone decoding,
where there's no original English to leak from in the first place.)

## Workflow

### Step 1: Read the reference
Read `references/core-categories.md` for the category map and the
version-confusion warning before parsing anything.

### Step 2: Segment the Ithkuil text into formatives
Break the input into individual words/formatives. Note that Ithkuil is
agglutinative and slot-based (Ch. 2-3) — a single formative packs multiple
grammatical categories into one word via infixes/affixes in defined slots,
so don't treat spaces as the only meaningful boundary; a "word" may need
internal decomposition.

### Step 3: Parse each formative's grammatical categories explicitly
For each formative, identify (showing your reasoning, not just a conclusion):
- The root/stem and its base lexical meaning
- Configuration, Affiliation, Perspective, Extension, Essence, Context,
  Designation
- Case (which of the 72 primary or 24 comparison cases — state the semantic
  role it encodes, not just a label)
- If verb-like: Valence, Version, Validation (evidentiality)
- Any derivational affixes present (Ch. 7) and what they add

If a form doesn't clearly match any category value you can confirm, say so
explicitly rather than picking the closest-sounding guess. **Check
`skills/ithkuil-lexicon/references/grammar-cache.md` first** for the
category/value in question — if it's there and marked `confirmed`, use it
directly rather than re-fetching. Only if it's not cached, fetch the
relevant chapter (Ch. 4 for case, Ch. 5-6 for verb categories, Ch. 7 for
affixes) via `web_search` → `web_fetch` to verify — this is where
misparses happen if skipped, but re-fetching something already cached is
pure wasted cost. Write any newly confirmed form back to
`grammar-cache.md` before finishing.

### Step 3b: Confirm the root via the lexicon skill
Before finalizing what a formative's root/stem means, check it against the
`ithkuil-lexicon` skill's glossary and lexicon sources rather than relying on
surface-similarity guessing. This matters especially when a root doesn't
immediately match anything in memory — that's a signal to look it up, not to
infer a meaning from phonological resemblance to a different root. If
`ithkuil-lexicon` isn't available in this session, flag any root
identification as unverified.

### Step 4: Render into English
Produce two things:
1. **A literal/glossed rendering** — as close to the Ithkuil's actual
   packed meaning as English allows, even if clunky (e.g. using
   parenthetical evidentiality markers like "(directly witnessed)" or
   "(inferred)" rather than dropping that information silently).
2. **A natural English rendering** — smoothed into idiomatic prose, which
   necessarily drops some of the packed precision. Note explicitly which
   categories got flattened in this step (e.g. "the Ithkuil validation
   marker indicating this was inferred rather than directly observed has no
   clean English equivalent and is only implied here by 'apparently'").

### Step 5: If this is a round-trip check, hand off to translation-loss-judge
Produce the parse and the two English renderings (literal + natural) per
Step 4, but don't do the detailed error classification here — that's
`translation-loss-judge`'s job, and it applies a more careful
predictability-weighted analysis (distinguishing errors caught on
easy-to-guess content, which prove little, from errors on specific
unpredictable content, which are the real signal). If `translation-loss-judge`
isn't available in this session, you can give a rough read using the same
two-bucket idea — (a) redundancy/ambiguity resolved vs. (b) actual error —
but flag that this is a simplified substitute, not the full analysis.

## Output format
Always show the formative-by-formative parse before the final English —
a bare English sentence with no parse trail gives the user nothing to audit,
which defeats the purpose of using this for loss-testing.

## Common pitfalls to avoid
- Don't smooth over evidentiality/validation markers silently when producing
  natural English — call out explicitly that they were dropped.
- Don't guess at a case/affix's identity from surface similarity to another
  form without checking the chapter — Ithkuil has many phonologically close
  but semantically distinct markers.
- Don't mix case/affix data from different Ithkuil version snapshots when
  using the official grammar as your reference point
  (2004 Ithkuil / Ilaksh / 2011 New Ithkuil / current ithkuil.net grammar
  have different case counts and rules — see reference file).
- Don't treat a departure from official Ithkuil grammar as a parse failure —
  check `ithkuil-lexicon`'s glossary first for a logged adaptation before
  concluding something is simply wrong.
- When acting as "Decode" in a round-trip test, never use the original
  English to shortcut or sanity-check your parse — that defeats the purpose
  of testing whether meaning actually transmits through the encoding, and
  produces a falsely reassuring result.
- Resist the urge to "correct" the back-translation toward matching an
  original you may have seen — parse what's actually there, even if it
  reveals an error upstream. The mismatch is the useful signal.
