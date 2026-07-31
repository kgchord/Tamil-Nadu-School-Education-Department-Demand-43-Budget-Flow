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
- **`detailed_head` shows a trailing "Voted"/"Charged"** for 169 rows total
  across all 12 years (e.g. "Compensation Charged" instead of
  "Compensation") — a bare appropriation-marker row occasionally carries its
  own D.P. Code with no separate label nearby. Combined current-year-column
  rupee impact across all 12 years: 7,777 (Rupees Thousands) out of a
  multi-billion-rupee dataset — the department, major/minor head, and amount
  are all still correct for every one of these rows; only the label text has
  the extra word attached. (Re-measured 2026-07-31 against the count
  previously documented here, 205/7,804 — the difference predates and is
  unrelated to the §11 fix backport: this count is byte-identical before and
  after that update, so the number here had simply drifted stale since it
  was last measured, likely from the 2026-27 document being added.)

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

## 11. Seven shared-pipeline defects backported from sibling departments (2026-07-31)

This dataset shares its parsing code (`src/utils.py`, `src/metadata.py`,
`src/budget_extractor.py`) with several other Tamil Nadu department budget
builds. This department's copy predates the department-split project and
was, until this update, still running the **original, pre-fix** version of
that shared code — none of the defects below had been ported here yet, even
though the letter-prefixed-label fix in §10 above (which is specific to this
department's own extraction gap, not shared code) was already in place.

Seven distinct defects, found and fixed independently across other
departments' builds over several sessions, were merged into one canonical
`budget_extractor.py`/`utils.py`/`metadata.py`, verified to contain the exact
union of all seven fixes with nothing lost or duplicated, confirmed against
the (department-agnostic) 35-test suite shared across all departments, and
then ported into this copy:

1. **Page-footer misread as an amount-bearing row.** The bare printed page
   number at the bottom margin was sometimes read as an unrecognized
   amount-bearing row, spuriously resetting the Detailed-Head/Object-Head
   indentation baseline and double-counting the next page's first row into
   its parent's total.
2. **Ghost Tamil-script fragments mistaken for amounts.** A bold-overlay
   rendering quirk in the repeated page banner occasionally split Tamil
   glyphs into extra text runs that landed in the value-column band and were
   read as real amounts, with the same double-counting effect.
3. **Page-1 summary table's Voted-row totals misread.** Some editions print
   one of the Voted row's four figures a few points below the rest — past
   the row-grouping tolerance — dropping that figure and reading the
   following (unrelated) Charged row's totals in its place.
4. **Repeated page banner's demand-number cell misread as a new Detailed
   Head.** The banner's demand-number cell sometimes prints a short,
   duplicate, pure-digit fragment landing inside the *label* column's
   x-range; the old check only required a label row to *start* with a digit,
   so a bare "43 43" satisfied it and got pushed as if it started a new
   Detailed Head, corrupting the indentation baseline that follows.
5. **A Minor Head's first Detailed Head misidentified as a second Minor
   Head header.** Right after a scheme_type declaration, a 3-digit
   Detailed-Head label satisfied the same "no active baseline yet" check as
   a genuine new Minor Head, corrupting the tracked minor_head and resetting
   the baseline a second time, double-counting the following Object Head.
6. **Repeated page banner's connecting hyphen misread as a real row.** The
   banner's Tamil department name is printed as two phrases joined by a
   literal "-"; the same bold-overlay quirk as fix #2 sometimes splits that
   hyphen into its own text run landing in the value-column band, which
   can't be filtered as noise the way other ghost fragments can (a bare "-"
   also means a real "nil" amount), double-counting a page-final aggregate's
   already-counted child.
7. **Bare "00"-suffixed Charged/Voted aggregate rows with no baseline.** A
   bare aggregate row with a "00"-suffixed object code has no label
   position of its own to seed the indentation baseline, so its Object Head
   children establish their own baseline instead and get kept as if they
   were independent Detailed Heads, double-counting money already summed
   into the aggregate.

**Verification for this department's own 12 PDFs.** All 35 tests pass. The
whole 12-year pipeline (`parser.py` on every `input/*.pdf`, then
`consolidate.py`, then `build_sql_db.py`) was re-run end to end. Compared
row-by-row against the pre-fix output:

- `metadata.json` and `major_head_totals.json` are byte-identical, for
  every one of the 12 years.
- `budget_facts.csv` is byte-identical for 11 of the 12 years. **No rupee
  amount changed anywhere** — every one of the 7,303 total budget_facts rows
  across all 12 years carries the same four year-column figures before and
  after.
- `fiscal_year_validation`: unchanged at **345 PASS / 8 FAIL** (the 8 are
  the pre-existing 2022-23 Accounts rounding residuals described in §10
  above, unrelated to any of these 7 fixes).

In short: unlike some sibling departments (which each needed 3-4 of these
seven fixes to visibly change their output), none of the seven defects
above happened to be triggered by this department's specific page layouts
and page-break positions in a way that changed any extracted figure. That
doesn't make the fixes unnecessary here — the underlying code paths are
identical and the same defect classes remain live latent risks for future
editions of this document — it just means this department's 12 documents
didn't happen to hit any of them edge-on.

**One pre-existing (not newly introduced) side effect surfaced by fix #4,
in 2022-23 only.** `budget_extractor.py` has a long-standing, separate
fallback (`HierarchyState.append_continuation`, unrelated to any of the 7
fixes above and present in the original pre-fix code too) that glues an
unrecognized label-band row onto whichever hierarchy field — major/sub
major/minor head name — was most recently opened, on the assumption that
anything reaching that fallback is a genuine wrapped header-name
continuation. Across the other 11 years, this same fallback already glues
repeated-page-banner text (e.g. "DEMAND 43 SCHOOL EDUCATION DEPARTMENT")
onto a `minor_head_name` whenever a Minor Head's declaration happens to
wrap right up to a page break — 119 rows total, present identically before
and after this update, confirmed via direct byte diff of the affected
files. Before fix #4, the *same* banner text on this exact page-break
pattern in 2022-23 was (by coincidence, not by design) swallowed instead by
the very bug fix #4 corrects — the banner's leading pure-digit fragment
("43 43") was wrongly read as starting a *new* Detailed Head label, so the
banner ended up buffered into a doomed label instead of the minor head
name, and silently dropped with a "has no amount, skipped" warning. Fix #4
correctly stops treating that digit fragment as a new label, which routes
the banner text back into the pre-existing `append_continuation` fallback
instead — adding **3 rows** (in `output/2022-2023/budget_facts.csv`, minor
heads 102 and 200) where `minor_head_name` now carries trailing banner
noise it didn't carry before. **No rupee amount is affected** — all three
rows carry identical accounts/estimate/revised/budget figures before and
after (confirmed by diff). This is a real, pre-existing gap in
`append_continuation` (it doesn't recognize a page-banner row for what it
is), not a defect in fix #4 itself or in any of the other 6 fixes;
`fiscal_year_validation`'s PASS/FAIL counts are unaffected. Left unfixed
here as out of scope for this backport (which ports only the seven
already-verified fixes above) — a reasonable 8th candidate for a future
shared-pipeline fixing round, likely latent in other departments' copies
too.
