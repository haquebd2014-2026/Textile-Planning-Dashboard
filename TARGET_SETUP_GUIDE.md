# v78 — Monthly Daily Summary Target Setup

## Deployment (from v77)
1. Run `target_setup_permission_migration.sql` in Supabase SQL Editor once. It extends the existing source-upload helper to source 29; existing prior migrations must already be installed.
2. Redeploy `supabase/functions/manage-users/index.ts`.
3. Replace `index.html` in the GitHub root and refresh (Ctrl+F5). Keep config.js and converter_studio.html unchanged.

## Use
- Open Data Management → Target Setup. Select year 2026 and December.
- Enter approved monthly totals in tons, not tons/day. Days Consider is read from saved Days Setup rules; if none matches, the existing delivery non-Friday or production 28-day default applies.
- Save Setup to publish the selected month. Open Daily Summary and select that month. A configured month can be selected before any actual data is uploaded.
- Blank fields preserve legacy target rates; a numeric zero is an explicit zero target. No December target quantities are prefilled.
- Ten Daily Summary table topics are included. In House Dyeing (top card) is optional and independent, retaining its previous target rate if unset. For this optional topic, working days follow a matching In House Dyeing rule or the EFL rule.
- Copy Previous Month copies effective targets into the draft; review before saving.
- Download Excel creates an editable workbook for the selected month. Keep the Year, Month, Topic and Target (Ton) headers. Import Excel validates the period, topic names, duplicate rows and numeric targets; it edits only the draft. Save Setup to publish.
- User Management → Data Management — KPI & Setup → Target Setup grants editing/publishing. Admin has access automatically. All Daily Summary viewers use shared saved targets.

## Calculation
Approved monthly target is fixed. Daily target = monthly target / Days Consider. MTD plan = daily target × existing Days Setup Days Gone; gap = plan minus MTD actual. Required average = max(0, remaining target / Days Left), or blank when no days remain. Existing Days Setup rules (including their current-month and closed-month convention) are retained. No new actual-production rules are introduced.

## Storage
Source 29 stores only compact numeric month/topic values in existing dashboard_data, not imported workbook bytes. Other source rows are not rewritten. Saving reads the latest target row before updating the selected month. As with other shared source uploads, avoid simultaneous editing/saving of the same setup by multiple administrators; simultaneous saves may overwrite one another.

## Validation
All inline scripts pass Node syntax check. Offline Chromium with stubbed chart/library and Supabase APIs passed target entry/save, month preservation, fixed target under changed working days, report rendering and permission routing. Converter Studio is byte-for-byte unchanged from v77. Real Supabase deployment and actual SheetJS import/export remain untested.
