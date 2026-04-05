# Philosophy

The non-obvious design decisions in llm-kb and why they exist.

---

## The three invariants

Everything in this system follows from three invariants. Violate any one of them and the KB starts drifting.

### Invariant 1: `raw/` is immutable

Sources in `raw/` are never edited. If you find an error in a source, add a `> [!patch]` block in the wiki article that cites it — not in the source itself.

**Why:** The moment you start editing sources, you lose the ability to distinguish "what the source said" from "what we think it said." The wiki is already an interpretation layer. `raw/` must remain ground truth.

**The temptation to break it:** You found a typo in a clipped article. It feels harmless. Resist.

### Invariant 2: Content and Interpretation are structurally separated

The `## Content` section contains only claims traceable to `raw/` sources. The `## Interpretation` section contains the compiler's synthesis — explicitly marked with `(⚠️ our interpretation)`.

**Why:** Silent drift almost always starts in `## Content`. An inference slips in. It feels like a fact. It gets cited. It spreads. By the time you notice, it's in 10 articles. Structural separation makes drift visible: if you see an unmarked "therefore" in `## Content`, that's a bug.

**The temptation to break it:** Interpretation sections feel verbose or redundant. "Surely this is obvious from the sources." If it's obvious, it can survive being explicitly labeled as interpretation.

### Invariant 3: Synthetic claims are quarantined before integration

Articles with `provenance: emergence` cannot be linked by other articles until they pass three criteria: time, cold review, and adversarial check.

**Why:** When a cross-domain connection is first discovered, excitement is a bias. In the session where the insight emerged, every argument seems to support it. The quarantine forces a cold look: in the next session, without the original warmth of context, does this still hold?

**The temptation to break it:** The connection is obviously real. The quarantine feels like bureaucracy. It's not — it's the difference between a hypothesis and a fact.

---

## Why the wiki is a hint, not truth

When you ask `/ask "how does X work?"`, the agent reads the wiki and answers. It feels like the wiki *is* the knowledge. It isn't.

The wiki is a **lossy compression** of `raw/`. The compression was done by an LLM under token budget pressure, in the context of whatever else was in the session. Some nuance was lost. Some emphasis was added. The wiki is useful precisely *because* it's compressed — but that compression has errors.

So `/ask` maintains a verification step: for important claims, go back to `raw/` to check. The wiki tells you where to look. `raw/` tells you what's true.

---

## Why the index contains only pointers

`_index.md` is the first thing `/ask` reads in every query. Its purpose is **orientation** — helping the agent decide which articles to read next. For this purpose, 150 characters per article (title + minimal context) is better than 500 characters.

When you dump summaries into `_index.md`, two things happen:
1. `/ask` answers from the index without reading the articles, missing nuance and citations
2. The index grows large enough that `/ask` stops reading it entirely

The invariant: index entries point to articles; articles contain knowledge.

---

## Why stigmergy instead of orchestration

The alternative to `kb-state.yaml` is a central orchestrator: a system that tracks state, decides what to run next, and coordinates commands.

Central orchestrators are powerful but fragile. They need to be maintained. They break when commands change. They create a single point of failure.

Stigmergy scales better. Each command is self-contained: it knows what state it needs, it does its work, it leaves signals. The "intelligence" is distributed across the commands themselves. Adding a new command means adding a new file — not modifying a central controller.

The cost: you have to read `kb-state.yaml` at the start of each session to orient. The benefit: the system keeps working even when you forget to.

---

## Why adversarial coverage is tracked

A KB that only accumulates confirming evidence is not a knowledge base — it's a bibliography organized to support existing beliefs.

The stance tracking (confirming / challenging / neutral) is not about balance for its own sake. It's about catching the specific failure mode where the KB becomes an echo chamber: every new source confirms what the wiki already says, because you're only adding sources that you already agree with.

The 20% threshold for challenging sources is a floor, not a target. Some domains genuinely have strong consensus. But if you've never ingested a source that complicates your model, you should ask why.

---

## Why 1 concept = 1 file

The alternative is source-centered organization: one file per ingested paper/article. This is natural when you're building the KB, but it breaks retrieval.

When `/ask` looks for "how does X relate to Y?", it needs to find the article where both X and Y appear. If X is in file A (because that's where you first read about X) and Y is in file B, the connection between them is invisible to retrieval.

Concept-centered organization forces you to decide: is this phenomenon X-with-Y-context or a distinct concept? That decision improves retrieval because the wiki becomes a model of the domain, not a transcript of your reading history.

---

## What this system is not

- **It's not a search engine.** `/ask` doesn't find documents — it synthesizes from them.
- **It's not a memory system.** `kb-state.yaml` coordinates, it doesn't remember everything.
- **It's not autonomous.** The agent proposes; you decide what to ingest, what to promote, what to publish.
- **It's not a replacement for reading.** The wiki helps you reason about what you've read. It doesn't replace the reading.
