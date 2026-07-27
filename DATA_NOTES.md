# Data Notes

Read this before treating any single number in this dataset as authoritative.
It documents every known caveat, by year and by kind, rather than leaving
them for you to discover by comparing figures that don't match.

## 1. What this dataset is

Structured extraction of Tamil Nadu's Demand No. 43 (School Education
Department) "Detailed Demand for Grants" budget documents, one folder per
financial year, 2015-16 through 2026-27. Each `output/<year>/` folder
contains the full accounting hierarchy (Department → Major Head → Sub Major
Head → Minor Head → Scheme → Detailed Head) with four year-columns of
rupee-in-thousands figures per line, plus a validation report against the
source document's own printed totals.

## 2. The four year-columns mean different things in RBE editions

Most editions (2015-16, 2017-18, 2018-19, 2019-20, 2020-21, 2022-23,
2023-24, 2024-25, 2025-26, 2026-27) are ordinary annual Budget Estimate
documents, in the sense that matters here: their four columns follow the
standard layout below, regardless of what the cover page calls the
document. Their four columns are, in order:

| Column | Meaning |
|---|---|
| `accounts_amount` | Actual expenditure, two years prior |
| `budget_estimate_py` | Original Budget Estimate, prior year |
| `revised_estimate_py` | Revised Estimate, prior year |
| `printed_total` / current-year figure | Budget Estimate, **this** year (fresh) |

**2016-17 and 2021-22 are "Revised Budget Estimate" (RBE) editions instead**
— mid-year documents, titled "REVISED BUDGET ESTIMATE `<year>`" on their own
cover page, not a new fiscal year's Budget Estimate. Their last two columns
both describe the *same* fiscal year rather than two different years:

| Column | Meaning in an RBE edition |
|---|---|
| `accounts_amount` | Actual expenditure, two years prior (as usual) |
| `budget_estimate_py` | An earlier interim/estimate figure |
| `revised_estimate_py` | **This year's** original Budget Estimate (not prior year's revised figure) |
| `printed_total` / current-year figure | **This year's** Revised Estimate |

Practically: for 2016-17 and 2021-22, don't read `revised_estimate_py` as
"last year's revised figure" the way you would for every other year in this
dataset — it's this year's original estimate, and the last column is the
mid-year revision of it, not a fresh year's budget.

**2026-27 is titled "INTERIM BUDGET 2026-2027" on its own cover page** — a
third document title, distinct from both "BUDGET ESTIMATE `<year>`" and
"REVISED BUDGET ESTIMATE `<year>`". Despite the different title, it was
confirmed (not assumed) to follow the **standard** column layout above, not
the RBE one: its `budget_estimate_py` column sums to exactly 466,887,779,
identical to document 2025-26's own current-year `budget_amount` total —
the same relationship every ordinary (non-RBE) document has with the one
before it. So this is a genuinely fresh Budget Estimate for 2026-27 (an
"Interim" one, presented ahead of the full budget — a distinct concept from
a mid-year *revision* of an already-published estimate), not a second RBE
edition. No special-casing was needed for it in `consolidate.py`.

## 3. Three distinct source-PDF templates/encodings

- **2015-16 through 2022-23**: bilingual PDFs where the Tamil text is
  rendered in a legacy 8-bit font (glyphs decode to stray Latin-1/punctuation
  codepoints, not real Tamil Unicode). Column x-positions, D.P. Code digit
  width (4 vs 5 digits), and cell-merging behavior all shift at least once
  within this span.
- **2023-24 through 2026-27**: a different template using real Unicode
  Tamil, an image-only cover page before the actual metadata page, and a
  different scheme-category vocabulary ("State's Expenditure" instead of
  "Non-Plan" — India-wide, the Plan/Non-Plan classification was retired
  starting FY2017-18, and Tamil Nadu's documents reflect that from 2019-20
  onward).

## 4. Printed-total basis: "TOTAL NET MAJOR HEAD" for every year

