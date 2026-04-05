# /promote [article]

Checks whether a quarantined article meets the criteria for promotion to the live wiki.

## Step 1 — Read frontmatter
If `quarantine: false` → "Article is not in quarantine."

## Step 2 — Criterion 1 (time)
Compare `quarantine_created` with today's date.
If < 24h → "Criterion 1 not met. Time remaining: Xh"

## Step 3 — Criterion 2 (cold review)
Search `outputs/logs/sessions/` for `review-[article]-*.md` with a date different from `quarantine_created`.
If not found → "Criterion 2 not met. Run `/review` in a different session."

## Step 4 — Criterion 3 (one of three)
Search for evidence of:
- a) `outputs/logs/sessions/challenge-[article]-*.md` with verdict ≠ DESTROYED / HIGH_RISK
- b) `outputs/reports/scout-*.md` without `subsumes: true` for this article
- c) A `## Falsifiable Prediction` section in the article with Pearl level L2+

If none found → "Criterion 3 not met. Run `/challenge`, `/scout`, or add a falsifiable prediction."

## Step 5 — Promotion
If ALL criteria met:
1. `quarantine: true` → `quarantine: false`
2. Add `quarantine_promoted: [date]`
3. Update `quarantine_criteria_met` with details
4. Remove quarantine notice from the article body
5. Log in `outputs/logs/sessions/YYYY-MM-DD/promote-[article]-HH-MM.md`
6. "Article promoted. It can now be linked by other articles."

## After successful promotion

Update `outputs/state/kb-state.yaml`:
1. Add promoted article to `promoted_since_last_emerge`
2. Update `last_updated` with today's date
3. If `promoted_since_last_emerge` reaches 3+ articles after this addition:
   print `⚠️ /emerge recommended — [N] articles promoted since last /emerge`
