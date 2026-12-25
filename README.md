# LEDES 1998B Sample File, Column Spec & Rejection Fix Cheat Sheet

Open reference pack for law firm billing specialists, paralegals, and legal ops teams working with **LEDES 1998B (24-column pipe-delimited)** e-billing files.

> **Synthetic data only:** All names, IDs, EIN (`00-0000000`), and amounts in `sample-ledes-1998b.txt` are fictional examples. Never commit real client billing files to Git repositories.

## Contents

- [`sample-ledes-1998b.txt`](./sample-ledes-1998b.txt) — Clean, portal-ready 3-line LEDES 1998B example (2 fee lines + 1 expense line, exact 24 columns, `[]` terminators, `INVOICE_TOTAL` = `1470.00` = `900.00 + 495.00 + 75.00`).
- [`rejection-codes-cheatsheet.md`](./rejection-codes-cheatsheet.md) — Quick triage matrix for the most common Legal Tracker, Brightflag, CounselLink, TyMetrix 360, Collaborati, and CounselGo rejections.

## Try a Free Browser-Local Validator (Zero File Upload)

If you need to inspect or convert `.xlsx` / `.csv` / `.txt` billing files without uploading confidential client narratives to any server (built for ABA Model Rule 1.6 workflows):

- Free validator & pre-flight checker: [legalbillconvert.com/ledes-validator/](https://legalbillconvert.com/ledes-validator/)
- Excel / CSV to LEDES 1998B converter: [LegalBillConvert](https://legalbillconvert.com/)
- Duplicate invoice / "previously uploaded" resubmit checklist: [resubmission guide](https://legalbillconvert.com/ledes-duplicate-invoice-resubmit/)
- CounselGo insurance defense mapping check: [CounselGo preflight](https://legalbillconvert.com/counselgo-ledes/)

*(Disclosure: This reference repository is maintained by the creator of LegalBillConvert.)*

## Fast Pre-Upload Checklist (6 Rules)

1. Line endings use **CRLF (`\r\n`)**; every header and data row ends with **`[]`**.
2. Exactly **24 pipe-delimited (`|`) columns** — no stray `|` inside `LINE_ITEM_DESCRIPTION`.
3. `INVOICE_TOTAL` (Col 5) equals the **exact penny sum** of `LINE_ITEM_TOTAL` (Col 13) across all rows of the invoice.
4. All dates (`INVOICE_DATE`, `BILLING_START_DATE`, `BILLING_END_DATE`, `LINE_ITEM_DATE`) use strict **`YYYYMMDD`** format; do not open and re-save `.txt` files directly in Excel.
5. Fee rows (`F`) carry `LINE_ITEM_TASK_CODE` and `LINE_ITEM_ACTIVITY_CODE` (leave expense code blank); expense rows (`E`) carry `LINE_ITEM_EXPENSE_CODE`.
6. Pure ASCII characters only in narratives (replace smart quotes `“ ”`, em-dashes `—`, and non-breaking spaces).

## License

CC0 1.0 Universal (public domain reference sample & documentation).

## Engine-generated static sample pack (2026-12-25)

These files are synthetic and were generated from the live LegalBillConvert `LEDESEngine` plus fictional timesheet rows. They can be opened without JavaScript:

- [`sample-timesheet.xlsx`](./sample-timesheet.xlsx) — filled 8-row synthetic timesheet (`INV-2026-0814`)
- [`sample-1998b.txt`](./sample-1998b.txt) — 24-column LEDES 1998B, total `5889.50`
- [`sample-98bi.txt`](./sample-98bi.txt) — 51-column LEDES 98BI V2 legacy dialect, not the 52-field LOC format
- [`sample-xml21.xml`](./sample-xml21.xml) — simplified well-formed LEDES XML 2.1 subset; not validated against the official LOC XSD
- [`rejected-before.txt`](./rejected-before.txt) — 2-line rejected sample with 5 local errors and 1 block-billing warning
- [`corrected-after.txt`](./corrected-after.txt) — auto-fixed 1998B export; 0 errors remain, 1 block-billing warning remains
- [`validation-report.json`](./validation-report.json) — machine-readable before/after audit

Live copies: [legalbillconvert.com/ledes-1998b-sample-template/](https://legalbillconvert.com/ledes-1998b-sample-template/)

The older 3-line [`sample-ledes-1998b.txt`](./sample-ledes-1998b.txt) remains in this repo as a short handmade example.
