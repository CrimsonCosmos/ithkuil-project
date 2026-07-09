# Ithkuil-Derived Corpus Project

This repo holds the full skill set and corpus scaffolding for the
Ithkuil-derived encoding project: generating English fragments, encoding
them into an Ithkuil-derived optimized code, decoding them back blind, and
judging round-trip fidelity — with a persistent, versioned lexicon and full
git history so any change can be reverted.

## Structure

```
skills/
  ithkuil-corpus-fragment-generator/   # Step 0: interactive fragment drafting
  ithkuil-lexicon/                     # persistent root/glossary skill
    references/glossary.md            # THE shared lexicon state — versioned in git
  english-to-ithkuil/                 # Encode
  ithkuil-to-english/                  # Decode
  translation-loss-judge/             # Eval
  verbose-english-paraphrase/         # brevity/precision baseline tool
  ithkuil-corpus-orchestrator/        # top-level orchestrator (Claude Code + Task subagents)
corpus/
  queue.md            # fragments waiting to be processed
  accepted/            # fragments that passed human review
  rejected/            # fragments the human rejected (with judge report attached)
  session-log.md       # append-only run log
```

## Why git

Every skill file, the glossary, and the corpus state are plain text under
version control specifically so any change — a tweak to
`ithkuil-corpus-fragment-generator`, a glossary correction, a rewritten
rule in `translation-loss-judge` — can be diffed, attributed, and reverted
if it turns out to make things worse. This matters more here than in a
typical project because several of these skills are meant to evolve through
iteration (per the skill-creator workflow), and "the skill got worse two
versions ago" should be a one-command fix, not a redo-from-memory problem.

## Recommended workflow

- **Every meaningful edit gets its own commit** with a message describing
  *why*, not just *what* (e.g. `git commit -m "loosen translation-loss-judge
  (C) criteria to allow logged grammar deviation, per user decision to treat
  Ithkuil as adaptable scaffold rather than spec"` rather than `git commit -m
  "update judge"`). Future-you (or future sessions) will need the reasoning,
  not just the diff.
- **Corpus state changes get committed too** — `glossary.md` updates,
  `queue.md` additions, and accept/reject decisions in `corpus/` should all
  be committed as part of the orchestrator's normal run, not left as
  uncommitted working-directory changes. See the orchestrator's own
  SKILL.md for exactly where in its workflow this happens.
- **To revert a skill to a previous version**:
  ```
  git log -- skills/<skill-name>/SKILL.md      # find the commit to revert to
  git checkout <commit-hash> -- skills/<skill-name>/SKILL.md
  git commit -m "revert <skill-name> to <commit-hash>: <reason>"
  ```
- **To see what changed in the lexicon over time**:
  ```
  git log -p -- skills/ithkuil-lexicon/references/glossary.md
  ```
- **Before generating any real volume**, it's worth tagging the commit you
  consider "good enough to start trusting":
  ```
  git tag v0-eval-passed -m "human-in-the-loop threshold reached, see session-log.md"
  ```
  so you always have a clean point to diff future drift against.

## Packaging skills for claude.ai (if not using Claude Code)

The `skills/*` folders here are the source of truth. If you need a `.skill`
zip to upload to claude.ai instead of running this via Claude Code, package
from this repo (not from a stray copy) so the packaged version and the git
history never drift apart:

```
python /path/to/skill-creator/scripts/package_skill.py skills/<skill-name> /path/to/output
```
