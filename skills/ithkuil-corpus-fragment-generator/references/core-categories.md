# Ithkuil Core Grammatical Categories — Quick Reference

Source of truth: https://ithkuil.net (John Quijada's current published grammar,
chapters 1-12). This file is a navigational overview only — it is NOT a
substitute for consulting the live chapters when actually selecting a specific
case, affix, or morpheme. Treat every specific form (vowel string, consonant
cluster, exact affix) as something to verify against the source, not recall
from memory or from this file.

## Why this matters for translation accuracy
Ithkuil categories combine combinatorially (9 x 4 x 4 x 6 x 2 x 4 x 2 x 96 x 14
x ... ). There is no shortcut around checking the actual chapter for any
category you are about to assign — guessing at a plausible-sounding affix is
exactly the failure mode this skill exists to prevent. When in doubt, fetch
the relevant chapter (URLs below) before committing to a form.

## Category map (formatives inflect for all of these)

| Category | Cardinality | Chapter | Notes |
|---|---|---|---|
| Configuration | 9 values (UNIPLEX, DUPLEX, DISCRETE, AGGREGATIVE, SEGMENTATIVE, COMPONENTIAL, COHERENT, COMPOSITE, MULTIFORM) | Ch. 3 | Shape/plurality of the concept, not simple singular/plural |
| Affiliation | 4 values | Ch. 3 | Relation of instance to its class/category |
| Perspective | 4 values (bounded, unbounded, collective/generic, spatio-temporal-neutral abstraction) | Ch. 3 | Closest analog to number/tense, but not equivalent |
| Extension | 6 values | Ch. 3 | Degree/manner of a concept's spatial-temporal extent |
| Essence | 2 values (NORMAL, REPRESENTATIVE or hypothetical/contrary-to-fact — verify exact term in chapter) | Ch. 3 | Real vs. hypothetical/contrary-to-fact framing |
| Context | 4 values (EXISTENTIAL, FUNCTIONAL, REPRESENTATIONAL, AMALGAMATE) | Ch. 3 | Which aspect of the concept is psychologically foregrounded |
| Designation | 2 values (informal/formal — verify exact terms) | Ch. 3 | Register |
| Case | 72 primary cases + 24 comparison cases = 96 total | Ch. 4, Ch. 6 | Semantic role, NOT surface grammatical role (no subject/object) |
| Valence | 14 values (MONOACTIVE, PARALLEL, COROLLARY, RECIPROCAL, COMPLEMENTARY, NONRELATIONAL, DUPLICATIVE, DEMONSTRATIVE, RESISTIVE, IMITATIVE, CONTINGENT, PARTICIPATIVE, INDICATIVE, MUTUAL) | Ch. 5 | Relation between participants of a verb |
| Version | 6 values (PROCESSUAL, COMPLETIVE, INEFFECTUAL, INCOMPLETIVE, POSITIVE, EFFECTIVE) | Ch. 5 | Goal-orientation / actualization of intent, marked by tone |
| Validation (evidentiality) | 14 values — 5 non-hearsay, 9 hearsay (split by trustworthy/verifiable) | Ch. 5 | How the speaker knows what they're asserting — approximable in English only via clumsy paraphrase (reportedly, presumably, allegedly, I have a feeling that...) |
| Affixes | ~1800 optional suffixes | Ch. 7 | Derivational/modificational layer on top of the above |
| Comparison cases | 24 (8 "Q" values x 3 "S" values) | Ch. 6 | Used for comparisons between two entities |

## Root/stem system
- Semantic roots diversify into stems (3 stems per root), which combine with
  Form, Mode, and Pattern to produce actual words (Ch. 2, Ch. 3).
- Nouns and verbs are NOT cognitively distinct in Ithkuil — same formatives,
  "reified" (nominalized) vs. "activized" (verbalized) derivation (Ch. 3, Ch. 5).
- Word-roots fall into ~17 morpho-semantic classes (per some grammar
  revisions) — verify current class count in Ch. 10 (Lexico-Semantics)
  before relying on it.

## Known version confusion — READ THIS FIRST
Multiple public Ithkuil "versions" exist with DIFFERENT case counts and rules:
- **Ithkuil (2004, original)** — sometimes cited with 96 cases under a
  different scheme.
- **Ilaksh (2007ish predecessor name)** — 96 cases, different internals.
- **New Ithkuil / Ithkuil III (2011 revision)** — cited with 68 cases in some
  sources.
- **Ithkuil IV / current ithkuil.net grammar** — 72 primary + 24 comparison
  cases (96 total), the categories tabled above.

Different snapshots/mirrors online (ithkuil.net, ithkuil.place mirrors,
archive.org PDFs, Scribd uploads) may reflect different versions. Always
confirm which version a source page belongs to before pulling specific forms
from it, and do not mix case tables or affix values across versions. Default
to the live ithkuil.net chapters unless the user asks for a specific
historical version.

## Key chapter URLs (fetch as needed — do not assume you already know the contents)
- Ch. 1 Phonology: https://ithkuil.net/01_phonology.html (verify exact path by searching if fetch fails)
- Ch. 2 Morpho-Phonology: https://ithkuil.net/02_morphophonology.html
- Ch. 3 Basic Morphology: https://ithkuil.net/03_morphology.html
- Ch. 4 Case Morphology: https://ithkuil.net/04_case.html
- Ch. 5 Verb Morphology: https://ithkuil.net/05_verbs_1.html
- Ch. 6 More Verb Morphology: https://ithkuil.net/06_verbs_2.html
- Ch. 7 Affixes: https://ithkuil.net/07_affixes.html (verify path)
- Ch. 11 Writing System: https://ithkuil.net/11_script.htm
- Texts/worked examples: https://ithkuil.net/texts.html

IMPORTANT: web_fetch can only retrieve URLs that have already appeared via
web_search or a prior fetch in the current conversation. If a direct fetch of
one of the above URLs fails with a permissions error, run web_search for the
chapter name/number first (e.g. "ithkuil.net chapter 7 affixes") and then
fetch the URL that appears in the search results.
