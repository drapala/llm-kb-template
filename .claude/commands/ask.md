# /ask

The user asks a question. To answer, follow the 3 retrieval layers:

Layer 1 — Orientation:
1. Read wiki/_index.md entirely (~150 chars per article, lightweight)
2. Identify the 5-10 most relevant articles by their pointers

Layer 2 — Depth:
3. Read those articles in wiki/concepts/
4. Treat the wiki as a HINT, not as truth

Layer 3 — Verification:
5. For important claims: go to the original source in raw/ to verify.
   If wiki contradicts raw/, raw/ wins.
6. Synthesize response

Mandatory format:
- **Answer** — straight to the point
- **Wiki sources** — [[wikilinks]] of articles used
- **Verified raw sources** — links to raw/ when claims were checked at origin
- **Confidence** — high/medium/low based on coverage AND verification
- **Gaps** — what the wiki doesn't cover and what source the user should add

If the answer depends on a claim not verifiable in raw/ (only exists in wiki
without a clear source), flag it with a warning emoji.
