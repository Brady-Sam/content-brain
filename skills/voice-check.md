---
name: voice-check
trigger: "voice check" | "does this match our voice" | "on brand"
description: Score a draft against voice-and-tone.md + terminology.md. Fast pass/fail with fixes.
---

# Skill · Voice Check

A fast, focused gate — narrower than `copy-critique`. Just: does this sound like us?

## Step 1 · Load the standard

Read `voice/voice-and-tone.md` and `voice/terminology.md`.

## Step 2 · Score

For the draft, check:
- **Voice principles** (plain / direct / time-respecting) — pass or fail each, one line why.
- **Tone fit** — right tone for the moment?
- **Terminology** — any banned words? any off-term nouns? List them.
- **Hard rules** — blaming the user? apologizing for normal behavior? more than one idea?

## Step 3 · Verdict

`✅ On voice` / `⚠️ Close — small fixes` / `❌ Off voice — rewrite`.

## Step 4 · Fix

For anything that failed, give the corrected string. Don't explain at length — just fix it.

## Output format

```
🎙️ Voice Check

Plain ✅ · Direct ⚠️ · Time-respecting ✅
Tone: [fit / off]
Terminology: [clean / flagged: "utilize" → "use"]
Hard rules: [pass / "blames the user"]

VERDICT: [✅/⚠️/❌]

FIXES
"[original]" → "[corrected]"
```
