# v82 — M/C Breakdown / Finishing

## Deployment from v81
1. Run `breakdown_permission_migration.sql` once in Supabase SQL Editor, after the earlier migrations (including v78 Target Setup).
2. Redeploy `supabase/functions/manage-users/index.ts`.
3. Replace `index.html` in GitHub Pages and hard-refresh. Keep `config.js` and `converter_studio.html` unchanged.
4. In User Management, assign Finishing Breakdown view and/or upload permission. Admins receive both. Upload permissions use the existing database write policy and the source-specific helper. Viewer visibility follows the existing dashboard UI permission model; it is not a new per-dashboard database read-isolation policy.
5. Data Management → Source Upload → M/C Breakdown → upload/replace `Finishing MC Breakdown (Format 02).xlsx`.
6. M/C Breakdown → Finishing Breakdown. The source is independently saved to dashboard_data row 30 via the existing compression codec. The raw workbook is not stored. No demo records are preloaded.

## Source and interpretation
Format 02 is required (smaller daily machine matrix); Format 1 is useful as the shift-level audit source. Do not upload both to combine them. Format 02 sheets:
- Daily Summary_Time: date/reason rows, floor-machine columns. Ordinary Excel time serial × 24 = hours. For UN-ANNOUNCED SHUT DOWN (TIMES), raw Excel days = event count, so 24:00 = 1 event; excluded from hours and kg.
- Daily Summary_Kg: recorded reason loss in kg; use the actual values, not an independent recalculation. NO GAS is absent in the demo Format 02 and all zero in Format 1; new reason rows in Format 02 are discovered dynamically.
- Daily Prod_kg: per-day machine production. Exact duplicate date rows are ignored, conflicting duplicate rows rejected.
- Capacity: floor, type, machine identifier and kg/day. Compact maps to Compactor. EKL-Santex Tube-COM and EKL-DR-Entema have blank daily capacities in the demo. Recorded hours and loss quantities remain visible, but their capacity and loss quantity are excluded from loss % calculations. Missing capacities are explicitly flagged; do not regard zero recorded kg as proof of zero actual loss.

Date range, multi-month, machine type, floor, machine and reason use independent multi-select filters styled like OTT. Default = latest active source month and Stenter/Dryer/Compactor. Clear machine type to see other machine categories. Current-month auto range ends yesterday. The reason filter changes only numerator, never denominator; production remains all production for the machine/date selection.

Capacity for selected period = sum of daily machine capacity × period working days for machines with valid capacity. First match Days Setup → M/C Breakdown → Finishing Breakdown → machine type, then existing Finishing KPI machine production rule. Planned monthly capacity uses Days Consider; partial date ranges prorate monthly Days Consider by calendar coverage (the setup does not store a specific day-by-day schedule). Without matching setup use distinct active reported dates with time coverage per machine, not all-zero template dates. In the demo there are 29 active dates and Nov 30 is all zero. Daily loss % uses nominal capacity for reported machine-days; monthly and overall use the selected working-day basis. Percentages may exceed 100% if the source records or selected working-day basis imply that; no artificial cap. Machine production summed across processing stages is not unique finished fabric.

Other reporting menus: existing Daily Summary/Target Setup behavior retained. Production Avg/day in Overview, Dyeing, Knitting, Finishing, Yarn Dyeing, Delivery and ETL uses the matching Days Setup rules with existing no-rule fallbacks. Mixed-month KPI selections use each month's configured rule or source dates for an unconfigured month; selected partial periods prorate configured elapsed working days. Event pass rates, percentages and measured duration averages are not divided by working days. No changes to existing converter engines.

## Demo reconciliation
Format 1: 2,262 dated shift records, 29 days. Format 02: 510 dated time rows, 480 dated kg rows, 32 production date rows (30 unique, two exact duplicates), 26 machines, 3 floors. 30 Nov is all-zero. Across all machines: production 4,396,479 kg; recorded loss 2,214,928.125 kg; loss hours 7,607.1333; shutdown 238 events. Both formats reconcile for these totals (excluding Format 1 shutdown pseudo-kg). With only main types: 904,702.43 kg loss, 2,814.6333 hours, 96 events. Fallback 29-day known planned capacity 4,178,900 kg; recorded loss percentage 21.6493%. With an illustrative 28 Days Consider rule on main types, planned capacity 4,034,800 kg and loss 22.4225%. Actual deployed results depend on saved Days Setup and selected filters.

## Testing
Inline JS syntax, source-derived data transformation, aggregate reconciliation, duplicate handling, shutdown unit, reason denominator invariance, working-day basis, and offline Chromium DOM/filter/navigation/permission tests with stubbed Chart.js/Supabase passed. Real CDN parsing, chart rendering, Excel export and live Supabase operations not tested. Review real files after deployment. No demo source uploaded to database.
