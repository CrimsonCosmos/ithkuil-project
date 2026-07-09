# Ithkuil Grammar Cache — Confirmed Forms

**Cache version: 0.1** (seed — grows across runs, see workflow in the
consuming skills)

## Purpose
`references/core-categories.md` is a light overview — a map of *which*
categories exist, not their exact phonological forms. Confirming an exact
form (a specific case's vowel string, a specific affix's exact
consonant/vowel shape, a specific Validation marker's form) currently
requires a live `web_fetch`/`web_search` against ithkuil.net. That's real
token and latency cost, and — critically — **the same category gets
re-fetched from scratch every time it comes up in a new fragment**, even
though its form never changes once confirmed. This file exists so that
cost is paid once per category, not once per fragment.

## How to use this file (both Encode and Decode)
- **Before fetching anything live**, check this file for the category/form
  you need. If it's already here, use it directly — do not re-fetch to
  "double check" unless you have a specific reason to distrust the cached
  entry (e.g. the user reports the grammar site has been updated, or the
  cached entry itself is flagged uncertain below).
- **If not found**, fetch it live as the other skills describe, then
  **add it here** before finishing your response, so the next run — even
  in a different session — doesn't pay the fetch cost again.
- Flag any cached entry you're not fully confident in as `uncertain` in
  the Confidence column rather than silently trusting or silently
  re-verifying it every time — that's a middle ground that avoids both the
  re-fetch cost and false confidence.

## Entry format
Category | specific value/name | exact form (vowel/consonant string,
affix, tone, etc.) | conditions/context where this form applies | source
citation | confidence (confirmed / uncertain) | date added.

## Seed entries (from direct grammar-chapter reads during this project's
construction — see `ithkuil-lexicon/references/lexicon-sources.md`-style
citation discipline; re-verify before high-stakes use since these were
pulled from search-result excerpts, not a full document read)

| Category | Value | Form | Context/conditions | Source | Confidence | Added |
|---|---|---|---|---|---|---|
| Case | CONTRASTIVE | -ie- or -ue- | -ie- after Cr stems ending in -w; -ue- after Cr stems ending in -y; either permissible after other stems | ithkuil.net Ch. 4 (Case Morphology) | confirmed | seed |
| Case | COMPOSITIVE | -io- or -uo- | -io- after Cr stems ending in -w; -uo- after Cr stems ending in -y; either permissible after other stems | ithkuil.net Ch. 4 | confirmed | seed |
| Version | PROCESSUAL | falling tone | default version; non-goal-oriented acts/states | ithkuil.net Ch. 5 (Verb Morphology) | confirmed | seed |
| Case count (current grammar) | — | 72 primary + 24 comparison = 96 total | applies to the CURRENT ithkuil.net grammar only — do not apply to 2004 Ithkuil (different scheme), Ilaksh (96 cases, different internals), or 2011 New Ithkuil (68 cases) | ithkuil.net Ch. 4, Ch. 6 | confirmed | seed |

## Known gaps
(Log categories/forms that were needed but couldn't be confirmed, so future
runs don't repeat a failed fetch attempt from scratch.)

- (empty — populate as translation work proceeds)

## Changelog
- v0.1 (seed): four entries confirmed during initial skill construction,
  flagged for re-verification against a full document read before
  high-stakes use.
