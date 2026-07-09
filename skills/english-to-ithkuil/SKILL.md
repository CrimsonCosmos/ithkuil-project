---
name: english-to-ithkuil
description: Translate English text into an Ithkuil-derived optimized encoding — starting from John Quijada's grammar (designed for maximal grammatical precision and disambiguation) as a scaffold, adapted where useful rather than copied exactly. Useful standing on its own for a single conversation — no corpus, queue, or orchestrator required — whenever the user asks to translate, render, or convert English (or other language) text into Ithkuil, or asks for an "Ithkuil version" of a sentence/passage, or wants to re-express something in a more disambiguated form. Always use this skill rather than attempting a from-memory translation — Ithkuil's ~96 cases, 14 validations, 9 configurations, and combinatorial affix system are too easy to get subtly wrong without checking the source grammar as a starting point. Pairs with ithkuil-to-english for round-trip translation-loss testing when that's specifically wanted, and requires the ithkuil-lexicon skill for actual root-word selection.
---

# English → Ithkuil Translation

## Standalone use
This skill is meant to be useful on its own, in a single conversation, for
anyone who wants to re-express something in a more disambiguated encoding
or just get an "Ithkuil version" of a passage — no corpus, queue, or
orchestrator required. The glossary/grammar-cache machinery (via
`ithkuil-lexicon`) is worth using even for a one-off request, since it
keeps a single session's translation internally consistent and gives you a
real starting lexicon instead of inventing roots from scratch — but nothing
here depends on those files persisting afterward if you don't want them to.
The corpus-building path (`ithkuil-corpus-orchestrator` and friends) is a
separate, optional use of this same skill for anyone specifically
accumulating fragments toward a possible future training corpus.

## Purpose and honesty about limits
This skill produces text in an **Ithkuil-derived optimized encoding** — it
starts from Quijada's grammar as a well-designed scaffold of categories
(case, evidentiality, aspect, etc.), not as a spec that must be matched
exactly. Deviating from official Ithkuil is expected and acceptable when a
category genuinely doesn't fit, or when a more efficient convention
serves this translation better — but every deviation must be logged, not
silent, so it's a deliberate design choice you (or a future session) can
evaluate rather than untracked drift. What must stay non-negotiable
regardless of deviation: (1) the encoding must remain internally
consistent within whatever scope matters — a single conversation at
minimum, a whole corpus if you're building one (see `ithkuil-lexicon`'s
glossary), and (2) it must actually carry the source content through a
round trip if you check one — see `translation-loss-judge`. This skill's
job is to make translations as accurate and as traceable as they can
realistically be by:
1. Grounding every category choice in the actual grammar as a starting point
   (via `references/core-categories.md` and live chapter fetches), not
   free-form guessing — then explicitly logging any deliberate departure.
2. Making every grammatical decision **visible** to the user, so errors and
   intentional adaptations are both easy to spot — not hidden inside an
   opaque "translation."
3. Flagging genuine uncertainty rather than presenting a guess as settled.

Do not present output as definitively correct official Ithkuil. Present it
as a best-effort, decision-transparent encoding for the user to review —
noting explicitly which choices are straight from the source grammar and
which are deliberate adaptations.

## Workflow

### Step 1: Read the reference
Read `references/core-categories.md` before starting. It gives the category
map, known version-confusion warning, and chapter URLs.

