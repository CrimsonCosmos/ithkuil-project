---
name: translation-loss-judge
description: Compare an original English fragment against a "twice-translated" version of it (English, translated to an Ithkuil-derived intermediate code, translated back to English) and judge what changed and why — weighting whether specific, unpredictable details survived over generic content, since that determines whether a pass is real evidence or just Decode reconstructing from expectation. Use whenever the user provides both an original English passage and its round-tripped version and asks how they differ, what was lost or gained, or whether the round trip was accurate, or says things like "compare these two versions" or "did this round trip correctly." Not a check against official Ithkuil grammar/lexicon — the intermediate code is expected to diverge from canonical Ithkuil as it optimizes. Pairs with english-to-ithkuil, ithkuil-to-english, and verbose-english-paraphrase as the judging/scoring step after those produce the two texts to compare.
---

# Translation-Loss Judge

## Purpose
Given (1) an original English fragment and (2) the same fragment after being
translated to an Ithkuil-derived intermediate code and back to English, this
skill produces a rigorous diff that separates **real translation errors**
from **genuine redundancy/ambiguity the round trip stripped out because the
intermediate code encodes meaning more efficiently than English does**.
Conflating these two is the main way this kind of evaluation goes wrong — a
naive "these sentences read differently" comparison tells you nothing
useful. The point of this skill is to assign each difference to the correct
bucket and say why.

**This is not a canonical-Ithkuil-conformance check.** The intermediate
language is allowed, and expected, to diverge from Quijada's official
grammar and lexicon as Encode/Decode converge on their own efficient
conventions — that divergence is the system doing its job, not corruption.
What this skill actually verifies is (a) internal consistency — does the
intermediate code use its own conventions the same way each time — and (b)
genuine fidelity — does content survive the round trip, especially content
a model could not simply reconstruct by guessing. It is impossible for the
round trip to carry more information than the original English contained;
the goal is minimizing how much of that original signal gets lost to
redundancy, not manufacturing new signal.

## Inputs expected
- The **original English fragment**.
- The **twice-translated (round-tripped) English fragment**.
- Optionally, the **Ithkuil form and its morpheme gloss** from the
  intermediate step (if available) — use this whenever provided, since it
  lets you trace a difference back to a specific category choice rather than
  guessing at the cause.

If the Ithkuil intermediate/gloss is not provided, say so and note that root-
causing will be limited to inference from the two English texts alone.

## Workflow

### Step 1: Read the reference
Read `references/core-categories.md` for the category checklist — you'll use
it in Step 3 to name *which* grammatical dimension a given difference maps
to, rather than describing differences vaguely. Treat these categories as a
vocabulary for describing what changed, not as a conformance target the
intermediate code must match exactly.

### Step 1b: Check what kind of content is being tested — this determines how much the result actually proves
Before judging, classify the original fragment's content by predictability:
- **Low-prior / hard-to-guess content**: specific names, numbers, dates,
  unusual causal chains, exact evidential status ("I inferred this from X"
  vs. "Y told me directly"), anything a model could not fill in correctly
  just from genre expectation.
- **High-prior / generic content**: predictable phrasing, common scenarios,
  anything a model could plausibly reconstruct without having extracted it
  from the intermediate code at all.

**Fidelity on low-prior content is real evidence the intermediate code
carried the information. Fidelity on high-prior content is weak evidence —
Decode could be reconstructing via expectation rather than actually reading
the code.** If the fragment being tested is mostly high-prior/generic, say
so explicitly and flag that a passing result here doesn't prove much; if the
user is building an eval set, suggest they weight it toward low-prior
content instead. This step matters more than any individual classification
below — a fragment full of (A)'s that's also entirely generic content is not
a strong result.

### Step 2: Align the two texts clause by clause
Segment both fragments into comparable clauses/propositions and line them up
side by side (a two-column table works well). Flag any clause in one that
has no clear counterpart in the other. Pay special attention to whether the
low-prior details identified in Step 1b survived intact.

### Step 3: Classify every difference
For each aligned pair (or unmatched clause), classify it into exactly one of:

- **(A) Faithful round trip** — no meaningful difference. Weight this more
  heavily as evidence when it holds on low-prior content (Step 1b); weight
  it lightly when it's only demonstrated on generic content.
- **(B) Ambiguity/redundancy resolved** — the original English was
  genuinely vague on some dimension (evidentiality, semantic role, aspect,
  reality-status, etc. — name which one), the intermediate code forced a
  specific resolution, and the back-translation is simply making explicit
  what the original left implicit or redundant. This is *not* an error —
  it's the compression working as intended. Note whether the resolution
  chosen seems like a reasonable reading of the original or an arbitrary one.
- **(C) Translation error** — real semantic drift: something changed or was
  lost that wasn't just added specificity — a low-prior detail was altered,
  dropped, or invented; a causal relationship changed; a name or number
  changed. Name the likely point of failure (forward encoding, backward
  decoding, or an internal-consistency break where the intermediate
  convention was applied differently than elsewhere in the corpus) using the
  gloss if available. Do not classify something as (C) merely for departing
  from official Ithkuil grammar — that departure is expected; (C) is about
  actual content drift.
- **(D) Register/style drift only** — wording changed (more formal, more
  awkward, different word choice) but no propositional content changed.
  Usually low-stakes but worth noting separately from (B) and (C) so it
  doesn't inflate either count.

### Step 4: Quantify
Give a simple tally: count of (A)/(B)/(C)/(D) differences, **and report it
separately for low-prior vs. high-prior content** per Step 1b. A good result
is mostly (A)/(B) on low-prior content specifically — a clean tally that's
only demonstrated on generic content is not the same achievement and should
not be reported the same way.

### Step 5: Give actionable feedback
For every (C) error, suggest the specific fix and name which step likely
introduced it (forward encoding, backward decoding, or a lexicon/consistency
break — consult `ithkuil-lexicon` if a root looks like it was applied
inconsistently with prior corpus entries). For (B) differences, note them as
evidence *for* the compression-efficiency hypothesis rather than something
to fix.

## Output format
1. Content-predictability classification from Step 1b (low-prior vs.
   high-prior) — stated up front, since it governs how much weight the rest
   of the result carries.
2. Side-by-side aligned comparison table.
3. Classification of each difference (A/B/C/D) with the specific category
   named.
4. Tally counts, split by predictability.
5. Actionable fix suggestions for any (C) errors.

Do not produce a single holistic "these are pretty similar" verdict — the
per-clause classification is the actual deliverable; a summary judgment
without it isn't useful for iterating on the translation skills.

## Common pitfalls to avoid
- Don't default everything to (D) style drift just because the exact wording
  differs — check whether propositional content actually changed first.
- Don't call every difference a translation "error" — a lot of what round
  trips surface is (B), which is the interesting result, not a failure.
- Don't classify a departure from official Ithkuil grammar/lexicon as (C) —
  that departure is expected as the intermediate code optimizes away from
  the source language; (C) is reserved for actual content drift.
- Don't skip naming the specific grammatical category responsible for a (B)
  or (C) classification — "something changed" is not a useful diagnosis.
- Don't report a clean (A)/(B)-heavy tally as strong evidence without
  checking whether the tested content was actually low-prior — a perfect
  score on generic, guessable content proves much less than the same score
  on specific, unpredictable content.
- If no Ithkuil gloss was provided, don't fabricate a specific category
  attribution for (C) errors — say the cause can't be pinned down further
  without the intermediate gloss.
