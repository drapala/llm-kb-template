# Troubleshooting

Classic failure modes and how to fix them. These are patterns that emerge reliably as the KB grows.

---

## `_index.md` became a content dump

**Symptom:** `_index.md` has 300+ character entries per article. Some entries have summaries, key points, or multiple sentences.

**Cause:** The `/ingest` prompt was modified, or the agent went off-script and added more context than the 150-char limit.

**Why it matters:** `/ask` reads `_index.md` on every query. When it's bloated, either:
- The agent reads it and thinks it has the full answer (stopping at Layer 1)
- The agent skips articles because "that was already in the index"

Both outcomes bypass Layer 2 and Layer 3, producing answers with lower accuracy and no citations.

**Fix:**
```bash
claude /review _index   # ask the agent to trim every entry to ~150 chars
```
Or manually: each entry should be `Title — [brief context phrase]` and nothing more.

---

## Quarantine being ignored

**Symptom:** Emergence articles have `quarantine: true` but are being linked by other articles. Or `/synthesize` is being run without the articles entering quarantine.

**Cause:** The agent bypassed the quarantine check, or the `quarantine: true` field was removed during an edit.

**Why it matters:** See [QUARANTINE.md](QUARANTINE.md). The short version: bad connections propagate.

**Fix:**
1. Check all emergence articles for `quarantine: true` in frontmatter
2. Find which articles are citing them (search for `[[article-name]]` in `wiki/concepts/`)
3. Remove those links until `/promote` clears the article
4. Review your `.claude/CLAUDE.md` to make sure the quarantine instructions are present

---

## `/ask` answers without citing `raw/`

**Symptom:** `/ask` gives a confident answer but all citations are to `[[wiki articles]]`, not to `raw/` sources.

**Cause:** The agent is answering from Layer 2 (wiki) without reaching Layer 3 (verification). Common when the question is well-covered by the wiki and the agent doesn't feel the need to verify.

**Why it matters:** Wiki articles are lossy compressions with potential errors. An answer that can't be traced to `raw/` may be wrong in subtle ways.

**Fix:**
- Add to your `/ask` prompt: "For every claim in your answer, cite the raw source."
- If the wiki article genuinely has no raw citation for a claim, that's a content bug — run `/review [article]` to fix it.

---

## The KB only confirms what you already believe

**Symptom:** Every `/ask` returns answers that support your existing model. `/challenge` never finds problems. All new sources confirm existing articles.

**Cause:** Source selection bias. You're ingesting sources you already agree with.

**Why it matters:** A KB that only confirms is not useful — it's an expensive way to tell yourself you were right.

**Fix:**
1. Check stance ratio: run `/lint-epistemic` and look at `% Challenging`
2. If < 15% challenging sources: run `/curate` to actively find adversarial sources
3. Search for papers with "limitations of [your main claim]" or "criticism of [your main claim]"
4. Ingest at least one source that makes you uncomfortable

---

## `## Interpretation` bleeding into `## Content`

**Symptom:** Articles in `## Content` contain phrases like "This suggests...", "Therefore...", "This implies...", "Given this, we can conclude..." — without those claims being explicitly in the cited sources.

**Cause:** The agent (or you, during manual editing) blurred the boundary between what sources say and what we infer.

**Why it matters:** This is the primary mechanism of silent drift. An unmarked inference in `## Content` gets cited as fact. It propagates. After 3 hops, no one can find the original source.

**Fix:**
```bash
claude /review [article]
```
Ask the agent to identify every claim in `## Content` that can't be traced to a specific line in `raw/` and move them to `## Interpretation` with the `(⚠️ our interpretation)` marker.

---

## Session amnesia: the agent doesn't know what happened last time

**Symptom:** You start a session and the agent doesn't know about recent ingestions, pending triggers, or the current quarantine state. You have to re-explain context every time.

**Cause:** `kb-state.yaml` is not being read at session start. Either the session-start hook is not configured, or `/self-report` is not being run at the start of sessions.

**Fix:**
1. Configure the session-start hook in `.claude/settings.json` (see `settings.json.template`)
2. Or: start every session with `/self-report` to orient the agent
3. Make sure every session that ingests or promotes updates `kb-state.yaml`

---

## Emergence article never gets promoted

**Symptom:** Articles with `quarantine: true` accumulate. Running `/promote [article]` always fails at criterion 2 or 3.

**Cause A (criterion 2 failing):** The cold review was run in the same session as creation. The log timestamp matches `quarantine_created`.

**Fix:** Start a new Claude Code session (close and reopen), then run `/review [article]`.

**Cause B (criterion 3 failing):** No `/challenge`, no `/scout`, and no falsifiable prediction.

**Fix:** Run `/challenge [article]`. Even if the verdict is PUBLISHABLE, it satisfies criterion 3. Takes 5 minutes.

**Cause C (article is genuinely fragile):** `/challenge` keeps returning NEEDS_CORRECTION or HIGH_RISK.

**Fix:** Don't promote. Either fix the article based on the challenge findings, or move it to `outputs/inbox/` as a working hypothesis rather than a wiki article.

---

## `/emerge` finds only superficial connections

**Symptom:** Every `/emerge` run produces candidates with "high spurious risk" that don't survive `/ask` testing.

**Cause:** The cluster definitions in `emerge.md` are too coarse, or the KB doesn't have enough cross-cluster articles yet.

**Fix:**
1. Check: do you have at least 5 articles per cluster? Less than that and `/emerge` doesn't have enough material to find real isomorphisms.
2. Review the cluster definitions — are they actually distinct knowledge areas, or are they sub-topics of the same field?
3. Ingest sources from genuinely distant domains (not just adjacent ones). The isomorphisms that survive are the ones from fields that share structure but not vocabulary.

---

## The wiki grows but `/ask` quality doesn't improve

**Symptom:** You have 100+ articles but `/ask` answers are no better than when you had 20. The wiki has low utility scores.

**Cause:** The wiki has coverage (many articles) but low density (few cross-article connections). Articles exist as isolated summaries.

**Fix:**
1. Run `/lint-epistemic` and look at hub health: `reads=0` articles with high in-degree
2. Improve `_index.md` pointers for those articles — better pointers = better retrieval
3. Run `/emerge` to find missing connections between existing articles
4. Add `## Connections` entries manually where obvious links are missing
