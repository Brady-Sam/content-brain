# Contributing — sharing this brain with your team

This repo is shared content infrastructure. Two or more content designers, one brain. Here's how to
work in it without stepping on each other.

## Onboarding a new teammate

1. They get added to the repo (private — invite, don't fork).
2. They `git clone`, `cd`, run `claude`.
3. Claude reads `CLAUDE.md` → `core/*` → they're oriented in one session. No hand-holding doc needed —
   the brain explains itself.
4. They read this file and `voice/voice-and-tone.md` before writing anything for the product.

## Who owns what

- **`voice/` and `patterns/`** — shared, team-owned. Changes here are decisions. Discuss, then commit
  with a clear `voice:` / `pattern:` message so everyone sees what changed and why.
- **`surfaces/`** — owned per the `owner:` field in each file. Edit your own; PR/flag changes to others'.
- **`core/practice.md`** — if the team shares one brain, this becomes "our practice." If each designer
  wants their own craft identity, split into `core/practice/<name>.md`.
- **`research/`** — append-only in spirit. Add entries, don't rewrite history. Dated files rarely collide.

## The memory-conflict rule

When Claude saves a person-specific preference, it attributes it (`— per Maya`). Shared facts (a voice
rule, a terminology decision) need no attribution. If two people hold opposite preferences, both get
recorded with attribution — the brain surfaces the conflict, it doesn't silently pick a winner.

## Commit conventions

`<type>: <short description>` — types: `voice`, `pattern`, `decision`, `surface`, `skill`, `agent`,
`output`, `memory`, `fix`. One logical change per commit.

## Keeping the brain healthy

- `index.md` is regenerated, never hand-edited (Claude does this — see `CLAUDE.md`).
- When a string gets written twice, it graduates to `patterns/`.
- When a `research/` finding becomes a rule, it graduates to `voice/` or `patterns/`.
- Run a monthly read-through: anything stale in `core/product.md`? Any orphaned surfaces?