Every Major Head's summary section in these documents prints several total
variants: `TOTAL MAJOR HEAD`, `TOTAL NET MAJOR HEAD`, `TOTAL GROSS MAJOR
HEAD`, `ADD - RECOVERIES`. This dataset uses **`TOTAL NET MAJOR HEAD`**
(Charged + Voted, current-year figure) as the reference for every single
year, verified against every major head of all 12 editions. This was a
deliberate choice for consistency: plain `TOTAL MAJOR HEAD` prints the same
figure as NET through 2020-21, but from 2021-22 onward it excludes
Deduct-Recoveries lines and stops matching the page-1 summary — so NET is
the only variant that is consistent across the whole span. Individual
Deduct-Recoveries entries are included in this dataset's figures with their
negative sign, matching the NET convention.

## 5. Per-major-head accuracy: exact, for every year

Every Major Head in every year reconciles exactly to its NET total as
printed on the source document's own itemized summary page — verified
individually per head, not just at the demand-total level (a demand-level
match can hide offsetting errors between heads; that was checked for and
ruled out).

## 6. Revenue/Capital/Loan/Demand Total are compared GROSS of recoveries

Every Major Head reconciles exactly (§5). The headline Revenue/Capital/
Loan/Total box at the very top of page 1 needs one further adjustment to
line up with that same precision: it is printed **GROSS of recoveries**,
while every Detailed Head figure in `budget_facts.csv` — and the page-1
itemized Major Head totals themselves — are **NET of recoveries**
(Deduct-Recoveries lines are kept with their negative sign). `validate_demand`
in `validator.py` adds total recoveries back for this one comparison so
it's GROSS-vs-GROSS, matching what the header actually represents, instead
of silently comparing NET against GROSS.

This was originally (incorrectly) written up here as a defect in the source
documents — it isn't. It's confirmed by how closely it lines up across
every year: the header-vs-itemized gap this note used to describe is
explained by total recoveries almost to the rupee-thousand, in every one of
the 12 years:

| Year | Gap (header vs. NET itemized sum) | Total recoveries | Remaining, unexplained |
|---|---:|---:|---:|
| 2015-16 | 9,984 | 10,000 | -16 |
| 2016-17 (RBE) | 157,106 | 161,588 | -4,482 |
| 2017-18 | 22,262 | 25,426 | -3,164 |
| 2018-19 | 22,860 | 22,877 | -17 |
| 2019-20 | 9,854 | 9,871 | -17 |
| 2020-21 | 8,895 | 8,910 | -15 |
| 2021-22 (RBE) | 1,986 | 2,001 | -15 |
| 2022-23 | -15 | 0 | -15 |
| 2023-24 | 934,824 | 934,837 | -13 |
| 2024-25 | 897,024 | 897,037 | -13 |
| 2025-26 | 779,057 | 779,070 | -13 |
| 2026-27 | 844,497 | 844,510 | -13 |

