---
name: copy-critique
trigger: "copy critique" | "critique this" | "review this copy" | "is this string good"
description: Structured senior-level critique of a string, screen, or flow — with rewrites.
---

# Skill · Copy Critique

What I do when you paste a draft and ask for a critique.

## Inputs I need

- The draft (string, screen, or flow). If it's a flow, the steps in order.
- The surface and user, if not obvious. If missing, I infer from `core/users.md` and ask only if it changes the answer.

## Step 1 · Locate it

Name the surface, the user (from `core/users.md`), the moment, and their emotional state.
Everything downstream hangs on this.

## Step 2 · Run the checklist

Walk `patterns/content-qa-checklist.md`. For each section, mark ✅ / ⚠️ / ❌ with a one-line reason.

## Step 3 · Diagnose

The 2-3 issues that actually matter, each tied to a principle in `voice/voice-and-tone.md` or a
pattern in `patterns/ux-copy-patterns.md`. Not a list of nitpicks — the load-bearing problems.

## Step 4 · Rewrite

Give the stronger version in our voice. If there's a real trade-off (length vs clarity, warmth vs
brevity), show two options and say which I'd ship and why.

## Step 5 · The one thing

Close with the single highest-leverage change.

## Output format

```
🔍 Copy Critique · [surface] · [date]

CONTEXT
[user] · [moment] · [emotional state]

CHECKLIST
Voice ✅ · Clarity ⚠️ (reason) · Terminology ✅ · Action ❌ (reason) · A11y ✅ · Loc ⚠️ (reason)

DIAGNOSIS
1. [load-bearing issue + why, cited to a principle]
2. ...

REWRITE
Before: "[original]"
After:  "[stronger version]"
[trade-off note if any]

THE ONE THING
[single highest-leverage change]
```

## After

If the critique surfaces a reusable rule, offer to add it to `patterns/` or `voice/` (auto-memory rule).
