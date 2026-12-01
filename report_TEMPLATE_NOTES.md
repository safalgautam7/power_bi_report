# QTD Trading Dashboard layout

Open `report.pbip` in Power BI Desktop, keeping `report.Report` and
`report.SemanticModel` alongside it. See [README.md](README.md) for setup and
refresh requirements.

## Current layout

- 1920 × 1080 landscape, Fit to Page; no vertical page scrolling.
- Existing logo; centered title and dynamic selected-quarter date line.
- Six inline filters in the supplied order. The native dropdown chevron on
  the right opens each filter. The Quarter filter uses the teal treatment.
- Five cream KPI blocks with orange top rules: Net Sales, Units,
  Transaction_count, ABV and Discount %.
- Four KPI comparisons use YoY %. Discount % uses percentage-point change
  (`pts YoY`); increases are adverse/red, decreases favourable/green.
- Current-quarter table: Period, Net Sales, PY Net Sales, YoY, YoY %, Units,
  Transaction_count, ABV, Disc %.
- Last-two-quarters table: Period, Net Sales, PY Net Sales, YoY, YoY %, Units,
  Transaction_count. Quarters are newest first; months are chronological.
- Month labels are `Jan 2026`; week labels are `W01`. At calendar/ISO-year
  boundaries the ISO year is added to remove ambiguity and retain correct
  ordering. January starts expanded; other months can be expanded using +.
- Teal table headers, cream alternating rows, orange rules, and coloured
  changes/triangles. Extra combined grand totals are blanked because the
  quarter subtotal already supplies the required total.
- Additional analysis is on `Department Analysis`, not on the official
  dashboard. `Running Total` remains a separate required page.

Default quarter is **2026 Q1**, as in the reference. Values remain calculated
from the imported data, not copied from the template's illustrative figures.
Quarter selection is synchronized across pages; other slicers do not filter
one another. Use the right-side chevrons to operate the inline filters.

## Data and historical validation

The report uses four Snowflake import partitions. Imported data is not stored
in this repository; a fresh clone needs an authorized source refresh before
values can be checked. Logo and theme assets are part of the project.

The following values were verified against a previous local data snapshot
using Desktop's DAX engine. They are examples, not guaranteed results after
refresh:

| Item | Result |
| --- | ---: |
| Imported sales lines | 86,652 |
| Full imported Net Sales | 941,254.40 |
| 2026 Q1 Net Sales | 107,125.50 |
| ISO-aligned PY Net Sales | 99,461.50 |
| YoY | 7,664.00 |
| YoY % | 7.705494% |
| Units | 29,625 |
| Transactioncount | 9,841 |
| ABV | 10.885632 |
| Discount % | 0.210895% |

The physical measure remains named `Transactioncount`; only its displayed
template caption is `Transaction_count`. There are still five physical
measures. The `Template Columns` calculation group supplies the mixed
table columns and text captions without creating dozens of measures.

Some older PY periods have incomplete coverage because the imported sales
start on 9 November 2024. Those comparisons intentionally remain blank.
The tables include every actual month/week, so their internal scrollbars can
appear when there are more rows than the illustrative template shows. No
business rows were suppressed just to reproduce the sample's row count.

Native dropdown arrows, expand/collapse controls, and authoring-only controls
are Power BI UI, not copied screenshot artwork.
The browser full-screen notification in the reference is not report content.
Review the layout in Desktop when checking it against the company template;
historical local caches and backups are not included in the clone.
