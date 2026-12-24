---
name: cdss-check
description: In eClinicalWorks, open a patient's CDSS dialog, read Practice Configured Alerts, and for red alerts apply the matching favorite template or order. Use when the user asks to check CDSS/practice alerts for a patient and close care gaps.
---
# CDSS Check (eClinicalWorks)
Drive the eCW tab in Google Chrome with cua-driver. Never copy patient names or identifiers into notes, logs, or this file.
## Steps
1. Open the patient from **Office Visits**.
2. Open **CDSS** (top menu bar in the patient chart, next to Medical Summary). Stay on the **All** tab.
3. Read **Practice Configured Alerts** only:
   - **Green icon** = up to date (ignore).
   - **Gray or black icon** = patient opted out (ignore completely; do not act and do not count as a gap).
   - **Red icon** = care gap. **Count the red alerts and list them** (e.g., `2 red: Breast, Osteoporosis`).
4. Click **Close** on the CDSS dialog.
5. In the right panel, open the **Templates** tab (**My Favorite Templates**).
6. For each red alert, click the **Merge Template** arrow (the blue arrow at the far left of that template's row—clicking the template name alone does nothing):
   - **Push exactly one template per red alert**, so the number of merges matches the red count from Step 3 (note: Advance Directives, COA, and Fall Risk share one template).
   - Verify the **Assessment** and **Treatment** sections updated (or the green `"Templates - Successfully merged to the Progress Note"` toast appeared). If any are missing, finish them.
7. Move to the next patient: click the yellow **S** counter ("S jelly bean") in the top bar to return to **Office Visits**, then click the next patient's name. Wait a few seconds after each click for charts and dialogs to load—do not double-click.
## Alert-to-Template Rules
| Red Practice Configured Alert | Favorite Template (click left **Merge Template** arrow) |
|---|---|
| Colon Cancer Screening | `* Hedis -COL- COLOGUARD` |
| Cervical Cancer Screening | `* Hedis - Cervical Cancer` (creates the order; team takes over) |
| Breast Cancer Screening | `* Hedis - BCS - Screening breast cancer` |
| Prostate Cancer Screening | `* Hedis -Screening Prostrate cancer` *(spelled "Prostrate" in eCW)* |
| Lung Cancer Screening | `* Hedis -Screening Lung Cancer` |
| Advance Directives, Care of Older Adults (COA), or Fall Risk Assessment | `* Hedis - Daily Template 65 and UP` *(one click covers all three)* |
| Osteoporosis Screening (bone density) | `* Hedis - Dexa Scan for All women 65-75` |
| Any other red alert | Do nothing; report it only. |
## Verification & Safety
- Only act on **red** icons in **Practice Configured Alerts**.
- Never click the same merge arrow twice without checking Assessment and Treatment first.
- Summarize each patient briefly: red alerts found, templates merged, and anything skipped.
