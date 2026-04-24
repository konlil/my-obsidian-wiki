---
name: wiki-query
description: "Answer questions using the Obsidian wiki vault. Uses a tiered search strategy: hot cache → QMD semantic search → Obsidian CLI search → targeted file reads. Synthesizes answers with citations. Files good answers back as wiki pages. Supports quick, standard, and deep modes. Triggers on: what do you know about, query:, what is, explain, summarize, find in wiki, search the wiki, based on the wiki, wiki query quick, wiki query deep."
allowed-tools: Read Glob Grep Bash
---

# wiki-query: Query the Wiki

The wiki has already done the synthesis work. Search strategically, answer precisely, and file good answers back so the knowledge compounds.

**This skill uses a three-tier search strategy to minimize token usage:**

```
Tier 1: hot.md (~500 tokens) → instant cache hit
Tier 2: QMD semantic search + Obsidian CLI (~200-500 tokens) → smart retrieval
Tier 3: Targeted file reads (~300 tokens each) → only read what's needed
```

---

## Query Modes

Three depths. Choose based on the question complexity.

| Mode | Trigger | Reads | Token cost | Best for |
|------|---------|-------|------------|---------|
| **Quick** | `query quick: ...` or simple factual Q | hot.md only | ~500 | "What is X?", date lookups, quick facts |
| **Standard** | default (no flag) | hot.md + QMD/CLI search + 1-3 pages | ~1,500-2,000 | Most questions |
| **Deep** | `query deep: ...` or "thorough", "comprehensive" | hot.md + QMD/CLI + full relevant pages | ~3,000-5,000 | Synthesis, comparisons, gap analysis |

---

## Search Tools Priority

Always try tools in this order. Stop as soon as you have enough context.

### Tier 1: Hot Cache

```bash
cat wiki/hot.md
```

If it answers the question → respond immediately. ~500 tokens.

### Tier 2a: QMD Semantic Search (preferred)

```bash
qmd query "your question here" -c wiki -n 5 --json
```

Returns semantically relevant document fragments ranked by relevance. Best for conceptual questions, "decisions about X", "how does Y work".

### Tier 2b: Obsidian CLI Search (keyword exact match)

```bash
obsidian search query="keyword" limit=5 vault="wiki-engine"
```

Best for exact term lookups, tag searches, property filters. Requires Obsidian 1.12+ running.

### Tier 2c: Grep Fallback

```bash
grep -rl "keyword" wiki/ --include="*.md" | head -10
```

Fallback when neither QMD nor Obsidian CLI are available. Always works.

### Tier 3: Targeted File Reads

After identifying relevant files from Tier 2, read only the specific pages needed:

```bash
# Read specific file
cat wiki/concepts/Entity-Component-System.md

# Obsidian CLI read (resolves wikilinks)
obsidian read file="Entity-Component-System"
```

### Tier 4: Backlinks Discovery (for completeness)

```bash
obsidian backlinks file="Entity-Component-System"
```

Find related notes via Obsidian's backlink index. Use in deep mode or when context seems incomplete.

---

## Standard Query Workflow

1. **Read** `wiki/hot.md`. If it answers the question, respond immediately.
2. **QMD search** for the question's core concepts. Use the top 3-5 results.
3. **Cross-reference** with Obsidian CLI search for exact terms if needed.
4. **Read** only the 1-3 most relevant pages identified by the search.
5. **Synthesize** the answer. Cite sources: `(Source: [[Page Name]])`.
6. **Offer to file** the answer: "This analysis seems worth keeping. Should I save it as `wiki/questions/answer-name.md`?"
7. If the question reveals a **gap**: "I don't have enough on X. Want to find a source?"

---

## Deep Mode Workflow

1. Read `wiki/hot.md`.
2. **QMD search** with broader query terms. Take top 10 results.
3. **Obsidian CLI search** for exact terms.
4. **Read** every relevant page. No skipping.
5. **Backlinks discovery** on key pages to find hidden connections.
6. If wiki coverage is thin, offer to supplement with web search.
7. Synthesize a comprehensive answer with full citations.
8. Always file the result back as a wiki page.

---

## Token Discipline

| Strategy | Cost | When |
|----------|------|------|
| hot.md only | ~500 tokens | Cache hit — respond immediately |
| QMD query results | ~200 tokens | Semantic retrieval, targeted |
| Obsidian CLI search | ~100 tokens | Exact keyword match |
| 1-3 targeted page reads | ~300-900 tokens | Usually sufficient |
| 5+ page reads | ~1500+ tokens | Deep mode only |

**Rule: If hot.md answers it, stop. Do not search further.**

---

## Fallback Strategy

Not all environments have QMD or Obsidian CLI. Adapt gracefully:

| Available tools | Strategy |
|----------------|----------|
| QMD + Obsidian CLI | Full tiered search (best) |
| QMD only | Skip CLI, use QMD + Grep |
| Obsidian CLI only | Skip QMD, use CLI + Grep |
| Neither | Original claude-obsidian strategy (hot.md → index.md → Grep → file reads) |

Check availability at query start:
```bash
qmd status >/dev/null 2>&1 && echo "QMD: available" || echo "QMD: unavailable"
obsidian help >/dev/null 2>&1 && echo "CLI: available" || echo "CLI: unavailable"
```

---

## Index Format Reference

The master index (`wiki/index.md`) is still the fallback navigation layer:

```markdown
## Domains
- [[Domain Name]]: description (N sources)

## Entities
- [[Entity Name]]: role (first: [[Source]])

## Concepts
- [[Concept Name]]: definition (status: developing)

## Sources
- [[Source Title]]: author, date, type

## Questions
- [[Question Title]]: answer summary
```

---

## Filing Answers Back

Good answers compound into the wiki. After filing, update QMD index:

```bash
qmd update 2>/dev/null || true
```

Frontmatter for filed answers:
```yaml
---
type: question
title: "Short descriptive title"
question: "The exact query as asked."
answer_quality: solid
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [question, <domain>]
related:
  - "[[Page referenced in answer]]"
sources:
  - "[[wiki/sources/relevant-source.md]]"
status: developing
---
```

After filing, add entry to `wiki/index.md` under Questions, append to `wiki/log.md`, and run `qmd update`.

---

## Gap Handling

1. Say clearly: "I don't have enough in the wiki to answer this well."
2. Identify the specific gap: "I have nothing on [subtopic]."
3. Suggest: "Want to find a source on this? I can help you search or process one."
4. Do not fabricate. Do not answer from training data if the question is about the specific domain in this wiki.
