---
description: Check a US medical bill, EOB or denial letter for likely errors with BillBack
argument-hint: "[paste or describe the bill]"
---

Use the BillBack `check-medical-bill` skill on the bill, EOB or denial letter the user shared: $ARGUMENTS

Send only billing fields (no names, member IDs or account numbers), ask whether they were insured and whether it was emergency care if the documents don't say, then call `check_medical_bill` and explain each finding with its rule.
