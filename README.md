# Data Cleanup Project: [Project Title, e.g. "E-commerce Customer Records Cleanup"]

## Overview
Short 2-3 sentence summary of what this project was and the outcome. Lead with the result, not the process.

**Example:**
> Cleaned and standardized a 12,000-row customer dataset containing duplicate entries, inconsistent formatting, and missing values. Reduced data errors by 95% and prepared the file for reliable use in CRM and reporting workflows.

---

## The Problem
Describe the messy state of the original data. Be specific — clients relate to concrete pain points.

- Duplicate rows (e.g. "1,200+ duplicate customer records")
- Inconsistent formatting (mixed date formats, inconsistent capitalization, extra whitespace)
- Missing or incomplete fields
- Invalid entries (bad emails, malformed phone numbers, typos)
- Misaligned columns / merged cells / structural issues

---

## What I Did
Walk through your process step by step. This shows clients *how* you think, not just that you can use Excel.

1. **Audited the data** — identified error types and scale (e.g. ran a duplicate check, null-value count, format inconsistency scan)
2. **Standardized formatting** — unified date formats, fixed capitalization, trimmed whitespace
3. **Removed duplicates** — deduplicated based on [criteria, e.g. email + name match]
4. **Validated fields** — flagged/corrected invalid emails, phone numbers, etc.
5. **Filled or flagged missing data** — [approach: imputed, flagged for review, removed]
6. **Final QA pass** — spot-checked a sample against source to confirm accuracy

**Tools used:** Excel / Google Sheets / Python (pandas) / OpenRefine *(edit to match what you actually used)*

---

## Before & After

| Metric | Before | After |
|---|---|---|
| Total rows | 12,000 | 11,410 |
| Duplicate records | 1,200+ | 0 |
| Missing values | 850 | 12 (flagged for client review) |
| Formatting errors | ~2,300 | 0 |

*(Add a screenshot or small sample table below — a visual comparison is more persuasive than numbers alone.)*

**Sample — Before:**
```
Name          | Email                | Date       | Phone
john smith    | john@@email.com      | 3/4/22     | 555.1234
JOHN SMITH    | john@email.com       | 03-04-2022 | (555) 123-4
```

**Sample — After:**
```
Name          | Email             | Date       | Phone
John Smith    | john@email.com    | 2022-03-04 | (555) 123-4567
```

---

## Result / Impact
What did the cleanup enable for the client? (Reporting accuracy, CRM readiness, time saved, etc.)

> Example: "The cleaned dataset was ready for direct import into the client's CRM, eliminating manual review and reducing reporting errors caused by duplicate/inconsistent entries."

---

## Files in This Project
- `before_sample.csv` — anonymized sample of raw data
- `after_sample.csv` — anonymized sample of cleaned data
- `cleanup_notes.md` — detailed logic/rules used for cleaning (optional, shows rigor)

---

*Note: Data shown is a sample and has been anonymized/sample-replaced to protect client confidentiality.*
