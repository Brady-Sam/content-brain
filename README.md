# Content Designer Brain — Starter

A working knowledge system for **professional content designers** — the in-house kind, embedded in a product team. Not a freelancer CRM. Not a generic AI assistant. A brain that holds your **voice, your patterns, your users, and your decisions**, and serves them back to you (and your team) inside Claude Code.

Built on the markdown-wiki method (Karpathy): pre-compiled, interlinked markdown files beat a vector database for a team's content knowledge. The agent reads the files, follows the links, and answers in *your* voice with *your* receipts.

Click **"Use this template" → "Create a new repository"** to start your own.

---

## Who this is for

A content designer who:
- owns the words across one or more product surfaces (flows, errors, empty states, onboarding, notifications)
- works with PMs, engineers, researchers, and other designers — not solo clients
- contributes to (or wants to own) the content layer of a design system
- has taste already, and wants a system that compounds it instead of re-deciding it every sprint

If you're a freelancer juggling clients, this is the wrong template — fork it heavily.

## What's in here

```
content-designer-brain/
├── CLAUDE.md            ← the rules. Claude reads this first, every session.
├── index.md            ← the map of the brain
├── log.md              ← append-only activity log
│
├── core/               ← the ground truth
│   ├── practice.md     ← who you are as a content designer (craft, principles, boundaries)
│   ├── product.md      ← the product(s) and org you design for
│   └── users.md        ← personas + jobs-to-be-done (NOT "ideal customers")
│
├── voice/              ← the content design system, part 1
│   ├── voice-and-tone.md   ← principles, register, do/don't, examples
│   └── terminology.md      ← approved terms, banned terms, product nouns
│
├── patterns/           ← the content design system, part 2
│   ├── ux-copy-patterns.md     ← buttons, errors, empty states, confirmations, notifications
│   └── content-qa-checklist.md ← the gate every string passes before ship
│
├── agents/             ← reviewers you can summon
│   └── _example-content-critic.md
│
├── skills/             ← recurring jobs
│   ├── copy-critique.md
│   └── voice-check.md
│
├── surfaces/           ← one workspace per feature/flow
│   └── _example-surface.md
│
├── research/           ← the knowledge layer (seed it, grow it)
│   ├── _README.md
│   └── _example-insight.md
│
├── outputs/            ← dated deliverables Claude generates
└── raw/                ← inbox — paste transcripts, tickets, Figma notes here
```

## First 20 minutes

1. **Use this template → Create a new repository.** Name it for the team (`acme-content-brain`), keep it private.
2. `git clone` it, `cd` in, run `claude`.
3. Fill `core/practice.md`, `core/product.md`, `core/users.md` — overwrite the example text with yours.
4. Make `voice/voice-and-tone.md` real. This is the highest-value file in the repo.
5. Try a skill: paste a draft in chat and say *"copy critique"*.
6. Commit and push. Invite a teammate — see `CONTRIBUTING.md`.

## Working with a team

This brain is shared infrastructure. Two content designers, one repo. See **`CONTRIBUTING.md`** for the contribution model, the memory-conflict rule, and commit conventions.
