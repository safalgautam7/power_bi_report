# Running Total page

Open `report.pbip` in Power BI Desktop and select **Running Total**. See
[README.md](README.md) for first-time setup and data-refresh requirements.

## Relationship to other pages

The **Running Total** layout is separate from the **QTD Trading Dashboard**.
It reuses the existing business measures and comparison logic, with dedicated
running-page helpers. Changes to this layout should not inadvertently alter
the QTD page or its preceding-quarter calculations.

## Format

- Landscape 1920 × 1080, Fit to Page, matching the supplied page proportions.
- Logo, centered Running Total title and the exact subtitle:
  `Cumulative Net Sales and Units within the selected quarter`.
- Quarter, Department, Region and Location Type filters, in that order.
  Existing selections and synchronization groups are preserved; the filters
  do not reduce one another's options. Use their right-side dropdown arrows.
- Two side-by-side charts: `Running Total – Net Sales (CY vs PY)` and
  `Running Total – Units (CY vs PY)`.
- Day-of-quarter X axes; Net Sales in millions, Units in thousands.
  Current Year is solid teal; Past Year is dashed orange. Each chart has a
  dotted reporting-cutoff marker, captioned `today` in the reference layout.
- Two tables headed `Net Sales – Running Total` and `Units – Running Total`.
  Each has exactly **Date, CY Value, CY Run Tot, PY Run Tot, YoY %**.
- Dates use `dd MMM`; values use whole-number display formatting; YoY % uses
  a signed single-decimal percentage without triangles, with green/red text.
- Dark teal table headers, cream alternating rows, orange top rules and
  aligned rectangular panels. Tables scroll internally for additional days.

Browser fullscreen buttons, navigation arrows and browser scrollbars in the
layout reference are not report artwork.

## Data semantics

The layout reference is not a source of financial figures.
Daily values and running totals come from the existing transaction-date model.
PY retains the existing ISO-comparable-date mapping.

The existing elapsed-period rule is preserved: both CY and PY stop at the
same reporting cutoff. PY is not extended into unelapsed days just to copy
the sample line's shape. The cutoff marker represents the selected quarter's
reporting-through day, not an invented interior point. It is at quarter end
for a completed historical quarter such as the default 2026 Q1.

Running-page helper objects include:

- Hidden day-of-quarter/cutoff/quarter-length columns.
- `Running Layout` calculation group for the chart series and four table
  value columns; five physical measures are still retained.
- `Running Dates`, a calculated date list filtered one-way by the disconnected
  Quarter Selector. It is intentionally **not related to DIM_DATE or FCT_SALES**.
  This bounds each daily table to the selected quarter without changing the
  QTD page's current/preceding-quarter behaviour.

## Historical validation example

The following values were checked against a previously imported local snapshot
using Desktop's DAX engine. They are **not included in a fresh clone** and may
differ when the source data is refreshed:

| Check | Result |
| --- | ---: |
| Imported sales rows | 86,652 |
| Imported Net Sales | 941,254.40 |
| Unchanged 2026 Q1 QTD Net Sales | 107,125.50 |
| 1 Jan daily Net Sales | 1,034.90 |
| 2 Jan CY running Net Sales | 2,235.10 |
| 31 Mar CY running Net Sales | 107,125.50 |
| 31 Mar PY running Net Sales | 99,461.50 |
| 31 Mar running YoY % | 7.705494% |
| Date rows selected for 2026 Q1 | 90 |
| Formatted table grid cells for 2026 Q1 | 360 |

In that snapshot, a negative daily running comparison displayed red and a
positive one green. Q4 chart results were blank after reporting day 49 for
both series. Check these behaviours against the current dataset after refresh;
the historical local cache and backups are not included in the repository.
