---
name: ithkuil-lexicon
description: Look up, adapt, and consistently reuse roots for an Ithkuil-derived optimized encoding when translating between English and this intermediate language. Use any time a translation task requires choosing a root/lexeme for an English concept, whether producing new text in the encoding or parsing it back to English. Not a strict-conformance check against official Ithkuil — the corpus builds its own optimized derivative, and official Ithkuil is a starting scaffold to adapt from, not a spec to match exactly. What this skill guarantees is internal consistency, via a persistent, versioned glossary (references/glossary.md), labeled by provenance (official / official-adapted / corpus-coined), carried forward across sessions so the same English concept always maps to the same root, since fresh sessions have no memory otherwise. Pairs with english-to-ithkuil, ithkuil-to-english, verbose-english-paraphrase, and translation-loss-judge as the lexical grounding step underneath all of them.
---

# Ithkuil Lexicon & Persistent Glossary

## Why this skill exists
The other Ithkuil-derived skills handle grammar (case, aspect, evidentiality,
configuration) using Quijada's original categories as a starting scaffold,
adapted as the corpus's own optimized encoding evolves. But grammar alone
doesn't guarantee root consistency — without this skill, the same English
concept could get a different invented root every session, which would
break the corpus regardless of how good the grammar is. This skill's job is
**not** to enforce conformance to the official Ithkuil lexicon. It is to
(1) start from the official lexicon as a sensible, well-designed source of
candidate roots rather than reinventing from scratch, and (2) maintain a
glossary that is the actual cross-session memory, so that whatever root gets
chosen — official or adapted — stays the same every time that concept comes
up again. Internal consistency is the goal; matching Quijada's dictionary is
a convenience, not a requirement.

## The cross-session model this skill assumes
Each translation session is expected to be a new, isolated chat containing
only: the text to encode/decode, and this skill (plus whichever translation
skill is doing the actual work). That isolation is intentional — it removes
conversational bias from the judging process. The tradeoff is that nothing
persists automatically between sessions. **This skill's `references/glossary.md`
file is the only thing standing in for that missing memory.** Concretely:

1. At the start of a session, read `glossary.md` in full before doing any
   root lookups.
2. During the session, whenever a new root is confirmed or an existing one
   reused, note it.
3. **At the end of the session, output the full updated `glossary.md`
   content** (or a clearly marked diff/appendix of new entries) so the user
   can save it and replace the file in the skill package before the next
   session. If this step is skipped, every gain from that session's lookups
   is lost the next time a fresh session starts.

Say this explicitly to the user at the end of any session where the
glossary changed — don't let an updated glossary silently stay only in the
conversation transcript.

## Workflow

### Step 1: Check the glossary first
Before choosing a root for any English concept, search `glossary.md` for it
or a close synonym. If found, use the exact same root/stem recorded there —
do not re-derive or second-guess it, even if a different root now seems
plausible. Consistency across the corpus matters more than any single
session's judgment about which root is "more correct."

### Step 2: If not found, check the official lexicon as a starting candidate
Follow the workflow in `references/lexicon-sources.md`: check the official
New Ithkuil Lexicon PDF first — it's a well-designed set of candidate roots
and a good default, not a requirement to match exactly. If an official root
fits the concept well, use it. If it's close but not quite right, adapting
it (or its scope) is legitimate — this corpus is building its own optimized
derivative, not a copy. Whatever you choose, don't fabricate a root with no
traceable rationale at all — "adapted from official root X because Y" is
fine; "sounds plausible" is not, since it breaks the ability to reason about
why the corpus's lexicon looks the way it does.

### Step 3: If genuinely no good starting point exists
If no official root fits even loosely:
- Check whether it can be derived from an existing root (official or
  already-adapted, per the glossary) plus affixes/suffixes rather than
  needing a new one.
- If not, it's fine to coin a new root for the corpus's own lexicon —
  but log the reasoning (what concept it covers, why nothing existing
  fit) so it's traceable and reusable, not a one-off improvisation.
  Note it clearly in `glossary.md` as "corpus-coined," distinct from
  "official" or "official-adapted."

### Step 4: Record the result
Add a new row to `glossary.md` (format specified in the file itself):
English concept, root, root's gloss/rationale, relevant stem, provenance
(official / official-adapted / corpus-coined), and that it was added this
session. If a concept was checked but no reasonable root could be settled
on, log it under "Known gaps" instead so future sessions don't repeat the
same unresolved lookup from scratch.

### Step 5: Surface the update
At the end of the response, explicitly tell the user which glossary
entries are new or changed this session, and remind them to save the
updated `glossary.md` into the skill package before starting the next
fresh session — this is the step that actually closes the loop.

## Interaction with the other skills
- `english-to-ithkuil` should consult this skill before finalizing any root
  choice in its Step 3 (category selection) — the root is chosen here, the
  grammar wrapped around it there.
- `ithkuil-to-english` should consult this skill when parsing an unfamiliar
  root, to check whether it matches a known glossary entry before treating
  it as novel.
- `translation-loss-judge` can use glossary mismatches (same English
  concept translated with two different roots across sessions) as a
  distinct class of error worth flagging — this indicates the glossary
  wasn't carried forward correctly, not a grammatical mistake.

## Common pitfalls to avoid
- Don't silently pick a "close enough" root without checking the glossary
  first — that's exactly the inconsistency this skill exists to prevent,
  and it matters more than whether the root matches Quijada's dictionary.
- Don't leave a root's provenance (official / official-adapted /
  corpus-coined) unlabeled — future sessions and `translation-loss-judge`
  need that distinction to reason about the corpus's own lexicon later.
- Don't forget to output the updated glossary at the end of a session —
  an unsaved update is functionally the same as never having looked it up.
- Don't overwrite an existing glossary entry based on a single session's
  fresh judgment without flagging it clearly as a correction (with
  reasoning) — silent changes make the glossary's history untrustworthy.