### Step 2: Semantic analysis of the source text (do this in English, visibly)
Before touching Ithkuil morphology, break the input sentence-by-sentence into:
- **Core lexical concepts** (the actual roots you'll need — nouns/verbs/states)
- **Semantic role** of each participant (not English grammatical role — e.g.
  is this a stimulus, experiencer, agent, force, patient, content? See Ch. 4
  case chapter for the semantic-role framework)
- **Evidential status** of each clause — is the speaker directly observing,
  inferring, recalling, speculating, reporting hearsay? This determines
  Validation and is usually the single biggest source of "lost nuance" if
  skipped.
- **Aspectual/goal status** — is this action goal-oriented, completed,
  attempted-but-failed, ongoing, habitual? This determines Version/Aspect.
- **Certainty/reality status** — is this real, hypothetical, contrary-to-fact?
  This determines Essence.

Show this analysis to the user as a short table or list before producing any
Ithkuil forms. This is the step where most "meaning" decisions actually
happen — the morphology afterward is largely mechanical once these are fixed.

### Step 2b: Get roots from the lexicon skill, not from memory
For every lexical concept identified in Step 2, use the `ithkuil-lexicon`
skill to obtain (or confirm) the actual root — check its glossary first,
then its lexicon-lookup workflow if not found. Do not generate a
consonant-cluster root yourself without going through that skill; an
invented-but-plausible root is a silent failure mode this pairing exists to
prevent. If `ithkuil-lexicon` isn't available in this session, say so
explicitly and flag every root used as unverified.

### Step 3: Select grammatical categories explicitly
For each root, explicitly state your chosen value for: Configuration,
Affiliation, Perspective, Extension, Essence, Context, Designation, Case,
and (for verb-like formatives) Valence, Version, Validation. Do this as a
labeled list per word, e.g.:

```
family (root: ...)
  Configuration: AGGREGATIVE (families as a collective class, not one instance)
  Case: OBLIQUE / CONTENT (subject of a non-causal descriptive state)
  Perspective: ...
```

When you are not confident which value is correct, say so explicitly and
pick the most defensible option rather than silently guessing — e.g. "Case:
likely OBLIQUE, but could argue for STIMULATIVE depending on whether X is
framed as cause — flagging this as uncertain."

If official Ithkuil's category set doesn't cleanly fit what you're trying to
encode, it's fine to adapt a category's usage or boundary — but say so
explicitly ("using EFFECTIVE version here in a slightly broader sense than
the source grammar defines, to cover X, because Y") rather than silently
picking the closest official label and moving on. A logged adaptation is
useful corpus data; an unlogged one is just drift.

### Step 4: Verify the form — cache first, live grammar only if not cached
For any case, affix, or morpheme whose exact phonological form
(vowel/consonant string) you are not certain of from `references/core-categories.md`
alone:
1. **Check `skills/ithkuil-lexicon/references/grammar-cache.md` first.**
   If the category/value is there and marked `confirmed`, use it directly —
   do not re-fetch from the live grammar. This is the single biggest cost
   lever in this skill; skipping it means paying a live-fetch cost on every
   fragment for categories that never change.
2. **Only if not cached**, fetch the relevant chapter live:
   - Try `web_fetch` on the chapter URL first.
   - If that fails with a permissions error, `web_search` for the chapter
     (e.g. "ithkuil.net chapter 4 case morphology [specific case name]") and
     fetch the resulting URL.
   - Confirm you're pulling from the current ithkuil.net grammar and not an
     older Ilaksh/New Ithkuil snapshot with different case counts (see the
     version-confusion note in the reference file).
3. **Write newly confirmed forms back to `grammar-cache.md`** before
   finishing (per `ithkuil-lexicon`'s "Grammar form caching" workflow), so
   the next fragment — even in a different session — doesn't pay this fetch
   cost again.

### Step 5: Assemble the formative and present it
Show:
1. The final Ithkuil form(s).
2. A morpheme-by-morpheme gloss (interlinear style, like the grammar's own
   worked examples in the Texts chapter) so the user can see exactly which
   piece encodes which category.
3. A short note on any category choices flagged as uncertain in Step 3.

### Step 6: Invite the round-trip check
Suggest the user (or you, in the same conversation) run the result through
the `ithkuil-to-english` skill to back-translate and check for drift — this
is the actual accuracy signal, more reliable than confidence in the forward
pass alone.

## Output format
Always show your work (semantic analysis → category selections → final
form + gloss). Never just output a bare Ithkuil string with no breakdown —
an unglossed string gives the user nothing to check for errors against.

## Common pitfalls to avoid
- Don't default every case to a generic/oblique choice out of laziness —
  the whole value of this encoding is semantic-role precision; pick the
  case/category that actually matches the role.
- Don't skip Validation (evidentiality) — it's easy to forget since English
  doesn't grammaticalize it, but it's often the category doing the most
  "precision work" versus English.
- Don't mix case/affix data from different Ithkuil version snapshots when
  using the official grammar as your starting reference.
- Don't claim more confidence in phonological exactness than you have —
  flag it instead.
- Don't silently adapt a category's meaning without logging it — an
  unlogged deviation is indistinguishable from an error later, which
  defeats the point of building a traceable, internally consistent
  encoding.
