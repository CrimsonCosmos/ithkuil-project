# Ithkuil Glossary — Persistent Root/Concept Lookup

**Glossary version: 0.1** (seed — expand this file across sessions, see workflow in SKILL.md)

## Purpose
This file is the actual persistence mechanism for root choices across fresh
LLM sessions. Since each translation session starts clean (new chat, only
this skill file + the text to translate), THIS FILE — not model memory — is
what keeps "family" mapping to the same root every time. This corpus is
building its own optimized encoding derived from Ithkuil, not a strict copy
of Quijada's dictionary — so this file tracks not just *what* root is used
for a concept, but *where it came from* (official lexicon, an adaptation of
one, or coined for this corpus), so the corpus's own lexicon stays legible
and internally consistent over time. At the end of every session that adds
or confirms a root, the model must output the updated version of this table
so the user can save it and bundle it into the skill package used for the
next session. If this file isn't updated and carried forward, the
consistency gap reopens every session.

## How to use this file (both directions)
- **Before assigning a root to any English concept**: check the table below
  first. If the concept (or a close synonym) already has an entry, reuse
  that exact root/stem — do not generate a new one, even if you think a
  different root might also fit.
- **If the concept isn't in the table**: look it up in the canonical lexicon
  (see `lexicon-sources.md`) rather than inventing a root. Once found, add a
  new row to this table (see format below) and say explicitly at the end of
  your response that you've added it and the user should save the updated
  file.
- **If you cannot find a matching root in the canonical lexicon**: say so
  explicitly. Do not fabricate a root or consonant cluster. Note the gap and
  suggest the user either search manually or treat the concept as
  untranslatable-by-single-root (may need to be expressed periphrastically
  via morphology + a related root instead).

## Entry format
Each row: English concept | root (with dashes, e.g. -MM-) | root's full
gloss/rationale | relevant stem(s) if identified | **provenance** (official
/ official-adapted / corpus-coined) | source citation or adaptation
reasoning | date/session added.

## Seed entries (confirmed from the canonical New Ithkuil lexicon, retrieved
July 2026 — starting scaffold; provenance marked "official" until/unless
adapted)

| English concept | Root | Root gloss (source) | Stem notes | Provenance | Source | Added |
|---|---|---|---|---|---|---|
| family (nuclear family members: parent, child, mother, father, son, daughter) | -MM- | "sanguine members of a nuclear family" | not yet stem-differentiated in this glossary | official | ithkuil.net grammar Introduction/Texts chapter | seed |
| happiness / degree of joy | -QT- | "DEGREE OF POSITIVE EMOTIONAL SATIETY/FULFILLMENT" | Pattern 1, Stem 2, FORMAL designation gives "öqtá" = "degree of happiness/joy"; combine with SUF (Sufficiency) or EXN (Extent/Degree) suffix to specify how much | official | ithkuil.net grammar Introduction (worked "Anna Karenina" example) | seed |
| change / variation / deviation | -SN- | "CHANGE / VARIATION / VERSION / DEVIATION" | Stem 1 = physical/tangible process of change | official | New Ithkuil Lexicon PDF (ithkuil.net) | seed |
| choice / alternative / option | -NY- | choice made / having an alternative available | Stem 1 = a choice (to be) made; Stem 2 = state of having an alternative (implies limited number of choices) | official | New Ithkuil Lexicon PDF (ithkuil.net) | seed |
| obscurity / ambiguity / stealth | -MĻ- | "OBSCURITY / AMBIGUITY / STEALTH / SURREPTITIOUSNESS" | not yet stem-differentiated | official | New Ithkuil Lexicon PDF (ithkuil.net) | seed |
| find / discover (via directed search) | -ND- | discovery made through directed inquiry/investigation (distinct from incidental finding) | not yet stem-differentiated | official | New Ithkuil Lexicon PDF (ithkuil.net), cross-ref from -MĻ- entry | seed |
| search / seek (unknown location) | (root TBD, appears near -SN- in lexicon) | "act of searching/seeking/looking for something specific whose location is unknown" | Stem 1 | official (unconfirmed exact form) | New Ithkuil Lexicon PDF (ithkuil.net) | seed — root consonant string not fully confirmed, re-verify |

## Known gaps / not yet looked up
(Add concepts here as you encounter them but haven't yet confirmed a root,
so future sessions know what's still missing rather than re-discovering the
same gap.)

- (empty — populate as translation work proceeds)

## Changelog
- v0.1 (seed): initial six entries pulled from search snippets of the
  canonical grammar/lexicon during skill creation. Flagged for
  re-verification against the live PDF before being trusted for anything
  high-stakes, since these were extracted from search result excerpts, not
  a full direct read of the source document.
