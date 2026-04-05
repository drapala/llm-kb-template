# /challenge [article]

Adversarial evaluation of a wiki article before using it as a source or publishing.

## Process

1. **Read the article** specified by the user (`wiki/concepts/name.md`)

2. **Identify the 3 strongest claims** — the central assertions the article makes

3. **For each claim, evaluate:**

   a. **Weakest evidence**: which is the most fragile source supporting this claim?
      If it depends on a single tertiary source (tweet, opinion), flag it.

   b. **Prior work**: does prior work already cover this?
      Check available `raw/` sources. If unknown, write:
      "not verified — check before publishing."

   c. **Failure scenario**: describe a concrete, plausible scenario where this
      claim does not hold. If you cannot imagine one, the claim may be too vague.

   d. **Verified raw citation**: does the claim have a traceable citation in `raw/`?
      If not, mark as INTERPRETATION or SPECULATION.

4. **Classify each claim:**
   - **SOLID** — 2+ primary sources agree; failure scenario is an edge case
   - **NEEDS REVIEW** — 1 source or unmarked interpretation
   - **UNMARKED SPECULATION** — presented as fact without empirical evidence

5. **Verify `## Interpretation` section:**
   - Does it exist? Is it separate from `## Content`?
   - Are interpretive claims in the right section?

6. **Web search for prior work:**
   For each central claim, search:
   - `"[central concept]" arxiv 2024 2025 2026`
   - `"[central concept]" limitations OR criticism`
   - `"[central concept]" benchmark OR evaluation`
   List the 3-5 most relevant papers the KB does NOT contain.
   For each: title, URL, which claim it affects.
   If a paper invalidates a claim, mark as HIGH RISK.

## Report format

```
ARTICLE: [name]

CLAIM 1: "[claim text]"
  Evidence: [weakest source]
  Prior work: [exists? where?]
  Failure scenario: [description]
  Raw citation: [confirmed / not found]
  VERDICT: SOLID / NEEDS REVIEW / UNMARKED SPECULATION

CLAIM 2: ...

CLAIM 3: ...

OVERALL: PUBLISHABLE / NEEDS CORRECTION / HIGH RISK
RECOMMENDED ACTION: [what to do before citing]

PRIOR WORK (web search):
  1. [Title] — URL — affects claim N — INVALIDATES/REFINES/CONFIRMS
  2. ...
```

## When to run

- Before citing a synthesis article in any output (reports, posts, presentations)
- Before using an article as the basis for a new article
- When `interpretation_confidence` is `medium` or `low`
- When `/review` flags over-synthesis

## kb-state.yaml

### Reads (at start)
- `corpus.quarantined_list` — if the article is quarantined, a non-destructive verdict satisfies criterion 3 of `/promote`
- `active_triggers` — print any `priority: high` trigger before starting

### Writes (at end)
```yaml
challenge:
  challenged_since_last_promote:
    - article: [name]
      verdict: PUBLISHABLE | NEEDS_CORRECTION | HIGH_RISK
      date: YYYY-MM-DD
      claims_survived: N
      claims_total: N
```

### Triggers — check at end

| Condition | Trigger |
|-----------|---------|
| Article is quarantined AND verdict ≠ HIGH_RISK | `💡 /promote [article] — criterion 3 satisfied by challenge. Check criteria 1 and 2.` |
| Verdict = HIGH_RISK on high in-degree article | `⚠️ Propagation risk — [article] has high in-degree and claims at risk. Check articles that cite it.` |
| Prior work found that invalidates a central claim | `💡 /ingest [paper] — external paper invalidates claim. Ingest to update the KB.` |
