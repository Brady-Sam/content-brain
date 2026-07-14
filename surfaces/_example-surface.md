---
type: surface
name: checkout
owner: [your name]
status: example
last_updated: 2026-05-26
---

# Surface · Checkout

> **Example workspace.** One file (or folder) per feature/flow you own. Copy this, rename it,
> delete this one. This is where the brain holds everything about a surface so you don't re-explain it.

## What it is

The one-page payment capture flow. Buyer enters card details and pays. Mobile-heavy, high anxiety.

## Primary user

[[Sam, the Buyer]] (see `core/users.md`) — often not an account holder, distracted, on mobile.
Job: "Pay and get on with my day."

## The flow (current copy)

1. **Amount confirm** — "You're paying $1,200.00 to Acme."
2. **Card fields** — labels: "Card number" / "Expiry" / "Security code"
3. **Pay button** — "Pay $1,200.00"
4. **Processing** — "Processing payment — a few seconds."
5. **Success** — "Paid. A receipt is on its way to your email."
6. **Errors** — see decisions below.

## Decisions made here

- **2026-05-20:** Button shows the amount ("Pay $1,200.00"), not just "Pay." Research showed buyers
  hesitate when the amount leaves the screen. → logged in `research/`.
- **2026-05-18:** Declined-card error names the bank, not us: "Card declined by the bank." Reduced
  support tickets in test.

## Open questions

- [ ] Empty cart state copy not written yet.
- [ ] Loc review for DE (button length on "Pay $1,200.00").

## Linked

- Voice: `voice/voice-and-tone.md`
- Patterns used: error formula, button-shows-action (`patterns/ux-copy-patterns.md`)
- Research: [[example-insight]]
