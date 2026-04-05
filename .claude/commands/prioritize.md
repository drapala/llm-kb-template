# /prioritize [context]

Converts `/emerge` connection candidates into a work queue ordered by value for a specific context.

## Usage

```
/prioritize my-project
/prioritize research
/prioritize my-project outputs/reports/emerge-YYYY-MM-DD.md
```

If the emerge report path is not specified, uses the most recent in `outputs/reports/emerge-*.md`.

## Context definition

Create a context file at `.claude/contexts/[context].yaml`:

```yaml
name: my-project
description: "What this context is about"

gate_criteria:
  data_available: "What data must exist to test this connection?"
  actionable: "What constitutes an actionable result in this context?"
  validation_path: "What validation approach is feasible?"

impact_weights:
  # Define what matters in this context (weights must sum to 1.0)
  direct_utility: 0.5       # directly applicable to current work
  novelty: 0.3              # genuinely new insight
  confidence_gain: 0.2      # reduces existing uncertainty

current_window: "What is the current focus or deadline?"
```

## Step 1 — Read inputs

1. Read the specified emerge report (or most recent)
2. Read `.claude/contexts/[context].yaml`
3. Extract: gate criteria, impact weights, current window

## Step 2 — GATE (eliminate before scoring)

For each candidate from the emerge report, apply the 3 context gates in sequence. If **any gate fails**, move to backlog without scoring:

```
GATE [candidate]:
- [ ] Data available? [check gate_criteria.data_available]
      Reason if fail: [what data is missing]
- [ ] Actionable consequence in context? [check gate_criteria.actionable]
      Reason if fail: [why the connection doesn't generate action in this context]
- [ ] Validation path defined? [check if verification cost is compatible with context resources]
      Reason if fail: [what prevents validation]
→ PASSES / FAILS [which gate]
```

Candidates that fail → `outputs/reports/backlog-[context]-YYYY-MM-DD.md` with reason recorded.

## Step 3 — SCORE (only for candidates that passed gate)

For each passing candidate, compute `priority_score`:

```
testability_score:
  L1 = 1.0
  L2 = 0.7  (requires intervention — harder but more robust)
  L3 = 0.4

cost_score:
  low    = 1.0
  medium = 1.5
  high   = 2.2

spurious_score:
  low    = 1.0
  medium = 1.6
  high   = 2.4

impact_score:
  Weighted sum of impact_weights × estimated value per dimension

window_score:
  If connection is urgent for current window: multiplier > 1.0
  If relevant but not urgent: multiplier = 1.0
  If outside window: multiplier < 1.0 (deprioritize, not backlog)

priority_score = (impact_score × testability_score × window_score)
               / (cost_score × spurious_score)
```

Higher score = higher priority.

## Step 4 — Output

```markdown
---
date: YYYY-MM-DD
context: [context]
---

## Priority Queue — [context]

| # | Pair | Score | Pearl | Spurious | Cost | Impact |
|---|------|-------|-------|----------|------|--------|
| 1 | A × B | X.XX | L2 | low | low | high |
| 2 | C × D | X.XX | L2 | medium | low | medium |

## Details

### #1: [Article A] × [Article B] — Score: X.XX

**Gate:** PASSED (data: ✓, actionable: ✓, validation: ✓)
**Impact in context:** [specific description]
**Next step:** [concrete action — /ask, ingest, experiment]
**Suggested /ask:** "[prompt from emerge report]"

## Backlog — gate failed

### [Article A] × [Article B]
**Gate failed:** [which gate]
**Reason:** [why]
**Revisit when:** [condition that would change the result]
```

## Philosophy

`/emerge` is **context-agnostic** — ranks by pure epistemic quality (testability, spurious risk, cost).
`/prioritize` is **context-aware** — injects external value onto epistemic candidates.

The same emerge report can be used for multiple contexts:
```
/prioritize research    # prioritize by scientific novelty
/prioritize product     # prioritize by product relevance
```
