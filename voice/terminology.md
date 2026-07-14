# Terminology — the product lexicon

> The single source of truth for what we call things. Inconsistent nouns are a content bug.
> Fill with your product's real terms. Claude checks drafts against this.

## Approved terms

| Concept | We say | We never say |
|---|---|---|
| The recurring charge | subscription | plan, membership, package |
| A single charge | payment | transaction, purchase |
| The person paying | buyer | customer, client, user (be specific) |
| The account holder | account owner | admin, master account |
| Failed recurring payment | past-due | delinquent, overdue, failed |
| Removing an item | delete | remove, discard, trash (pick one and hold) |

## Product nouns (capitalization + form)

| Feature | Correct form |
|---|---|
| Billing | "Billing" (capitalized as a surface name), "your billing" (lowercase generic) |
| Invoices | lowercase unless it's a screen title |

## Banned words (general)

`utilize`, `leverage`, `seamless`, `effortless`, `simply`, `just`, `please note`, `kindly`,
`oops`, `whoops`, `uh-oh`. (Cutesy error words break trust in a payments context.)

## Numbers, dates, money

- Money: always show currency symbol + thousands separator. `$1,200.00`.
- Dates: `Mar 3, 2026` in UI; ISO `2026-03-03` in logs/exports.
- Never spell out numbers in UI copy. "3 items," not "three items."

## Localization notes

- No idioms — they don't translate ("you're all set," "hang tight").
- No string concatenation — each string stands alone so translators have context.
- Keep button verbs short; some languages run 30% longer.
