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

## Hosting on GitHub/GitLab (recommended setup)

This project is designed to live on a remote (GitHub or GitLab), with each
Claude Code session cloning it fresh at the start and pushing commits as it
works — rather than living only on one local machine. This gives you
off-machine backup and makes the full history (including every run record)
visible somewhere other than your disk.

### One-time setup
1. Create an empty repo on GitHub or GitLab (don't initialize it with a
   README/license — this project already has its own history to push).
2. From this extracted project directory, add it as the remote and push
   the existing history:
   ```
   git remote add origin <your-repo-url>
   git branch -M main
   git push -u origin main
   ```
3. Set up authentication Claude Code can use non-interactively — an SSH
   deploy key or a personal access token configured in the environment
   Claude Code runs in. This has to be done by you, once, outside the
   orchestrator's own workflow; the orchestrator assumes push access
   already works and will surface an error if it doesn't, rather than
   trying to set up credentials itself.

### Every session going forward
Point Claude Code at the repo URL and have it clone fresh
(`git clone <your-repo-url>`) rather than reusing a stale local copy — see
`ithkuil-corpus-orchestrator`'s Step 0, which now does this automatically.
The orchestrator pushes after every commit it makes (run records, glossary
merges, skill tweaks), so the remote stays the source of truth and you can
inspect the full history from any machine, or from GitHub/GitLab's own
web UI, without needing local access to whichever machine ran a given
session.

### If push fails
Don't let a push failure (auth expired, network issue, merge conflict from
a concurrent session) get silently swallowed. The orchestrator should stop
and surface the actual git error to you rather than continuing with
unpushed local commits — an unpushed commit sitting only on a disposable
Claude Code session's filesystem defeats the entire purpose of this setup.

## Packaging skills for claude.ai (if not using Claude Code)

The `skills/*` folders here are the source of truth. If you need a `.skill`
zip to upload to claude.ai instead of running this via Claude Code, package
from this repo (not from a stray copy) so the packaged version and the git
history never drift apart:

```
python /path/to/skill-creator/scripts/package_skill.py skills/<skill-name> /path/to/output
```
