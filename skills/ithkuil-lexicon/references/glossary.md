# Ithkuil Glossary — Persistent Root/Concept Lookup

**Glossary version: 0.2** (expanded during Encode run on fragment unreasonable-love-01, see workflow in SKILL.md)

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

## Entries added during Encode of fragment unreasonable-love-01 (2026-07-08)

| English concept | Root | Root gloss (source) | Stem notes | Provenance | Source | Added |
|---|---|---|---|---|---|---|
| remember / know (persistent memory) | -MZ- | "REMEMBER / RECALL / MEMORY / MEMORIZATION" | Stem 2 = retention of something past into present (used for "I still know") | official | New Ithkuil Lexicon PDF (ithkuil.net), full document read | 2026-07-08 |
| color / shade (general) | -ŠP- | "COLOR" — Stem 1 = something having a particular color | Stem 1 | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| grey | -CV- | "GRAY" — Stem 1 = something gray | Stem 1 (Stem 2 = light-gray, Stem 3 = dark-gray) | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| green | -ČW- | one of 8 primary color roots — Stem 1 = green | Stem 1 (Stem 2 = yellowish-green/chartreuse, Stem 3 = light-bluish green/teal) | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| see / eye / stare / notice | -Ẓ- | "SEE / SIGHT / VISION" — Stem 1 = act of seeing; Stem 2 = eye (organ); Stem 3 = visual faculty. Derivations list includes stare, gawk, glance | Stem 1 (act) and Stem 2 (organ) both used | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| sibling / sister | -SR- | "SIBLING RELATIONS" — Stem 1 = sibling (use SEX affix for gender) | Stem 1 + SEX affix | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| end / cease / terminate | -MPR- | "TERMINATION / FINISH / END / FINALITY / COMPLETION" | Stem 1 = state/act of ending | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| speak / say / tell (linguistic communication) | -M- | "LINGUISTIC COMMUNICATION / SPEAK / SAY / TELL" | Stem 1 = spoken/written/signed utterance; used for "spoke," "told," "said" | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| measurement / tally / review (mental) | -ZDR- | "MEASUREMENT / DISCERNMENT / COLLATION" | Stem 1 = act of measuring/quantifying | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| comparison / contrast / difference | -ZD- | "COMPARISON / CONTRAST / DISTINGUISH / MATCHING" | Stem 1 = act of comparison; adapted (negated) for "touch/affect" and "outnumber" and "different" and "verify" senses in this session | official-adapted | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| marry / marriage / union | -MFL- | "UNION / BETROTHAL / MARRIAGE" | Stem 3 = state/act of being married; to marry | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| write / compose (in writing) | -Ň- | "WRITE / INSCRIPTION / COMPOSE IN WRITING" | Stem 2 = written composition; to author/compose | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| happen / occur | -PS- | "HAPPEN / OCCUR(ENCE) / MANIFEST / EVENT" | Stem 1 | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| audibility / loudness / quiet (low-degree) | -TKR- | "AUDIBILITY / EMISSION OF SOUND / LOUDNESS" | Stem 1 = state of being audible/audible volume; low-degree affix used for "went quiet" | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| eat / drink / nutritional consumption (base for "diner") | -TX- | "EAT / DRINK / NUTRITIONAL CONSUMPTION" | used compositionally + place-nominalizing derivation for "diner"; no dedicated restaurant root exists | official-adapted | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| bench / booth-seating | -KŠTL- | "BENCH / COUCH / FUTON" | used for "booth" (diner booth seating) | official-adapted | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| autumn (season) | -ŇŠ- | "AUTUMN (SEASON) / AUTUMN-RELATED NATURAL PHENOMENON" | not yet stem-differentiated | official | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| touch / affect (emotionally) | -FT- | "TOUCH / FEEL / TEXTURE / TACTILE PERCEPTION" | used metaphorically (negated) for "none of that arithmetic touches..." | official-adapted | New Ithkuil Lexicon PDF (ithkuil.net) | 2026-07-08 |
| decide / decision (new sense of existing root) | -NY- (reused) | see seed entry above — Stem 1 "choice (to be) made" reused for "decide," combined with EFFECTIVE Version rather than a separate root | Stem 1 | official-adapted | New Ithkuil Lexicon PDF (ithkuil.net); reuses existing glossary root, adds new sense | 2026-07-08 |

## Known gaps / not yet looked up
(Add concepts here as you encounter them but haven't yet confirmed a root,
so future sessions know what's still missing rather than re-discovering the
same gap.)

- "decide" as a dedicated root (currently using adapted -NY-)
- "forget" as a dedicated root (currently using negated -MZ-)
- "restaurant / diner" as a dedicated root (currently using compositional -TX-)
- "doubt" as first-person subjective epistemic stance (currently using broadened DUBITATIVE Validation, officially hearsay-only)
- "assume / presume" as first-person stance (currently using broadened PUTATIVE Validation, officially hearsay-only)
- "admit / confess"
- "attempt / try" as a distinct root (currently using Version category instead)
- "quiet / silence" as a standalone root (currently using low-degree -TKR-)
- proper nouns (personal names, place names) — phonetically transliterated only, not verified against Ithkuil phonotactic constraints

## Changelog
- v0.1 (seed): initial six entries pulled from search snippets of the
  canonical grammar/lexicon during skill creation. Flagged for
  re-verification against the live PDF before being trusted for anything
  high-stakes, since these were extracted from search result excerpts, not
  a full direct read of the source document.
- v0.2 (2026-07-08): +18 entries (17 new roots + 1 adapted sense of
  existing -NY-) added during Encode subagent run on fragment
  unreasonable-love-01. Sourced from a full-document read of the New
  Ithkuil Lexicon PDF per the subagent's own report (not search snippets),
  so these carry higher confidence than the v0.1 seed entries. Notable
  systematic deviation introduced this version: DUBITATIVE and PUTATIVE
  Validations (officially hearsay-only categories) broadened to cover
  first-person subjective doubt/presumption — flagged as the most
  consequential adaptation in this run, worth close attention in the
  Judge report.
