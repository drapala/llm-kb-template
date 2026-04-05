# /document-session

Logs what happened in the current session. Lighter than `/dream` — captures facts, not insights.

## Process

1. **Review the conversation** for actions taken this session

2. **Generate a structured log:**

```markdown
# Session Log — YYYY-MM-DD HH:MM

## Actions
- [command]: [what was done] → [result]

## Sources ingested
| Path | Type | Quality | Stance | Articles affected |
|------|------|---------|--------|-------------------|

## Articles created
| Article | Provenance | Quarantine |
|---------|------------|------------|

## Articles updated
| Article | What changed |
|---------|-------------|

## Questions asked (/ask)
| Question | Confidence | Gaps identified |
|----------|------------|-----------------|

## Triggers fired
| Type | Priority | Action taken |
|------|----------|-------------|
```

3. **Save** in `outputs/logs/sessions/YYYY-MM-DD/[primary-action]-HH-MM.md`

4. **Update `kb-state.yaml`** with any counters that changed this session

## When to run

- At the end of any session involving ingest or /ask
- When handing off to another session (context switch)
- When `/promote` was run (the log is evidence for criterion 2)
