# Common LEDES 1998B Rejection Errors & Fixes

| Symptom / Portal Error | Likely Root Cause | Safe Fix |
| --- | --- | --- |
| `Error occurred while reading the file` / hanging row | UTF-8 BOM, trailing blank row, missing `[]`, or wrong column count (not 24) | Strip BOM, remove blank trailing lines, verify 23 `|` separators and trailing `[]` per row |
| `INVOICE_TOTAL does not equal sum of line items` | Excel floating-point rounding on fractional hours (e.g., 14 min = `0.2333 hrs`) | Round each `LINE_ITEM_TOTAL` to 2 decimals first, then sum into `INVOICE_TOTAL` |
| `File has previously been uploaded` / Duplicate Invoice | Re-uploading a corrected bill with the exact same filename or portal duplicate check | Check portal rules first: **Brightflag** requires keeping the invoice number unchanged and renaming the `.txt` file; **Legal Tracker** allows reposting rejected/disputed bills under the same invoice number per portal workflow |
| `Invalid date format` / leading zeros missing | Opening `.txt` directly in Excel converts `YYYYMMDD` to `MM/DD/YYYY` and drops leading zeros | Import as Text or edit in a plain text editor / local LEDES tool |
| `LAW_FIRM_MATTER_ID` rejected (e.g., Clio → CounselGo) | Case names, commas, or punctuation mixed into the matter code | Use clean numeric/alphanumeric portal matter IDs; put descriptive captions in a separate field |
| Adjustment / split-billing rejected | Negative numbers wrapped in accounting parentheses `(125.00)` instead of `-125.00` | Use explicit leading minus (`-125.00`) and verify `IF` / adjustment type codes |
| Non-ASCII character error | Word smart quotes (`“ ”`), em-dash (`—`), or accented characters in narratives | Normalize narratives to plain ASCII before upload |

For free browser-local checking (zero invoice bytes uploaded), see [legalbillconvert.com/fix-ledes-file/](https://legalbillconvert.com/fix-ledes-file/).
