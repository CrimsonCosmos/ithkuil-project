# Run Record Template

Copy this structure for every run into `corpus/runs/<timestamp>_<fragment-id>.md`.
This file is what gets automatically committed at the end of Step 4/5 — it
is the actual historical record of "how good was this version of the
system," independent of whether the human later accepts or rejects the
fragment itself.

```markdown
# Run: <fragment-id> — <ISO-8601 timestamp>

## Models used
- Orchestrator session model: <model string — see "Capturing model info" below>
- Fragment-generator step model: <model string, or "same as orchestrator, inline">
- Encode subagent model: <model string as passed to the Task tool, or "inherited default — not explicitly pinned">
- Decode subagent model: <model string as passed to the Task tool, or "inherited default — not explicitly pinned">
- Judge subagent model: <model string as passed to the Task tool, or "inherited default — not explicitly pinned">

## Skill versions used
- ithkuil-corpus-fragment-generator: <git commit hash of skills/ithkuil-corpus-fragment-generator at run time>
- english-to-ithkuil: <commit hash>
- ithkuil-to-english: <commit hash>
- ithkuil-lexicon: <commit hash>
- translation-loss-judge: <commit hash>
(Get these with `git log -1 --format=%H -- skills/<name>` before spawning
each subagent, so the record reflects exactly which version of each skill
produced this run's output — this is what makes "was version X better than
version Y" answerable later.)

## Fragment
**Designed to stress:** <categories from the fragment-generator's tag>

<full original English fragment text>

## Encode output (full, unedited)
<complete subagent output: encoded form + gloss + any logged grammar
deviations + any new/changed glossary entries it proposed>

## Glossary diff applied after Encode
<the actual diff — new rows added/changed in glossary.md as a result of this
run's Encode step>

## Decode output (full, unedited)
<complete subagent output: formative-by-formative parse + literal rendering
+ natural English rendering + any glossary confirmations>

## Glossary diff applied after Decode
<diff, if any>

## Judge output (full, unedited — this is the actual eval transcript)
<complete subagent output: Step 1b predictability classification, aligned
comparison table, per-clause A/B/C/D classification, tallies split by
predictability, fix suggestions for any (C) errors>

## Human decision
<accepted / rejected / retried / stopped — filled in after Step 6, appended
via a follow-up commit that amends this same file, not a separate one>
**Reasoning:** <one line, if given>
```

## Capturing model info
"Model used" needs to be the actual identifier, not a guess or the model's
own self-report of its version (models are not always reliable narrators of
their own exact identity/version). Two acceptable sources, in order of
preference:
1. **Explicitly pin the model when spawning each Task subagent**, if the
   Task tool in this environment accepts a model parameter — then log
   exactly the string you passed. This is the most reliable option and also
   lets you deliberately vary models across roles later (e.g. to test
   whether a different model as Judge catches errors Encode/Judge sharing
   weights would miss — see the correlated-bias discussion in
   ithkuil-corpus-orchestrator's own notes).
2. **If the Task tool does not expose a model parameter**, log "inherited
   default — same as orchestrator session" and record the orchestrator's
   own model identifier as reported by its environment/system context
   (not by asking the model to self-identify from memory). Flag clearly
   in the run record that role-model differentiation wasn't possible for
   this run, so anyone reading the history later understands why every
   run shows the same model across roles.
