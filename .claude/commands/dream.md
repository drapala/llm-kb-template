# /dream

Memory consolidation. Run at the end of a productive session to capture what happened and prime the next session.

## Process

1. **Read session logs** from `outputs/logs/sessions/YYYY-MM-DD/`
   (today's date or the session just completed)

2. **Read `outputs/state/kb-state.yaml`** for current state

3. **Identify what happened this session:**
   - Which sources were ingested?
   - Which articles were created or updated?
   - Which `/ask` sessions ran? What questions were asked?
   - Which connections were discovered?
   - Any articles promoted from quarantine?
   - Any triggers fired?

4. **Identify the most important non-obvious insight from the session:**
   Not a summary of what was done — what did the KB reveal that you didn't know before?
   If nothing surprising: "No emergent insights this session."

5. **Update `kb-state.yaml`:**
   - Increment `sessions_since_last_dream: 0` (reset)
   - Add any new insights to `ask.articles_with_recent_gaps` if discovered
   - Update `last_updated`

6. **Write consolidation log** in `outputs/logs/sessions/YYYY-MM-DD/dream-end.md`:

```markdown
# Dream — YYYY-MM-DD

## Session summary
- Ingested: [list]
- Created: [list]
- Updated: [list]
- Promoted: [list]
- Questions asked: [list]

## Key insight
[The one thing this session revealed that was non-obvious]

## Open threads
[Questions or connections that came up but weren't pursued — candidates for next session]

## State after session
[Relevant kb-state.yaml values that changed]
```

## When to run

- At the end of any session where you ingested ≥3 sources or had ≥2 `/ask` sessions
- Before closing a context switch to a different domain

## Note

`/dream` is a consolidation tool, not a journaling tool. Focus on what would help you orient in the next session — not on documenting every step.
