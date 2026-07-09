# Corpus Queue

Fragments waiting to be processed by ithkuil-corpus-orchestrator go here,
one per entry, added via the ithkuil-corpus-fragment-generator workflow.

Format per entry:

## Fragment: <short-id>
**Designed to stress:** <categories this fragment targets, e.g. evidentiality, causal chain>
**Status:** pending

<fragment text>

---

(No entries yet — the orchestrator will generate the first one interactively
if this file is empty when it's run.)
