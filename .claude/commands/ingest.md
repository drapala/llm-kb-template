# /ingest

Compare raw/ with wiki/_registry.md. For each new source:

1. Read the content (for PDFs, extract text; for images, describe)
2. Identify key concepts (max 3 per source)
3. For each concept:
   - If article exists in wiki/concepts/: UPDATE by adding new information
   - If it doesn't exist AND the concept will likely be referenced from other articles:
     CREATE following the template (use granularity heuristics from CLAUDE.md)
   - If it doesn't justify its own article: mention as a section in the closest existing article
4. Classify the source: type (article/paper/repo/note/dataset) and quality (primary/secondary/tertiary)
5. Check: does any existing article now have >60% overlap with another? If so, suggest merge
6. Process any `> [!patch]` blocks found in touched articles
7. AFTER all articles are written/updated, update:
   - _registry.md: path | date | type | quality | concepts | status
   - _index.md: 1 pointer per article (~150 chars: title + minimal context)
   Order matters: article first → index second. Never the reverse.

Report: X sources processed, Y articles created, Z updated, W patches resolved.
If you find problematic sources (empty, unreadable, exact duplicate): report without processing.
