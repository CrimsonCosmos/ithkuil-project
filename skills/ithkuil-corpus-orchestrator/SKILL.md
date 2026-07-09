---
name: ithkuil-corpus-orchestrator
description: Orchestrate the full corpus pipeline for a fragment, end to end, from a single invocation — generating the source English fragment interactively with the user (via ithkuil-corpus-fragment-generator, inline), then running it through isolated Claude Code subagents (via the Task tool) for Encode, Decode, and Judge. Use whenever the user wants to run the pipeline, process the next queue item, or asks to "run the orchestrator" or "process a fragment." Clones/pulls from a remote git repo at session start and pushes after every commit, so the project lives off-machine rather than only in one session's disposable filesystem. Manages the shared glossary file on disk so root consistency persists across subagent calls, and enforces strict isolation so Decode never sees the original English. Automatically commits a full run record every run — models, skill versions, and the complete unedited Judge transcript — regardless of the human's accept/reject decision. Pauses after Judge's report for human review by default.
---

# Ithkuil Corpus Pipeline Orchestrator (Claude Code)

## This is the optional corpus-building path
Everything in this skill exists to serve one specific, optional goal:
accumulating an accepted set of encoded fragments with full eval history,
toward a possible future training corpus. If someone just wants to
translate something using `english-to-ithkuil`/`ithkuil-to-english`, or run
a one-off round-trip check with `translation-loss-judge`, none of this
skill's queue/orchestration/git machinery is needed — those skills work
standalone. Reach for this skill specifically when the user wants to build
up that accumulating, audited corpus over time, not for ordinary
translation requests.

## What this skill is and isn't
This is the top-level skill the orchestrating Claude Code session reads. It
runs fragment generation and human review **inline, in the main
conversation** (via the `ithkuil-corpus-fragment-generator` skill's
workflow), then switches modes for the actual pipeline: it spawns and
sequences subagents (via the Task tool) that each read one of the other
skills (`english-to-ithkuil`, `ithkuil-to-english`, `ithkuil-lexicon`,
`translation-loss-judge`, `verbose-english-paraphrase`) and do exactly one
job with a deliberately narrow view of the world. The orchestrator's real
job from Step 2 onward is **context control**: making sure each subagent
sees only what it should, and that shared state (the glossary) is read and
written correctly between them. Before that, its job is just being a good
interactive collaborator on the source text — no isolation concerns apply
yet at that stage.

## Cost considerations
This pipeline is a careful-QA tool, not a bulk-generation tool — every
fragment pays real token cost across 3-4 subagent spawns plus git
overhead. Four levers are built into this design to keep that cost from
compounding as the corpus grows:

1. **Grammar caching** (`ithkuil-lexicon/references/grammar-cache.md`) —
   confirmed category forms get looked up once and reused, instead of
   re-fetched from ithkuil.net on every fragment that needs them. See
   Steps 2-3 below and `ithkuil-lexicon`'s "Grammar form caching" section.
2. **Targeted lookup instead of full-file dumps** — `glossary.md` and
   `grammar-cache.md` both grow monotonically; passing either in full to
   every subagent call means later fragments cost more than earlier ones
   purely from file size. Steps 2-3 below instead grep/filter each file
   down to just the rows relevant to the current fragment before including
   them in a subagent's prompt. This is the biggest lever, since it's the
   one cost that otherwise compounds indefinitely.
3. **Cheaper models for Encode/Decode, reserve stronger reasoning for
   Judge** — Encode/Decode are largely mechanical once categories are
   cached; Judge is the step that most benefits from strong reasoning
   (predictability classification, subtle (B) vs. (C) calls). If your Task
   tool setup allows pinning a model per subagent, use this asymmetry
   deliberately rather than running every role on the same tier by default.
4. **Batched git commits per fragment** — glossary/grammar-cache merges
   from Steps 2-3 are written to disk immediately but not committed
   separately; they ride along in Step 4b's single combined commit instead
   of each needing their own commit+push round-trip. Per fragment this is
   roughly 3 push round-trips (queue addition, the combined run/glossary/
   cache commit, the human decision) rather than 5+.

None of these change what gets tested or how rigorously — they only remove
redundant, non-compounding cost. If a run ever seems to be skipping a
verification step to save cost rather than just avoiding a repeat lookup,
that's a bug in how these levers were applied, not an acceptable tradeoff.

