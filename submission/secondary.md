# HMS Medico | 22 additional findings

The [short report](report.md) covers seven business workflows. The [full report](../full-report.md) contains all 29 findings. The numbers below match the full report so reviewers can cross-reference the evidence.

These additional findings include related symptoms, validation gaps and controls that remained available in unexpected states. The order reflects submission priority. An enabled button alone does not establish that submitting the action would succeed.

Use synthetic records in the student demo. Counts reflect the shared workspace during testing on 12 and 13 December 2026.

## Scheduling and care records

### 13. A cancelled visit can be marked Completed after its slot is rebooked

**Page:** Appointments

**Reproduction steps:**

1. Use **Book appointment** to schedule a test patient with a doctor for an available time. Click **Save changes**.
2. Open the visit with **View**, click **Cancel visit** and then click **Confirm**.
3. Book a replacement visit for the same patient, doctor, date and times. Filter by the patient to see both visits.
4. Open the original **Cancelled** visit. Click **Update status**, select **completed** under **Status** and click **Save changes** without reinstating the visit.
5. Reload and filter by the same patient again.

**Expected behaviour:** Completing a cancelled visit should require reinstatement or an explicit correction that accounts for the replacement booking.

**Actual behaviour:** The original visit changed directly from **Cancelled** to **Completed**. The replacement remained **Scheduled** for the same doctor, patient and time after reload.

### 17. A future appointment can be marked Completed

**Page:** Appointments

**Reproduction steps:**

1. Use **Book appointment** to schedule a test patient with a doctor on a future **Visit date**. Set **Start time** to 10:00 and **End time** to 10:30, then click **Save changes**.
2. Before the visit date, click **View** on the scheduled visit and choose **Update status**.
3. Select **completed** under **Status**, enter a short note in **Notes** and click **Save changes**.
4. Reload and check the visit date and status together.

**Expected behaviour:** The app should prevent completion before the visit begins or ask the user to correct the date.

**Actual behaviour:** On 12 December 2026, the app marked a visit scheduled for 18 February 2027 as **Completed** without warning. The future date and completed status both persisted.

### 11. A visit in the year 1 appears under “Upcoming appointments”

**Page:** Appointments and Overview

**Reproduction steps:**

1. Click **Book appointment** and select a test patient and doctor.
2. Set **Visit date** to 1 January 0001, **Start time** to 11:00 and **End time** to 11:30. Click **Save changes**.
3. Filter Appointments by the patient and open **View** to verify the date.
4. Open Overview, reload and inspect **Upcoming appointments**.

**Expected behaviour:** The booking form should reject an implausible date for a new visit. The upcoming list should exclude past dates.

**Actual behaviour:** The visit saved as **Scheduled** with the date `0001-01-01`. Overview displayed it as **Jan 1, 1** from 11:00 to 11:30 after reload.

### 15. A visit can end before it starts

**Page:** Appointments

**Reproduction steps:**

1. Click **Book appointment** and select a test patient and doctor.
2. Choose an available future **Visit date**. Set **Start time** to 16:30 and **End time** to 16:00.
3. Click **Save changes**. Reload, select the patient and click **Apply filters**.

**Expected behaviour:** The form should require an end time after the start time or an explicit end date for an overnight visit.

**Actual behaviour:** The app saved a **Scheduled** visit from 16:30 to 16:00 on a single date. After reload, nothing indicated that the visit ended the next day.

### 16. A visit can start and end at exactly the same time

**Page:** Appointments

**Reproduction steps:**

1. Click **Book appointment**, select a test patient and doctor, and choose an available future **Visit date**.
2. Enter 13:00 in both **Start time** and **End time**. Click **Save changes**.
3. Reload the page, filter by the patient and check the times in the **Visit** column.

**Expected behaviour:** The form should require a positive duration before saving the appointment.

**Actual behaviour:** The visit appeared as **Scheduled** from 13:00 to 13:00 and kept those times after reload.

### 20. A follow-up date can precede the visit

**Page:** Medical records

**Reproduction steps:**

