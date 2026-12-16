---
name: insurance-appeal
description: Help someone understand a US health insurance claim denial or an explanation of benefits (EOB) and plan an appeal using BillBack's guides and appeal letter. Use when someone says their claim was denied, shares denial reason codes like CO-50 or PR-204, asks how to read an EOB, or asks how long they have to appeal.
---

# Understand a denial and plan an appeal

## Steps

1. If the person shares the denial or EOB, run `check_medical_bill` with a `denial_letter` or `insurance_eob` document (codes, amounts and dates only; no member or claim numbers).
2. Read the matching BillBack guide with `read_guide`:
   - `read-an-eob` to explain the statement line by line,
   - `appeal-insurance-denial` for internal appeals, external review and where the deadline is written,
   - `no-surprises-act` when the denial or bill involves out-of-network emergency care.
3. Explain the deadline from the person's own letter first. BillBack's guide gives the usual windows (often 180 days for most plans; shorter for some Medicare Advantage and Medicaid plans), but the letter governs.
4. Get the `insurance_appeal` template with `get_letter_template` and help fill it in from what the person gave you.

Cite the guide's sources when you state a rule. BillBack is not a law firm, and this is not legal or medical advice.
