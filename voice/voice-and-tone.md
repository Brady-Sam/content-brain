# Voice & Tone

> The highest-value file in this repo. Claude writes every product string against it.
> The example below is a starting point — make it yours and delete what doesn't fit.

## Voice (constant) vs Tone (shifts by context)

**Voice** is who we are — it never changes. **Tone** flexes with the user's emotional state.

## Our voice — three principles

1. **Plain.** We use the words our users use. No "utilize," no "in order to," no "please be advised."
2. **Direct.** We say what happened and what to do next. We don't hedge or pad.
3. **Respectful of time.** Shortest version that's still warm. We don't make people read twice.

## Tone by context

| Context | Tone | Example |
|---|---|---|
| Success | Brief, unceremonious | "Saved." — not "Success! Your changes have been saved." |
| Error (user can fix) | Calm, specific, actionable | "That card number is too short. Check the last digits." |
| Error (system fault) | Honest, accountable | "We couldn't reach the bank. Try again in a minute." |
| Destructive confirm | Clear-eyed about consequences | "Delete this invoice? You can't undo this." |
| Empty state | Warm, points to first action | "No invoices yet. They'll show up here after your first charge." |
| Waiting | Sets expectation | "Processing — this takes a few seconds." |

## Do / Don't

| Do | Don't |
|---|---|
| "Card declined. Try another card." | "We're sorry, but your transaction could not be completed at this time." |
| "We saved your draft." | "Your draft has been successfully saved." |
| "Delete team member?" | "Are you sure you want to proceed with this action?" |
| Active voice, present tense | Passive voice, future-perfect |
| Say "you" and "we" | Say "the user" or "the system" |

## Hard rules

- Never blame the user. "That card was declined," not "You entered an invalid card."
- Never apologize for normal product behavior. Save "sorry" for when we actually failed them.
- One idea per string. If it has an "and," consider two strings.
- Read it aloud. If you stumble, rewrite.

## Where this gets enforced

- The `voice-check` skill scores a draft against this file.
- The `content-qa-checklist` blocks ship if voice fails.
- The `_example-voice-guardian` agent reviews in this file's spirit.
