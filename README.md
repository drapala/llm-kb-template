# llm-kb

A personal knowledge base compiled by an LLM agent with scientific rigor. Drop raw sources in `raw/`, run `/ingest`, and the agent synthesizes interlinked wiki articles with full epistemic tracking. Then `/ask` answers questions with source citations and confidence scores.

**No embeddings. No vector DB. No infra.** Just files, an LLM, and a disciplined protocol.

---

## Why this exists

Most LLM knowledge bases accumulate summaries without epistemic discipline. The agent generates content that feels authoritative, links it together, and over time the wiki becomes self-referential. This is **silent drift** — the KB drifts from its sources without any explicit error.

llm-kb prevents this through three structural invariants and a coordination protocol. See [PHILOSOPHY.md](PHILOSOPHY.md) for the full argument.

---

## How it works

```
raw/  ──→  /ingest  ──→  wiki/  ──→  /ask  ──→  answer with citations
                              ↕
                     quarantine gate  ──→  /promote
                              ↕
                          /emerge  ──→  cross-domain connections
```

1. You clip articles, papers, or notes into `raw/`
2. `/ingest` reads new sources and creates/updates wiki articles
3. `/ask` uses 3-layer retrieval to answer questions with citations and confidence scores
4. Cross-domain connections are discovered by `/emerge` and validated before integration

---

## Structure

```
llm-kb/
├── .claude/
│   ├── CLAUDE.md              # agent instructions and article template
│   └── commands/              # 16 slash commands
├── raw/
│   ├── articles/              # web articles, blog posts (markdown)
│   └── papers/                # academic papers (PDF or markdown)
├── wiki/
│   ├── _index.md              # lightweight pointers (~150 chars/line)
│   ├── _registry.md           # source tracking table
│   └── concepts/              # 1 concept = 1 file
├── outputs/
│   ├── state/
│   │   └── kb-state.yaml      # stigmergic coordination state
│   ├── logs/                  # session logs
│   ├── reports/               # generated reports
│   ├── drafts/                # draft posts
│   └── inbox/                 # quarantine updates pending review
```

---

## Quick start

```bash
git clone https://github.com/drapala/llm-kb-template.git my-kb
cd my-kb
```

