# /review [article]

Reviews and updates an existing wiki article for accuracy, completeness, and epistemic hygiene.

## Process

1. **Read the article** (`wiki/concepts/[article].md`)

2. **Read the sources** listed in frontmatter (from `raw/`)
   - For each source, verify the main claims in `## Content` are still accurate
   - Flag claims in `## Content` that don't have traceable citations

3. **Check epistemic structure:**
   - Does `## Content` contain only source-traceable claims? (no "therefore", no analogies)
   - Does `## Interpretation` exist and is it correctly separated?
   - Are interpretive claims marked with `(⚠️ our interpretation)`?
   - Is `## Speculation` appropriately scoped?

4. **Check adversarial coverage:**
   Count `stance: challenging` sources vs. `stance: confirming` in this article's sources.
   If ratio > 5:1 confirming → flag for `/curate`.

5. **Check connections:**
   - Are `[[wikilinks]]` still valid? (referenced articles still exist)
   - Are there obvious connections missing? (articles added since this was written)

6. **Update the article:**
   - Fix any factual errors found
   - Move misplaced claims to the correct section
   - Add missing `(⚠️ our interpretation)` markers
   - Update `updated: YYYY-MM-DD` in frontmatter
   - Process any `> [!patch]` blocks found

7. **Report:**
   ```
   ARTICLE: [name]
   CLAIMS VERIFIED: N/N
   CLAIMS MOVED: N (Content → Interpretation or vice versa)
   PATCHES RESOLVED: N
   ADVERSARIAL COVERAGE: confirming/challenging = N:N [OK / FLAG for /curate]
   CONNECTIONS ADDED: N
   CONNECTIONS BROKEN: N (removed)
   UPDATED: yes/no
   ```

## When to run

- As part of the quarantine cold review criterion (criterion 2 of `/promote`)
- When a source in `raw/` has been updated or superseded
- Monthly maintenance on hub articles (high in-degree)
- When `/ask` returns a gap that should have been covered by an existing article

## kb-state.yaml

Log completed review in session file:
`outputs/logs/sessions/YYYY-MM-DD/review-[article]-HH-MM.md`

This log is what `/promote` looks for when checking criterion 2 (cold review).
