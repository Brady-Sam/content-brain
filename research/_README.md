# Research — the knowledge layer

> This is the wiki. It's where insights, decisions, and findings live so they compound instead of
> evaporating after the sprint. The agent reads these, follows the `[[links]]`, and answers with
> *your* receipts.

## What goes here

- **Research insights** — a study finding, a usability result, a support-ticket pattern.
- **Content decisions** — "we chose X over Y, and why." Dated. These are the most valuable entries.
- **Findings worth reusing** — A/B copy test results, readability data.

## What does NOT go here

- Daily output (that's `outputs/`).
- Unprocessed input (that's `raw/`).
- Voice/pattern rules (those graduate to `voice/` or `patterns/`).

## Entity template

Every entry is one file, dated, with frontmatter and backlinks:

```markdown
---
type: insight | decision
name: <kebab-case-slug>
date: YYYY-MM-DD
source: <study / ticket / test / call>
surface: <which surface, if any>
---

# <Title>

**Finding / Decision:** one sentence.

**Evidence:** what backs it.

**So what:** how it changes the copy.

**Linked:** [[surface-name]] [[other-insight]]
```

## Naming

`YYYY-MM-DD-<slug>.md`. One entity per file. Never a mega-file.
