# /synthesize [article-a] [article-b] [ask-session-log]

Creates a wiki article with `provenance: emergence` from two existing articles and an `/ask` session log that confirmed the connection.

## Usage

```
/synthesize article-a article-b outputs/logs/sessions/YYYY-MM-DD/ask-HH-MM.md
```

If the log path is not specified, uses the most recent in `outputs/logs/sessions/`.

## Step 1 — Read inputs

1. Read `wiki/concepts/[article-a].md`
2. Read `wiki/concepts/[article-b].md`
3. Read the specified `/ask` log
4. Identify in the log: what question was asked, what connection emerged, what Pearl level was assigned

## Step 2 — Define name and scope

Name: descriptive kebab-case of the emerged concept (not a concatenation of the two article names).
Scope: only the concept that was absent from both individual sources.

If the emerged concept already exists in any current article (check `_index.md`), do not create — instead add to the `## Connections` section of both original articles.

## Step 3 — Create article with emergence template

```markdown
---
title: "[Name of Emerged Concept]"
sources:
  - path: wiki/concepts/[article-a].md
    type: synthesis
    quality: primary
  - path: wiki/concepts/[article-b].md
    type: synthesis
    quality: primary
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
source_quality: medium
interpretation_confidence: low
resolved_patches: []
reads: 0
retrievals_correct: 0
retrievals_gap: 0
last_read: null
quarantine: true
quarantine_created: YYYY-MM-DD
quarantine_reason: "Emergence article from /ask cross-domain — awaiting adversarial validation and cold review"
quarantine_promoted: null
quarantine_criteria_met:
  time: false
  cold_review: false
  adversarial_or_scout_or_prediction: false
provenance: emergence
emergence_trigger:
  pair: [[article-a], [article-b]]
  ask_session: [log path]
  connection_type: ANALOGOUS-TO | INSTANCE-OF | EMERGES-FROM
  pearl_level: L1 | L2 | L3
emerged_on: YYYY-MM-DD
---

## Summary

[2-3 sentences describing the emerged concept — what was absent from each individual source]

## Content

### What [article-a] contributes

[A's mechanism relevant to the connection]

### What [article-b] contributes

[B's mechanism relevant to the connection]

### What emerges from the combination

[The concept that neither articulates individually]
[(⚠️ our interpretation) — mark explicitly]

## Speculation

- [claims that depend on future validation]

## Falsifiable Prediction

[A concrete prediction at Pearl L2+ that would confirm or refute this connection.
Example: "If mechanism X from A applies to domain B, then we should observe Y under condition Z."]

## Connections
- [[article-a]]
- [[article-b]]

## Sources
- [article-a](../../wiki/concepts/article-a.md) — [contribution]
- [article-b](../../wiki/concepts/article-b.md) — [contribution]

---

> ⚠️ **Quarantined** — This article emerged from a cross-domain `/ask` session and has not been adversarially validated. Do not cite or link from other articles until `/promote` clears all criteria.
```

## Step 4 — Update state

1. Add wikilink to both source articles (`## Connections` section): `[[new-article]]`
2. Update `_index.md` with new article pointer
3. Update `_registry.md`
4. Update `outputs/state/kb-state.yaml`:

```yaml
synthesize:
  pending_from_ask: []  # if this article was in the pending list, remove it
  completed:
    - pair: [[article-a], [article-b]]
      article: wiki/concepts/[new-article].md
      ask_session: [log path]
      status: quarantine
```
