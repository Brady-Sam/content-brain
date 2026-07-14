# UX Copy Patterns

> The reusable building blocks. When you solve a copy problem twice, it belongs here.
> Claude reaches for these before inventing a new string. Examples are illustrative — replace with yours.

## Buttons

- **Lead with the verb the user is doing:** "Save changes," "Send invoice," "Add team member."
- **Match the action, not the object:** a delete button says "Delete," not "OK."
- **No "Submit," no "Click here."**
- Cancel/dismiss pairs with a specific primary: `[Keep editing] [Discard draft]` beats `[Cancel] [OK]`.

## Error messages — the formula

`What happened` + `Why (if useful)` + `What to do next`.

| Situation | Pattern |
|---|---|
| Validation | "That email is missing an @. Check the address." |
| Declined payment | "Card declined by the bank. Try another card or contact your bank." |
| System fault | "We couldn't load your invoices. Refresh to try again." |
| Permission | "Only the account owner can change billing. Ask them to update it." |

Never: "Invalid input." "An error occurred." "Something went wrong." (Always name the thing.)

## Empty states

`What's empty` + `Why it's empty (reassure)` + `First action`.
- "No invoices yet. They'll appear here after your first charge. [Create invoice]"

## Confirmations (destructive)

`Action as a question` + `Consequence` + `Honest buttons`.
- "Delete this team member? They'll lose access immediately. [Keep] [Delete]"
- Only use "can't be undone" when it's true.

## Notifications / toasts

- Past tense, what happened: "Invoice sent." "Changes saved."
- If there's an action, offer it: "Member removed. [Undo]"
- Toasts auto-dismiss, so never put critical info only in a toast.

## Loading / waiting

- Set the expectation: "Processing payment — a few seconds."
- For long waits, say what's happening: "Importing 1,200 invoices…"

## Onboarding / first-run

- One job per step. Don't explain the whole product on screen one.
- Show value before asking for setup. Let them see the thing, then configure it.