1. Click **Create record** and select a test patient and doctor.
2. Set **Visit date** to 1 March 2027 and **Follow-up date** to 1 February 2027. Enter a short test description in **Diagnosis**.
3. For the same test record, enter `abc` in **Pulse**, `-5` in **Weight** and `-10` in **Height**.
4. Click **Save changes**, reload and filter by the patient. Click **View** to compare the two dates.

**Expected behaviour:** The follow-up for an encounter should fall on or after the visit date.

**Actual behaviour:** The saved record showed a follow-up one month before the visit. Both dates persisted after reload.

### 21. Medical records retain a nonnumeric pulse and negative measurements

**Page:** Medical records

**Reproduction steps:**

1. Click **Create record** and select a test patient and doctor. Set **Visit date** to 1 March 2027 and **Follow-up date** to 1 February 2027. Enter a short **Diagnosis**.
2. Under **Vitals**, enter `abc` in **Pulse**, `-5` in **Weight** and `-10` in **Height**.
3. Click **Save changes**. Reload, filter by the patient and click **View** to inspect the recorded measurements.

**Expected behaviour:** The form should flag the nonnumeric pulse and negative measurements for correction before saving.

**Actual behaviour:** The app saved all three values without a warning. The record still displayed `abc`, `-5` and `-10` after reload.

## Billing, navigation and filters

### 2. The Total column shows the remaining balance after payment

**Page:** Billing

**Reproduction steps:**

1. Click **Create invoice**, select a test patient and enter a **Description**. Set **Quantity** to 1 and **Unit price** to ₹90. Leave tax and discount at zero, then click **Save changes**.
2. Open the invoice with **View** and click **Record payment**. Enter ₹30 in **Payment amount**, select **cash** under **Payment method** and click **Save changes**.
3. Reload Billing and compare **Total** and **Balance** in the table with the amounts under **View**.
4. Record the remaining ₹60 using the same payment method. Reload and compare the amounts again.

**Expected behaviour:** **Total** should stay at ₹90. **Balance** should fall to ₹60 after the first payment and ₹0 after the second.

**Actual behaviour:** Both columns showed ₹60 when the invoice was **Partial** and ₹0 when it was **Paid**. The invoice details still showed a total of ₹90.

### 5. Three “View all” links open unfiltered lists

**Page:** Overview, Appointments, Laboratory and Billing

**Reproduction steps:**

1. On Overview, click **View all** under **Upcoming appointments** and inspect the **Status** column.
2. Return to Overview and click **View all** under **Pending laboratory work**. Check the order statuses.
3. Return to Overview and click **View all** under **Outstanding invoices**. Check the invoice statuses.

**Expected behaviour:** Each link should show the full list for its section. Upcoming visits and pending orders should exclude cancelled entries, and outstanding invoices should exclude paid bills.

**Actual behaviour:** The first page of each destination included unrelated entries. Appointments and Laboratory showed cancelled records, and Billing showed paid invoices.

### 6. The Department filter matches a doctor’s specialization

**Page:** Care team

**Reproduction steps:**

1. Click **Clear** and find a test doctor with a distinctive **Department** and a different **Specialization**. Note both values.
2. Enter the doctor’s department in **Department**, leave the other filters empty and click **Apply filters**.
3. Replace the value in **Department** with the doctor’s specialization and click **Apply filters** again.

**Expected behaviour:** The doctor should appear when the department matches and disappear when only the specialization matches.

**Actual behaviour:** The correct department returned no rows. Entering the specialization in **Department** returned the doctor, whose row displayed a different department.

### 14. Cleared appointment filters return when the page reloads

**Page:** Overview and Appointments

**Reproduction steps:**

1. On Overview, click **View all** under **Today's visits**.
2. Check the **Date** and **Status** filters in Appointments, then click **Clear**.
3. Confirm that both fields are empty, inspect the browser address and reload the tab.

**Expected behaviour:** Clearing the filters should remove the date and status from the address so the unfiltered list survives a reload.

