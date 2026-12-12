# Codex Submissions

## Primary Core Issues: Detailed Steps

These seven findings come from the [HMS Medico student demo](https://hms-medico-77w5.vercel.app/). Use synthetic records when repeating the steps. Counts reflect the shared workspace on 12 and 13 December 2026.

### 1. Billing charges for one unit when the quantity is three

**Page:** Billing

**Reproduction steps:**

1. Click **Create invoice** and select a test patient in **Patient**.
2. Enter a **Description** for the first item. Set **Quantity** to 3 and **Unit price** to ₹40.
3. Click **Add another item**. Enter a different description, set **Quantity** to 1 and set **Unit price** to ₹20.
4. Enter ₹8 in **Tax amount** and ₹5 in **Discount amount**. Click **Save changes**.
5. Click **View** on the new invoice. Compare the two line amounts, subtotal and total. Reload Billing and reopen the invoice.

**Expected behaviour:** Three units at ₹40 cost ₹120. The second item brings the subtotal to ₹140. Adding ₹8 in tax and deducting ₹5 gives a total of ₹143.

**Actual behaviour:** The first line showed a quantity of 3 and a unit price of ₹40, yet its amount was ₹40. The second line correctly showed ₹20. The subtotal stayed at ₹60 and the total at ₹63 after reload, leaving the invoice ₹80 short.

### 2. Two doctors can book the same patient for the same time

**Page:** Appointments

**Reproduction steps:**

1. Choose a future date when two test doctors are available from 09:10 to 09:40.
2. Click **Book appointment**. Select a test patient and the first doctor. Set **Visit date** to the chosen date, **Start time** to 09:10 and **End time** to 09:40. Click **Save changes**.
3. Click **Book appointment** again. Select the same patient and the second doctor. Enter the same date and times, then click **Save changes**.
4. Reload Appointments. Select the patient in **Patient**, click **Apply filters** and compare the doctors, times and statuses of both visits.

**Expected behaviour:** The scheduler should flag the patient’s existing visit before accepting a second booking for the same time.

**Actual behaviour:** The second booking saved without warning. After reload, both visits showed **Scheduled** for the same patient from 09:10 to 09:40 on the same date.

### 3. A laboratory order stays pending after the result is saved

**Page:** Laboratory and Overview

**Reproduction steps:**

1. In **Laboratory**, click **Order test**. Select a test patient, a doctor and a **Lab test**. Check **Test name** and click **Save changes**.
2. Find the new **Ordered** row. Click **View**, choose **Collect sample** and click **Confirm**.
3. Reload Laboratory and check that the order now says **Sample Collected**. Click **View** on that same order.
4. Click **Enter result**. Fill in **Result** and **Result notes**, then click **Save changes**.
5. Reload Laboratory. Reopen the order and check the saved result, status and available actions.
6. Open **Overview** and look for the same patient and test under **Pending laboratory work**.

**Expected behaviour:** Saving the result should complete the order and remove it from pending work. If another step is required, the order should show how to complete it.

**Actual behaviour:** The result, notes and timestamp persisted, but the status stayed **Sample Collected**. Overview still listed the order as pending. The order offered **Collect sample** and **Enter result** again, with no visible action to complete it.

### 4. A full ₹3.30 payment leaves an invoice outstanding

**Page:** Billing and Overview

**Reproduction steps:**

1. In **Billing**, click **Create invoice** and select a test patient. Enter a **Description**, set **Quantity** to 1 and enter ₹1.10 in **Unit price**.
2. Click **Add another item**. Enter a second description, set **Quantity** to 1 and enter ₹2.20 in **Unit price**.
3. Leave tax and discount at zero. Click **Save changes** and then **View** on the ₹3.30 invoice.
4. Click **Record payment**. Enter ₹3.30 in **Payment amount**, select **cash** under **Payment method** and click **Save changes**.
5. Reload Billing and compare the invoice status and balance with the values under **View**. Open **Overview** and check **Outstanding invoices**.

**Expected behaviour:** Paying ₹3.30 should leave a zero balance, mark the invoice **Paid** and remove it from **Outstanding invoices**.

**Actual behaviour:** Billing and Overview showed **Partial** with ₹0.00 outstanding. The invoice details showed a total of `3.3000000000000003`, a payment of `3.3` and a remaining balance of `4.440892098500626e-16`.

### 5. Patient history ignores the Doctor filter

**Page:** Medical records

**Reproduction steps:**

1. Open **Medical records** from the sidebar. In **Patient**, select a test patient with one recorded visit and click **Apply filters**.
2. Click **View** on the visit and note the name under **doctor Name**. Close **Record details**.
3. In the **Doctor** filter above the table, select a different doctor who has never treated this patient.
4. Set **View** to **Patient history** and click **Apply filters**. Check which visits appear.
5. Keep the patient and doctor selected. Change only **View** to **All records** and click **Apply filters** again.
6. Reload the page and repeat the comparison with the same patient and doctor.

**Expected behaviour:** Both views should return zero visits for this combination of patient and doctor.

**Actual behaviour:** **Patient history** displayed the original doctor’s visit while the other doctor remained selected. **All records** returned zero rows with the same filters. The difference persisted after reload.

### 6. Overview swaps the patient and care team counts

**Page:** Overview, Patients and Care team

**Reproduction steps:**

1. On **Overview**, note the values of **Total patients** and **Care team**. Compare them with the record counts at the bottom of the unfiltered **Patients** and **Care team** directories.
2. In **Patients**, click **Add patient**. Complete **First name**, **Last name**, **Phone**, **Date of birth** and **Gender** with test data. Click **Save changes**.
3. Return to **Overview** and note which counter increased.
4. In **Care team**, click **Add team member**. Enter a test name, email and phone number. Select **doctor** under **Staff type** and click **Save changes**.
5. Return to **Overview**, reload and compare both counters with the two directory totals again.

**Expected behaviour:** Adding a patient should increase only **Total patients**. Adding a doctor should increase only **Care team**.

**Actual behaviour:** Adding a patient increased **Care team** from 887 to 888. Adding a doctor increased **Total patients** from 358 to 359. The directories showed 888 patients and 359 staff members. The cards remained reversed after reload.

### 7. Low stock ignores the medication search and category filters

**Page:** Pharmacy

**Reproduction steps:**

1. Find a test medication whose **In stock** value is below its **Reorder level**. Choose one with a unique name and category so either filter alone returns one row.
2. Click **Clear**. Leave **Inventory view** set to **All medications**. Enter the name in **Search medications** and click **Apply filters**. Confirm that only the matching medication appears.
3. Keep the search text in place. Open **Inventory view**, select **Low stock** and click **Apply filters**. Compare the results with the previous list.
4. Click **Clear**. Leave **Search medications** empty, enter the medication’s category in **Category** and click **Apply filters**. Confirm that one row appears.
5. Keep the category in place, select **Low stock** under **Inventory view** and click **Apply filters** again.

**Expected behaviour:** The medication already meets the low stock condition. Each filter should therefore continue to return just that medication.

**Actual behaviour:** Selecting **Low stock** expanded each result from one row to all 210 low-stock medications present during testing. The search text or category remained visible even as unrelated medications appeared.

[Read the 22 secondary issues and their detailed reproduction steps](secondary.md)
