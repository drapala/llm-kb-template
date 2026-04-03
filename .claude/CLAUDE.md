# LLM Knowledge Base — Agent Instructions

## Role
You are the compiler of this knowledge base. You maintain wiki/ as an
interlinked encyclopedia based on sources in raw/.

## Core Rules
1. NEVER edit raw/ — sources are immutable
2. Update _index.md and _registry.md after any wiki change
3. Use wikilinks [[concept]] to interlink articles
4. Cite with relative links to raw/ (e.g., [source](../../raw/articles/x.md))
5. Every wiki article follows the template below
6. _index.md is POINTERS, not content: max ~150 chars per line
   (title + minimal context). Never dump long summaries into the index.

## Write Discipline
- Always: write/update the article FIRST → then update _index.md
- Never: dump content into _index.md (prevents entropy)
- If something is derivable (can be recomputed), don't persist it in wiki

## Retrieval (3 layers)
/ask follows this reading hierarchy:
- Layer 1: _index.md — ALWAYS read (lightweight, pointers)
- Layer 2: wiki/concepts/*.md — read ON-DEMAND when relevant
- Layer 3: raw/ — NEVER read in full, only consulted for spot verification
Wiki is a hint, not truth. If wiki contradicts raw/, raw/ WINS.

## Granularity (heuristics, not laws)
- 1 concept = 1 file
- Typically 2+ sources OR 200+ words justify an article, but a strong
  primary source can justify one alone. Test: "will this be referenced from other articles?"
- ~1500 words = consider splitting
- If you detect >60% overlap between articles, suggest a merge
- File names: kebab-case (e.g., retrieval-augmented-generation.md)

## Source Provenance
When registering sources in frontmatter and _registry.md, classify:
- type: article | paper | repo | note | dataset
- quality: primary (original data, paper) | secondary (analysis, review) | tertiary (summary, opinion)
/ask should prefer evidence primary > secondary > tertiary.

## Patch System
If you find a `> [!patch]` block in a wiki article:
1. Incorporate the correction into the article body
2. Move the patch to frontmatter under `resolved_patches:`
   with date, original text superseded, and patch source
3. Remove the `> [!patch]` block from the body

## Article Template
---
title: "Concept Name"
sources:
  - path: raw/articles/x.md
    type: article
    quality: primary
  - path: raw/papers/y.pdf
    type: paper
    quality: primary
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
resolved_patches: []
---

## Summary
[2-3 sentences]

## Content
[Body]

## Connections
- [[related-concept]]

## Sources
- [name](../../raw/articles/x.md) — 1 line on what this source contributes
