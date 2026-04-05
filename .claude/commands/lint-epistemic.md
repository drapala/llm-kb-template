# /lint-epistemic

Audits the epistemic health of the KB. Computes 4 metrics and generates a report.

## Step 1 — Stance ratio

Read `wiki/_registry.md`. For each source, identify its `stance` field.

Compute by month:
- `challenging / total` per month for core-domain sources
- **Alert threshold:** challenging < 20% in a month with ≥5 sources → `⚠️ ADVERSARIAL ALERT`

If your KB tracks lateral domains (Zone 3 sources from distant fields), compute separately:
- **Bradford Zone3/Zone2 ratio**: `(lateral sources accumulated) / (adjacent sources accumulated)`
- **Alert threshold:** Zone3/Zone2 < 0.8 → `⚠️ LATERAL COVERAGE ALERT`

### Output of this section

```
## Stance Ratio
| Month | Confirming | Neutral | Challenging | Total | % Challenging | Status |
...
⚠️ ALERT if < 20% challenging in month with ≥5 sources
```

## Step 2 — Synthesis ratio

For each article in `wiki/concepts/*.md`:
- Count items in `## Speculation` section (lines starting with `-`)
- Count items in `## Content` + `## Interpretation` as proxy for total claims
- Compute: `speculation_items / total_items` per article

Aggregate: % of articles with speculation_ratio > 50% (signal of structural over-synthesis).

Do not read all files at once. Use Glob to list, then read in batches of 10.
Circuit breaker: if ≥10 articles lack epistemic sections (no `## Speculation` or `## Content`), note as "articles without epistemic levels" — do not try to infer.

## Step 3 — Quarantine rate

From the article list, count:
- `quarantine: true` → active quarantine
- `quarantine: false` + `quarantine_promoted` filled → promoted
- no quarantine field → not applicable (legacy articles)

Compute: `quarantine_rate = active_quarantine / total_articles`

List quarantined articles with their reasons.

## Step 4 — Hub health

From `wiki/_registry.md`, identify articles with `reads: 0`:
- If `last_read` is null or date < (today - 30 days) → unused hub

Compare with graph in-degree if available.
Articles with in-degree ≥ 5 and reads = 0 are candidates for review: highly linked but never directly read via `/ask`.

## Step 5 — Output

Save in `outputs/reports/epistemic-lint-YYYY-MM-DD.md`:

```markdown
---
date: YYYY-MM-DD
---

## Stance Ratio
[monthly table: confirming/neutral/challenging/total/% challenging/status]
[⚠️ ALERT if < 20% challenging in month with ≥5 sources]

## Synthesis Ratio
[% articles with speculation_ratio > 50%]
[top 3 most speculative]

## Quarantine Rate
[N quarantined / N total = X%]
[list quarantined articles with reasons]

## Hub Health
[N articles with reads=0]
[highlight: hubs with in-degree ≥5 and reads=0]

## Recommended Actions
[prioritized list based on alerts]
```

## Notes

- Circuit breaker: if `_registry.md` has > 200 rows, do not read it entirely — extract stances with a targeted search
- Do not modify any article during lint — this is a read-only operation
- If a metric cannot be computed (missing data), report as "not measurable" rather than estimating

## kb-state.yaml

### Reads (at start)
- `ingest_count_since_last_lint` — contextualizes how many sources were added since last lint

### Writes (at end)
```yaml
ingest_count_since_last_lint: 0   # reset
slow_cycle:
  lint:
    last_run: YYYY-MM-DD
    alerts:
      - type: adversarial_gap
        value: X%
        threshold: 20%
        message: "Month YYYY-MM: X% challenging (below 20%)"
      - type: quarantine_rate
        value: X%
        threshold: 15%
        message: "X% of articles quarantined (above 15%)"
```

### Triggers — check at end

| Condition | Trigger |
|-----------|---------|
| `alerts` contains `adversarial_gap` | `⚠️ /curate — adversarial deficit in core sources. Find a challenging source.` |
| `alerts` contains `quarantine_rate` high | `⚠️ /challenge or /promote — many articles in quarantine. Prioritize oldest.` |
| Hubs with `reads=0` and in-degree ≥5 | `💡 /ask — hubs never read directly: [list]. Run /ask to validate utility.` |
| synthesis_ratio > 50% in ≥3 articles | `⚠️ Structural over-synthesis. /review focusing on Speculation section of those articles.` |
