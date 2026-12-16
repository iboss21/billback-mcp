---
name: medical-bill-letters
description: Get and fill in BillBack's free letter templates for medical billing problems - itemized bill request, billing dispute, request to pause collections, bill-my-insurance request, surprise bill complaint, good faith estimate dispute, insurance appeal and hospital financial assistance application. Use when someone needs to write to a hospital, doctor, insurer or collector about a medical bill.
---

# Write a medical-bill letter with BillBack

BillBack has eight free letter templates. `list_letter_templates` lists them; `get_letter_template` returns one as text with `[placeholders]`, plus when to send it, what to attach and a suggested deadline.

| Situation | `letter` |
|---|---|
| The bill shows only totals | `itemized_request` |
| A charge looks wrong (duplicate, not received, above the EOB) | `billing_dispute` |
| The bill went or may go to collections while it's disputed | `hold_request` |
| The provider billed the patient before or instead of the insurer | `resubmit_request` |
| Surprise out-of-network bill (No Surprises Act) | `nsa_complaint` |
| Self-pay bill far above the good faith estimate | `ppdr_packet` |
| The insurer denied a claim | `insurance_appeal` |
| Asking a nonprofit hospital for financial assistance (charity care) | `charity_application` |

## Steps

1. Pick the letter from the situation (or from the finding's letter after `check_medical_bill`).
2. Call `get_letter_template` and show the person when to send it, what to attach and the deadline.
3. Fill in only details the person gave you. Leave other `[placeholders]` for them to complete; never guess account numbers or dates.
4. Remind them: they read, sign and send the letter themselves, keep a copy, and send it in a way they can track.

BillBack is not a law firm and this is not legal advice.
