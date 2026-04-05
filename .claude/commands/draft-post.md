# /draft-post [article] [format]

Generates a publishable post from a wiki article.

## Usage

```
/draft-post article-name linkedin
/draft-post article-name blog
/draft-post article-name thread
```

Formats: `linkedin` | `blog` | `thread` (Twitter/X) | `newsletter`

## Prerequisites

Before drafting, verify:
1. `quarantine: false` — article must be promoted
2. Run `/challenge [article]` first if `interpretation_confidence: medium` or `low`
3. Run `/scout` if the article has not been scouted recently

## Process

1. **Read the article** (`wiki/concepts/[article].md`)

2. **Read its raw sources** for specific quotes, data, and examples

3. **Identify the lead insight:**
   Not the summary of the article — the most counter-intuitive or non-obvious claim
   that a practitioner would find valuable. This becomes the hook.

4. **Draft by format:**

   **LinkedIn** (800-1200 words):
   - Hook: lead with the cross-domain observation or counter-intuitive insight
   - Name the traditions/fields, not internal KB article slugs
   - 3-5 concrete takeaways
   - Readable without KB context
   - End with a question to the reader

   **Blog post** (1500-2500 words):
   - Full argument with evidence
   - Cite sources with links where available
   - Include a "Further reading" section

   **Thread** (8-15 posts):
   - First post = hook (must standalone)
   - Each post = one idea
   - Last post = the insight that reframes everything

   **Newsletter** (400-600 words):
   - One idea, clearly stated
   - Why it matters now
   - What to do with it

5. **Save draft** in `outputs/drafts/[article]-[format]-YYYY-MM-DD.md`

6. **Flag any claims** that could not be traced to a primary source with `[UNVERIFIED]`

## Post-draft checklist

- [ ] No internal KB jargon (no "wiki article", no "emergence", no "/ask")
- [ ] All data claims have source attribution
- [ ] No `[UNVERIFIED]` flags remain
- [ ] Readable by someone who has never heard of this KB
