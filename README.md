# HMS Medico | Functional bug report

[Read the submission](submission/report.md) · [Browse all 29 findings](full-report.md) · [Review the 22 additional findings](submission/secondary.md)

The submission focuses on seven problems that affect billing, scheduling, laboratory work, patient history and daily operations. The numbers below refer to the detailed report.

1. **Billing (#1)** charges ₹40 for three units priced at ₹40 each, leaving ₹80 off the invoice.
2. **Appointments (#12)** lets two doctors book the same patient for the same time without warning.
3. **Laboratory (#8)** saves a result but leaves the order in pending work without a visible completion step.
4. **Billing (#3)** keeps a fully paid ₹3.30 invoice outstanding despite a displayed balance of ₹0.00.
5. **Medical records (#9)** shows another doctor’s visit in Patient history even when the Doctor filter excludes it.
6. **Overview (#4)** increases the staff count for a new patient and the patient count for a new doctor.
7. **Pharmacy (#10)** drops the medication search and category filters when Low stock is selected.

## Scope

Testing used synthetic records in the student demo on 12 and 13 December 2026. Record counts can change as other testers use the workspace. The reports exclude anomalies seen only in existing data.

The detailed report groups findings by workflow. The additional findings include related symptoms, pagination labels, validation gaps and actions still available after a status change. Where a check stopped at an enabled control, the report describes only what was visible.
