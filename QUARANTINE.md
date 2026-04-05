# Quarantine

Why it exists, how it works, and why you should keep it.

---

## The case for quarantine

When the agent discovers a cross-domain connection — say, that mechanism A in field X is structurally identical to mechanism B in field Y — the discovery feels compelling. The reasoning is warm. The analogies seem tight. Every example fits.

This is the worst time to commit the insight to the KB.

Not because the insight is wrong. It may well be right. But **the same cognitive state that generates insights also suppresses counter-evidence.** In the session where a connection emerges, you are primed to see confirming examples. You are not primed to ask: "what would have to be true for this to fail?"

Quarantine breaks this lock-in. By forcing a 24h+ gap and a review in a different session, it requires the insight to survive outside the cognitive context that produced it.

---

## The three criteria

An emergence article stays quarantined until all three are met:

### Criterion 1: Time (24h+)

The minimum gap between creation and promotion. Not arbitrary — it's the minimum needed to ensure the cold review happens in a different session with different context.

**Cannot be waived.** If you're thinking "this connection is so obvious the 24h is unnecessary" — that's exactly the situation where the 24h is most necessary.

### Criterion 2: Cold review

`/review [article]` must be run in a different session than the one that created the article. The review log must exist in `outputs/logs/sessions/` with a different date.

**Why a different session?** The agent maintains context within a session. A "review" run immediately after creation is not a cold review — the agent still has all the original reasoning available. In a new session, it must re-derive the logic from the article alone.

### Criterion 3: Adversarial check (one of three)

One of:
- `/challenge [article]` with verdict ≠ DESTROYED / HIGH_RISK
- `/scout` finding no prior work that subsumes this connection
- A `## Falsifiable Prediction` section in the article with a claim at Pearl causal level L2+

**Why L2+?** Level L1 predictions are correlational ("if A, we'd also see B"). They're easy to generate and hard to falsify. Level L2 requires an interventional mechanism: "if we change X, we should see Y change via Z." This forces you to think about what the connection actually predicts, not just what it's consistent with.

---

## What happens if you skip quarantine

Short-term: nothing visible. The connection gets linked into the wiki. Other articles start citing it. It feels like the KB is growing.

Long-term: the connection propagates. If it was wrong, it's now in 10 articles. When you eventually discover the error (because `/challenge` catches something, or a new source invalidates it), you have to trace and fix every article that depended on it.

The quarantine exists because **the cost of a bad connection is proportional to how widely it's been linked.** Quarantine caps the blast radius.

---

## Common objections

**"This connection is obviously right."**
The quarantine is not a judgment about the connection. It's a judgment about the process. "Obviously right" is the highest-risk state — it's when we're least likely to look for disconfirming evidence.

**"I don't have time to wait 24 hours."**
You don't have time to propagate an error through your entire KB either. The quarantine is insurance, not bureaucracy.

**"The cold review is redundant if I already /challenged it."**
`/challenge` checks the claims against existing sources. The cold review checks whether the article's structure holds up when re-read from scratch. They test different things.

**"I'll just disable the quarantine field."**
You can. The system won't break. But you'll lose the protection that matters most — precisely for the insights you're most excited about.

---

## When quarantine can be shortened (but not skipped)

If the article is purely a `/synthesize` of two already-promoted articles and:
- The connection is at Pearl L1 (correlational, not interventional)
- The article explicitly labels all claims as `(⚠️ our interpretation)`
- You're using it for private analysis, not publishing

Then the cold review criterion is less critical. But criterion 3 (adversarial check) still applies.

---

## How to check quarantine status

```
/promote [article]
```

This checks all three criteria and tells you exactly what's missing. If criterion 1 is not met, it tells you how many hours remain. If criterion 2 is missing, it tells you to run `/review` in a new session. If criterion 3 is missing, it lists the three options.
