# /scout

Discovers adjacent papers the KB does not contain. Looks outward via web search.

## Process

1. **Identify central concepts from synthesis articles:**
   Read `wiki/concepts/` and select articles with `interpretation_confidence: medium` or `low`.
   For each, extract the 2-3 central concepts that define the article.

2. **Generate search queries:**
   For each concept, generate 2-3 queries:
   - `"[concept]" arxiv 2024 2025 2026`
   - `"[concept]" survey OR benchmark site:arxiv.org`
   - `"[concept]" limitations OR criticism`

3. **Web search + triage:**
   Run web search. For each result:
   - Already in `raw/papers/`? If yes, skip.
   - Is it a primary source (arxiv, conference, journal)? Discard blogs/tweets.
   - Does it cover similar ground to a synthesis article?
   - Does it potentially invalidate, confirm, or refine a claim?

4. **Rank candidates:**
   Prioritize by:
   a. Papers that INVALIDATE synthesis claims (highest epistemic value)
   b. Papers that REFINE claims with new data
   c. Papers that CONFIRM with independent evidence
   d. Recent surveys covering the same ground

5. **Save report** in `outputs/reports/scout-YYYY-MM-DD.md`:

   ```
   # Scout Report — YYYY-MM-DD

   ## Synthesis articles analyzed
   - [article]: concepts searched

   ## Ingest candidates (ranked)

   ### 1. [Paper Title]
   - URL: arxiv.org/abs/XXXX
   - Relevant to: [wiki article]
   - Impact: INVALIDATES | REFINES | CONFIRMS
   - Affected claim: "[claim text]"
   - Rationale: [why this paper matters]

   ### 2. ...

   ## Already in KB (skipped)
   - [papers found that are already in raw/]

   ## Discarded
   - [irrelevant papers + reason]
   ```

6. **Do NOT ingest automatically.**
   Report candidates. User decides which to ingest.

## When to run

- Before publishing any synthesis (blog post, report, presentation)
- Monthly as maintenance
- When `/challenge` finds "prior work not verified"
- When `ingest_count_since_last_scout >= 10` in `kb-state.yaml`

## Utility analysis (run alongside periodic scout)

For each article in `wiki/concepts/`, read frontmatter and compute:

`utility_score = retrievals_correct / reads` (if reads = 0: null)

Classify:

| Profile | Condition | Action |
|---------|-----------|--------|
| HIGH USE + HIGH UTILITY | reads >= 5, utility >= 0.7 | Hub article — prioritize `/challenge` (errors propagate) |
| HIGH USE + LOW UTILITY | reads >= 5, utility < 0.3 | Consulted but not helpful — `/review` content or pointer |
| LOW USE | reads < 3 | Underused — check pointer in `_index.md` |
| NEVER READ | reads = 0 | Candidate for removal or pointer improvement |
| HIGH GAP | retrievals_gap >= 3 | Exists but retrieval misses it — improve pointer or wikilinks |

Save analysis in `outputs/reports/utility-YYYY-MM-DD.md`.

## kb-state.yaml

### Reads (at start)
- `ingest_count_since_last_scout` — contextualizes how much has changed since last scout
- `emerge_top_pairs` — if `/emerge` identified high-potential pairs, include those articles in scope

### Writes (at end)
```yaml
ingest_count_since_last_scout: 0  # reset
slow_cycle:
  scout:
    last_run: YYYY-MM-DD
    candidates_pending:
      - title: [title]
        url: [url]
        impact: INVALIDATES | REFINES | CONFIRMS
        article: [affected wiki article]
```

### Triggers — check at end

| Condition | Trigger |
|-----------|---------|
| `candidates_pending` contains papers with `impact: INVALIDATES` | `⚠️ Urgent /ingest — paper found that invalidates a claim. Article: [name]` |
| Emergence article has prior work that subsumes it | `⚠️ /challenge [article] — prior work may subsume this emergence. Check before publishing.` |
| Utility analysis: articles with `reads=0` and in-degree ≥5 | `💡 Unused hub: [article]. Improve pointer in _index.md.` |
