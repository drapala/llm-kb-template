---
title: "Example Concept"
sources:
  - path: raw/articles/example-article.md
    type: article
    quality: primary
    stance: confirming
  - path: raw/papers/example-paper.md
    type: paper
    quality: primary
    stance: neutral
created: 2026-01-01
updated: 2026-01-15
tags: [example, template]
source_quality: high
interpretation_confidence: medium
resolved_patches: []
reads: 0
retrievals_correct: 0
retrievals_gap: 0
last_read: null
quarantine: false
provenance: synthesis
synthesis_sources:
  - raw/articles/example-article.md
  - raw/papers/example-paper.md
---

## Summary

Example Concept is a mechanism by which X causes Y under condition Z. It was first described in [Domain A] and has since been applied in [Domain B].

## Content

The core claim of Example Concept is that when X increases, Y decreases proportionally, provided Z is held constant. This was demonstrated empirically in three independent studies (see Sources below).

Key properties:
- Property 1: [factual, traceable to source]
- Property 2: [factual, traceable to source]
- Property 3: [factual, traceable to source]

The mechanism has a known failure mode: when condition W is present, the X→Y relationship breaks down. This was documented in [Source 2].

## Interpretation

(⚠️ our interpretation) The X→Y relationship in Example Concept appears to be an instance of a more general principle: systems with bounded resources exhibit trade-offs when one resource is optimized at the expense of another. This connects to [[related-concept-a]] and [[related-concept-b]], though this analogy has not been tested empirically.

(⚠️ our interpretation) The failure mode under condition W may explain why applications in [Domain B] showed mixed results — W is common in that context.

## Connections
- [[related-concept-a]]
- [[related-concept-b]]

## Sources
- [Example Article](../../raw/articles/example-article.md) — primary description of the mechanism and empirical evidence for properties 1 and 2
- [Example Paper](../../raw/papers/example-paper.md) — documents the failure mode under condition W; provides independent replication of property 3

---

<!--
NOTES FOR TEMPLATE USERS:

1. ## Content should contain ONLY claims traceable to the sources listed.
   If you can't point to a line in raw/ that supports the claim, it belongs in ## Interpretation.

2. ## Interpretation is marked with (⚠️ our interpretation). This is not a flaw — it's honest.
   Some of the most valuable knowledge is synthesis. Just be explicit about it.

3. source_quality vs interpretation_confidence are independent:
   - source_quality: high = you have strong primary sources
   - interpretation_confidence: medium = you synthesized across them (which adds uncertainty)
   Both can be high, both can be low, or they can differ. That difference is informative.

4. quarantine: false here because this is a synthesis (not emergence).
   Emergence articles always start quarantine: true — see /synthesize.

5. Delete this comment block when using this as a real article template.
-->
