---
name: ithkuil-corpus-orchestrator
description: Orchestrate the full corpus pipeline for a fragment, end to end, from a single invocation — generating and iterating on the source English fragment interactively with the user (via ithkuil-corpus-fragment-generator, inline in this conversation), then running it through isolated Claude Code subagents (via the Task tool) for Encode, Decode, and Judge. Use this skill whenever the user wants to run the pipeline, process the next item in a corpus queue, or asks to "run the orchestrator," "make me a fragment and encode it," "process a fragment," or similar. Manages the shared glossary file on disk so root/lexicon consistency persists across subagent calls without manual copy-paste, and enforces strict context isolation so Decode never sees the original English and Judge never sees subagent reasoning it shouldn't. Pauses after Judge's report for human review before proceeding, by default.
---

# Ithkuil Corpus Pipeline Orchestrator (Claude Code)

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
      references/glossary.md     # THE shared persistent state — read/write this directly
    translation-loss-judge/
    verbose-english-paraphrase/
  corpus/
    queue.md                     # fragments waiting to be processed (one per entry)
    accepted/                    # fragments that passed human review, one file each
    rejected/                    # fragments the human rejected, with judge report attached
    session-log.md               # append-only log of every run, for auditability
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
This project is a git repo (see the top-level README.md for the full
workflow). The orchestrator is responsible for keeping history meaningful
as it runs — uncommitted changes to the glossary or corpus state defeat the
purpose of having git here at all. Concretely:

- After merging glossary updates in Step 2 or Step 3, commit them:
  `git add skills/ithkuil-lexicon/references/glossary.md && git commit -m
  "glossary: add <concept(s)> from fragment <id>"`.
- After a fragment is approved and added to the queue in Step 1, commit:
  `git add corpus/queue.md && git commit -m "queue: add fragment <id>,
  stresses <categories>"`.
- After the human decision in Step 6, commit the move to accepted/rejected
  and the session-log append together: `git add corpus/ && git commit -m
  "fragment <id>: <accepted|rejected> — <one-line reason from judge report>"`.
- If the user chooses to tweak a skill file itself (e.g. the fragment
  generator, per Step 1, or any other skill based on a recurring judge
  finding), commit that separately with a message explaining *why*, not
  just what changed — e.g. `git commit -m "fragment-generator: increase
  evidential-variety emphasis after 3 consecutive fragments scored weak on
  Step 1b predictability"`. This is what makes reverting a bad tweak later
  a one-command operation instead of a redo-from-memory problem.
- Never leave a run's changes uncommitted at the Step 5 pause — commit
  before handing control back to the user, even if they haven't decided
  accept/reject yet, so the state of that review is itself recoverable.

## Workflow

### Step 0: Setup check
Confirm the file layout above exists; create it if not. Read
`skills/ithkuil-lexicon/references/glossary.md` once to confirm it's
present and valid before starting.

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
fragment (with its density-checklist tag) to `corpus/queue.md` before
continuing to Step 2.

Only once a fragment is approved and in the queue does the isolated part of
the pipeline begin.

### Step 2: Spawn Encode
Spawn a subagent via the Task tool with a prompt containing:
- The full contents of `skills/english-to-ithkuil/SKILL.md` and its
  `references/`.
- The full current `skills/ithkuil-lexicon/SKILL.md` and its
  `references/glossary.md` (Encode needs this to check/reuse roots).
- The fragment to encode.
- Instruction to follow that skill's workflow exactly and to output, at the
  end: (a) the final encoded form, (b) the full glossed breakdown, (c) any
  new or changed glossary entries as a clearly delimited block.

Capture its output. If it produced new/changed glossary entries, merge them
into `skills/ithkuil-lexicon/references/glossary.md` on disk now, before
proceeding — this is the write half of the persistence mechanism.

### Step 3: Spawn Decode
Spawn a fresh subagent with a prompt containing ONLY:
- The full contents of `skills/ithkuil-to-english/SKILL.md` and its
  `references/`.
- The full (now-updated) `skills/ithkuil-lexicon/SKILL.md` and
  `references/glossary.md`.
- The encoded text from Step 2 — and nothing else from Step 2's output.
  Do not include Encode's gloss, category reasoning, or the original
  English.
- Instruction to parse blind and output: (a) the formative-by-formative
  parse, (b) literal rendering, (c) natural English rendering, (d) any
  glossary confirmations/additions.

Re-verify the isolation rule before sending: scan the constructed prompt
for the original English fragment's text and confirm it is not present.

Merge any glossary updates from this step into the same shared file.

### Step 4: Spawn Judge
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

### Step 5: Pause for human review
**Do not automatically proceed past this point.** Present to the user:
- The original fragment.
- The final encoded form.
- The round-tripped English.
- Judge's full classification report (predictability split, A/B/C/D tally,
  fix suggestions).
- Any glossary entries added or changed this run.

Append this run's full record to `corpus/session-log.md` regardless of
outcome (for auditability), then explicitly ask the user whether to: accept
the fragment into `corpus/accepted/`, reject it into `corpus/rejected/`
(with the judge report attached, for later analysis of failure patterns),
retry with adjustments, or stop.

### Step 6: Act on the user's decision
Only after explicit instruction: move the fragment to `accepted/` or
`rejected/` accordingly, and update `corpus/queue.md` to remove it from the
pending list. Do not advance to the next fragment automatically — return
control to the user after each pause unless they've explicitly said to
proceed through N fragments unattended (in which case, still stop
immediately and surface the run if any fragment scores a (C) error above
whatever threshold the user has set, rather than silently continuing).

## Common pitfalls to avoid
- Don't leave glossary merges, queue additions, or accept/reject moves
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
