# /self-report

Generates a system health overview. Answers the question: "How is the KB doing?"

## Process

1. **Read `outputs/state/kb-state.yaml`**

2. **Read `wiki/_index.md`** for article count and structure

3. **Read `wiki/_registry.md`** for source statistics

4. **Compute and report:**

```markdown
# KB Health Report — YYYY-MM-DD

## Corpus
- Articles: N total (N source, N synthesis, N emergence)
- Sources: N total (N articles, N papers)
- Quarantined: N articles
- Promoted (all time): N articles

## Recent activity
- Last ingest: YYYY-MM-DD (N sources ago)
- Last scout: YYYY-MM-DD
- Last emerge: YYYY-MM-DD
- Last lint: YYYY-MM-DD

## Active triggers
[list from kb-state.yaml active_triggers, by priority]

## Pending work
- Ingest queue: N sources flagged
- Emerge candidates: N pairs pending /ask
- Quarantine: N articles awaiting promotion
- Scout candidates: N papers pending ingestion

## Stance ratio (last 30 days)
- Confirming: N (X%)
- Challenging: N (X%)
- Neutral: N (X%)
Status: [OK / ⚠️ adversarial deficit]

## Recommendations
1. [highest priority action based on state]
2. [second priority]
3. [third priority]
```

## When to run

- At the start of a new session to orient quickly
- Before a long session to plan work
- To share KB status with a collaborator
