# Onboarding

A sequential guide to building your KB. The system has growing complexity — you don't need all of it on day one.

---

## Before you start

**Decide your domain.** llm-kb works best when you have a clear question you're trying to answer, not just a topic you want to document. Good: "I'm building a fraud detection system and need to understand the theory behind anomaly detection." Bad: "I want to learn about machine learning."

A focused domain produces a denser wiki (more inter-article connections), which makes `/emerge` more powerful later.

**Set up Claude Code** if you haven't:
```bash
npm install -g @anthropic-ai/claude-code
```

---

## Week 1: The core loop

**Goal:** Get 10-20 articles into the wiki. Learn `/ingest` and `/ask`.

### Day 1

```bash
git clone https://github.com/drapala/llm-kb-template.git my-kb
cd my-kb
```

Edit `.claude/CLAUDE.md`:
- Change the role description to match your domain
- Add any domain-specific rules you already know

Drop 3-5 sources into `raw/articles/` or `raw/papers/`. Use whatever you have: blog posts, papers, your own notes. Start with sources you've actually read.

```bash
claude /ingest
```

Read what was created in `wiki/concepts/`. Does it match what the sources actually say? If not, the CLAUDE.md needs adjusting.

### Days 2-5

- Add 2-3 sources per day
- Run `/ingest` after each batch
- Run `/ask` with real questions you have about your domain

Your first 10 articles will feel thin. That's correct — the wiki reflects what you've ingested, not what you know. It gets denser as you add more sources.

### End of week 1 checklist
- [ ] 10-20 articles in `wiki/concepts/`
- [ ] `_index.md` has a pointer for each article
- [ ] `_registry.md` has an entry for each source
- [ ] You've run `/ask` at least 3 times with real questions
- [ ] You've read at least one wiki article and verified it against `raw/`

---

## Week 2-4: Quality discipline

**Goal:** Establish the quality habits before the KB grows too large.

### Activate `/review`

When a wiki article is wrong or outdated, don't re-run `/ingest` — run `/review [article]`. This updates the specific article without rebuilding everything.

### Learn `/challenge`

Before you use a wiki article as the basis for a decision or share it with anyone, run `/challenge [article]`. This is not optional for synthesis articles (`provenance: synthesis` or `interpretation_confidence: low`).

The first time you run `/challenge` and it finds a real problem, you'll understand why it exists.

### Track your source stances

When you ingest a new source, make sure it has a `stance` field in `_registry.md`. After 20+ sources, look at the ratio:
- If challenging < 15%: you're building an echo chamber. Run `/curate`.
- If challenging > 40%: you may be over-indexing on contrarian sources. Check if confirming sources are being neglected.

### End of month 1 checklist
- [ ] 30-50 articles
- [ ] Every synthesis article has been `/challenge`-d
- [ ] Source stance ratio is tracked
- [ ] `kb-state.yaml` counters are being updated

---

## Month 2: The emergence layer

**Goal:** Start discovering cross-domain connections.

### Prerequisites before activating `/emerge`
- At least 30 articles across at least 3 distinct knowledge clusters
- At least one promoted emergence article (even if it came from a simple synthesis)

### How to run your first `/emerge`

```bash
claude /emerge
```

Read the output. It will propose connection candidates with spurious risk and verification cost assessments. **Do not accept all of them.** Pick the 1-2 with:
- Lowest spurious risk
- Lowest verification cost
- Highest Pearl level

Then test the connection:
```bash
claude /ask "[the suggested /ask from the emerge report]"
```

If the connection holds, run:
```bash
claude /synthesize [article-a] [article-b] [ask-log-path]
```

The new article enters quarantine. Wait 24h, run `/review` in a new session, run `/challenge`. Then `/promote`.

### Customize the cluster list in `/emerge`

The cluster list in `.claude/commands/emerge.md` was written for the template's original domain. By now you know what your clusters actually are. Edit the file to match your KB's structure.

### End of month 2 checklist
- [ ] At least 1 `/emerge` run completed
- [ ] At least 1 emergence article in quarantine or promoted
- [ ] Cluster list in `emerge.md` updated to match your domain
- [ ] `kb-state.yaml` triggers being acted on

---

## Month 3+: Maintenance mode

**Goal:** The KB is a tool you use, not a project you build.

### Monthly cadence

```
/lint-epistemic   # audit: stance ratio, synthesis ratio, quarantine rate, hub health
/scout            # discover what the KB is missing
/emerge           # new connections after recent ingestion
```

### Signs the KB is healthy
- `/ask` questions you can't answer from memory get answered by the wiki with citations
- The wiki surprises you occasionally (finding connections you didn't consciously make)
- `/challenge` sometimes finds problems (if it never does, it's not being run on the right articles)
- The quarantine has caught at least one insight that didn't survive cold review

### Signs the KB needs attention
- `/ask` keeps saying "gap in coverage" for things you've already ingested → `_index.md` pointers need improvement
- All `/challenge` verdicts are PUBLISHABLE → not being run on the right articles, or the KB is too narrow
- `promoted_since_last_emerge` keeps growing without `/emerge` being run → you're building connections but not discovering them

### When to use `/prioritize`

Once you have a specific project, research question, or product decision that the KB should inform, create a context file:

```yaml
# .claude/contexts/my-project.yaml
name: my-project
description: "Building X for Y users"
gate_criteria:
  data_available: "Do I have data to test this?"
  actionable: "Can I act on this connection now?"
  validation_path: "Can I validate this with available resources?"
impact_weights:
  direct_utility: 0.6
  novelty: 0.2
  confidence_gain: 0.2
current_window: "Q2 2026"
```

Then:
```bash
claude /prioritize my-project
```

This converts the abstract `/emerge` candidates into a work queue ordered by value to your specific context.

---

## Command introduction timeline

| Phase | Commands to activate |
|-------|---------------------|
| Week 1 | `/ingest`, `/ask` |
| Week 2 | `/review`, `/challenge` |
| Week 3 | `/promote`, `/curate` |
| Month 1 | `/scout`, `/dream`, `/self-report` |
| Month 2 | `/emerge`, `/synthesize`, `/question` |
| Month 3+ | `/lint-epistemic`, `/prioritize`, `/draft-post` |

You can activate them earlier — but this sequence prevents you from being overwhelmed by the full system before the core loop is solid.
