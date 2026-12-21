# Form to CRM Check · Three branches

Three enquiries. Three CRM rows. One row per branch. **Two enquiries still reached the wrong branch.**

These fictional CSV files let an agency reproduce a routing mistake without connecting a CRM or sharing customer records.

[Try this three-branch example in your browser](https://yerinhazir-crm-check.tunahanozturk36.chatgpt.site/?demo=swap&src=github)

No account or download required. Select **See corrected example** to switch from 1/3 to 3/3. The button changes the fictional data. It does not edit a live CRM.

[Türkçe örneği aç](https://yerinhazir-crm-check.tunahanozturk36.chatgpt.site/?demo=swap&src=github&lang=tr)

[How to test lead routing across multiple CRM locations](https://yerinhazir-crm-check.tunahanozturk36.chatgpt.site/lead-routing-test) · [Türkçe rehber](https://yerinhazir-crm-check.tunahanozturk36.chatgpt.site/crm-subeleri)

## Reproduce with CSV files

1. Download this repository with **Code → Download ZIP** and extract the files. On a phone, you can also [open the test guide and download the sample CSVs individually](https://yerinhazir-crm-check.tunahanozturk36.chatgpt.site/lead-routing-test).
2. In the checker, choose **Check my CSVs**. Select `01-form.csv` for the form and `02-crm-swapped.csv` for the CRM. Confirm the time window, test IDs and row format. Compare the lists.
3. Check the destinations for T01 and T02. North (N) and East (E) received each other's enquiries. South (S) is correct.
4. Keep the form file. Try each remaining CRM file separately. The aligned sample intentionally matches the source. For this simulation only, acknowledge the identical lists. When testing your own system, confirm only after verifying that you exported the CRM data independently. The extra copy case is why a perfect match count alone cannot prove delivery.

| CRM file | Once at the intended site | What to look for |
| --- | --- | --- |
| 02-crm-swapped.csv | 1 of 3 | T01 went to E and T02 went to N. Each branch still got exactly one row. |
| 03-crm-aligned.csv | 3 of 3 | All three IDs arrived once at the intended branch. |
| 04-crm-extra-copy.csv | 3 of 3 | T01 also appeared in E. Review both N and E. |

## What counts as evidence?

The form file records where each enquiry should go. In the CRM file, `site_id` must come from the **actual receiving list**, not a label copied from the form. A copied label can hide a routing error.

Use one unique `submission_id` per test across all branches. Include every destination in scope. A copy outside the supplied lists is invisible. Compare exports of the same group of submissions. Use fresh IDs for a new run.

The checker compares snapshots. It does not submit forms, diagnose a cause, or verify delivery speed. All examples here are simulations. Never upload customer records or credentials to this repository.

Maintained by Yerinhazır.