**Actual behaviour:** **Clear** expanded the list from 16 visits to 1,749 but left the date and scheduled status in the address. Reloading restored both filters and the original 16 visits.

### 24. Browser Back restores the patient list but leaves the wrong name in the header

**Page:** Global patient search and Patients

**Reproduction steps:**

1. In **Find a patient…**, type a test patient’s name and press Enter. Check which rows appear.
2. Search for a different test patient in the same field and press Enter.
3. Use the browser’s **Back** button once. Compare the header with **Search patients**, the address bar and the patient rows.
4. Place the cursor in the header field and press Enter without changing its contents.

**Expected behaviour:** When the browser restores the earlier results, the header should show the restored search or clear the obsolete name.

**Actual behaviour:** The address, directory search and results returned to the first query. The header retained the second name. Pressing Enter switched the results back to the second patient. The same mismatch occurred when the first query was an email address.

### 7. The patient directory starts at Page 0

**Page:** Patients

**Reproduction steps:**

1. Open a patient directory containing more than five patients. Click **Clear** and set **Per page** to 5.
2. Note the page number, click **Next** and then click **Previous**.
3. Enter a unique patient name in **Search patients** and click **Apply filters**.

**Expected behaviour:** The page numbers should read 1, 2 and 1. A single search result should appear on Page 1.

**Actual behaviour:** The rows changed correctly, but the page numbers read 0, 1 and 0. The single search result also appeared on Page 0.

## Directory and catalog data

### 23. The booking form cannot distinguish doctors with the same name and specialization

**Page:** Care team and Appointments

**Reproduction steps:**

1. In Care team, click **Add team member**. Enter a test name, email and phone number. Select **doctor** under **Staff type**, fill in **Department** and **Specialization**, and click **Save changes**.
2. Open the doctor with **View**, select **Edit details**, change **Phone** and click **Save changes**. Add a second doctor with the original values, including the original phone number. Confirm that the directory shows two separate records.
3. In Appointments, click **Book appointment** and type the shared name in **Doctor**.
4. Compare the two suggestions. Reload and repeat the search without saving a visit.

**Expected behaviour:** The suggestions should include a distinguishing detail, such as a staff reference, so the user can select the intended doctor.

**Actual behaviour:** The directory showed two distinct staff references. Both booking suggestions displayed the same name and specialization with no visible way to tell them apart.

### 18. An active patient can have a future date of birth

**Page:** Patients

**Reproduction steps:**

1. Find a test patient using **Search patients** and click **Apply filters**.
2. Click **View**, choose **Edit details** and set **Date of birth** to a future date, such as 29 February 2032. In the same edit, enter `abc` in **Phone**.
3. Click **Save changes**. Reload the directory, search for the patient again and open **View**.

**Expected behaviour:** The form should reject a date of birth later than today and keep the previous date.

**Actual behaviour:** The patient’s date of birth changed from 29 February 2000 to 29 February 2032. Both the directory and the reopened details showed the future date.

### 19. Patient and staff phone fields accept letters without any digits

**Page:** Patients and Care team

**Reproduction steps:**

1. In Patients, open a test patient with **View** and choose **Edit details**.
2. Replace the main **Phone** value with `abc`. In the original patient test, the same edit also set **Date of birth** to 29 February 2032. Click **Save changes**.
3. In Care team, open a test doctor with **View**, choose **Edit details** and save `abc` in **Phone**.
4. Reload both directories and reopen the two records.

**Expected behaviour:** Both forms should require a phone number containing digits and flag a value made entirely of letters.

**Actual behaviour:** Both forms reported success. The patient and doctor still had `abc` in **Phone** after reload.

### 22. Two differently priced laboratory tests share the same code without a warning

**Page:** Laboratory, Test catalog

**Reproduction steps:**

1. Open **Test catalog** and click **Add lab test**. Enter a unique **Test name**, a new **Test code**, a **Category** and a **Sample type**. Set **Price** to ₹15 and click **Save changes**.
2. Click **Add lab test** again. Give the second test a different name with the same first word. Reuse the code, category and sample type, set **Price** to ₹17 and save.
3. Reload, enter the shared first word in **Search tests** and click **Apply filters**. Compare the **Code** and **Price** columns.

