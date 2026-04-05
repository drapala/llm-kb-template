# /curate

Finds adversarial sources that challenge existing wiki assumptions. Looks outward via web search.

## Process

1. **Identify unchallenged assumptions:**
   Read `wiki/_index.md` and identify the 3-5 strongest claims the wiki treats as established truth without a challenging source. Prioritize claims that:
   - Appear in 3+ articles as established fact
   - Have no documented tension
   - Are interpretations (not directly verified primary data)

2. **Formulate adversarial queries:**
   For each assumption, generate 2-3 search queries looking for counter-arguments:
   - `"[assumption]" limitations`
   - `"[assumption]" criticism`
   - `"[assumption]" alternatives to`
   - `"[assumption]" fails when`

3. **Web search + triage:**
   Run web search with the queries. For each result:
   - Is it a primary or secondary source? (Discard tertiary: opinion blogs, tweets)
   - Does it present a substantive argument or just disagree without data?
   - Does it bring evidence the wiki doesn't have?
   Select the 2-3 strongest sources.

4. **Save to `raw/` with `stance: challenging`:**
   For each selected source, save in `raw/articles/` or `raw/papers/`
   with frontmatter including `stance: challenging` and a note about which
   wiki assumption it challenges.

5. **Do NOT run `/ingest` automatically.**
   Report saved sources and which assumptions they challenge.
   User decides whether to run `/ingest` or discard.

## Report format

```
🎯 Identified assumptions: [list with articles that support each]
🔍 Queries generated: [list]
📄 Sources found: [list with title, type, which assumption it challenges]
💾 Saved to raw/: [paths]
❌ Discarded: [rejected sources + reason]
⏭️ Next step: run /ingest to process the challenging sources
```

## When to run

- When `/review` reports adversarial gap (confirming:challenging ratio > 5:1)
- When `/ask` reports a gap in coverage
- Periodically — suggested: every 10 confirming sources ingested
- When `/lint-epistemic` fires an `adversarial_gap` alert