## Why subagents instead of manual fresh sessions
Claude Code subagents (spawned via the Task tool) get a genuinely fresh
context window with no visibility into the orchestrator's conversation or
each other's — this satisfies the isolation goal that motivated using
separate chat sessions, without manual copy/paste. Because subagents run in
the same environment/filesystem as the orchestrator, the glossary file can
be read and written directly on disk between calls instead of being
manually carried forward by the user.

**What this does NOT fix:** every subagent is still the same underlying
model. Isolation removes conversational bias (leakage, priming from the
orchestrator's framing) but does not remove correlated bias — a systematic
misunderstanding shared across Encode/Decode/Judge because they're the same
weights. Don't oversell this architecture as solving that; it doesn't.

## File layout this skill assumes
```
project-root/
  skills/                        # the actual skill folders, read by subagents
    english-to-ithkuil/
    ithkuil-to-english/
    ithkuil-lexicon/
      references/glossary.md       # THE shared root/lexicon state — read/write this directly
      references/grammar-cache.md  # THE shared confirmed-grammar-form cache — read/write this directly
    translation-loss-judge/
    verbose-english-paraphrase/
  corpus/
    queue.md                     # fragments waiting to be processed (one per entry)
    accepted/                    # fragments that passed human review, one file each
    rejected/                    # fragments the human rejected, with judge report attached
    session-log.md               # append-only one-line-per-run log, for quick scanning
    run-record-template.md       # template for the full per-run record (see Step 4b)
    runs/                        # one full record per run — the actual eval history
```
If this layout doesn't exist yet, create it before the first run and tell
the user what you set up.

## Critical isolation rules (non-negotiable)

1. **Decode subagent must never see the original English fragment.**
   Its prompt must contain ONLY: the `ithkuil-to-english` skill contents,
   the current `glossary.md`, and the encoded text to decode. Before
   spawning it, re-read the constructed prompt and confirm the original
   English string does not appear anywhere in it — not in an example, not
   in a "for context" aside, not in a filename that echoes it. This is the
   single most important rule in this skill; violating it silently
   invalidates every round-trip test that follows.
2. **Encode subagent must never see prior Judge reports for this same
   fragment.** It should encode fresh each time, not aim at a known-good
   answer. (It's fine, and expected, for Encode to consult the glossary —
   that's shared lexical state, not test-answer leakage.)
3. **Judge subagent gets the original English, the round-tripped English,
   and (if available) the Ithkuil gloss — nothing about which model or
   process produced either.** It should not be told "this is Claude's
   output" or given any framing that could bias it toward leniency.
4. Each subagent call is a fresh Task invocation. Do not reuse a subagent
   across steps or let one subagent's context bleed into another's prompt
   beyond what's explicitly specified above.

## Version control
This project is a git repo hosted on a remote (see the top-level README.md
for the full workflow) — the remote, not any single local machine, is the
source of truth. **Every commit this skill makes must be followed by `git
push` immediately**, not batched up for later. Concretely, that means after
Step 4b's automatic run-record commit, after Step 6's decision commit, and
after any skill-tweak commit, push before moving on. If a push fails (auth
expired, network issue, someone else's concurrent push causing a conflict),
stop and surface the actual git error to the user — do not continue with
unpushed local commits, since a Claude Code session's local filesystem is
disposable and an unpushed commit sitting there is one session-end away
from being lost entirely.

**Every run produces an automatic commit at Step 4b, unconditionally** —
this is the actual eval history (models used, skill versions used, full
Encode/Decode/Judge transcripts) and does not wait on the human's
accept/reject decision. That decision gets its own follow-up commit in
Step 6. Beyond those two automatic commits per run:

- If the user chooses to tweak a skill file itself (e.g. the fragment
  generator, per Step 1, or any other skill based on a recurring judge
  finding), commit that separately with a message explaining *why*, not
  just what changed — e.g. `git commit -m "fragment-generator: increase
  evidential-variety emphasis after 3 consecutive fragments scored weak on
  Step 1b predictability"`. This is what makes reverting a bad tweak later
  a one-command operation instead of a redo-from-memory problem, and it's
  also why Step 4b logs each skill's commit hash per run — so you can later
  correlate "quality changed" with "this specific skill edit happened here."
- Never leave any state uncommitted at the Step 5 pause — by the time you
  reach it, Step 4b's commit should already be done.

## Workflow

### Step 0: Setup check
This project lives on a remote (GitHub/GitLab), not just on whichever
machine happens to run a given session — see the top-level README.md for
the one-time hosting setup. At the start of every session:
- If a local working copy doesn't already exist, `git clone <repo-url>`
  fresh rather than assuming stale local state from a previous session.
- If a local copy does exist, `git pull` before doing anything else, so
  you're never working from behind the remote (this matters if more than
  one session/machine touches this repo).
- Confirm the file layout below exists; create it (and commit + push) if
  this is genuinely the first run ever.
- Read `skills/ithkuil-lexicon/references/glossary.md` once to confirm it's
  present and valid before starting.
- If `git pull` or the initial clone fails (auth, network, conflict), stop
  and surface the actual error to the user rather than proceeding with a
  stale or absent local copy.

### Step 1: Get a fragment — generate one if the queue is empty
Check `corpus/queue.md` for unprocessed fragments. If one exists (or the
user directly provided text this turn), use it.

**If the queue is empty and no fragment was provided**, run the
`ithkuil-corpus-fragment-generator` skill's workflow yourself, inline, in
this same orchestrator conversation — do NOT spawn it as an isolated Task
subagent. Fragment generation is deliberately interactive (topic selection,
drafts, revisions, approval), so it belongs in the main conversation where
the user can go back and forth with it. Isolation only matters starting at
Encode, since Encode/Decode/Judge are the parts being tested for
bias-free, blind translation — the fragment itself has no "right answer" to
leak.

Concretely: draft a fragment per that skill's checklist, show it with the
density self-assessment, and let the user react. If they don't like it,
ask explicitly which they want to adjust — **the fragment itself** (tweak
wording, topic, or specific details) or **the generator's approach** (e.g.
it's consistently too generic, too long, missing evidential variety) —
since those call for different fixes: editing this one fragment, versus
editing `ithkuil-corpus-fragment-generator/SKILL.md` itself so future
fragments improve by default. Iterate until approved, then append the
fragment (with its density-checklist tag) to `corpus/queue.md`, commit, and
push: `git add corpus/queue.md && git commit -m "queue: add fragment <id>,
stresses <categories>" && git push`, before continuing to Step 2. If the
user chose to tweak the generator skill itself, that's a separate commit +
push too — see the Version control section.

Only once a fragment is approved and in the queue does the isolated part of
the pipeline begin.

### Step 2: Spawn Encode
Before spawning, record the current commit hash of the skills you're about
to use (`git log -1 --format=%H -- skills/english-to-ithkuil` and same for
`skills/ithkuil-lexicon`) — this run's record needs to show exactly which
skill version produced its output.

Spawn a subagent via the Task tool with a prompt containing:
- The full contents of `skills/english-to-ithkuil/SKILL.md` and its
  `references/`.
- The full `skills/ithkuil-lexicon/SKILL.md` (the instructions, which are
  small and fixed-size) — but **not** the full `glossary.md` or
  `grammar-cache.md` content. Instead: pull the concepts/categories this
  specific fragment will need (from the semantic analysis Encode's own
  Step 2 will produce — you can do a quick first pass yourself, or let
  Encode do it and grep on its behalf mid-task if your Task tool setup
  allows a follow-up read), then `grep`/search `glossary.md` and
  `grammar-cache.md` for just those rows and include only the matches in
  the prompt, plus each file's path so the subagent can search further
  itself if it needs a concept you didn't anticipate. This is the single
  biggest recurring cost in this pipeline — both files grow monotonically,
  so passing them in full means every later fragment costs more than the
  first one purely from file size, independent of fragment complexity.
- The fragment to encode.
- Instruction to follow that skill's workflow exactly and to output, at the
  end: (a) the final encoded form, (b) the full glossed breakdown, (c) any
  new or changed glossary/grammar-cache entries as a clearly delimited
  block.

If the Task tool in this environment accepts a model parameter, pin it
explicitly and note which model string you passed — don't leave it
unspecified and guess later what it must have been. If no such parameter
exists, note "inherited default" and capture the orchestrator's own model
identifier from its environment/system context. This is also a cost lever
worth considering deliberately: Encode/Decode are largely mechanical once
categories are cached, so a cheaper model here (reserving a stronger one
for Judge, per the Version control / cost notes) is a reasonable default
unless you have a specific reason to want top-tier reasoning at this step.

Capture its full, unedited output — this is going in the run record
verbatim, not summarized. If it produced new/changed glossary or
grammar-cache entries, merge them into the actual files on disk now,
before proceeding — this is the write half of the persistence mechanism.

### Step 3: Spawn Decode
Record the current commit hash of `skills/ithkuil-to-english` and
`skills/ithkuil-lexicon` before spawning, same as Step 2.

Spawn a fresh subagent with a prompt containing ONLY:
- The full contents of `skills/ithkuil-to-english/SKILL.md` and its
  `references/`.
- `skills/ithkuil-lexicon/SKILL.md`'s instructions (small, fixed-size) —
  but again, not the full `glossary.md`/`grammar-cache.md`. Since Decode
  must not see the original English (isolation rule below), you can't
  filter by English concept here the way Encode's prompt does. Instead,
  filter by matching root consonant-clusters that actually appear as
  substrings in the *encoded text itself* against `glossary.md`'s Root
  column, and pass only those matching rows, plus the file's path so
  Decode can search further if it identifies an unfamiliar root
  mid-parse. Same approach for `grammar-cache.md` where feasible.
- The encoded text from Step 2 — and nothing else from Step 2's output.
  Do not include Encode's gloss, category reasoning, or the original
  English.
- Instruction to parse blind and output: (a) the formative-by-formative
  parse, (b) literal rendering, (c) natural English rendering, (d) any
  glossary/grammar-cache confirmations or additions.

Pin and record the model the same way as Step 2 — the same cost-lever
reasoning applies here.

Re-verify the isolation rule before sending: scan the constructed prompt
for the original English fragment's text and confirm it is not present.

Capture its full, unedited output for the run record. Merge any glossary
or grammar-cache updates from this step into the same shared files.

### Step 4: Spawn Judge
Record the current commit hash of `skills/translation-loss-judge` before
spawning.

Spawn a fresh subagent with a prompt containing ONLY:
- The full contents of `skills/translation-loss-judge/SKILL.md` and its
  `references/`.
- The original English fragment (Step 1).
- The natural English rendering from Step 3.
- The Ithkuil gloss from Step 2 (or Step 3's parse, if more complete) —
  labeled neutrally, not attributed to "Claude" or any specific model.
- Optionally, if the user wants the brevity/precision comparison too, also
  spawn (or fold into this same call) a `verbose-english-paraphrase` pass
  on the original fragment, so word-count comparisons are available in the
  same report.

Pin and record the model the same way as Steps 2-3. Capture Judge's full,
unedited output — this is the actual eval transcript that Step 4b commits.

### Step 4b: Assemble and automatically commit the run record
This happens every run, unconditionally — it does not wait on the human's
accept/reject decision in Step 6. The point is that the historical record
of "how good was this version of the system" exists regardless of what the
user ultimately decides to do with the fragment itself.

Using `corpus/run-record-template.md`, create
`corpus/runs/<ISO-8601-timestamp>_<fragment-id>.md` filled in with:
- Every model identifier captured in Steps 2-4 (or explicit "inherited
  default" notes if pinning wasn't possible).
- Every skill commit hash captured in Steps 2-4.
- The fragment and its stress-tag.
- Encode's full unedited output and the glossary diff it produced.
- Decode's full unedited output and the glossary diff it produced.
- Judge's full unedited output — the complete report, not a summary. This
  is the actual eval data the user asked to preserve; do not compress it
  down to just the tally.
- Leave "Human decision" blank for now — Step 6 appends it.

Also append a one-line summary to `corpus/session-log.md` for quick
scanning (timestamp, fragment id, tally counts, link to the full run file).

Commit everything from this fragment's run together, in one shot,
automatically, without waiting for the user — this is also the fix for a
gap worth naming: Steps 2-3 write glossary/grammar-cache updates to disk
but deliberately don't commit them separately, so they land in this same
commit instead of needing their own push round-trip each:
```
git add corpus/runs/<file> corpus/session-log.md \
  skills/ithkuil-lexicon/references/glossary.md \
  skills/ithkuil-lexicon/references/grammar-cache.md
git commit -m "run: fragment <id> — <A/B/C/D tally> (<predictability split
summary>) — models: encode=<x> decode=<y> judge=<z>"
git push
```
Do this before Step 5's pause, not after — the run record should exist,
be committed, AND be pushed to the remote even if the user walks away
without deciding anything.

### Step 5: Pause for human review
**Do not automatically proceed past this point.** The run record is already
committed as of Step 4b — this step is purely about presenting it to the
user and getting their decision, not about writing anything new yet.
Present:
- The original fragment.
- The final encoded form.
- The round-tripped English.
- Judge's full classification report (predictability split, A/B/C/D tally,
  fix suggestions).
- Any glossary entries added or changed this run.
- The path to the full run record file, so the user can open it directly
  if they want the complete transcript rather than this summary.

Explicitly ask the user whether to: accept the fragment into
`corpus/accepted/`, reject it into `corpus/rejected/` (with the judge
report attached, for later analysis of failure patterns), retry with
adjustments, or stop.

### Step 6: Act on the user's decision
Only after explicit instruction: move the fragment to `accepted/` or
`rejected/` accordingly, update `corpus/queue.md` to remove it from the
pending list, and fill in the "Human decision" field in this run's record
file under `corpus/runs/` (the file already exists from Step 4b — amend it,
don't create a new one). Commit this as its own small commit and push it
immediately: `git commit -m "fragment <id>: <accepted|rejected|retried> —
<reason>" && git push`. Do not advance to the next fragment automatically —
return control to the user after each pause unless they've explicitly said
to proceed through N fragments unattended (in which case, still stop
immediately and surface the run if any fragment scores a (C) error above
whatever threshold the user has set, rather than silently continuing).

## Common pitfalls to avoid
- Don't pass the full `glossary.md` or `grammar-cache.md` to a subagent
  when a filtered subset would do — this is the cost lever that matters
  most as the corpus grows; see "Cost considerations" above.
- Don't skip writing newly-confirmed grammar forms back to
  `grammar-cache.md` — an unwritten confirmation just means the next
  fragment pays the same fetch cost again.
- Don't commit without immediately pushing — this project's source of
  truth is the remote, and a local-only commit on a disposable Claude Code
  session's filesystem is one session-end away from being lost.
- Don't silently retry or work around a failed push — surface the actual
  git error to the user; a stale/conflicted remote needs a human decision,
  not a guessed resolution.
- Don't skip capturing model identifiers and skill commit hashes in Steps
  2-4 — reconstructing "what version produced this" after the fact from
  memory is unreliable; capture it in the moment or the run record's most
  important columns are blank.
- Don't compress Judge's output down to just the tally when writing the
  run record — the user specifically wants the full eval transcript
  preserved, not a summary of it.
- Don't leave glossary merges, queue additions, or run records
  uncommitted — an uncommitted change is not meaningfully different from
  one that was never made, the next time something needs to be reverted.
- Don't spawn the fragment-generation step as an isolated Task subagent —
  it's meant to be interactive with the user in this conversation; isolation
  only starts at Encode.
- Don't skip the fragment-approval loop to move faster — if the user
  doesn't like a generated fragment, ask explicitly whether to tweak this
  fragment or tweak `ithkuil-corpus-fragment-generator` itself, since those
  are different fixes with different scope.
- Don't let Decode's subagent prompt include the original English "just so
  it has context" — this is the single most damaging mistake this skill
  exists to prevent, and it's easy to do by accident when constructing
  prompts quickly.
- Don't skip merging glossary updates to disk between steps — if Decode
  runs before Encode's new roots are written back, it's working from stale
  state and consistency breaks silently.
- Don't auto-advance past the Step 5 pause without explicit user
  instruction, even if the result looks clean.
- Don't frame Judge's prompt in a way that reveals which step or model
  produced the round-tripped text — neutral framing avoids biasing leniency.
- Don't treat a subagent's self-reported "new glossary entries" block as
  automatically correct — a quick sanity check against the existing table
  (no duplicate concepts with different roots) before merging is worth the
  extra step.