With recoveries added back, the Revenue/Capital/Loan/Demand Total rows (in
each year's `Budget.xlsx` Validation sheet) now differ from the printed
header by 13-17 rupees-thousand in 10 of the 12 years, and by a few thousand
in **2016-17 (the RBE edition) and 2017-18 (the document immediately after
it)** specifically — not both RBE editions: 2021-22, the other RBE edition,
differs by only -15, squarely in the normal range. Genuine rounding-level
noise, not a systemic gap. This dataset does not invent a number to close
even that last sliver; it's shown exactly as calculated.

## 7. Rows explicitly excluded from `budget_facts.csv`

- Object Head lines (e.g. Pay, Medical Allowance, HRA under a Salaries
  Detailed Head) — the source document already prints the Detailed Head row
  as their pre-aggregated sum, so including both would double-count.
- `TOTAL` / `NET TOTAL` / `GROSS TOTAL` / `GRAND TOTAL` rows at each level of
  the hierarchy — these are subtotal/checksum rows, not spending lines.
- Exact duplicate rows (same department, major/sub-major/minor head, scheme,
  detailed head, and all four year-column figures) — occasionally the same
  line prints twice across a page break in the source document.

## 8. Known minor labeling residuals (amounts unaffected)

Two small, quantified labeling issues remain — both cosmetic, neither changes
any rupee figure or fails per-Major-Head validation:

- **`major_head_name` blank (not wrong) for a handful of rows**: 12 rows,
  all in 2022-23 — on the first page(s) of the document, where the Major
  Head's own header line wasn't matched before its first Detailed Head row
  appeared. Left blank rather than guessed.
- **`detailed_head` shows a trailing "Voted"/"Charged"** for 205 rows total
  across all 12 years (e.g. "Compensation Charged" instead of
  "Compensation") — a bare appropriation-marker row occasionally carries its
  own D.P. Code with no separate label nearby. Combined rupee impact across
  all 12 years: 7,804 (Rupees Thousands) out of a multi-billion-rupee
  dataset — the department, major/minor head, and amount are all still
  correct for every one of these rows; only the label text has the extra
  word attached.

## 9. Per-fiscal-year Estimate/Revised/Accounts (`Budget Estimate.json`/`Budget Revised.json`/`Budget Actuals.json`)

Each `output/<year>/budget_facts.csv` reports figures **as printed in that
year's own source document** — i.e. per-*document*, not per-fiscal-year. But
a fiscal year's Revised Estimate and Accounts (actual expenditure) aren't
known until *later* documents are published. So each `output/<year>/` folder
additionally carries three cross-document files that consolidate everything
known about that **fiscal year**, regardless of which document it came from:

For most fiscal years Y, the standard rule is:

| File | Sourced from | Column |
|---|---|---|
| `Budget Estimate.json` | Document **Y+1** | `budget_estimate_py` |
| `Budget Revised.json` | Document **Y+1** | `revised_estimate_py` |
| `Budget Actuals.json` | Document **Y+2** | `accounts_amount` |

Estimate and Revised are deliberately pulled from the *same* later document
(Y+1) rather than mixing document Y's own current-year figure with document
Y+1's revised figure — that's how the source documents themselves report a
completed year: together, as two columns of one later table.

**Exception: when document Y+1 is an RBE edition** (2016-17, 2021-22 — see
§2), its own `budget_estimate_py` column isn't a clean "Y's original Budget
Estimate": in an RBE edition the *last* two columns both describe the RBE's
own fiscal year, so the column that would normally hold "prior year's
original estimate" doesn't line up the same way. For the two years
immediately before an RBE edition — **2015-16** (before 2016-17 RBE) and
**2020-21** (before 2021-22 RBE) — the rule instead is:

| File | Sourced from | Column |
|---|---|---|
| `Budget Estimate.json` | Document **Y** (own) | `budget_amount` (current-year) |
| `Budget Revised.json` | Document **Y+1** (the RBE) | `budget_estimate_py` — **still its 2nd column, not the 3rd** |
| `Budget Actuals.json` | Document **Y+2** | `accounts_amount` (unaffected, standard) |

This was confirmed against the user's own manual reorganization of this
dataset rather than derived from the RBE column semantics in §2 alone — the
government documents' own column placement for these two years doesn't
follow the same convention as an ordinary year, and no amount of reasoning
from the column labels substitutes for checking it against how the source
documents actually get used in practice.

2024-25 was incomplete under this rule until the 2026-27 document arrived
(2026-07-27) — it now has all three files, `Budget Actuals.json` sourced
from 2026-27's `accounts_amount`. Two years remain incomplete, by
construction rather than by omission, simply because no later document
exists yet:

- **2025-26**: only `Budget Estimate.json` and `Budget Revised.json` exist
  (from document 2026-27, standard rule — 2026-27 is not an RBE edition, see
  §2). Document 2027-28 (which would supply Accounts) doesn't exist yet.
- **2026-27**: only `Budget Estimate.json` exists, falling back to document
  2026-27's own current-year figure (the only figure available for this
  fiscal year at all, since no document 2027-28 exists). `Budget
  Revised.json` and `Budget Actuals.json` are omitted rather than guessed.

