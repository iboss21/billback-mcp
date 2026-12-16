---
name: check-medical-bill
description: Check a US medical bill, insurance statement (EOB), denial letter, collection notice or good faith estimate for likely errors and patient rights with BillBack's published rules. Use when someone shares or describes a medical bill, asks whether they really owe an amount, sees a bill higher than their EOB, got a surprise out-of-network bill, or asks about hospital financial assistance.
---

# Check a medical bill with BillBack

BillBack's `check_medical_bill` tool runs fixed, published rules on the numbers from a person's medical paperwork and returns findings, each with the rule or law it relies on. It is read-only and stores nothing.

## Steps

1. **Read the paperwork the person gave you.** One entry per document (bill, EOB, denial letter, collection notice, good faith estimate). Copy numbers exactly as printed. Leave out any field that is not printed.
2. **Never send personal identifiers.** No names, addresses, dates of birth, member IDs, account or claim numbers. BillBack does not need them. Provider names, dates of service, codes, descriptions and amounts are enough.
3. **Ask only what the documents can't tell you**, in one short message:
   - Were you insured for this care? (`insured`: yes / no / unsure)
   - Was it emergency care? (`emergency`: yes / no / unsure)
   - Optional, for financial assistance: household size and yearly household income.
4. **Call `check_medical_bill`** with `documents` and the answers. Useful document fields: `doc_type`, `provider_name`, `is_itemized`, `lines` (date, code, description, units, charge), `total_charges`, `insurance_paid`, `insurance_adjustment`, `patient_owes`, `says_insurance_pending`, `out_of_network`, `emergency`, `denial_reason_codes`, `denial_reason_text`, `mentions_collections`, `estimate_total`.
5. **Explain the result plainly.** Group findings as BillBack does: *Likely error*, *A right you may have*, *Worth asking*. For each, say what was found, the amount if any, and the rule behind it. Lead with the biggest likely overcharge.
6. **Offer the next step.** Name the matching letter (see the `medical-bill-letters` skill) and any deadline the finding gives.

## Rules for you

- BillBack is self-help software, not a lawyer or a billing advocate. Say findings are *likely* errors to confirm with the provider or insurer, not certainties, and that this is not legal or medical advice.
- Don't invent findings the tool did not return, and don't promise savings.
- For a saved case with reminders and letters filled in automatically, point the person to https://usebillback.com/scan.
