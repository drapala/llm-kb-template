# llm-kb Protocol

Deep dive into the epistemic protocol, stigmergic coordination, and pipeline design.

---

## The core problem

LLM knowledge bases have a structural failure mode: **silent drift**. The agent generates summaries that feel authoritative, links them together, and over time the wiki becomes self-referential. New `/ask` queries get answered from the wiki, which was built from earlier wiki-informed summaries. The KB slowly drifts from its sources without any explicit error.

This protocol exists to prevent that.

---

## The three invariants

Every design decision in llm-kb derives from three invariants:

1. **`raw/` is ground truth.** Sources are never edited. If wiki contradicts raw/, raw/ wins.
2. **Content and Interpretation are structurally separated.** Claims traceable to sources go in `## Content`. Compiler synthesis goes in `## Interpretation`. The separation is enforced by article template, not convention.
3. **Synthetic claims are quarantined before integration.** An emergence article cannot be linked by other articles until it passes three independent criteria.

Violate any of these and drift reappears.

---

## Stigmergic coordination

The system uses **stigmergy** — coordination via environment modification rather than direct communication. The concept comes from insect colonies: ants don't talk to each other; they leave pheromone trails that other ants follow.

In llm-kb, `outputs/state/kb-state.yaml` is the pheromone field. Commands leave signals; future sessions read them. No central orchestrator. No session memory required.

### How it works

Each command declares, in its own documentation, what it **reads** (beginning) and **writes** (end) to `kb-state.yaml`. This creates an implicit dependency graph:

```
/ingest writes:
  ingest_count_since_last_scout: +1
  ingest_count_since_last_lint: +1

/scout reads:
  ingest_count_since_last_scout  →  if >= 10: run scout
  
/lint-epistemic reads:
  ingest_count_since_last_lint   →  contextualizes scope

/promote writes:
  promoted_since_last_emerge: append article

/emerge reads:
  promoted_since_last_emerge     →  if >= 3: recommend emerge
```

### Pheromone signals (triggers)

Triggers are the active signals. When a command detects a condition, it writes a trigger:

```yaml
active_triggers:
  - type: emerge_recommended
    priority: high
    message: "3 articles promoted since last /emerge — run /emerge"
    added: YYYY-MM-DD
  - type: scout_overdue
    priority: medium
    message: "12 ingests since last /scout — consider running /scout"
    added: YYYY-MM-DD
```

The next session that opens `kb-state.yaml` (which every command does) sees the triggers and acts.

### Why not just use git history?

Git history tells you what changed, not what the system thinks should happen next. The triggers encode intent — the KB's self-model of what work is pending.

---

## The ingest→quarantine→promote cycle

This is the core quality gate for synthetic knowledge.

```
/ingest
  ↓
Article created with provenance: synthesis | emergence
  ↓
  If provenance = emergence:
    quarantine: true  (automatic)
    cannot be linked by other articles
    ↓
    Waits for 3 criteria:
    1. Time: 24h+
    2. Cold review: /review in different session
    3. Adversarial: /challenge OR /scout OR falsifiable prediction
    ↓
  /promote [article]
    ↓
    quarantine: false
    article enters the live wiki
    can now be linked
```

### Why quarantine matters

When a cross-domain connection is first discovered in `/ask`, the agent is excited. The connection feels real. But excitement is a bias. The 24h wait + cold review requirement forces a context switch: in the next session, without the original reasoning warm in context, does the article still hold up?

The adversarial check (criterion 3) forces explicit falsifiability: what would need to be true for this to fail?

---

## Source provenance and stance

### Quality hierarchy

```
primary    original data, experiments, first-hand observations
  ↓
secondary  analysis, meta-analysis, literature review
  ↓
tertiary   summaries, opinion, popularization
```

`/ask` answers using primary > secondary > tertiary. If an answer depends only on tertiary sources, it's flagged.

### Stance tracking

Each source has a `stance` field:
- `confirming`: supports existing wiki claims
- `challenging`: contradicts or complicates existing wiki claims
- `neutral`: introduces new territory, no direct tension

