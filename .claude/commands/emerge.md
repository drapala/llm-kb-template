# /emerge

Discovers latent connections between articles that don't cite each other but share analogous causal structure. Activated when the KB has accumulated enough diverse sources.

## When to run

- After 3+ articles have been promoted since the last `/emerge`
- Before any new lateral ingestion pause
- After promoting a high-importance hub article

## Step 1 — Cluster mapping

> **Before running `/emerge` for the first time:** define your clusters below.
> Read `wiki/_index.md`, look at the articles you have, and group them into 3-6 meaningful knowledge areas.
> The cluster list is the only part of this command that requires manual setup.

Read `wiki/_index.md` to list all articles. Classify each by cluster:

```
EDIT THIS LIST — replace with your actual clusters after your first 20+ articles:
- **cluster-A**: [list your articles here]
- **cluster-B**: [list your articles here]
- **cluster-C**: [list your articles here]
```

How to define good clusters: group articles by the *type of mechanism* they describe, not by topic similarity. "Memory systems" and "caching strategies" might belong in the same cluster if they both describe retention/eviction tradeoffs. "Procurement" and "incentive theory" might be different clusters even though they're related.

For each pair of articles from **different clusters** that **do not cite each other** (check the `## Connections` section of each):

Ask: "Do these two articles have analogous causal structure?"
Criterion: same cause→effect relationship in different domains.
**This is not thematic similarity — it's structural isomorphism.**

Read articles in batches of 10. Circuit breaker: if ≥15 pairs consecutively show no isomorphism, stop and report what was found so far.

## Step 2 — Generate connection candidates

For each pair with detected isomorphism, generate a structured block:

```
CONNECTION CANDIDATE:
- Article A: [name] — mechanism: [X causes Y via Z]
- Article B: [name] — mechanism: [analogous in different domain]
- Relation type: ANALOGOUS-TO | INSTANCE-OF | EMERGES-FROM
- Pearl level: L1 | L2 | L3
- Falsifiable question: [question that would test the connection]
- Spurious check: low | medium | high
  Reason: [why the connection might be superficial — confounding, surface similarity, etc.]
- Verification cost: low | medium | high
  Reason: [what would be needed to confirm — internal /ask, external data, new paper]
- Recommended /ask:
  "[Article A] proposes [mechanism X]. [Article B] proposes [analogous mechanism Y].
  What emerges from the combination that neither articulates individually?"
```

### Spurious check criteria

**Low spurious risk:** mechanism A and mechanism B are structurally identical with 1:1 mappable variables, independent domains, non-obvious connection.

**Medium risk:** plausible similarity but mechanisms have important asymmetries; or the domains are not as independent as they seem.

**High risk:** connection based on surface metaphor; variables don't map cleanly; or both articles could cite a third article that connects them (non-emergent connection).

### Verification cost criteria

**Low:** a single `/ask` cross-domain resolves it (no external data, no new ingestion).

**Medium:** requires ingesting 1-2 additional sources OR analyzing existing data.

**High:** requires external data not currently available, an experiment, or a paper not yet in `raw/`.

## Step 3 — Rank candidates

Order by verification priority (not contextual impact — that's `/prioritize`):

1. **Highest Pearl level** (L2 > L1 > L3)
2. **Lowest spurious risk** (low before high)
3. **Lowest verification cost** (low before high)
4. Tiebreaker: articles with `provenance: emergence` already existing (more fertile territory)

## Step 4 — Identify unblockable quarantine articles

Check articles with `quarantine: true`. For each: would the identified connection be a new instance of the quarantined claim? If yes, list as "unblockable if connection confirmed."

## Step 5 — Save

Save in `outputs/reports/emerge-YYYY-MM-DD.md`:

```markdown
---
date: YYYY-MM-DD
---

## Summary
- N pairs analyzed
- N connection candidates found
- N articles with provenance: emergence in current corpus

## Candidates (ordered by verification priority)

### 1. [Article A] × [Article B]
[structured block from Step 2]

### 2. ...

## Quarantined articles unblockable if connection confirmed
[list]

## Graph state
[N articles per cluster, N existing cross-cluster connections vs. candidates]
```

## What /emerge does NOT do

- Does not evaluate contextual impact (for your project, research, product) — that's `/prioritize`
- Does not create wikilinks automatically
- Does not modify articles
- Does not ingest sources
- Only maps and ranks by verifiability — human decides what to connect

## kb-state.yaml

### Reads (at start)
- `promoted_since_last_emerge` — contextualizes how much has changed

### Writes (at end)
```yaml
promoted_since_last_emerge: []   # reset
emerge_top_pairs:
  - [article-a] x [article-b]   # top candidates from this run
last_updated: YYYY-MM-DD
```
