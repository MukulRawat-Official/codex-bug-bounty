Page: **Billing**  
Reproduction steps: Create an invoice for three units at ₹40 each. Save and click View.  
Expected behaviour: The line totals ₹120.  
Actual behaviour: It totals ₹40, undercharging by ₹80.

Page: **Appointments**  
Reproduction steps: Book one patient with two doctors for the same slot. Reload.  
Expected behaviour: Warn about the conflict.  
Actual behaviour: Both visits remain Scheduled without warning.

Page: **Laboratory**  
Reproduction steps: Order a test. Click Collect sample, Confirm, then Enter result. Save the result and reload.  
Expected behaviour: Complete the order or indicate the next step.  
Actual behaviour: Status stays Sample Collected, pending on Overview.

Page: **Billing**  
Reproduction steps: Invoice two items at ₹1.10 and ₹2.20. Record a ₹3.30 payment.  
Expected behaviour: The invoice becomes Paid.  
Actual behaviour: Overview shows Partial with ₹0.00 outstanding.

Page: **Medical records**  
Reproduction steps: Filter Patient history by a doctor who never treated this patient. Compare All records.  
Expected behaviour: Neither view shows visits.  
Actual behaviour: Only Patient history shows another doctor’s visit.

Page: **Overview**  
Reproduction steps: Add a patient, then a doctor. Check both counters after each save.  
Expected behaviour: Only the matching counter increases.  
Actual behaviour: Adding a patient increases Care team. Adding a doctor increases Total patients.

Page: **Pharmacy**  
Reproduction steps: Search for one medication below its reorder level. Select Low stock and click Apply filters.  
Expected behaviour: One match.  
Actual behaviour: All low-stock medications appear.

[All 29 findings](https://github.com/MukulRawat-Official/codex-bug-bounty)
