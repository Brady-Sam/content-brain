# Content QA Checklist

> The gate every string passes before it ships. The `copy-critique` and `voice-check` skills
> run this. Nothing ships red.

## 1. Voice & tone

- [ ] Matches `voice/voice-and-tone.md` (plain, direct, time-respecting)
- [ ] Tone fits the user's emotional state in this moment
- [ ] No blaming the user, no apologizing for normal behavior

## 2. Clarity

- [ ] A first-time user understands it without context
- [ ] One idea per string (no buried "and")
- [ ] Reads cleanly aloud — no stumble

## 3. Terminology

- [ ] Uses approved terms from `voice/terminology.md`
- [ ] No banned words
- [ ] Product nouns consistent with the rest of the surface

## 4. Action clarity

- [ ] Buttons name the action, not "OK / Submit"
- [ ] Errors say what to do next
- [ ] Consequences of destructive actions are explicit

## 5. Accessibility

- [ ] Meaningful link/button text (not "click here" / "read more")
- [ ] No meaning carried by color/icon alone — the words stand on their own
- [ ] Screen-reader order makes sense; no orphaned "Yes/No"
- [ ] Plain-language reading level (aim ~grade 8)

## 6. Localization readiness

- [ ] No idioms or culture-bound phrases
- [ ] No string concatenation — each string is self-contained
- [ ] Fits the character budget with ~30% expansion headroom
- [ ] Numbers, dates, currency follow `terminology.md`

## 7. Edge & state coverage

- [ ] Empty, loading, error, and success states all written (not just the happy path)
- [ ] Zero/one/many handled (1 item vs 2 items)
- [ ] Long-content truncation handled

## 8. Compliance (regulated copy)

- [ ] Legal/finance strings flagged for sign-off
- [ ] No claim we can't back up
