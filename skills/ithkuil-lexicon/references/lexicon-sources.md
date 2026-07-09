# Ithkuil Lexicon Sources

The grammar (cases, aspect, evidentiality, etc.) is well-documented at
ithkuil.net, but ROOTS are a separate resource from the grammar chapters.
Do not guess a root's consonant cluster from the grammar chapters alone —
look it up in one of these.

## Primary/canonical
- **New Ithkuil Lexicon PDF**: https://ithkuil.net/newithkuil_lexicon.pdf
  (also mirrored at https://ithkuil.net/New_Ithkuil_Lexicon.pdf for an
  earlier point-release — check the version number at the top of whichever
  copy you fetch). This is the closest thing to an official root dictionary:
  organized by semantic category, each root given as a consonant cluster
  (e.g. -SN-, -NY-, -MĻ-) with its full gloss and stem-by-stem meanings.
- **Chapter 10, Lexico-Semantics**: https://ithkuil.net/10_lexico-semantics.html
  — not a root list itself, but explains the organizing logic (semantic
  categories, why concepts are grouped the way they are, how Ithkuil
  generalizes vs. splits meanings compared to English). Useful for judging
  whether a candidate root's scope actually matches your intended concept.

## Community-maintained (verify before trusting — not authored by Quijada)
- **ithkuil.place**: https://ithkuil.place/ — hub page linking to:
  - A collaborative TNIL Roots and Affixes spreadsheet (crowd-sourced,
    computerized edition of the lexicon)
  - A computer-readable root list ("Elamxhí") pulled from the official
    lexicon page
  - "TNIL Community Lexical Supplement" — informal dictionary of roots
    coined by the community that are NOT in Quijada's official lexicon;
    flag anything sourced from here as community-coined, not official,
    if precision/authenticity matters to the user's use case.

## Scale reality check
There are roughly 3600 phonotactically possible root slots, of which only
just over 1000 have assigned official definitions (per Wikipedia's summary
of the current lexicon state) — figures vary slightly by source and lexicon
version, so treat this as approximate, not exact. This means: **many
ordinary English concepts may simply have no official Ithkuil root yet.**
When that happens, do not fabricate one. Options, in order of preference:
1. Check whether the concept can be built from an existing root plus
   derivational affixes/suffixes (Ch. 7) instead of needing its own root.
2. Check the community supplement, clearly flagged as non-official.
3. Report the gap to the user rather than inventing a root — this is a
   real limit of the language's current lexicon, not something to paper over.

## Workflow for looking up a root
1. Check `glossary.md` first — if the concept is already there, use it and
   stop.
2. If not, web_search for the concept alongside "ithkuil root" or "ithkuil
   lexicon" to find which PDF/page section covers it.
3. web_fetch the PDF or page (search first if a direct fetch is rejected —
   see the URL-permission note in `core-categories.md`).
4. Confirm the root's consonant cluster, its full gloss, and which stem (1,
   2, or 3) matches the intended meaning — roots are not single-meaning,
   stems differentiate related senses.
5. Add the confirmed entry to `glossary.md` in the format specified there,
   citing the source URL and noting it needs re-verification if pulled from
   a search snippet rather than a full document read.