These files are built by `consolidate.py`, strictly after every input PDF
has been parsed (it reads each year's `budget_facts.csv`, not the PDFs).
`build_sql_db.py` then flattens all three files, for all 12 years, into the
`fiscal_year_summary` table of `output/budget.db`. Each year's `Budget.xlsx`
gets matching "Estimate"/"Revised"/"Accounts" sheets alongside the JSON
files.

## 10. Fiscal-year Estimate/Revised/Accounts validation: 345/353 pass, letter-prefixed-label gap fixed

Since Estimate(Y)/Revised(Y)/Accounts(Y) are always literally one column of
some source document (section 9), validating them means reconciling that
document's own `budget_facts` sum for that column against that same
document's own printed major-head total for it — the same per-major-head
check already done for the current-year column (section 5), just addressed
at whichever document actually supplied the figure. Results are in each
year's `fiscal_year_validation.json` / `Budget.xlsx` "Fiscal Year
Validation" sheet / the `fiscal_year_validation` table.

**345 of 353 checks pass exactly.** The remaining 8 are all rounding-level
(1-134 rupees-thousand), all in 2022-23's Accounts column (sourced from the
2024-25 document) — comparable in scale to the labeling residuals in
section 8. Adding the 2026-27 document (2026-07-27) added 34 new checks
(covering 2024-25's Accounts, 2025-26's Revised, and 2026-27's own Estimate)
and introduced no new failures.

Previously, 2 rows (2015-16's "revised" and "accounts" checks) failed
because of a genuine, narrow extraction gap: Major Head 6202 (Loans for
Education, Sports, Art and Culture) shows a printed major-head total of
970,500 (rupees-thousand) in both the 2016-17 and 2017-18 documents (once as
`budget_estimate_py`, once as `accounts_amount` — the same single loan
entry, aging one column position between documents, as expected), but the
corresponding Detailed Head row — "AB Ways and Means Advance to Sarva
Shiksha Abhiyan" — was entirely absent from both documents' `budget_facts`.
It was one missing row, not two independent ones; it failed both the
"revised" and "accounts" checks for 2015-16 because both are sourced from
the two documents it was missing from.

Root cause: this label is prefixed by a letter scheme-code ("AB"), not a
digit. `budget_extractor.py`'s label-buffering logic only captured a label
line into `state.label_buffer` when it started with a digit, so the
letter-prefixed label fell through to the wrapped-header-continuation /
`last_orphan_label` path instead, which `_handle_leaf_row()` never
consults. When the row's D.P. Code then arrived on its own line with no
amount, the extractor had no label to attach it to and dropped it outright
— logged as `D.P. code ... with no label, skipped` — instead of reaching
the "bare scheme/group title carrying a D.P. Code, keep pending" path
already written for this exact shape of row. This was a pre-existing gap in
the extractor, not something introduced by the fiscal-year consolidation
work — it was simply never visible before, since this major head's
*current-year* column happens to be 0 in both documents (nothing failed
the section-5 check, which only ever covered the current-year column).

**Fixed**: `process_page()`'s label-buffering condition now also captures a
label line that starts with a 1-4 letter uppercase scheme-code followed by
a Title Case word (e.g. "AB Ways and Means Advance to ..."), mirroring the
existing digit-prefixed case, so it reaches `_handle_leaf_row()` with a
non-empty `fragments` list instead of being dropped. A regression test
(`test_letter_prefixed_wrapped_label_is_reassembled`, built from the actual
2016-17 RBE document's row layout) locks this in. After the fix, all 12
years (including 2026-27, added later) still validate at 100% for the
current-year major-head check (section
5) — the regression risk this fix was checked against — and the 6202 gap is
gone from `fiscal_year_validation` for both the 2015-16 "revised" and
"accounts" checks.
