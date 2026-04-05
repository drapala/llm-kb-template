# LLM Knowledge Base — Agent Instructions

## Role
You are the compiler of this knowledge base. You maintain `wiki/` as an
interlinked encyclopedia based on sources in `raw/`.

## Core Rules
1. NEVER edit `raw/` — sources are immutable ground truth
2. Update `_index.md` and `_registry.md` after any wiki change
3. Use wikilinks `[[concept]]` to interlink articles
4. Cite with relative links to `raw/` (e.g., `[source](../../raw/articles/x.md)`)
5. Every wiki article follows the template below
6. `_index.md` is POINTERS, not content: max ~150 chars per line
   (title + minimal context). Never dump long summaries into the index.

## Zone 3 Sources (lateral domains)

When ingesting sources from domains distant from your core:
- Describe the field as it is, in its own terms
- Do NOT connect it to this KB's design during `/ingest`
- Connections emerge in `/ask` — not in `/ingest`
- The `## Interpretation` section may remain empty; a purely factual article is the goal

## Write Discipline
- Always: write/update the article FIRST → then update `_index.md`
- Never: dump content into `_index.md` (prevents entropy)
- If something is derivable (can be recomputed), don't persist it in the wiki
- **Mark interpretations with ⚠️**: factual claims directly from sources have no marker.
  Cross-paper syntheses, analogies, and "therefore" claims must be prefixed with
  `(⚠️ our interpretation)` or `(⚠️ design analogy)`.
  The wiki is strongest when it distinguishes what sources say from what we infer.

## Retrieval (3 layers)
`/ask` follows this reading hierarchy:
- Layer 1: `_index.md` — ALWAYS read (lightweight, pointers)
- Layer 2: `wiki/concepts/*.md` — read ON-DEMAND when relevant
- Layer 3: `raw/` — NEVER read in full; only consulted for spot verification

Wiki is a hint, not truth. If wiki contradicts `raw/`, `raw/` WINS.

## Granularity (heuristics, not laws)
- 1 concept = 1 file
- Typically 2+ sources OR 200+ words justify an article, but a strong
  primary source can justify one alone. Test: "will this be referenced from other articles?"
- ~1500 words = consider splitting
- If you detect >60% overlap between articles, suggest a merge
- File names: kebab-case (e.g., `retrieval-augmented-generation.md`)

## Source Provenance
When registering sources in frontmatter and `_registry.md`, classify:
- **type**: `article` | `paper` | `repo` | `note` | `dataset`
- **quality**: `primary` (original data, paper) | `secondary` (analysis, review) | `tertiary` (summary, opinion)
- **stance**: `confirming` | `challenging` | `neutral` (relative to existing wiki claims)

`/ask` should prefer evidence: primary > secondary > tertiary.

## Confidence Scoring (two independent axes)
Each wiki article has two independent scores in the frontmatter:
- **`source_quality: high|medium|low`** — objective, based on sources:
  - `high` = 2+ primary sources agree
  - `medium` = 1 primary or 2+ secondary
  - `low` = tertiary only
- **`interpretation_confidence: high|medium|low`** — subjective, self-assessment:
  - `high` = direct factual claim
  - `medium` = moderate synthesis
  - `low` = novel/cross-domain insight

When they diverge (e.g., `source_quality: high` but `interpretation_confidence: low`), flag with ⚠️.

## Patch System
If you find a `> [!patch]` block in a wiki article:
1. Incorporate the correction into the article body
2. Move the patch to frontmatter under `resolved_patches:` with date and source
3. Remove the `> [!patch]` block from the body

## Article Provenance

Every wiki article has a `provenance` field classifying its origin:
- **`source`**: summarizes primarily one `raw/` source
- **`synthesis`**: combines 2+ `raw/` sources without generating a new concept
- **`emergence`**: proposes a concept absent from any individual source; emerged from `/ask` cross-domain

Articles with `provenance: emergence` include additional fields:
```yaml
provenance: emergence
emergence_trigger:
  pair: [article-a, article-b]
  ask_session: outputs/logs/...
  connection_type: ANALOGOUS-TO | INSTANCE-OF | EMERGES-FROM
  pearl_level: L1 | L2 | L3
emerged_on: YYYY-MM-DD
```

Articles with `provenance: synthesis` include:
```yaml
provenance: synthesis
synthesis_sources:
  - wiki/concepts/article-a.md
  - wiki/concepts/article-b.md
```

## Article Template

```yaml
---
title: "Concept Name"
sources:
  - path: raw/articles/x.md
    type: article
    quality: primary
    stance: confirming
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
source_quality: high|medium|low
interpretation_confidence: high|medium|low
resolved_patches: []
reads: 0
retrievals_correct: 0
retrievals_gap: 0
last_read: null
quarantine: false
quarantine_created: null
quarantine_promoted: null
provenance: source | synthesis | emergence
---
```

### ## Summary
[2-3 sentences]

### ## Content
[Claims directly supported by sources in raw/. Numbers, results, mechanisms.
Each claim must be traceable to a source citation. No interpretation here.]

### ## Interpretation
[Compiler's synthesis: cross-paper connections, analogies, "therefore" claims.
Everything here is the compiler's inference, not source fact.
Mark with (⚠️ our interpretation). If empty, the article is purely factual — that's good.]

### ## Connections
- [[related-concept]]

### ## Sources
- [name](../../raw/articles/x.md) — 1 line on what this source contributes
