# llm-kb

A personal knowledge base compiled by an LLM agent. Drop raw sources in `raw/`, run `/ingest`, and the agent synthesizes interlinked wiki articles. Then `/ask` answers questions with source citations and verification.

**No embeddings. No vector DB. No infra.** Just files, an LLM, and a good prompt.

## How it works

```
raw/  ──→  /ingest  ──→  wiki/  ──→  /ask  ──→  answer with citations
```

1. You clip articles, papers, or notes into `raw/`
2. `/ingest` reads new sources, extracts concepts, and creates/updates wiki articles
3. `/ask` uses a 3-layer retrieval (index → articles → raw sources) to answer questions
4. The wiki is a living encyclopedia — interlinked, cited, and skeptical of itself

## Structure

```
llm-kb/
├── .claude/
│   ├── CLAUDE.md              # agent instructions
│   └── commands/
│       ├── ingest.md          # source → wiki pipeline
│       └── ask.md             # question answering with citations
├── raw/
│   ├── articles/              # web articles, blog posts
│   └── papers/                # academic papers, PDFs
├── wiki/
│   ├── _index.md              # lightweight pointers (~150 chars/line)
│   ├── _registry.md           # source tracking table
│   └── concepts/              # 1 concept = 1 file
└── outputs/                   # reports and derived artifacts
```

## Quick start

```bash
# Clone the template
git clone https://github.com/jdrapala/llm-kb.git
cd llm-kb

# Add some sources to raw/articles/
# (paste markdown files, use a web clipper, etc.)

# Process sources into wiki articles
claude /ingest

# Ask a question
claude /ask "how does RAG compare to long context?"
```

Requires [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (slash commands use `.claude/commands/`).

## Design principles

| Principle | Why |
|-----------|-----|
| **raw/ is immutable** | Sources are never edited — they're the ground truth |
| **Wiki is hint, not truth** | If wiki contradicts raw/, raw/ wins. Always. |
| **Index = pointers, not content** | Knowledge lives in articles, not in the index |
| **Don't persist derivables** | If it can be recomputed, don't store it |
| **1 concept = 1 file** | Granularity by concept, not by source |
| **Articles first, index second** | Write the article, then update the pointer |

## 3-layer retrieval

`/ask` follows a bandwidth-aware hierarchy:

- **Layer 1 — Orientation**: Read `_index.md` (always, it's lightweight)
- **Layer 2 — Depth**: Read relevant `wiki/concepts/*.md` articles on-demand
- **Layer 3 — Verification**: Spot-check claims against `raw/` originals

The agent cites both wiki articles (`[[wikilinks]]`) and raw sources, flags unverifiable claims with a warning, and reports gaps in coverage.

## Patch system

Found an error in a wiki article? Add a patch block:

```markdown
> [!patch]
> The correct launch date is March 2026, not February.
> Source: https://example.com/correction
```

On the next `/ingest` or `/review` run, the agent incorporates the fix and moves it to the frontmatter audit trail (`resolved_patches:`).

## Source provenance

Every source is classified by type and quality:

- **Type**: `article` | `paper` | `repo` | `note` | `dataset`
- **Quality**: `primary` (original data/paper) > `secondary` (analysis/review) > `tertiary` (summary/opinion)

The agent prefers primary evidence and flags when answers rely on lower-quality sources.

## Scaling

This scaffold is designed for Phase 0 (~10-50 articles). As it grows:

- **50+ articles**: Add `/review` for active wiki maintenance
- **100+ sources**: Migrate `_registry.md` to JSONL
- **200+ articles**: Split `_index.md` or add `/search`
- **Month 3+**: Consider embeddings, semantic search, quality scoring

See the [blueprint](BLUEPRINT.md) for the full roadmap.

## Customization

The agent instructions are in `.claude/CLAUDE.md` — edit freely to match your workflow. The commands in `.claude/commands/` are the pipeline — tweak the prompts to change how ingestion and retrieval work.

Works great as an [Obsidian](https://obsidian.md) vault — just open the project directory. Graph view, backlinks, and search all work out of the box with the `[[wikilinks]]` format.

## License

MIT
