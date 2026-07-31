# Tamil Nadu School Education Department Budget Dataset (Demand No. 43)

A structured, year-by-year dataset built from Tamil Nadu's published
"Detailed Demand for Grants" budget documents for the School Education
Department, covering financial years **2015-16 through 2026-27**.

**Read [DATA_NOTES.md](DATA_NOTES.md) before using this data.** It documents
every known caveat — including a discrepancy in the source government
documents themselves that this dataset deliberately does not paper over.

## What's in here

```
input/                  Source PDFs, as published by the Government of Tamil Nadu
                         (named <year>.pdf, or <year>_RBE.pdf for the two
                         mid-year Revised Budget Estimate editions — see
                         DATA_NOTES.md §2)
output/<year>/           One folder per financial year (e.g. output/2023-2024/)
output/budget.db         SQLite database covering all 12 years — see below
DATA_NOTES.md            Caveats, per year and per kind — read this first
LICENSE                  CC0 for the structured dataset (source PDFs remain Govt. of TN's own)
```

Each `output/<year>/` folder contains:

| File | Contents |
|---|---|
| `metadata.json` | Demand number, department, financial year, and the four top-line totals (Revenue/Capital/Loan/Grand) as printed on the document's cover page |
| `budget_facts.csv` | **The primary per-document dataset.** One row per Detailed Head budget line, as printed in *this year's own* source document, with all four year-columns and the page number it came from |
| `major_head_totals.json` | Each Major Head's 4 printed year-column totals from this document's own page-1 summary — the reference data used to validate other years' Estimate/Revised/Accounts (see below); not a dataset to read on its own |
| `Budget Estimate.json` | This fiscal year's Budget Estimate, nested as Demand → Major → Sub Major → Minor → Scheme → Detailed Head → amount |
| `Budget Revised.json` | This fiscal year's Revised Estimate, same nested shape |
| `Budget Actuals.json` | This fiscal year's actual expenditure (Accounts), same nested shape |
| `fiscal_year_validation.json` | Per major head, per kind (estimate/revised/accounts): printed total vs. calculated total from whichever document actually supplied that figure, and the difference |
| `Budget.xlsx` | One workbook: Metadata, Budget Facts, Validation (this document's own current-year reconciliation), Estimate, Revised, Accounts (mirroring the 3 JSON files above), and Fiscal Year Validation (mirroring fiscal_year_validation.json) |

**Why `Budget Estimate.json`/`Budget Revised.json`/`Budget Actuals.json` don't always source from
that year's own PDF:** a fiscal year's Revised Estimate and Accounts (actual)
figures are only published *retrospectively*, in later years' documents (see
DATA_NOTES.md §9 for the full rule, including the RBE-adjacent-year
exception). Concretely, for most fiscal years Y:

- `Budget Estimate.json` and `Budget Revised.json` are both built from document **Y+1**'s
  `budget_estimate_py` and `revised_estimate_py` columns respectively (the
  same later document reports both, together, as its own prior-year
  columns).
- `Budget Actuals.json` is built from document **Y+2**'s `accounts_amount` column.

**Exception:** for the two years right before a mid-year RBE edition
(**2015-16**, before 2016-17 RBE, and **2020-21**, before 2021-22 RBE — see
DATA_NOTES.md §2), `Budget Estimate.json` falls back to that year's *own* document
instead, and `Budget Revised.json` is still sourced from document Y+1 but from its
2nd column (`budget_estimate_py`) rather than the 3rd — the RBE edition's own
column layout doesn't line up with the standard convention for these two
years.

The two most recent years are incomplete, simply because no later document
exists yet to source from: **2025-26** has only `Budget Estimate.json` and
`Budget Revised.json` (no 2027-28 document exists yet to supply Accounts), and
**2026-27** has only `Budget Estimate.json` (no 2027-28 document exists yet at
all). Nothing is guessed to fill these in. (2026-27's own document, titled
"INTERIM BUDGET 2026-2027" on its cover page, was confirmed to follow the
standard — not RBE — column layout; see DATA_NOTES.md §2.)

### `output/budget.db` (SQLite)

A single database file covering all 12 years, built by `consolidate.py` +
`build_sql_db.py` from the files above (not from the PDFs directly):

| Table | Contents |
|---|---|
| `metadata` | One row per financial year — the same fields as each `metadata.json` |
| `budget_facts` | Every `budget_facts.csv` row from every year, with a `financial_year` column added |
| `fiscal_year_summary` | Every `Budget Estimate.json`/`Budget Revised.json`/`Budget Actuals.json` tree, flattened to rows with a `kind` column (`estimate`/`revised`/`accounts`) — the queryable equivalent of the per-year flow JSON files, across all years at once |
| `fiscal_year_validation` | Every `fiscal_year_validation.json`, across all years — per major head, per kind: printed vs. calculated vs. difference vs. status |

