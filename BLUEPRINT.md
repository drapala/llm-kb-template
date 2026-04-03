# LLM Knowledge Base — Blueprint v3.2

## TL;DR

Minimum viable loop: **raw/ → /ingest → wiki/ → /ask with source citation and raw/.** Hard success criteria. Article granularity defined. Patch system with audit trail. _registry.md as bootstrap with planned migration. Everything else is a horizon upgrade.

---

## Principles

1. **Prove the loop before building the system.** Only add complexity when you feel real pain.
2. **The LLM is the main compiler, but humans can annotate.** Patches are welcome — the LLM reconciles on the next compilation and preserves the audit trail.
3. **Perceived utility comes from good answers.** `/ask` that answers well drives adoption. A pretty pipeline doesn't.
4. **Output only goes back to wiki if it's canonical.** Better synthesis than the previous one, original reusable insight, or high-reference artifact. The rest stays in outputs/. If it's derivable (regenerable via /report), don't persist.
5. **_index.md and _registry.md are phase 0 crutches, not architecture.** They work up to ~200 articles. Then they migrate.
6. **Answers cite raw/, not just wiki/.** For important claims, /ask should verify against the original source.
7. **Index = pointers, not content.** _index.md is an index of ~150 chars per line: title + minimal context. Real knowledge lives in articles. Never dump content into the index.
8. **3 retrieval layers (bandwidth-aware):**
   - Layer 1: _index.md — always read (lightweight, pointers)
   - Layer 2: wiki/concepts/*.md — read on-demand when relevant
   - Layer 3: raw/ — never read in full, only consulted for spot verification
9. **Retrieval is skeptical, not blind.** Wiki is a hint, not truth. If wiki contradicts raw/, raw/ always wins.
10. **If it's derivable, don't persist.** Don't store in wiki what can be recomputed: stats, counts, code structure, regenerable outputs.

---

## Phase 0 — Day 1-3: The Minimum Viable Loop

### Goal
Have 10 sources ingested and ask the first question that passes the validation criteria.

### Validation Criteria

Run `/ask` with a real question you care about answering well. The answer must pass **4 of 5 criteria**:

| # | Criterion | Pass/Fail |
|---|-----------|-----------|
| 1 | Cites at least **2 wiki sources** with [[wikilinks]] | |
| 2 | Cites at least **1 raw/ source** verified | |
| 3 | Points out at least **1 gap** in the wiki | |
| 4 | Contains at least **1 non-obvious connection** between different sources | |
| 5 | You read the answer and think: "this is better than I would have assembled myself" | |

4/5 = Phase 0 validated, move forward.
3/5 = Diagnose what failed. Probably bad ingestion (weak sources) or insufficient index.
<3 = The basic loop doesn't work. Reassess before proceeding.

---

## Phase 1 — Week 1-2: Solidify

**Gate:** Phase 0 validated (4/5 criteria).

- Add `/review` command (diagnosis + active rewrite, inspired by autoDream)
- Patch system with full audit trail
- Expand to `wiki/entities/` when 3+ companies/people are mentioned

---

## Phase 2 — Month 1-2: Scale

**Gate:** 50+ articles AND hitting limits of flat _index.md.

- Add `/report` command (theme-based reports, optional Marp slides)
- Quality scoring on /ingest (1-5 scale)
- Migrate _registry.md → JSONL at ~100 entries
- Split _index.md at ~200 entries

---

## Phase 3 — Month 3+: Horizon

Not a commitment. A vision.

- /lint (inconsistencies, stale data, cross-check with raw/)
- Multi-domain (tags vs separate vaults)
- Auto-enrichment (web search for low-confidence sources)
- Semantic search with embeddings
- Synthetic data + fine-tuning (when wiki > 1M words)

---

## Evolution Map

```
DAY 1-3            WEEK 1-2           MONTH 1-2            MONTH 3+
──────────         ──────────         ────────              ──────
raw/               + /review          + /report             + /lint full
/ingest            + patch system     + quality scoring      + semantic search
/ask               + audit trail      + _registry→JSONL      + embeddings
_index.md          + entities/        + _index split         + multi-domain
granularity                           + Marp slides          + fine-tuning

     ↑                  ↑                    ↑                    ↑
  VALIDATE           SOLIDIFY            SCALE                OPTIMIZE
```