**Expected behaviour:** The catalog should warn about a reused code or explain how to distinguish intentional variants when selecting a test by code.

**Actual behaviour:** Both tests saved without warning under the same code at ₹15 and ₹17. The catalog showed no rule about code uniqueness or explanation for the different prices.

## Actions available after a status change

### 25. The result form opens before sample collection

**Page:** Laboratory

**Reproduction steps:**

1. Click **Order test**, select a test patient, doctor and **Lab test**, then check **Test name** and click **Save changes**.
2. Reload, filter by the patient and click **View** on the **Ordered** row with no result.
3. Without choosing **Collect sample**, click **Enter result**. Inspect the form and close it without saving.

**Expected behaviour:** If collection is required, the app should explain that prerequisite before opening the result form. If preliminary results are allowed, the form should identify them clearly.

**Actual behaviour:** **Enter result** opened an editable form while the order was still **Ordered**. No result was submitted, so this check establishes only that the form was accessible.

### 26. Cancelled lab orders still offer collection, result entry and cancellation

**Page:** Laboratory

**Reproduction steps:**

1. Click **Order test** and select a test patient, doctor and **Lab test**. Check **Test name** and click **Save changes**.
2. Click **View** on the new **Ordered** row, choose **Cancel order** and click **Confirm**.
3. Reload, select the patient, set **Status** to **cancelled** and click **Apply filters**.
4. Open the cancelled order with **View** and inspect the available actions.

**Expected behaviour:** The app should disable collection, result entry and repeat cancellation while the order is cancelled.

**Actual behaviour:** The order remained **Cancelled**, but **Collect sample**, **Enter result** and **Cancel order** were all enabled. No further action was submitted.

### 27. Paid invoices still offer Record payment

**Page:** Billing

**Reproduction steps:**

1. Click **Create invoice**, select a test patient and enter a **Description**. Set **Quantity** to 1 and **Unit price** to ₹90. Leave tax and discount at zero and click **Save changes**.
2. Open the invoice with **View** and select **Record payment**. Enter ₹30 in **Payment amount**, select **cash** and click **Save changes**. Repeat for the remaining ₹60.
3. Reload Billing and open the **Paid** invoice. Check the balance and the available actions without submitting another payment.

**Expected behaviour:** The app should disable or hide **Record payment** when the invoice has no outstanding balance.

**Actual behaviour:** The invoice details showed full payment and a zero balance, but **Record payment** remained enabled. No additional payment was attempted.

### 28. Cancelled appointments still offer Cancel visit

**Page:** Appointments

**Reproduction steps:**

1. Click **Book appointment**, select a test patient and doctor, and choose an available date and time. Click **Save changes**.
2. Click **View** on the booking, select **Cancel visit** and click **Confirm**.
3. Use **Book appointment** to reserve the released slot for the same patient and doctor. Click **Save changes**.
4. Reload Appointments, filter by the patient and open the original **Cancelled** visit. Inspect the available actions.

**Expected behaviour:** The app should hide or disable **Cancel visit** after cancellation.

**Actual behaviour:** After reload, the original visit was still **Cancelled** and **Cancel visit** remained enabled even though the slot had been rebooked. No repeat cancellation was submitted while the visit was cancelled.

### 29. Read notifications still offer Mark as read

**Page:** Notifications

**Reproduction steps:**

1. Click **Send notification**. Enter a test address such as `review@example.invalid` in **Email or phone**. Select **email** under **Channel** and **general** under **Type**.
2. Enter a distinctive **Subject** and a short **Message**, then click **Save changes**.
3. Find the **Unread** row by its subject. Click **View**, choose **Mark as read** and click **Confirm**.
4. Reload Notifications, reopen the same row and inspect its read status and available actions.

**Expected behaviour:** Once the notification is read, the app should hide or disable **Mark as read**.

**Actual behaviour:** The row changed to **Read** and the details showed that the notification was read. **Mark as read** remained enabled after reload.