### Column reference (`budget_facts.csv`, `budget_facts` table)

| Column | Meaning |
|---|---|
| `department_code` / `department_name` | Which wing/directorate this line belongs to |
| `major_head` / `major_head_name` | 4-digit government accounting code (e.g. 2202 General Education) |
| `sub_major_head`, `minor_head` | Further accounting subdivisions, codes as printed |
| `scheme_type` | Normalized scheme category — see DATA_NOTES.md §3 for how this vocabulary changed over the years |
| `detailed_head` | The spending category (Salaries, Grants-in-Aid, Office Expenses, etc.) — this is the finest level of detail kept; the finer "Object Head" breakdown beneath it (Pay, HRA, Medical Allowance...) is already summed into this figure by the source document itself |
| `dp_code` | The government's own D.P. Code for this line, as printed |
| `accounts_amount`, `budget_estimate_py`, `revised_estimate_py`, `budget_amount` | The four year-columns — **meaning differs for 2016-17 and 2021-22**, see DATA_NOTES.md §2 |
| `page_number` | Source PDF page this line was taken from |

All amounts are in **Rupees, Thousands**, as printed in the source documents.

## Accuracy

Every Major Head in every one of the 12 years reconciles **exactly** to its
own printed *current-year* total in the source document — checked
individually per head, not just at the demand-total level. The
Revenue/Capital/Loan/Demand Total rows in each year's `Budget.xlsx`
Validation sheet are within 13-17 rupees-thousand of the printed header
figure in 10 of the 12 years, and by a few thousand in 2016-17 (an RBE
edition) and 2017-18 (the document right after it) specifically — not both
RBE editions; 2021-22, the other one, is a normal -15 — genuine
rounding-level noise once recoveries are accounted for on a like-for-like
basis. See [DATA_NOTES.md](DATA_NOTES.md) §6 for the full evidence.

The Estimate/Revised/Accounts consolidation (above) is validated the same
way, per major head, against whichever document actually supplied each
figure: **345 of 353** checks pass exactly. The remaining 8 are rounding-level
(a few rupees-thousand to 134, in 2022-23's Accounts). A previously-missing
Detailed Head row (a "Ways and Means Advance to Sarva Shiksha Abhiyan" loan,
Major Head 6202, worth 970,500 rupees-thousand) that had been dropped from
both the 2016-17 and 2017-18 documents' extraction has since been fixed —
see [DATA_NOTES.md](DATA_NOTES.md) §10 for the root cause and the fix.

**Extraction bugs found and fixed (7, ported from sibling departments'
builds, 2026-07-31).** This dataset shares its parsing code (`src/utils.py`,
`src/metadata.py`, `src/budget_extractor.py`) with several other Tamil Nadu
department budget builds. Seven defects found and fixed independently
across those builds — page-footer rows and ghost Tamil-script/banner
fragments mistaken for real amounts, a page-1 summary row misread across a
split visual row, a repeated-banner digit fragment and a post-scheme-type
Detailed Head each misidentified as a new header, and bare "00"-suffixed
Charged/Voted aggregates losing their indentation baseline — were merged
into one canonical, verified copy of the shared code and backported here.
All 35 tests pass, and the full 12-year pipeline was re-run: no rupee
amount changed anywhere and `fiscal_year_validation` is unchanged at
345/353. Unlike some sibling departments, none of the seven defects
happened to be triggered by this department's specific page layouts in a
way that changed any figure — see [DATA_NOTES.md](DATA_NOTES.md) §11 for
the full list, the verification method, and one small pre-existing
label-text side effect (no amounts affected) it surfaced in 2022-23.

## License

The structured dataset (everything in `output/`) is released under
**CC0 1.0** — no rights reserved, use it for anything. See
[LICENSE](LICENSE). The source PDFs in `input/` remain the property of the
Government of Tamil Nadu; they're included here because they're public
records.

## Scope

This dataset covers Demand No. 43 (School Education Department) only —
Tamil Nadu's state budget has ~40 other demands for other departments, not
included here. It captures the budget/accounting hierarchy (which
directorate spends how much, on what, under which scheme) — it does not map
the administrative governance structure below the directorate level
(District Education Offices, Block Education Offices, School Management
Committees), which isn't part of a Demand for Grants document.
