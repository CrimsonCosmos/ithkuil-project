---
name: ithkuil-corpus-fragment-generator
description: Draft the original English fragments that seed the optional Ithkuil-derived corpus-building pipeline, before any encoding happens — only relevant if you're specifically accumulating fragments toward a possible future training corpus, not needed for standalone use of the translation skills. Use this skill whenever the user wants to write, brainstorm, or generate source text for the encode/decode/judge loop, wants to add fragments to corpus/queue.md, or asks for text "for the corpus," "to encode," or "to test the pipeline." This is a human-facing, interactive, iterative skill (unlike the isolated pipeline subagents) — the user reviews and approves subject matter here before anything is encoded. Deliberately favors content with specific, unpredictable details (exact names, numbers, causal chains, evidential distinctions) over generic prose, since translation-loss-judge only gives a meaningful signal on content that can't be reconstructed by guessing.
---

# Ithkuil Corpus Fragment Generator

## What this skill is for, and why it's kept separate
This is Step 0 of the pipeline — the human-facing step, deliberately kept
outside the isolated Encode/Decode/Judge subagent chain. Unlike those
skills, this one is meant to be interactive and iterative: the user picks
topics, reviews drafts, asks for revisions, and approves subject matter
before anything gets encoded. It's also the one skill in this project the
user is expected to tweak directly and often (tone, topic areas, density
targets) without touching the pipeline's isolation guarantees at all.
Keeping it separate means changing how fragments are generated never risks
accidentally weakening Decode's blindness or Judge's neutrality — those
live in other skill files untouched by edits here.

## The core design requirement: write for the test, not just for content
A fragment full of pleasant, generic prose will pass through the pipeline
looking clean regardless of whether the encoding is doing any real work —
`translation-loss-judge` classifies that kind of pass as weak evidence,
per its own Step 1b. This skill's job is to make sure that problem doesn't
happen at the source, by deliberately writing fragments dense in exactly
the kind of content that can't be reconstructed by guessing:

- **Specific, arbitrary facts**: exact names, numbers, dates, quantities,
  places — details a model could not fill in correctly from genre
  expectation alone.
- **Explicit evidential status**: mix direct observation, inference,
  hearsay (trusted/untrusted, verifiable/not), and speculation within the
  same fragment — don't let everything default to plain assertion. Use
  concrete phrasing like "I saw X myself," "she told me Y, though I have no
  way to confirm it," "it's likely that Z, based on..." so there's a real
  evidential distinction for Encode to capture and Decode to either
  preserve or flatten.
- **Nontrivial causal chains**: sequences where A causes B which enables C,
  with the causal mechanism specific enough that a vaguer paraphrase would
  lose it.
- **Aspectual variety**: mix completed, ongoing, attempted-and-failed, and
  habitual actions rather than defaulting to simple past/present.
- **Reality-status variety**: include at least one hypothetical,
  counterfactual, or explicitly uncertain claim alongside factual ones.
- **Comparisons with a specific basis**: "X was colder than Y by mid-
  afternoon" rather than just "X was cold" — gives the comparison-case
  machinery something real to do.

A good fragment reads a little unusual precisely because it's dense with
this kind of material — that's a feature, not a sign it needs to be
smoothed into more natural-sounding prose.

## Workflow

### Step 1: Establish topic and constraints with the user
This is interactive — ask about (or take direction on) subject matter,
length, tone, and whether there's a particular category from
`references/core-categories.md` the user specifically wants stress-tested
this round (e.g. "I want a fragment that really exercises evidentiality" or
"give me something with a lot of hypothetical/counterfactual content").
Don't skip straight to generating a full fragment on a topic the user
hasn't actually confirmed interest in — subject-matter approval is meant to
happen here, before any encoding investment.

### Step 2: Draft the fragment
Write the fragment, consciously hitting several of the checklist items
above rather than however many happen to occur naturally. Keep length
reasonable for a single pipeline test run (a paragraph or a few, not a full
document) unless the user wants a longer batch.

### Step 3: Self-check against the density checklist
Before presenting the draft, go through the checklist explicitly and note
which elements are present and where (e.g. "evidential variety: yes — one
direct-observation clause, one hearsay clause; causal chain: yes, the
weather to the delay to the missed connection; comparison: no — could add
one if you want"). Offer to revise if coverage is thin.

### Step 4: Get user approval
Present the fragment and the checklist coverage together. Revise based on
feedback — on subject matter, tone, or checklist density — until the user
is satisfied. This is the point in the whole project where subject-matter
judgment belongs; don't defer it downstream.

### Step 5: Format for the queue
Once approved, format the fragment for `corpus/queue.md` (one entry per
fragment, plainly delimited) so the orchestrator can pull it directly as
the next item. Include a short tag noting which categories this fragment
was designed to stress, so `translation-loss-judge`'s eventual report can
be checked against original intent (e.g. "designed to stress: evidentiality,
causal chain — did the round trip actually preserve these?").

## Output format
Always show the density-checklist self-assessment alongside the fragment
itself — a fragment with no checklist annotation gives the user nothing to
approve against beyond "does this read well," which isn't the actual bar
this content needs to clear.

## Common pitfalls to avoid
- Don't generate smooth, generic, pleasant prose and call it done — that's
  exactly the weak-signal content this skill exists to avoid feeding into
  the pipeline.
- Don't skip the user-approval step to move faster — subject-matter buy-in
  belongs here, deliberately before any pipeline cost is spent.
- Don't overload a single fragment with every checklist item crammed in
  awkwardly — natural density across a few sentences beats a checklist-
  driven word salad. A couple of well-chosen unpredictable details per
  fragment is enough to make the eventual judge result meaningful.
- Don't quietly make fragments longer/more complex than the user asked for
  in pursuit of "more test coverage" — check with them if scope creeps.