Requires [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

**New to the system?** Read [ONBOARDING.md](ONBOARDING.md) — it walks you through the first week, first month, and when to activate each command.

---

## 10-minute hello world

The fastest way to feel what the system does:

**1. Create one source** — paste any article you've read recently into `raw/articles/my-first-article.md`. Use this frontmatter:

```markdown
---
title: "Article Title"
url: https://example.com/article
type: article
quality: primary
stance: confirming
---

[paste the article text here]
```

**2. Ingest it:**
```bash
claude /ingest
```
The agent will create 1-3 wiki articles in `wiki/concepts/`, add pointers to `_index.md`, and register the source in `_registry.md`.

**3. Ask a question about it:**
```bash
claude /ask "what is the main claim of [topic from your article]?"
```
The response will cite both the wiki article and the original source in `raw/`.

**4. Check what the wiki got right and wrong** — open `wiki/concepts/[created-article].md` and compare against `raw/articles/my-first-article.md`. If something is off, add a patch:

```markdown
> [!patch]
> The correct value is X, not Y.
> Source: [your article]
```

**5. Run `/ingest` again** — the patch is incorporated and moved to `resolved_patches:` in the frontmatter.

That's the core loop. Add more sources, ask more questions. See [ONBOARDING.md](ONBOARDING.md) for what to activate next.

---

## Commands

### Core pipeline

| Command | When to use |
|---------|-------------|
| `/ingest` | New sources added to `raw/` |
| `/ask [question]` | Answer a question using the wiki |
| `/review [article]` | Review and update a specific article |

### Epistemic quality

| Command | When to use |
|---------|-------------|
| `/challenge [article]` | Adversarial evaluation before citing or publishing |
| `/promote [article]` | Promote a quarantined article once criteria are met |
| `/scout` | Discover external papers the KB is missing |
| `/curate` | Find adversarial sources for unchallenged claims |
| `/lint-epistemic` | Systemic quality audit (run monthly) |

### Knowledge synthesis

| Command | When to use |
|---------|-------------|
| `/emerge` | Discover cross-domain structural isomorphisms |
| `/synthesize [A] [B] [log]` | Create an emergence article from a confirmed connection |
| `/question [topic]` | Suggest the best question type before running `/ask` |
| `/prioritize [context]` | Rank emergence candidates by value to a specific context |

### Maintenance & output

| Command | When to use |
|---------|-------------|
| `/dream` | Consolidate session insights (run at session end) |
| `/self-report` | System health overview |
| `/document-session` | Log what happened in a session |
| `/draft-post [article]` | Generate a publishable post from a wiki article |

---

## Core concepts

### 3-layer retrieval

`/ask` follows a bandwidth-aware hierarchy:

- **Layer 1 — Orientation**: Read `_index.md` (always; lightweight pointers)
- **Layer 2 — Depth**: Read relevant `wiki/concepts/*.md` on demand
- **Layer 3 — Verification**: Spot-check claims against `raw/` originals

The wiki is a hint, not truth. If wiki contradicts `raw/`, `raw/` wins.

### Confidence scoring (two independent axes)

Each wiki article tracks:
- **`source_quality`**: objective — how strong are the sources?
  - `high` = 2+ primary sources agree
  - `medium` = 1 primary or 2+ secondary
  - `low` = tertiary only
- **`interpretation_confidence`**: subjective — how much synthesis is involved?
  - `high` = direct factual claim from source
  - `medium` = moderate cross-paper synthesis
  - `low` = novel cross-domain insight

### Quarantine protocol

New synthetic (`emergence`) articles cannot be linked by other articles until they pass three criteria:
1. **Time**: 24h+ since creation
2. **Cold review**: `/review` in a different session
3. **Adversarial check**: `/challenge`, `/scout`, or a falsifiable prediction at causal level L2+

See [QUARANTINE.md](QUARANTINE.md) for the full argument (and why you shouldn't skip it).

### Stigmergic coordination

`outputs/state/kb-state.yaml` is the coordination layer. Commands leave signals for future sessions without a central orchestrator. This prevents session amnesia. See [PROTOCOL.md](PROTOCOL.md) for the full design.

---

## Design principles

| Principle | Why |
|-----------|-----|
| `raw/` is immutable | Sources are never edited — they're ground truth |
| Wiki is hint, not truth | If wiki contradicts `raw/`, `raw/` wins |
| Index = pointers, not content | Knowledge lives in articles, not the index |
| Don't persist derivables | If it can be recomputed, don't store it |
| 1 concept = 1 file | Granularity by concept, not by source |
| Articles first, index second | Write the article, then update the pointer |
| Separate Content from Interpretation | Structural separation prevents silent drift |
| Quarantine before linking | New synthetic claims need cold validation |

See [PHILOSOPHY.md](PHILOSOPHY.md) for the reasoning behind each decision.

---

## Further reading

| File | Contents |
|------|----------|
| [PHILOSOPHY.md](PHILOSOPHY.md) | Design decisions and invariants |
| [PROTOCOL.md](PROTOCOL.md) | Stigmergy, pheromones, pipeline design |
| [QUARANTINE.md](QUARANTINE.md) | Why quarantine exists and why to keep it |
| [ONBOARDING.md](ONBOARDING.md) | First week, first month, scaling guide |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Classic failure modes and fixes |
| [GLOSSARY.md](GLOSSARY.md) | Terms: emergence, stigmergy, Bradford zones, etc. |

---

## Works with Obsidian

Open the project directory in [Obsidian](https://obsidian.md). Graph view, backlinks, and search work out of the box with the `[[wikilinks]]` format.

---

## License

MIT
