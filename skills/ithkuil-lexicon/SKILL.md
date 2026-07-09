---
name: ithkuil-lexicon
description: Look up, adapt, and consistently reuse roots for an Ithkuil-derived optimized encoding when translating between English and this intermediate language. Use any time a translation task requires choosing a root/lexeme for an English concept, whether producing new text or parsing it back to English. Not a strict-conformance check against official Ithkuil — the corpus builds its own optimized derivative, and official Ithkuil is a starting scaffold to adapt from, not a spec to match exactly. Guarantees internal consistency via a persistent, versioned glossary (references/glossary.md), labeled by provenance (official / official-adapted / corpus-coined), carried forward across sessions. Also caches confirmed exact grammar forms (references/grammar-cache.md) so live-grammar-site lookups aren't repeated every fragment. Pairs with english-to-ithkuil, ithkuil-to-english, verbose-english-paraphrase, and translation-loss-judge as the grounding step underneath all of them.
---

# Ithkuil Lexicon, Grammar Cache & Persistent Glossary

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

This skill also maintains a **second, parallel cache for confirmed grammar
forms** (`references/grammar-cache.md`) — separate from roots, but solving
the same underlying cost problem: `english-to-ithkuil` and
`ithkuil-to-english` both need to verify exact category forms (a case's
vowel string, an affix's exact shape) against the live grammar, and without
a cache, the same category gets re-fetched from ithkuil.net every time it
comes up in a new fragment, even though its form never changes once
confirmed. See "Grammar form caching" below for that workflow — it mirrors
the root workflow but is a distinct file, since roots and grammar forms are
different kinds of state with different lookup patterns.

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

## Grammar form caching (separate from root lookup above)
This is a distinct, parallel workflow using `references/grammar-cache.md`
instead of `glossary.md`. Use it whenever you (or `english-to-ithkuil` /
`ithkuil-to-english`) need to confirm the exact phonological form of a
grammar category — a case's vowel string, an affix's exact shape, a
Version's tone — rather than a root word.

### GC Step 1: Check the cache first
Before fetching anything live from the grammar site, search
`grammar-cache.md` for the specific category/value you need. If it's there
and marked `confirmed`, use it directly — don't re-fetch "just to be sure."
If it's marked `uncertain`, treat it as a starting hypothesis worth
verifying rather than either blindly trusting or blindly re-fetching it.

### GC Step 2: If not cached, fetch live
Follow the normal live-verification workflow (`web_search` → `web_fetch`
against ithkuil.net, per `core-categories.md`'s version-confusion warning)
exactly as described in `english-to-ithkuil`/`ithkuil-to-english`.

### GC Step 3: Record the result
Add a new row to `grammar-cache.md` (format specified in the file itself):
category, value, exact form, context/conditions where it applies, source
citation, confidence, and that it was added this session — so the next
run, even in a different session, doesn't pay the fetch cost again.

### GC Step 4: Surface the update
Same as Step 5 above — tell the user what was added to
`grammar-cache.md` this session, since it needs to be carried forward the
same way the glossary does.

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
- Don't re-fetch a grammar form from the live site when `grammar-cache.md`
  already has a `confirmed` entry for it — that's the exact repeated cost
  this cache exists to eliminate.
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