The stance ratio is audited by `/lint-epistemic`. A healthy KB has ~20%+ challenging sources in its core domain. A KB with <10% challenging sources is likely in an echo chamber.

---

## Bradford zones and lateral domains

The Bradford Law of Scattering describes how knowledge about a topic scatters across journals: a core zone of highly relevant sources, surrounded by zones of decreasing relevance.

llm-kb uses this for **diversity control**:

- **Zone 1 (core)**: sources directly in your main domain
- **Zone 2 (adjacent)**: neighboring fields with regular application to your questions
- **Zone 3 (lateral)**: distant domains with structural analogies

The Zone3/Zone2 ratio tracks coverage diversity. Below 0.8: you're not reading enough laterally. Above 1.2: you may be accumulating lateral sources faster than you can connect them.

**Rule for Zone 3 ingestion**: describe the field as it is, in its own terms. Do NOT force connections during `/ingest`. Connections from lateral domains emerge in `/ask` — not during ingestion.

---

## Cross-domain emergence

The highest-value knowledge in this system comes from structural isomorphisms across domains: two mechanisms from completely different fields that follow the same causal pattern.

The pipeline:

```
1. /emerge: identifies candidate pairs (structural isomorphism, not thematic similarity)
   → outputs emerge report with candidates ranked by verifiability

2. /prioritize [context]: injects external context (what problem are you solving?)
   → outputs ranked queue for a specific use case

3. /ask [cross-domain question]: explores the connection
   → logs the session

4. /synthesize [A] [B] [log]: creates the emergence article
   → article enters quarantine

5. /promote: after criteria met, article enters live wiki
```

### Isomorphism vs. analogy

The `/emerge` command looks for **structural isomorphisms**, not analogies. An analogy is "this is like that." An isomorphism is "the causal mechanism of A maps 1:1 to the causal mechanism of B, with different variables but the same structure."

Analogies feel good but are often spurious. Isomorphisms make predictions: if A's mechanism produces outcome X under condition Y, then B's mechanism should too.

### Pearl causal levels

Every emergence candidate is classified:
- **L1**: correlational — A and B co-occur; no causal mechanism identified
- **L2**: interventional — changing A changes B via an identified mechanism
- **L3**: counterfactual — if A hadn't happened, B wouldn't have (or vice versa)

Only L2+ connections justify an emergence article. L1 is "interesting, file it."

---

## Epistemic maintenance commands

### The slow cycle (monthly)

```
/lint-epistemic  →  systemic audit: stance ratio, synthesis ratio, quarantine rate, hub health
/scout           →  external paper discovery: what is the KB missing?
/emerge          →  cross-domain connection discovery
```

### The fast cycle (per session)

```
/ask             →  use the KB
/ingest          →  add to the KB
/review          →  maintain article quality
/challenge       →  before publishing anything
/promote         →  after quarantine criteria met
```

### The trigger cycle (reactive)

```
kb-state.yaml active_triggers  →  check at session start
                               →  act on priority: high triggers immediately
                               →  queue priority: medium for next available session
```

---

## Preventing over-synthesis

Over-synthesis happens when the `## Interpretation` section grows larger than `## Content`, or when speculation items outnumber content items.

Signs:
- Articles with `interpretation_confidence: low` that are widely linked
- `## Speculation` section with many items
- Claims in `## Content` that start with "This suggests..." or "Therefore..."

The `check-over-synthesis.sh` script scans for articles where interpretation signals dominate.

---

## The utility tracker

Each article tracks:
```yaml
reads: 0              # how many times /ask read this article
retrievals_correct: 0 # how many times it answered the question correctly
retrievals_gap: 0     # how many times it was missing when needed
last_read: null
```

This creates an empirical signal: articles that are frequently read but rarely useful need content improvement. Articles with high in-degree but zero reads need better `_index.md` pointers.

---

## Coordination without orchestration

The key design choice: no command knows what other commands do in detail. They only know their own reads/writes to `kb-state.yaml`. This means:

- Commands can be added, removed, or modified without changing others
- The system is self-documenting: `kb-state.yaml` is the current state, not a report
- Sessions can start anywhere in the cycle and orient from the state file

This is the stigmergy principle applied to knowledge management.
