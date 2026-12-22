# V119 — Textile Planning Dashboard: Complete System & Update Guide

## Current update — V118 → V119

### Delivery Load — permission-controlled source upload

User Management → Load now includes a new separate permission: **Upload Delivery Load** (upload_delivery_load). Administrators still have upload access by default. Existing viewer profiles without the new key have it disabled. An administrator can grant it to any active viewer. The existing **Delivery** view permission (load_delivery) is independent: the user can upload/replace the source from Data Management → Load without being given the Delivery dashboard view permission. Users with view permission alone cannot upload. The Data Management menu automatically becomes visible to a user with this upload permission, as with other source uploads.

The previous admin-only upload card now appears for administrators and explicitly authorized active uploaders. Upload-only users receive source file name and publication time (metadata only); full data stays behind the original V102 read policy. File format, existing source validation, size limit, converter, derived Lock Plan lookups, charts and other permissions remain unchanged.

### Database implementation

The existing source is still public.dashboard_data row 33. Do not create a new table or alter previous source rows. The new SQL creates two authenticated, fixed-source functions (no dynamic SQL):
- v119_delivery_load_upload_status() returns only readiness and publication metadata after checking the active profile and permission.
- v119_publish_delivery_load(text,jsonb) rechecks the active caller's permission on each write, restricts the operation to row 33, validates the expected payload envelope, writes the server-derived uploader ID and timestamp, and returns only success. It does not return the previous workbook or grant direct SELECT, INSERT, UPDATE or DELETE on the row to upload-only users. Direct writes continue to be governed by the existing V102 policies; existing administrator upload remains unchanged.

The loader isolates row 33 to its Delivery Load payload so a malformed source cannot overlay unrelated dashboard sources. An unreadable Delivery Load source does not stop loading other menus. No RLS policy is relaxed, no anonymous access is granted, and no existing profiles or business data are modified by the migration itself. The SQL requires the existing V102 restrictive guards and RLS already enabled, and is transactional with a bounded lock wait. The original browser-side workbook validation remains in place. As with all upload permissions, grant only to trusted people who are responsible for replacing the published data.

### What you need to do (V118 → V119)

| Component | Action |
| --- | --- |
| SQL migration | Run v119_delivery_load_upload_permission.sql once in Supabase SQL Editor. Do not rerun previous migrations. |
| Edge Function | Redeploy the included supabase/functions/manage-users/index.ts (existing function named manage-users) so it can save the new permission. |
| index.html | Replace in GitHub Pages and refresh with Ctrl+F5. |
| converter_studio.html | No change. |
| config.js | No change. |
| Previously uploaded data | No change or re-upload required. |
| User permissions | Existing permissions retained. Grant **Upload Delivery Load** only to the selected active users. |

Suggested sequence:
1. In the existing Supabase project, open SQL Editor → New query; paste the contents of the new V119 SQL file and Run. Confirm success. It does not replace or delete uploaded records.
2. Open Edge Functions → manage-users, replace the existing function source with the included version and redeploy (or use the existing CLI deployment workflow). Keep its name, project/secrets and authentication settings unchanged.
3. Replace the existing index.html in the GitHub Pages repository; hard refresh (Ctrl+F5).
4. Sign in as administrator → User Management → edit user → Load → check **Upload Delivery Load**, then save. Check **Delivery** only if the user should also view the dashboard.
5. The user refreshes/signs in again, goes to Data Management → Load → Upload / Replace. Existing Delivery Load data remains there until an authorized user publishes a replacement.

If a user receives a permission error, confirm the new SQL succeeded, the Edge Function was redeployed and the saved user permission is checked. Do not grant users administrator access or relax RLS to solve an upload problem. If the SQL fails, stop and keep the previous version; do not disable the existing protections.

### Validation

JavaScript syntax and isolated permission tests passed: administrator, authorized uploader without view access, viewer without upload permission, inactive and unassigned users, strict boolean permission normalization, scoped write request, status metadata, existing direct read gate and other source upload behavior. The SQL was reviewed for its fixed ID, authenticated profile check, privilege scope, payload envelope and lack of changes to existing policies. Actual PostgreSQL execution, live Supabase access, Edge Function deployment and authenticated browser upload were **not** performed; confirm the deployment using a permitted non-admin account before relying on it operationally.

---

# Historical V118 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V117 → V118

### Load → Delivery

Only the **Fabric Delivery Load — Locked & To be Locked** buyer matrix and the **Buyer-wise Load** and **PMC-wise Load** charts change. Existing input file, data parsing, allocation by inclusive calendar day, overdue handling, filters, chart types/styles, table formatting, security, other menus and converter are unchanged.

- Buyer matrix (all five months, kg): Locked = Date Type Locked only. To be Locked = CP Asking + T&A. Hold is excluded from these two categories; it normally falls beyond the reporting horizon. The matrix retains the V116 header shading and Copy Image option.
- Both charts (selected Chart Month(s), tonnes): Locked, CP Asking and T&A are separate stacked status datasets, with the existing Overall dataset (sum of those three) beside the stack. Legend toggles, on-bar labels, chart dimensions and options are retained. CP Asking uses a muted teal; the other three existing colors remain unchanged.
- Buyer-wise Load: rank buyers by the sum of the three statuses in the selected period after the existing filters; display the first 15 individually, with all remaining buyers combined into one **Rest Buyers** group. If there are 15 or fewer, no Rest Buyers group is added. Each status is summed separately, and Overall uses their sum. The buyer matrix remains unrestricted (all eligible buyers).
- PMC-wise Load: show every eligible PMC; no top-15 restriction.
- The existing Management View automatically reflects the updated table and charts. Hold stays available in the underlying data and order details / CSV / existing cards and reconciliation, unchanged; it is not a category in the three revised visuals. As a consequence, if an uploaded Hold row is dated within the reporting horizon, those visuals will exclude its quantity even though the original summary and detail may include it.

### What you need to do (V117 → V118)

| Component | Action |
| --- | --- |
| index.html | Replace and press Ctrl+F5. |
| converter_studio.html | No change. |
| SQL migration | No new SQL required. |
| Edge Function | No change. |
| config.js | No change. |
| Previously uploaded data | No change or re-upload required (V117 Date Type support retained). |
| Other files | No change. |

No change to user permissions or underlying database. If upgrading from V116 or earlier, consult the previous version instructions below.

### Validation

Controlled fixtures test all four date types, multi-month selection, 15-buyer ranking, Rest Buyers status totals, all PMC groups, preservation of unrounded quantities, the existing matrix totals and the four chart datasets/configuration. JavaScript syntax and ZIP integrity verified. Chart configuration and matrix HTML were tested with controlled JavaScript fixtures; the local browser renderer was unavailable, so visual browser rendering and live Supabase deployment were not tested.

---

# Historical V117 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V116 → V117

### Converter Studio → Delivery Load

Only Upload 02 and the delivery-date selection rules change. Upload 01 (Fabric Delivery Plan, MAINDATA, Urgent) and Upload 03 (General Information & Planning) retain their previous extraction and program-type rules. The 19-column Data sheet, XLSX/XLSB download, quantities, row eligibility, and permission keys are unchanged. All conversion is browser/session-only; no converter workbook is stored in Supabase.

Upload 02 now accepts Weekly Lock Plan-EFL-PMC-116… workbook names (including variations containing Weekly Lock Plan). Required sheet: **Weekly Plan**; row 3 headers, data starting row 4.

| Weekly Plan column | Actual sample header | Purpose |
| --- | --- | --- |
| D | EWO | Booking number |
| AI | START | Locked delivery start |
| AJ | END | Locked delivery end |
| AO | fab start | CP Asking delivery start |
| AP | fab end | CP Asking delivery end |

Match the complete booking ID (trimmed; case-insensitive) against the existing Upload 01 booking number. Date Type and dates follow this priority:

1. **Hold:** case/space-insensitive Hold or Block in either AI or AJ. Both dates = local calendar date at conversion/download + 1,800 days (Excel TODAY()+1800).
2. **Locked:** otherwise at least one valid date in AI/AJ; use AI for start and AJ for end.
3. **CP Asking:** only if neither AI nor AJ contains a valid date or a Hold/Block marker; use AO for start, AP for end when either is a valid date.
4. **T&A:** if no eligible date in either pair or the booking is not matched, use the existing Upload 01 start/end date extraction.

When just one endpoint in the chosen date pair is valid, the missing endpoint falls back to the original Upload 01 date, as before. If that fallback is also missing, it stays blank. The Date Type reflects the selected pair. For repeated matching booking rows the highest priority wins; compatible same-priority rows may fill missing endpoints, and conflicting dates at the highest priority produce a clear correction error instead of silently choosing one. No delivery balance is duplicated.

The output retains exactly 19 columns including H Delivery Start Date, I Delivery End Date, J Date Type, and S Program type. Numeric Excel dates and quantities remain values, with the same formatting. Converter preview separately counts all four date types. The former fixed 01-Dec-2030 Block rule is superseded.

### Load → Delivery compatibility

The dashboard accepts old Lock/Locked/T&A as well as Hold and CP Asking. Date Type is preserved in order details and CSV. The existing Locked and To be Locked categories remain unchanged in structure: only Locked is counted in Locked; CP Asking, T&A and Hold are included in To be Locked when within the reporting period. Hold normally falls beyond the standard reporting horizon. Existing CSV monthly T&A column names are retained for compatibility; these now represent all non-Locked quantities. No calculation, layout, matrix styling, permission or database change beyond this compatibility adjustment.

### What you need to do (V116 → V117)

| Component | Action |
| --- | --- |
| index.html | Replace (new Date Type acceptance and Upload 02 label). |
| converter_studio.html | Replace (new Weekly Plan extraction and date rules). |
| SQL migration | No new SQL required. |
| Edge Function | No change. |
| config.js | No change. |
| Previously uploaded data | No mandatory change. To update dashboard dates, generate and upload the new Delivery Load file through Data Management → Load. |
| Other files | No change. |

Upload both HTML files to the same GitHub Pages folder, then Ctrl+F5. Existing permissions continue to apply, including Delivery Load Upload 02; no new user permission assignment is needed. Do not re-run completed historical migrations.

### Validation

The attached Weekly Plan demo contained 14 unique matching-format bookings, with 12 real locked date pairs and two Block markers (confirmed to mean Hold). Actual workbook cell values passed the worker extraction and classification tests. Controlled fixtures verified all four priorities, mixed Hold/date pairs, CP Asking fallback, unmatched bookings, partial pairs, duplicate conflict handling and legacy Upload 01/03 extraction. Dashboard tests confirmed all four Date Types parse and quantities reconcile. The other three embedded converter documents were identical to V116. JavaScript syntax and ZIP integrity were checked. Browser rendering, actual SheetJS binary export, and live Supabase deployment were not exercised in this update.

---

# Historical V116 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V115 → V116

### Delivery Load — buyer-wise matrix header

The Buyer / Locked / To be Locked header row now has a soft warm cream shade, with a slightly deeper pale gold shade for Locked and an ivory cream shade for To be Locked. The same header styling applies to Copy Image and Management View, with a muted amber treatment in dark mode. Existing Month, combined load and Total rows retain their previous appearance. No data, calculation, filter, chart, column, converter or permission changes are included.

### What you need to do (V115 → V116)

| Component | Action |
| --- | --- |
| index.html | Replace with V116 and refresh with Ctrl+F5. |
| SQL migration | No new SQL required. |
| Edge Function | No change. |
| converter_studio.html | No change. |
| config.js | No change. |
| Previously uploaded data | No change. |

If upgrading from V114 or earlier, follow the V115 historical migration steps below before using its new data features. Do not repeat already completed migrations.

Validation: the change was scoped to one header row and its CSS, including dark mode and image-export selectors. Inline JavaScript syntax and package integrity were checked. Live-browser rendering was not verified.

---

# Historical V115 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V114 → V115

### Lock Plan Details Board

- Add the **Program type** multi-select filter immediately after **FLOOR**. Values: Solid, YD, Solid + YD; missing/unmatched values retain the existing Solid fallback.
- Uses the existing Delivery Load program lookup for normalized Booking No. while preserving the Board's original Floor and all other fields. The filter applies to its cards, charts, Management View and filtered CSV records. Existing CSV columns and calculation rules remain unchanged.
- Board-only users receive only Program type and the existing four chart balances through the existing restricted booking lookup; the full Delivery Load source is not newly exposed.

### Event Detail

The **NRFD** value becomes a clickable button only when the current Booking No. exactly matches an Order No. in the uploaded Slow Moving workbook (trimmed, case-insensitive comparison; no partial matching). The numeric NRFD value itself still comes from Delivery Load, unchanged.

The compact NRFD detail popup includes every matching source row in original order, the booking, matching row count, source filename and all ten converter-output columns:

Order No.; Batch No; Color; Fabric Construction; Fabric Details; Net Received Qty Kg; Net Received Qty Pcs; Net Received Qty Yds; Aging; Reason.

Nonmatching rows retain the normal numeric NRFD cell, with no popup action. Matching rows remain clickable even when the displayed NRFD is zero. Unmatched records and missing source data do not prevent normal Event Detail use. Close with ×, Escape or the backdrop. Existing OTT, Details, summary, filter, CSV and meeting-zoom actions are unchanged.

### Data Management → Daily & Lock Plan Data → Slow Moving

Upload or replace the V114 output workbook **Slow Moving.xlsb** (also supports .xlsx/.xlsm/.xls, up to 30 MB). The first row must contain all ten required headers. The preferred sheet is Slow Moving; a compatible alternative sheet is accepted. Original values and source row ordering are retained. Nonempty rows without Order No. are excluded and the count is disclosed before confirmation.

The source is stored separately as dashboard_data row ID 34; the existing codec compresses large payloads. Only the new source is replaced. Admins can upload; to delegate the upload, grant **Upload Slow Moving** in User Management. Event Detail viewers (and explicit uploaders) have read access to the complete ten-column Slow Moving snapshot; the UI shows only booking-matched records. Board-only users without the upload permission do not receive this source. Existing normal user permissions remain unchanged. As with other authorized dashboard sources, a permitted reader can access the authorized data; the popup itself is not an independent database-level row filter.

### What you need to do (V114 → V115)

| Component | Action |
| --- | --- |
| SQL migration | Run **v115_slow_moving_and_board_program_type.sql** once in Supabase SQL Editor before deploying index.html or uploading Slow Moving. |
| index.html | Replace with V115. |
| converter_studio.html | No change (V114 already creates Slow Moving.xlsb). |
| Edge Function | Redeploy included supabase/functions/manage-users/index.ts to allow saving the new delegated upload permission. Admin upload does not need a new viewer assignment. |
| config.js | No change. |
| Previously uploaded data | No change; do not re-upload unless the existing Delivery Load program projection was never published or is unavailable. |
| New Slow Moving file | Upload via Data Management → Daily & Lock Plan Data → Slow Moving. |

Run only the new V115 SQL when upgrading from V114. It retains the current V112 lookup fields and adds Program type for Board-only access, plus restrictive RLS policies for the new source 34 and scoped delegated insert/update policies. It does not modify previous source records, existing table grants, or existing role permissions. The V114 converter remains browser-session-only; publishing its output through Data Management is a separate, explicitly authorized database operation.

After replacement refresh with Ctrl+F5. In User Management, assign Upload Slow Moving only to designated publishers; Event Detail viewers already use their existing view permission. Verify a matching and nonmatching Booking No. and the Board's Program type filter. If V111/V112 was not fully installed, consult the historical instructions below.

### Validation

The attached binary workbook was opened locally and confirmed to have 14 populated rows, 10 columns and 10 distinct Order No. values. Its extracted cells were passed through the new workbook parser with an XLSX adapter; all rows and values, duplicate order lookup, blank/zero handling, exact matching, escaped popup HTML, no-match state, Board multi-select filtering, unchanged original Board fields and Event Detail data passed controlled tests. Simulated source-load permissions and independent row-34 publication, previous Lock Plan and Balance Status regression tests, and inline JavaScript syntax passed. The actual SheetJS parser, live Supabase SQL execution and live browser rendering were not tested; the available local Chromium executable could not launch. No sample business data is included in the ZIP.

---

# Historical V114 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V113 → V114: Slow Moving converter

**Converter Studio → Production Data Consolidation → Policy 08 • Upload 11 (Finished Fabric Slow Moving (Date Wise))**

Upload the source Excel file (including dated filename suffixes) using Upload 11 or drag it anywhere onto the converter. The matching worksheet has headers in row 3, with Order No. in C and Batch No in D. The converter selects the matching sheet automatically; change the active sheet if needed. It removes original rows 1–2 and original columns A, B, E, F, J, K, L, P and S. Other columns and data rows remain in their original order, with values only and original header wording; completely empty trailing rows are omitted. No row filtering or aggregating is applied.

Click **Download .XLSB (Binary)** to download **Slow Moving.xlsb**, worksheet **Slow Moving**, header at A1. The preview search does not restrict the export.

Sample retained source columns: C (Order No.), D (Batch No), G (Color), H (Fabric Construction), I (Fabric Details), M (Net Received Qty Kg), N (Net Received Qty Pcs), O (Net Received Qty Yds), Q (Aging), R (Reason). The demo has 20 populated data rows and 10 retained columns.

Upload and download have separate user permissions, disabled by default for non-admin users. Admins have both automatically. For delegated access, enable Converter Studio Access, Upload 11 — Finished Fabric Slow Moving, and Download 11 — Slow Moving in User Management. The converter processes the file locally in the browser; neither the input nor output is stored in Supabase. No new SQL is needed.

### What you need to do (V113 → V114)

| Component | Action |
| --- | --- |
| index.html | Replace with V114. |
| converter_studio.html | Replace with V114. |
| Edge Function | Redeploy included `supabase/functions/manage-users/index.ts` to save the new viewer permission settings. |
| SQL migration | Not required for V114. |
| config.js | No change. |
| Previously uploaded dashboard data | No change. |

Refresh with Ctrl+F5. Existing dashboard menus, charts, conversion policies and existing permission settings remain unchanged. The new policy uses the same locally executed, existing SheetJS binary XLSB writer. No sample business data is embedded in the package.

### Validation

The attached demo's 20 populated rows and ten retained columns were compared cell-for-cell with the projected data, including original header strings. Worker and UI flow, the source-sheet validation, upload/download permission gates, reset behavior, and XLSB writer options were tested using the sample's extracted values and a mock SheetJS adapter. Inline JavaScript and worker syntax checks passed. Actual SheetJS binary serialization and a live deployment/browser test were not performed in this environment.

---

# Historical V113 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V112 → V113: Balance Status chart position

**Lock Plan Details → Lock Plan Details Board**: move the existing full-width **Balance Status** chart to the first chart position, immediately after the KPI card row and before Floor OTD Comparison. The same order is included in Management View.

All chart calculations, data sources, filters, buttons, permissions, styling, other chart positions relative to one another and other features are unchanged.

### What you need to do (V112 → V113)

| Component | Action |
| --- | --- |
| index.html | Replace with V113. |
| converter_studio.html | No change. |
| SQL migration | Not required. |
| Edge Function | No change. |
| config.js | No change. |
| Previously uploaded dashboard data | No change. |

No new SQL is required when V112 is already deployed. Previously required SQL and complete Delivery Load upload remain prerequisites for V112 Balance Status data, as documented below. Do not rerun old migrations unnecessarily.

After replacing index.html, press Ctrl+F5 and open Lock Plan Details Board. Balance Status is now the first chart. Existing KPI cards remain above the charts.

### Validation

Static chart-order checks verified that Balance Status is the first chart and that all other charts retain their original relative order and grid styling. Existing V112 calculation regression tests and inline JavaScript syntax checks passed. Live deployment and browser rendering were not performed.

---

# Historical V112 — Textile Planning Dashboard: Complete System & Update Guide


## Historical update — V111 → V112: Balance Status chart

**Lock Plan Details → Lock Plan Details Board** has one new, full-width chart named **Balance Status**. Existing menus, filters, charts, Event Detail table, Converter Studio and other modules remain unchanged.

The chart shows the five criteria in the requested order. Each criterion has two independent series: **Qty (kg)** and **No. of Booking**, with dedicated quantity and booking-count axes, direct value labels, data viewer, fullscreen and Management View.

| Criterion | Quantity data source |
| --- | --- |
| Knit Bal | Delivery Load — K-BAL |
| Dye Bal | Delivery Load — D-Bal |
| Del Bal | Delivery Load — Delivery Bal. |
| NRFD | Delivery Load — Slow Moving |
| WIP | Lock Plan Details — WIP |

### Calculation

- Recalculate from the current Board-filtered Lock Plan events, not the entire unfiltered Delivery Load file.
- Count each normalized Booking No. once per criterion if its numeric balance is greater than zero; sum those positive quantities in kg. A booking can qualify in more than one criterion.
- START and END are never counted twice in a criterion. For the WIP value, when multiple matching filtered events exist, prefer END; among events of the same type prefer the latest Lock Plan date, consistent with the Event Detail booking-summary rule.
- For Delivery Load fields, keep the V111 join and first matching Delivery Load row per booking. Zero and negative balances are not counted. Exclude missing/unavailable data rather than substituting stale Lock Plan fields. Where all values for a criterion are missing despite some filtered bookings, show an unavailable result (dash in the chart-data viewer); a genuinely empty filtered set yields zero.
- Existing standard chart actions and Management View include the new chart; old chart calculations are unchanged.

### What you need to do (V111 → V112)

| Component | Action |
| --- | --- |
| index.html | Replace with V112. |
| converter_studio.html | No change. |
| SQL migration | Run **v112_balance_status_security.sql** once in Supabase SQL Editor, before replacing index.html. |
| Edge Function | No change. |
| config.js | No change. |
| Previously uploaded dashboard data | No change, provided the complete Delivery Load workbook was re-uploaded with V111. Otherwise upload it once with V112 as explained in the V111 guide. |

The new SQL replaces the existing V111 read-only lookup, adding only NRFD to the Board-only projection. It retains the active-user and menu-permission checks, fixed source IDs, current Lock Plan booking match, and existing RLS protections. Access to the full Delivery Load row is not granted. Do not run the old V111 lookup SQL after the new V112 SQL, because that would remove NRFD from the Board-only projection. No new table, row migration, or Edge Function deployment is required.

After deploying, press Ctrl+F5 and open Lock Plan Details Board. Check that the chart updates when changing Month, ACTUAL, EVENT, and the other Board filters. Confirm access from a normal permitted user as well.

### Validation

Controlled JavaScript fixtures passed for the five criteria, positive-only quantity/count logic, START/END deduplication, WIP event precedence, filter changes, missing values, zero and negative balances, chart series and axes. V111 regression tests and simulated permission-dependent loading passed, and both HTML files' inline scripts passed syntax checks. SQL was statically verified to extend only the Board projection with NRFD; live Supabase execution and real-browser chart rendering were not performed.

---

# Historical V111 — Textile Planning Dashboard: Complete System & Update Guide


## Historical update — V110 → V111: Lock Plan Event Detail and department balance chart

Only the Lock Plan Details menus and the Delivery Load upload's retained source columns are revised. Converter Studio (including CP File V110), Sales Update, other dashboards, menu permissions, uploaded sources other than Delivery Load, and the Edge Function remain unchanged.

### Event Detail

Program type options are **Solid**, **YD**, and **Solid + YD**. Unmatched bookings, blank Program type, and other previously Not available values now display and filter as Solid.

Join the Lock Plan Details Booking No. to Delivery Load's Data sheet **Booking** (column A), trimming whitespace and matching without case differences. The separate **BOOKING** header (column E in the supplied sample) is a quantity, not an identifier.

| Event Detail field | Delivery Load source header |
| --- | --- |
| Floor | Floor |
| Booking | BOOKING |
| Delivery | DELIVERED |
| Del. Bal | Delivery Bal. |
| RFD | RFD |
| NRFD | Slow Moving |
| Knit ok | KNIT |
| Knit Bal | K-BAL |
| Dye Ok | Dyeing |
| Dye Bal | D-Bal |

Use the first matching Delivery Load row per booking, consistent with V106's Program type lookup. Both START and END use the same booking values. Missing matches or missing numeric source fields display as blank/dash, not as zero or stale Lock Plan quantities; an actual numeric zero remains zero. The existing WIP field and all other Lock Plan event fields retain their existing source. Floor and Balance filters, filtered booking summary, Event Detail CSV and Meeting Zoom reflect the updated values. Details and OTT popup data sources are unchanged.

### Lock Plan Details Board

- Add **ACTUAL** immediately before EVENT, with the same Close/Pending single/multiple selection and cascading behavior as Event Detail. Existing charts, cards, Management View and Board CSV follow it.
- Add **Responsible Department — Balance qty**, using Delivery Load's K-BAL, D-Bal and Delivery Bal. in kg. It uses the currently filtered Lock Plan events, and groups by Responsible department. A booking is counted once in each responsible department, even when both START and END assign it to that same department. A booking assigned to two departments can appear once in each. Unmatched or unavailable quantities are not added to the totals; missing totals are left blank. The chart shows all nonblank responsible departments in the selected view, with the standard chart-data viewer, fullscreen and Management View. Existing Board charts and their original source fields are otherwise unchanged.

### What you need to do (V110 → V111)

| Component | Action |
| --- | --- |
| index.html | Replace with the V111 file. |
| converter_studio.html | No change (included for full-package completeness). |
| SQL migration | Run **v111_lock_delivery_values.sql** once in Supabase SQL Editor, before publishing the new index.html. No other SQL needs to be repeated if previously installed. |
| Edge Function | No change. |
| config.js | No change. |
| Previously uploaded dashboard data | Re-upload only **Delivery Load** using Data Management → Load after publishing V111 and refreshing. No other data needs replacement. |

The re-upload is necessary: earlier versions retained only a subset of Delivery Load's fields during parsing. Select the existing complete 19-column Delivery Load workbook (Data sheet). The new upload stores the additional source columns in the same protected source row 33. Verify that the latest Lock Plan Details source is already loaded before re-uploading Delivery Load. Press Ctrl+F5 after deployment, sign in as Admin and republish Delivery Load. Verify the Event Detail rows and Board chart, then verify a normal permitted viewer. If no balance data appears, first verify the workbook contains the listed source headers and matching booking numbers.

### Permission-preserving source lookup

The V111 migration adds a read-only, authenticated function that uses the current Lock Plan Details booking list and fixed Delivery Load source. Event Detail viewers receive only the requested fields and Program type for matching bookings. Board-only viewers receive only the three balance fields for matching bookings. Active status and existing menu permissions are checked; anonymous and unpermitted users receive no newly exposed data. The full Delivery Load row remains protected by the existing V102 row-level guard, and no table grants or RLS policies are widened. The V106 program-only lookup remains available for compatibility. Missing lookup or missing fields do not prevent the rest of the dashboard from rendering.

### Validation

The supplied Delivery Load sample was used for mapping tests (including the separate Booking/BOOKING fields), plus controlled fixtures for unmatching bookings, true zeros, nonzero NRFD, multiple event rows, different departments, actual filters, source isolation, summary and CSV. New chart configuration and permission-dependent loading paths passed controlled JavaScript tests. All changed executable scripts pass syntax checks. SQL permissions and field whitelisting were reviewed statically; execution on the live Supabase database and live-browser production-data verification have not been performed.

---

# Historical V110 — Textile Planning Dashboard: Complete System & Update Guide


## Historical update — V109 → V110: CP File formulas from attached workbook

Source of the requested formulas: `01. FABRIC DELIVERY PLAN FOR CP(2).xlsx`, MAINDATA, row 4 onwards. The attachment contains formulas in AC, AK and AL only; unrelated columns and the workbook layout are not imported or replaced.

| Output column | Exact calculation for row 4 (same rule for each subsequent output row) |
| --- | --- |
| AC | `=MIN(AL4,MAX(0,AA4-AB4))` |
| AK | `=MAX(AZ4,X)`, where X is SUMIFS of PMC Monitoring maindata AE2:AE100000, matching F2:F100000 to A4 and excluding BOOKING in AR2:AR100000. |
| AL | `=MAX(0,AF4-MAX(BB4,AK4))` |

**The only calculation correction from V109 is AL: MAX replaces MIN inside the subtraction.** AC and AK already matched the attachment. The explicit AK → AL → AC calculation order is maintained, and recalculated row-2 subtotals follow the balances. All cells in the export remain values only. No other formula calculation, source, booking filter, manual field, formatting or menu is changed.

### What you need to do (V109 → V110)

| Component | Action |
| --- | --- |
| index.html | Replace (only CP File versioned URL). |
| converter_studio.html | Replace (AL correction and CP File V110 marker). |
| SQL migration | Not required; do not rerun historic migrations. |
| Edge Function | No change (assuming V107 CP permissions were already deployed). |
| config.js | No change. |
| Previously uploaded dashboard data | No change. |

After deployment use Ctrl+F5, confirm the CP File header shows V110, select the same six inputs and generate a fresh CP output. The file name, MAINDATA sheet, headers, 61 columns and browser-only processing are unchanged.

### Validation

The attached workbook's formulas were inspected directly; AL uses MAX, while AC and AK match V109. Controlled tests cover BB > AK, AK > BB, AZ precedence, the bounded non-BOOKING source aggregation, AL's zero floor, AC's cap and zero floor, all other output values against V109, updated subtotals, and zero formula cells in the generated XLSX. Simulated upload/download and permission checks with a mock workbook reader passed. The supplied formula-only example has no source input values, so a populated production conversion on the deployed dashboard remains unverified.

---

# Historical V109 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V108 → V109: CP File balance verification and revision marker

**Superseded in part by V110:** The AL formula now uses MAX instead of MIN; see the current update above.

The three V108 expressions were present in the packaged source and passed controlled tests. The user reported that the changes were not apparent in the newly downloaded CP file; the cause was not confirmed from a production output. V109 makes the dependency chain explicit and changes the CP File iframe URL to a versioned URL to avoid reuse of a previously cached converter URL. The CP File header shows **V109** as confirmation.

The converter calculates the following in sequence for every row:

1. X = SUM of PMC Monitoring maindata AE rows 2–100000, matching that booking number in column F and excluding BOOKING in AR.
2. AK = MAX(AZ, X).
3. AL = MAX(0, AF − MIN(BB, AK)).
4. AC = MIN(AL, MAX(0, AA − AB)).

The updated values are used in the preview, row-2 totals, and the downloaded output. The entire output workbook remains **values only**, including rows 1 and 2; the file name, MAINDATA worksheet, 61-column layout, styling, blank manual columns, source selection and other calculations are unchanged. If an existing cell already met the new formula, its numeric value can legitimately stay the same.

### What you need to do (V108 → V109)

| Component | Action |
| --- | --- |
| index.html | Replace (versioned URL for CP File only). |
| converter_studio.html | Replace (explicit AK → AL → AC order and V109 CP File marker). |
| SQL migration | Not required. Do not rerun historical migrations. |
| Edge Function | No change, provided V107 CP permission setup was already completed. |
| config.js | No change. |
| Previously uploaded dashboard data | No change. |

After GitHub Pages deployment, press Ctrl+F5 and open Converter Studio → CP File. Confirm the header says **CONVERTER STUDIO / CP FILE · V109**. Re-select all six source workbooks and download a fresh output (do not reopen an older downloaded file). The three columns contain numbers, not Excel formulas, as requested. To verify a particular row, use the values in AA, AB, AF, AK, AL, AZ and BB and the PMC maindata sum; if it does not match, provide the affected row and source data for investigation.

### Validation

Rechecked the V108 ZIP itself and reproduced the corrected calculations in V109 using controlled fixtures. The tests cover both AK comparison cases, exclusion of BOOKING, source row 100000 vs row 100001, AC cap and nonnegative floor, AL without the prior fallback, all unaffected formula results in the example template, subtotal updates, empty output, and the permission-controlled simulated worker upload and download. Generated XLSX files contain zero worksheet formulas. Live production-file conversion and the actually deployed website version were not verified. No workbook data is retained in Supabase; all other system runtime files are unchanged except the CP URL in index.html and the CP document in converter_studio.html.

---

# Historical V108 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V107 → V108: CP File balance corrections and values-only output

Only **Converter Studio → CP File** is changed. All previous menus, six source upload slots, selection criteria, matching rules, permissions, data management, other converter tools, workbook layout and manual columns remain as in V107.

### Corrected calculations

| Output column | Calculation for the first output row (row 4); same rule for every data row |
| --- | --- |
| AC (K-BAL) | `=MIN(AL4,MAX(0,AA4-AB4))` |
| AL (D-Bal) | `=MAX(0,AF4-MIN(BB4,AK4))` |
| AK (Dyeing) | `=MAX(AZ4,X)`, where X is the sum of PMC Monitoring's maindata!AE2:AE100000 for matching booking numbers in F2:F100000 and status in AR2:AR100000 not equal to BOOKING |

AK uses the specified bounded range for every output row, including the first and subsequent rows. AZ continues to use the existing Dyeing Production Summary source calculations. AL no longer falls back to AA if AF is zero; AC is capped at AL. The calculations occur in the browser and the revised results flow into the existing preview and row-2 subtotals.

### Output: values only

The exported `01. FABRIC DELIVERY PLAN FOR CP.xlsx` workbook is entirely values-only. All previously live Excel formulas are evaluated in the converter before writing the workbook, including current date, subtotals and other calculated cells in rows 1–2. No worksheet formula, external workbook link or calculation chain is included. Numeric results remain numeric, date serials retain their Excel formatting, texts remain texts, and manual fields remain blank. The 61-column layout, styles, A3 header, A4 data start and frozen panes are preserved. To update the values after changing inputs, rerun the converter.

No source workbook data is retained in Supabase.

### What you need to do (V107 → V108)

| Component | Action |
| --- | --- |
| index.html | No change (included, byte-identical to V107). |
| converter_studio.html | Replace in GitHub and use Ctrl+F5. |
| SQL migration | Not required. Do not rerun historical migrations. |
| Edge Function | No change, provided V107 CP permission setup was already completed. |
| config.js | No change. |
| Previously uploaded data | No change. |

For an initial installation from a version older than V107, follow the applicable historical deployment instructions below.

### Validation

- Verified 132 unaffected formula results using 22 unchanged formula columns and six supplied template example rows.
- Tested the new logic using controlled source data: AK when either source wins, excludes BOOKING, includes row 100000 and excludes row 100001 onward, applies consistently to repeated and subsequent output rows; AL uses AF directly; AC clamps negative balances and caps the result at AL; revised row-2 subtotals.
- Verified populated and empty output XLSX files using an Excel workbook parser and inspection of the worksheet XML: zero formula cells; 61 columns; original sheet, formatting, header layout and blank manual fields retained.
- The simulated browser/worker workflow with a mock SheetJS input reader passed output download and existing permission checks. The live deployed dashboard and production workbook conversion were not tested.

---

# Historical V107 — Textile Planning Dashboard: Complete System & Update Guide

## Historical update — V106 → V107: Converter Studio / CP File

**Superseded in part by V108:** CP File calculations in AC, AK, AL and the export’s formula policy below describe V107 only. For current behavior, see the V108 update at the top of this guide.

V107 adds **CP File** to Converter Studio alongside Production Data Consolidation, Close Order GMT & Delivery Status, and Delivery Load. All existing converter documents are unchanged. No change to Lock Plan Details, Sales Update, KPI/OTT boards, data management, or historical uploaded data.

### What you need to do (V106 → V107)

| Component | Action |
| --- | --- |
| index.html | Replace with this V107 file in GitHub. |
| converter_studio.html | Replace with this V107 file in GitHub. |
| SQL migration | Not required for V107. Do not rerun previous migrations. |
| Edge Function | Redeploy `supabase/functions/manage-users/index.ts` to allow administrators to save the seven new CP permission settings for viewers. Administrators can use CP File immediately after replacing both HTML files. |
| config.js | No change. |
| Previously uploaded data | No change. No re-upload to the dashboard is required. |

The Edge Function update extends its existing permission whitelist only. Previously supported permission keys are retained. No database table, RPC, SQL or storage bucket is created. Administrators may grant CP File permissions via User Management; they are disabled by default for viewers. Existing viewer permissions are retained.

### How to use CP File

1. Sign in, open Converter Studio and choose CP File.
2. Select all six source workbooks, either together or in their individual upload slots. The template is already built into the tool and is not a seventh upload. The uploads support XLSX, XLSM, XLSB and XLS through the existing SheetJS reader (use the supplied file layouts, with saved formula results).
3. The output preview is generated when all six inputs are ready. Source filename, row count, and status appear for each slot. An invalid source layout is rejected.
4. Select Download CP file (.xlsx). The filename is `01. FABRIC DELIVERY PLAN FOR CP.xlsx`, sheet `MAINDATA`.
5. Reset all, leave the converter, or refresh to clear its in-memory state. Source file contents and generated workbook data are not transmitted to Supabase or saved by the converter. The user explicitly downloads the output to their device.

### Source mapping (using exact supplied column references)

| Upload | Sheet(s), header row | Mapping |
| --- | --- | --- |
| 01 — 1 PMC MONITORING M1 M2 M3 M4 M5 BY MOZAHIDUL FOR COO SIR | 1, row 2; maindata, row 1 | Select column A from row 3 onward only when I = URGENT, H = Bulk or Add, AS is not SMS (case-insensitive, surrounding spaces ignored). Keep row order and duplicate qualifying booking rows. Use first exact booking lookup: B from B, C from F, D from G, E from E, F from N, G from M, H from O, T from L (rows 2–50000). AT from I and AX from K (full column). AF/AG/AK/AM from maindata per template. |
| 02 — FFS Data | Data, row 1 | Exact booking A; AO from sum D, AP sum E, AQ sum F, AR sum G, BB sum H. |
| 03 — Knitting_Summary | Data, row 1 | Exact booking A; AA sum C (if zero, AQ × 1.12); AB sum D + E, rows 2–50000. |
| 04 — Yarn Allocation | Main, row 2 | Exact booking A; V sum U when H is not Proposed for allocation. W = IF(MAX(0,sum V)=allocated,AQ × 1.15,MAX(0,sum V)) + sum U for Proposed for allocation. |
| 05 — Event wise ott | Data, row 1 | Match first six characters of the output booking against A. O/P/Q/R from SUMIFS C with event labels Fabric Delivery Start, Fabric Delivery Complete, Fabric Send to AOP Factory, Yarn Allocation; zero → dash. BG from D where Final Confirmation For Fabric Production, with original FC text/date or FC:Pending. |
| 06 — Dyeing Production Summary | Data, Inhouse, Direct_Finish, row 1 | AZ = sum Data E by C + sum Inhouse D by B + sum Direct_Finish E by B; each source rows 2–100000. |

PMC maindata calculations: AF = sum S by F (rows 2–100000) if positive, otherwise AQ × 1.115. AG = sum U excluding GREIGE and BOOKING. AK = sum AE excluding BOOKING, rows 2–100000 for the first output row and full column for subsequent output rows, as the provided template specifies. AM = sum AE for NEED FINISH, rows 2–100000. Booking joins normalize case and surrounding spaces and match equivalent numeric/text booking identifiers; suffixes remain distinct except for the original six-character Event wise OTT logic.

### Output format and calculation policy

- MAINDATA, 61 columns A:BI. Preserve supplied header labels including A3 "EKL ", column widths and styles, row 1 and 2 positions, and header row height/frozen panes.
- Data starts A4. The current date and row-2 subtotals are calculated for the new output; row-2 source lookups are obtained from the new PMC workbook, not the old example's cached results.
- No extra source workbook tabs or external workbook links in the result. Source-dependent Excel formulas are evaluated locally using the original formula conditions and written as values; the 24 within-row formulas are retained as live Excel formulas with calculated cached results, including planning dates, balances, month and T&A calculations. In-workbook subtotal and date formulas also remain live.
- Manual columns I, J, AY, BA, BC, BD and BF remain blank, as confirmed. Their data-row formulas were absent in the sample. The original rows 1 and 2 are still populated as specified.
- All selected rows appear in the download. The on-screen preview is limited to 150 rows for speed. With no eligible booking, the tool reports zero rows and permits a header-only file.
- Source formulas use saved cell results; macros are never executed. If an input formula value is stale, recalculate and save that source file in Excel before conversion. Source-dependent values are a point-in-time snapshot; rerun the conversion when source workbooks change.
- No changes to the existing Delivery Load converter, which still handles its own program-type input and lookup.

### Validation

- Reviewed the source sheet/header layouts of the six supplied files, including the XLSB Yarn Allocation header.
- The supplied PMC sample contains 4 populated booking rows, all excluded by the requested criteria (0 qualifying rows).
- Tested controlled data covering eligible Bulk/Add, COMPLETE, SMS, other order types, duplicate bookings, booking suffixes, six-source aggregation, manual blanks, and no-match/header-only output.
- Compared 144 calculated cells (24 formulas × 6 cached example rows) against provided Excel template values; all matched.
- Generated XLSX workbooks passed ZIP integrity and Excel workbook parser checks for 61 columns, sheet name, row positions, styles, formulas, cached totals, frozen panes, and no external workbook links.
- Simulated the UI and worker using a mock SheetJS reader: six-file readiness, preview, XLSX download and permission revocation passed. A full live-browser test with the CDN Excel reader was unavailable in this environment; verify the first conversion on the deployed dashboard with actual urgent production data.

---

# Historical V106 — Textile Planning Dashboard: System & Update Guide

## Historical update — V105 → V106: Event Detail Program type

Only the Event Detail display/filter and the supporting Delivery Load source import/lookup are changed. No new upload control is added to Event Detail. Use the existing Data Management → Load → Delivery Load upload.

- Match Event Detail Booking No. against Delivery Load worksheet Data, Column A (Booking). Read Column S (Program type, matched by header). Retain Program type as one of the existing V105 classifications: Solid, YD, Solid + YD. Match exact booking IDs after trimming and case normalization, including numeric versus text representations. Duplicate bookings use the first source row, consistent with the V105 converter. Unmatched, blank, unrecognized, or unavailable values show — in the table and Not available in the filter; they are not assumed to be Solid.
- The **Program type** column is placed immediately after FLOOR, before Buyer. The cascading searchable single/multiple-selection filter is immediately after FLOOR and before PMC. All existing selections, date/balance filters, cards, unique-booking summary logic, OTT and Details popups remain unchanged. Both START and END events for a matched booking receive the same Program type. Existing Export CSV includes the new column after FLOOR and meeting zoom includes it too. Details CSV keeps its existing schema and follows the selected Program type criteria as part of the usual filtered booking set. Board, Sales Update, Delivery Load dashboard, and all other menus remain unchanged.
- Old eight-column and eighteen-column Delivery Load workbooks remain valid; they simply have no Program type. The previous upload discarded the extra V105 field: re-upload the latest 19-column Delivery Load file once using the V106 dashboard.
- Event Detail users who have Delivery Load permission use the authorized full source already loaded. For Event Detail-only users, the new read-only RPC returns only matched booking keys and their Program type, never Delivery Load quantities, dates, floors, buyers or PMC. It requires an authenticated active profile with the existing Event Detail permission (including established legacy defaults). The existing V102 RLS restrictions on row 33, current user permissions, and upload rights are unchanged. No new table, source row or Edge Function is needed. The RPC is called on data load/refresh, not on each menu click. If the RPC is absent or fails, the rest of the dashboard remains accessible; Event Detail-only users see unavailable values. Authenticated users without Event Detail permission do not receive the new lookup.
- For legacy compressed Lock Plan records, the Delivery Load upload stores the current source-25 booking key list with its source revision timestamp, allowing the narrow lookup without re-uploading Lock Plan Details. Future V106 Lock Plan uploads include a compact booking index automatically. The SQL function checks the current revision before using the legacy snapshot; if the old Lock Plan source was subsequently replaced using an earlier dashboard version, the Event Detail-only lookup is unavailable until a current Delivery Load or Lock Plan upload. An absent source-25 row also prevents the narrow lookup. If necessary, first refresh the dashboard, then re-upload the current Delivery Load file. Uncompressed Lock Plan records use their actual event booking keys directly. No workbook records are bundled in the package.

### What you need to do (V105 → V106)

| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Run v106_event_program_type.sql once in Supabase SQL Editor |
| Edge Function | No change |
| config.js | No change |
| Previously uploaded data | No change, except re-upload latest Delivery Load file with Program type |
| Viewer permissions | No changes |

1. In Supabase SQL Editor, open and run **v106_event_program_type.sql** once. It uses a transaction and checks existing V102 source protection and RLS. Do not run any historical SQL files again. This creates only the restricted read-only function; it does not modify existing tables, source records, role grants on tables, or RLS policies.
2. Replace index.html in the existing GitHub Pages repository and press Ctrl+F5.
3. As Admin, go to Data Management → Load, re-upload the full current Delivery Load workbook with the Program type column. Do not upload the small sample in place of production data.
4. Open Lock Plan Details → Event Detail. Check the Program type column/filter with an Admin and an authorized Event Detail-only viewer. Old dashboards and existing records keep working even if the new SQL has not been installed; viewers without Delivery Load permission will not get Program type until it is installed and the source is re-uploaded.

Rollback: restore V105 index.html. All existing data remains usable. The narrow RPC need not be called by the old frontend; it can be removed by the database owner if no longer required. No need to drop any existing source or policy.

### Validation

- Independently decoded the attached XLSB sample: Data sheet has 19 headings, including Booking (A) and Program type (S); four sample bookings, one Solid and three YD. Ran importer and join/filter JavaScript against these cached values with a simulated SheetJS interface. Verified original eight required Delivery Load fields remain identical, old 18-column layout remains accepted, exact numeric/text booking match, START/END duplication behavior, first-match duplicate handling, missing values, single/multi-select and balance combinations, 23-column table, filtered CSV and unaffected Board filtering/export.
- Simulated Supabase calls verified Event Detail-only viewers do not query row 33, the narrow RPC is requested only for eligible users without Load permission, RPC failure does not block normal rendering, and the two source indexes survive the existing compression wrapper. Unrelated source writes remain unchanged.
- JavaScript syntax and ZIP integrity tested. SQL was reviewed but not executed against PostgreSQL/Supabase; live deployment, browser rendering, and real SheetJS processing were not tested. Existing V102 protections are not altered.

---

# Historical V105 — Textile Planning Dashboard: System & Update Guide

## Historical update — V104 → V105: Delivery Load Program type

Only Converter Studio → Delivery Load changes. Upload all three workbooks:

| Upload | File name | Sheet |
|---|---|---|
| 01 | 01. FABRIC DELIVERY PLAN FOR CP | MAINDATA (header row 3) |
| 02 | Lock Plan Details | Data (header row 1) |
| 03 | General Information & Planning | General Info (header row 1) |

Upload 03 reads only Column A (OrderNo / booking number) and Column AD (Program type). The source sheet and headers are validated. Booking numbers are matched using the existing case-insensitive, trimmed booking key; numeric and text representations such as 270655 match. If multiple records have the same key, use the first source row (first-match lookup behavior). Matching is exact, not a partial booking-number search. Unmatched bookings and blank or unrecognized program types default to Solid.

The new output column S, **Program type**, is appended after D-Bal. Columns A–R, all filters, quantities, dates, Block handling, preview, and existing calculation rules remain as in V104. The output Data worksheet has 19 columns, in both XLSX and XLSB formats. Program type is text, not a quantity. The exact requested formula semantics are reproduced as case-insensitive substring checks (on the source AD value):

```excel
=IF(AND(ISNUMBER(SEARCH("Solid",AD2)),ISNUMBER(SEARCH("YD",AD2))),"Solid + YD",IF(ISNUMBER(SEARCH("YD",AD2)),"YD","Solid"))
```

| Example source value | Output |
|---|---|
| SOLID | Solid |
| YD (BODY+RIB) | YD |
| YD (BODY) | YD |
| Solid + YD (or YD + Solid) | Solid + YD |
| No booking match / blank / neither keyword | Solid |

All three inputs remain browser-memory-only, as before. Upload 03 requires both existing Delivery Load upload permissions (01 and 02), so existing fully authorized converter users need no permission changes. Existing Download permission is still required for export. No new permission keys, database writes, SQL migrations, or Edge Function changes are introduced.

The existing Load → Delivery dashboard still imports its eight required columns by heading; the new Program type field is for the output file only and is not added to the dashboard database or filters.

### Validation

- Read the real General Information & Planning sample (six populated booking rows) and the previously supplied Fabric Delivery Plan. Using actual cached cell values and simulated SheetJS worker interfaces: nine eligible Fabric Delivery Plan rows, six Solid and three YD; all original 18 fields and aggregate results unchanged compared with V104 using identical lock inputs. Checked Solid + YD, mixed case, blank, missing match, number/text keys, duplicate first-match, and invalid header handling.
- Simulated DOM tested 3-source readiness, preview values, both 19-column export configurations, unchanged number/date formatting, permissions and clearing on revocation. JavaScript syntax and ZIP integrity verified. Browser launch was unavailable; real SheetJS browser serialization and live Supabase deployment were not tested.
- No source workbook data is bundled in the ZIP. Other executable files are unchanged byte-for-byte.

### What you need to do (V104 → V105)

| Component | Action |
|---|---|
| index.html | No change |
| converter_studio.html | Replace |
| SQL migration | Not required |
| Edge Function | No change |
| config.js | No change |
| Previously uploaded data | No change |
| Viewer permissions | No change |
| Delivery Load output | Generate a new file using all three sources when needed |

Replace converter_studio.html in the existing GitHub Pages folder and press Ctrl+F5. Open Converter Studio → Delivery Load, select all three files, then download the output. If upgrading from earlier than V104, follow relevant historical setup steps below. Do not rerun old SQL migrations. Rollback: restore V104 converter_studio.html.

---

# Historical V104 — Textile Planning Dashboard: System & Update Guide

## Historical update — V103 → V104: Delivery Load expanded output

Only the embedded Delivery Load converter changes. The output follows the supplied `Delivery Load(1).xlsb` template with 18 columns in this exact order. All extra fields are read from MAINDATA, header row 3, in `01. FABRIC DELIVERY PLAN FOR CP`.

| Output column | Heading | Source |
|---|---|---|
| A | Booking | A |
| B | Floor | B |
| C | Buyer | E |
| D | PMC | T |
| E | BOOKING | AQ (new) |
| F | DELIVERED | AR (new) |
| G | Delivery Bal. | AS |
| H | Delivery Start Date | Lock Plan E / MAINDATA O |
| I | Delivery End Date | Lock Plan F / MAINDATA P |
| J | Date Type | Existing Locked / T&A logic |
| K | Slow Moving | AO (new) |
| L | RFD | AP (new) |
| M | K-REQ | AA (new) |
| N | KNIT | AB (new) |
| O | K-BAL | AC (new) |
| P | GREY REQ | AF (new) |
| Q | Dyeing | AK (new) |
| R | D-Bal | AL (new) |

Additional source headers are validated to prevent accidental extraction from the wrong columns. All quantities are read as numeric values with existing quantity parsing; blanks/invalid values remain blank, zero and negative values are preserved. Output formatting shows quantities to two decimal places without rounding stored values. Both date columns H/I retain dd-mmm-yyyy formatting. One output row per eligible source row; exact booking matching, Urgent status, Locked/T&A date priority and Block handling are unchanged. Preview, XLSX/XLSB download, local browser processing, permissions and all other tools are retained.

The existing V103 dashboard reads its eight required fields by heading, so the new output is compatible. The dashboard does not store or display the ten additional fields in this release; this is a converter-only change. Old eight-column output remains accepted.

### Validation
Read the attached XLSB template and actual demo MAINDATA headers. Executed original and revised JavaScript worker extraction and conversion logic in Node using actual cached workbook cell values with simulated SheetJS interfaces. Nine eligible rows, 6,815.377002 kg delivery balance, one Locked and eight T&A; all eight previous values per row and all 90 newly extracted values match the source/previous result. Signed quantities, zeros, blanks and numeric strings checked. Preview column count and both export configurations (18 columns, dates in H/I, quantity formats, Data worksheet) verified using a mock serializer; actual browser XLSX/XLSB serialization not tested. V103 importer returned identical records from both layouts. No live Supabase test. All unrelated executable files unchanged.

### Deployment
Replace `converter_studio.html` only, then Ctrl+F5. No new SQL, Edge Function, config, permission or data changes. Generate a new Delivery Load file when the extra columns are needed. For first-time Load dashboard setup, follow the historical V102 section. Do not rerun older migrations. Rollback: restore V103 converter_studio.html.

---

# Historical V103 — Textile Planning Dashboard: System & Update Guide

## Historical update — V102 → V103: Delivery Load presentation

- Load → Delivery only. The new **Fabric Delivery Load — Locked & To be Locked** buyer table shows five consecutive calendar months starting with the selected Till Date month, in kg. Each month has a combined total, separate Locked and To be Locked totals, and one row per buyer with two data-bar cells. All buyer rows are included. The table follows Floor, Buyer, PMC, Booking No. and Till Date filters. Chart Month continues to control only the two charts, not this table or the existing cards/details. This preserves the V102 four-month calculations, including Beyond 4 months and Unscheduled, while matching the five-month screenshot for the new table. The fifth month is a subset of Beyond 4 months; do not add it again to source balance. Numbers are calculated with full precision and rounded for display only. Source buyer names are preserved.
- Buyer-wise and PMC-wise charts use paired vertical bars: Locked + T&A in one stack, and Overall (= Locked + T&A) in an adjacent separate stack. The Overall bar is a comparison, not an additional load. Ton values, navy/light blue/grey palette, value labels when space allows, chart data and full screen retained. For readability the charts occupy full-width rows; no buyers or PMCs omitted. Mixed signed values stack according to Chart.js positive/negative conventions, while Overall remains the algebraic sum.
- Chart Month moved to the first position of the main filter area. Four-month chart selection semantics and date reset remain unchanged.
- Management View now includes the buyer table as well as the existing cards, reconciliation and both charts; excludes order details. The new table has its own Copy Image button; if clipboard access is blocked, a PNG download is attempted instead. Capture expands the full matrix rather than just the visible horizontal scroll area. Actual html2canvas image fidelity and clipboard permissions depend on the deployed browser.
- Actual sample on 14 Dec 2026: 1129 source rows, 24 buyers. Monthly combined kg (rounded): Dec 863,332; Jan 1,311,056; Feb 668,448; Mar 147,919; Apr 24,588. April Locked 0, To be Locked 24,588. Existing four-month total remains 2,990,755.793949 kg.
- Tests: JS syntax passed; independent Python calendar calculation matched all five table totals using supplied XLSB data; Chromium with simulated SheetJS, Chart.js, Supabase and html2canvas passed filter position, chart stack configuration and sum equality, month selection, buyer filtering, Till Date rollover, Management View clone, PNG fallback event, and no page errors. No real Chart.js render, actual html2canvas capture, clipboard, or live Supabase deployment tested. Only index.html and documentation changed.

### Deployment

Replace index.html, refresh Ctrl+F5. No new SQL, Edge Function deployment, configuration changes, permission changes or data re-upload required if V102 is already installed. If upgrading directly from V101 or earlier, complete the historical V102 source setup below first (one-time SQL and manage-users redeployment). V97 migration remains deferred as previously instructed. Rollback: replace index.html with V102; leave row 33 and its existing protection intact.

---

# Historical V102 — Textile Planning Dashboard: System & Update Guide

## Historical update — V101 → V102: Load → Delivery

New independent menu, Delivery Load source (dashboard_data row 33), and explicit `load_delivery` Viewer permission. Existing KPI Delivery dashboard is unchanged. Upload is Admin-only via Data Management → Load; source is loaded together with existing authorized data for fast navigation. No demo production records are embedded in the package. The Converter Studio output from V101 is unchanged.

### Deployment (one-time setup)

1. Run **v102_delivery_load_security.sql** only in the existing Supabase SQL Editor, before uploading Delivery Load. Review the SQL; it installs restrictive policies exclusively for row 33 and a readiness RPC, within a transaction with a five-second lock timeout. No existing records, user assignments, or existing source policies are removed. It requires the already verified RLS on dashboard_data and profiles and relies on the existing Admin upload helper. Do not run historical SQL or V97 security hardening (previously deferred). If the database has an additional source-ID CHECK constraint excluding 33, upload will fail; do not drop it blindly; inspect the constraint first. SQL has not been run against live Supabase. The browser refuses to publish if the readiness RPC is missing or fails. No full staging/backup workflow is required by the software itself; a recoverable backup is recommended before any production DDL. If SQL is skipped, do not publish the new data; existing menus remain usable.
2. Replace index.html. Keep converter_studio.html and config.js unchanged. Redeploy `supabase/functions/manage-users/index.ts` for new Viewer permission support. Do not use service-role keys in the browser.
3. Ctrl+F5. Sign in as Admin, go to Data Management → Load, select `Delivery Load.xlsb` (or .xlsx output from the converter), and click Upload / Replace. Only the new source is replaced. Required worksheet Data, eight V101 output columns; 30 MB limit. Confirm source count and data totals. File is processed locally before authorized upload.
4. In User Management assign **Load → Delivery** to the appropriate Viewer accounts (default false). Existing Viewer permissions are unchanged. The new menu is accessible automatically to Admin. The policy additionally enforces access on direct database requests to row 33. Test permitted and unpermitted Viewer accounts. This does not solve the previously audited access weaknesses for older sources or excessive grants.

### Calculation policy

- Till Date defaults to current Dhaka date and is selectable. Four calendar months beginning with that date's month, matching the supplied Lock Plan Load template. Calendar days (not working days): effective start = max(Till Date, Delivery Start Date), inclusive days = End Date − effective start + 1. If End Date is earlier than Till Date, use one day at Till Date. Req/Day = Delivery Balance / inclusive days. Monthly allocation is the intersection of the effective date interval and each calendar month multiplied by Req/Day. Same-day records receive full balance on that day.
- Normalize Lock / Locked to Locked; T&A unchanged. Both locked and T&A amounts are allocated independently, with full numeric precision. Missing/invalid dates or Start > End are not fabricated: show full balance in Unscheduled and blank Diff/Req/Day. Balances beyond the four displayed months are in Beyond 4 months, including any 2030 Block dates. Preserve signed amounts and source rows, including repeated booking numbers; unique booking count is separately shown. Unknown Date Type or missing/invalid numeric quantity is rejected to prevent silent misclassification. Dates use Excel serials or ISO / D-M-YYYY text.
- Five template cards: Total Load (four-month scheduled sum), Lock Plan Load, Yet to Lock Load, Running Month Lock Load, Next Month Lock Load. The reconciliation note gives full source balance, beyond horizon, and unscheduled amounts. Total source balance = scheduled + beyond + unscheduled. Cards show Ton; order details and CSV use kg. No rounded intermediate calculations.
- Filters: Till Date, Floor, Buyer, PMC, Booking No.; cascading searchable multi-select, bottom-left Apply. Shared chart month slicer selects any of four months for both Buyer and PMC charts (Locked, T&A, Overall), without changing cards or detail table. No top-N truncation. Management View contains the cards and charts, plus reconciliation note; no order table. Standard chart data/full-screen and image copy controls retained. Detail table includes PMC (also in the source), four Locked and four T&A month columns, Beyond 4 months and Unscheduled; totals include all filtered rows, pagination 50 rows. CSV includes full precision and date issues, with spreadsheet text formula-injection mitigation.
- Historical Till Date is a scenario using the latest uploaded remaining balance; it does not reconstruct historic snapshots.

### Verified sample (Till Date 14 Dec 2026)

Actual supplied Delivery Load.xlsb: 1,129 rows / 1,129 unique bookings, 655 Locked, 474 T&A. Full source balance 3,047,405.291705 kg. Dec–Mar scheduled 2,990,755.793949 kg; Locked 1,637,997.126591 kg; T&A 1,352,758.667358 kg. December Locked 521,040.314913 kg; January Locked 797,227.135787 kg. Beyond horizon 56,577.497756 kg; unscheduled 72 kg (2 rows). Totals reconcile before rounding.

### What you need to do

| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change from V101 |
| SQL | Run new v102_delivery_load_security.sql once before upload; do not rerun old migrations |
| Edge Function | Redeploy manage-users for new Viewer permission |
| config.js | No change |
| Previously uploaded data | No change |
| Delivery Load source | Upload through Data Management → Load |
| Viewer permissions | Assign new Load → Delivery permission only where needed |

Validation: parsed real source data using pyxlsb and passed same grid through browser JS with mock SheetJS, Chart.js and Supabase services. Isolated Chromium tested cards, totals, filters, slicer, pagination, management view without table, CSV download, Admin upload control and Viewer menu visibility. JS syntax and ZIP integrity checked. Real CDN chart rendering, live XLSB upload and live SQL/Edge Function deployment not tested. Verify the new menu after deployment. Rollback: restore V101 index.html and Edge Function (if desired). Leave row 33 and its security policies intact to preserve data confidentiality; rollback of website does not require deleting data or policies.

---

# Historical V101 — Textile Planning Dashboard: System & Update Guide

## Historical update — V100 → V101: Delivery Load output correction

Only the embedded Delivery Load converter is revised to follow the supplied `Delivery Load(2).xlsx` template. Production Data Consolidation, Close Order GMT & Delivery Status, index.html, database policies, permissions and Edge Function remain unchanged.

### Corrected output

`Delivery Load.xlsx` or `.xlsb`, worksheet `Data`, row 1: Booking, Floor, Buyer, PMC, Delivery Bal., Delivery Start Date, Delivery End Date, Date Type. Columns F and G are numeric Excel dates formatted dd-mmm-yyyy; E retains full numeric precision with two-decimal display. No template instruction rows are exported. Each qualifying Urgent source row produces exactly one output row with both dates, even when dates coincide. Delivery balance is included once. Duplicate eligible source rows are retained as before; no additional booking aggregation or filtering is introduced.

The previous source mappings, Urgent filter, complete booking match including suffixes, Block behavior (both dates 01-Dec-2030), individual T&A fallback and conflicting-lock-duplicate validation remain unchanged. If either endpoint is supplied by Lock Plan (including Block), the single Date Type is Locked; otherwise T&A. This includes mixed Locked/T&A pairs, with the missing locked endpoint using its corresponding O or P fallback. Missing dates/quantities remain blank. Preview search does not restrict download. KPI counts now represent output rows (Locked vs T&A), not separate date events; Missing dates counts individual missing endpoints.

### What you need to do

| Component | Action |
|---|---|
| index.html | No change from V100 |
| converter_studio.html | Replace; Ctrl+F5 |
| SQL migration | Not required; do not rerun historical SQL |
| Edge Function | No change from V100 |
| config.js | No change |
| Previously uploaded data | No change |
| Existing permissions | No change |

If upgrading directly from V99 or earlier, follow the historical V100 deployment instructions too (replace index.html and deploy V100 manage-users for new Viewer permissions). Rollback from V101: restore V100 converter_studio.html. V97 security migration remains deferred; no database changes are required.

### Validation and limitations

Inspected corrected template headers and source rules. Tested actual source workbook cell values using the revised JS functions: 9 eligible rows / 9 unique bookings, 1 Locked and 8 T&A output rows, 6,815.377002 kg total (no repeated balance), 8 columns. Synthetic cases cover Block, partial lock, blank dates/quantity, zero and negative balances, suffix matching, conflicting lock rows. Node tests with mocked DOM/SheetJS verify the preview, both export writer configurations, F/G date formats and download permission guard. These are logic and configuration tests, not real browser workbook serialization or live Supabase tests. Other two embedded converter documents are unchanged. Verify actual downloads on your deployed site before operational use.

---

# Historical V100 — Textile Planning Dashboard: System & Update Guide

## Historical update — V99 → V100: Delivery Load converter (output layout superseded by V101)

New Converter Studio tool **Delivery Load**, alongside the existing Production Data Consolidation and Close Order GMT & Delivery Status tools. Existing embedded converters remain byte-for-byte unchanged. Browser-only session memory, sandboxed iframe, Web Worker and restricted network policy are inherited. No workbook data is uploaded to Supabase. Original source workbooks are not included in the release.

### Source and output rules

- Upload 01: `01. FABRIC DELIVERY PLAN FOR CP.xlsx`, MAINDATA, header row 3. Keep only AT = Urgent (case-insensitive, trimmed). A Booking, B Floor, E Buyer (Customer), T PMC, AS Delivery Bal. (kg), O/P T&A Start/End. No balance cutoff: zero and negative balances are retained, missing numeric values blank. Uses saved Excel cell values; does not recalculate formulas or external links.
- Upload 02: `Lock Plan Details.xlsb`, Data, header row 1. A Booking No., E Start, F End. Match entire booking ID, preserving Add/Drop suffixes. If either lock date is Block, set both dates to 01-Dec-2030 and both Date Type values to Locked. Otherwise a valid locked date overrides its corresponding T&A date; a missing or non-date lock value falls back to O/P individually. Missing dates remain blank. Conflicting duplicate lock dates for relevant bookings stop the conversion with a notice.
- Output `Delivery Load.xlsx` or `.xlsb`, sheet `Data`, row 1 exactly: Booking, Floor, Buyer, PMC, Delivery Bal., Delivery Date, Date Type. Dates are Excel dates, formatted dd-mmm-yyyy; full numeric precision retained. No extra columns or template instruction rows.
- **Interpretation requiring user verification:** template has only one Delivery Date column but calls for both Start and End. Output two rows per source booking row, Start then End, even if same date. Full booking balance repeats on both rows; these are two event records, NOT additive daily load. Summary balance counts each original source row once. No splitting or spreading across dates was specified or implemented. Date Type is Locked or T&A; missing fallback dates are blank. Preview search does not restrict download.
- Sample sources: 26 main rows with booking IDs; 9 Urgent, 13 lock rows, 1 matched Urgent booking; 18 output date rows (2 Locked, 16 T&A), 6,815.377002 kg source balance. Block logic verified on synthetic data because demo Block booking is not Urgent.

### Permissions

Admin receives all new permissions automatically. Existing Viewer permissions remain unchanged. To grant the new converter, enable Converter Studio Access and the three new permissions under **Converter Studio — Delivery Load**: `converter_load_upload_01`, `converter_load_upload_02`, `converter_load_download`. Both upload permissions and download permission required for export. Redeploy `manage-users` Edge Function to allow saving the new keys. No schema changes. Existing SQL migrations are retained but deferred and not required.

### What you need to do

| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | Replace |
| SQL migration | Not required; do not rerun historical SQL |
| Edge Function | Redeploy manage-users for new Viewer permissions |
| config.js | No change |
| Previously uploaded data | No change |
| Existing permissions | Retained; explicitly grant new tool permissions if needed |

Hard refresh Ctrl+F5. Rollback: restore V99 index.html, converter_studio.html and manage-users source; note any new permission keys may be ignored by older Edge Function. No live database changes made. V97 security rollout remains deferred as requested.

### Validation and limitations

Read both actual workbooks and output template; tested extraction logic against actual extracted source values using mocked SheetJS, individual fallback, Block, negative and zero quantities, suffix match and missing dates. JavaScript syntax passed; existing converter documents unchanged. Browser end-to-end attempt blocked by environment policy (local HTTP navigation blocked). Real browser XLSX/XLSB decoding, writing, downloads, permission relay and Supabase deployment not verified. Test new converter with demo files after deployment before operational use. The new permissions are UI action controls, not a mechanism to stop someone from independently processing their own local files.

---

# Historical V99 system and update guide

## Historical update — V98 → V99

Sales Update → Order Wise Status only: replace the eight large cards with a compact nine-card summary strip matching Lock Plan Event Detail. Preserve the seven balance metrics in their previous order (Delivery Balance, Dye Balance, Knit Balance, Yarn Balance, RFD, NRFD, WIP), show distinct order-colour count separately, and show unique Orders last. Quantities are whole kg, not Ton, to match the existing order table; signed unrounded values remain the calculation basis. Summary includes all filtered records across every page, not just checked rows. Missing quantities display a dash. All source rows and CSV exports remain unchanged.

Add one checkbox column, Select visible, selected count, Highlight Selected, Meeting Zoom and Clear. Select visible applies to the current page (25/50/100); the partial-selection checkbox is indeterminate. Checked rows receive the existing Event Detail meeting highlight; Highlight Selected toggles dimming of unselected rows. Meeting Zoom opens a large read-only table of only checked orders, using the same 13 data columns, excluding the three action-button columns. Close by X, Escape or background click. Clear removes selection and focus. Selection resets on pagination, page size change, filter application or page re-render. Existing pagination is retained in a compact footer below the table. OTT, Details and Colour Details keep original permissions and data mappings. No changes to Sales Dashboard, Balance filter, Lock Plan Details or other menus. Empty filtered results retain the compact summary (zero counts and unavailable quantity dashes) and disabled selection controls. Dark mode order-number contrast is adjusted only in this table. No new SQL or security changes.

### What you need to do

| Component | Action |
|---|---|
| `index.html` | Replace, Ctrl+F5 |
| `converter_studio.html` | No change |
| SQL migration | Not required |
| Edge Function | No change |
| `config.js` | No change |
| Previously uploaded data | No change / no re-upload |
| User permissions | No change |

V97 security SQL remains in the package, but is not required for this update and the deferred rollout stays deferred. Do not rerun historical SQL. Rollback: restore V98 index.html. Keep the deployed config.js.

### Validation

Node syntax checks passed for both inline scripts. Isolated Chromium tests with mocked external services used all 685 colour records from the supplied Sales-3 workbook (316 unique orders). Filter selections, both existing CSV download actions, all nine summary totals, individual and select-visible checkboxes, indeterminate state, selected highlights, meeting zoom content and Escape, Clear, page change and size change, empty results, Sales Dashboard isolation, three original popup openings and explicit Viewer permission restrictions passed; no page errors. Desktop and narrower light/dark layouts inspected, compact summary fits in one desktop row. Live Supabase, actual external library behavior and real CSV serialization not retested. Dedicated guides and other supporting files unchanged.

---

# Historical V98 system and update guide

## Historical update — V97 → V98

Sales Update → Order Wise Status: add only the searchable **Balance** multi-select immediately before OrderNo (after the existing categorical filters). Options: Del. Bal, NRFD, WIP, Knit Bal and Dye Bal. Each option requires the corresponding unrounded signed order total to be strictly greater than zero. Totals are calculated from colour records remaining after the existing Floor, RMG Unit, PMC, Buyer, Fabric Type and Color filters. Orders matching any selected option qualify (OR). All five selected still requires at least one positive balance; clear all and Apply or Reset all to remove the restriction. All five options remain available. OrderNo options cascade from the qualifying orders. Keep all otherwise-matching colour rows of each qualifying order; do not discard negative or zero colour-level balances from those orders. Existing cards, table, pagination, popups and both CSV exports follow the filtered data. No layout, column, permission, upload, chart or other menu changes. Sales Dashboard ignores the Balance selection; the selection is retained for Order Wise Status until reset or reload by the existing Sales data lifecycle.

### V98 deployment (historical)

| Component | Action |
|---|---|
| `index.html` | Replace, then Ctrl+F5 |
| `converter_studio.html` | No change |
| SQL migration | None required; prior V97 SQL remains optional/pending, not part of this update |
| Edge Function | No change |
| `config.js` | No change |
| Previously uploaded data | No change; no re-upload |
| User permissions | No change |

The previous V97 SQL file is retained for reference. As requested, the backup/staging and database security rollout are deferred; this filter works without SQL. Previously identified database-level risks remain if the migration has not been applied. Do not run historical SQL as part of V98. Rollback of this UI-only release: restore V97 index.html.

### Validation

Both inline scripts passed Node syntax checks. Isolated Chromium tests of the actual HTML with mocked external services used 685 records (316 orders) parsed from the supplied Sales-3 workbook. Five individual filters, multiple selections, all selected, clear/reset, both CSV download actions, hide filters, Sales Dashboard isolation and signed-order aggregation with synthetic mixed balances passed. The browser had no page errors. Live Supabase and real SheetJS CSV serialization were not tested. Supporting files are unchanged except the consolidated guide and README.



## Historical V97 update — V96 → V97

### Event Detail: Balance filter

Lock Plan Details → Event Detail now contains a searchable, single/multiple selection **Balance** dropdown immediately before Actual. Its five fixed options match the existing raw fields: Del. Bal (`DeliveryBal`), NRFD (`NRFD`), WIP (`WIP`), Knit Bal (`KnitBal`), Dye Bal (`DyeBal`). A selected field must have a finite numeric value strictly greater than zero. The existing numeric parser supports numeric strings with comma separators; blanks, invalid values, zeros and negative quantities do not qualify. Multiple selections use OR (any selected positive balance); all five selected still requires at least one positive balance. Clear all checkboxes and Apply, or Reset all, to remove the balance restriction. This is intentionally different from the other pickers' select-all shortcut, which clears their categorical filters. All five Balance choices remain visible even when they have no matching rows. Date filters apply first, then Balance, followed by the existing downstream cascading filters. Other selected criteria continue to combine with AND. The Event Detail table, unique-booking summary, Export CSV and Details CSV use the same filtered result. Board does not use Balance. The original quantities, event merging and popup data are unchanged.

### Targeted database security hardening (one-time SQL)

`v97_security_hardening.sql` addresses the verified V96 audit (three tables, enabled RLS, broad authenticated read policy and current Sales source ID 32). It removes all table-level privileges for anon and PUBLIC, removes TRUNCATE/REFERENCES/TRIGGER from authenticated, preserves existing normal authenticated grants and RLS policies, and adds a RESTRICTIVE SELECT policy on dashboard_data row 32 using the existing `v89_sales_can_read()` helper. Active admins and active viewers with sales_dashboard, sales_orders or upload_sales_update retain Sales read access. Sales publication stays Admin-only in the shared source; the V89 legacy snapshot policies remain unchanged. No data deletion, profile updates, new roles or Edge Function changes. The SQL runs in one transaction with a five-second DDL lock timeout and checks expected effective grants before commit. Repeatable for the audited schema. Do not rerun historical migrations.

**Scope limitation:** this is an incremental security update, not full department-level isolation. Other source rows retain the existing active-user read policy because shared Overview, OTT, Lock Plan, Details popups and legacy row 1 need a separate dependency audit. This release does not add MFA, change password/session settings, upgrade SheetJS, change CDN dependencies, enforce export controls, or test secret keys. No claim of complete security is made. Revoking table-level privileges does not independently audit column-level grants, other inherited roles, exposed views/RPCs, or public signup. Keep RLS enabled; use strong individual passwords, account MFA for GitHub and Supabase admins, disable public signup if not needed, and verify backups.

### What you need to do (from V96)

| Component | Action |
|---|---|
| `index.html` | Replace in GitHub Pages, then Ctrl+F5 |
| `converter_studio.html` | No change |
| SQL migration | Run only `v97_security_hardening.sql` once, after backup and staging test |
| Edge Function | No change |
| `config.js` | No change; ensure only publishable/anon key is in browser |
| Previously uploaded data | No change; no re-upload |
| User permissions | No changes to existing assignments |

Recommended rollout: back up database and existing site; run migration on staging with the same policy schema and representative permissions. Use an admin, a Sales-enabled viewer, a viewer without Sales permission, an uploader and an inactive account to verify access. Verify both dashboard and converter login/operation, normal upload and User Management, Sales and non-Sales menu behavior. Then run the new SQL in the production Supabase SQL Editor as database administrator during a low-traffic period. Deploy index.html independently (the filter works without SQL). If SQL reports a failure, stop and inspect; the transaction will not commit. If Sales access unexpectedly fails after successful deployment, investigate the user's existing profile flags and existing helper, not broadening all read permissions. Emergency rollback of the new Sales policy only (after confirming impact): `DROP POLICY IF EXISTS "v97 sales source read guard" ON public.dashboard_data;` This temporarily restores the prior Sales read exposure; do not restore unnecessary anonymous/TRUNCATE grants. Reverting index.html is independent. The historical SQL files are for reference only.

### Verify after SQL deployment

Run the read-only queries in Supabase SQL Editor:

```sql
SELECT t.tablename,r.role_name,
       has_table_privilege(r.role_name,format('%I.%I',t.schemaname,t.tablename),'SELECT') AS can_select,
       has_table_privilege(r.role_name,format('%I.%I',t.schemaname,t.tablename),'TRUNCATE') AS can_truncate
FROM pg_tables t CROSS JOIN (VALUES ('anon'),('authenticated')) r(role_name)
WHERE t.schemaname='public' ORDER BY t.tablename,r.role_name;

SELECT tablename, policyname, permissive, roles, cmd, qual
FROM pg_policies WHERE schemaname='public' AND policyname='v97 sales source read guard';
```

Expected: anon SELECT and TRUNCATE false on all three tables; authenticated SELECT true and TRUNCATE false on all three. New Sales guard is RESTRICTIVE for authenticated SELECT. These grants/policy checks do not replace tests with real access tokens. Test actual read access for a Sales-enabled and a non-Sales Viewer: the authorized user can see row 32; the unauthorized user cannot retrieve row 32 from the API even if the user bypasses the menu. Existing authorized functions must still work; unauthorized upload/delete should remain blocked. Verify backup availability before running this migration.

### V97 verification

Node syntax tests passed for both inline scripts. Isolated Chromium tests of the actual dashboard HTML with mocked external Chart.js/Supabase/SheetJS services and synthetic event data passed: position before Actual, all five individual filters, OR selections, Select All semantics, clear, downstream Actual, date limits, unique booking totals, both CSV downloads, no matching rows, reset, Board exclusion, no page errors. These tests do not establish real SheetJS export compatibility or live DB security. SQL was reviewed against the provided live policy/function definitions and PostgreSQL/Supabase documentation, but no PostgreSQL execution or live Supabase testing was available. ZIP integrity and unchanged files were verified. Future security work must preserve existing menu dependencies while isolating source data, particularly legacy source 1.

## Historical V96 update — V95 → V96

Only Converter Studio Policy 01 (Upload 01 / PMC1 Urgent) changes: **Need Issue** is now the eleventh permitted Status. The existing ten statuses remain: Need Dye, Need Finish, PP Booking, Reject, Rejected, replace, Return, RFD, Slow moving, T.Reject. The lookup in Sheet "1" must still identify an Urgent Work Order; only matching main data rows with an allowed status are included. Case-insensitive, trimmed status matching and canonical output labels remain unchanged. The existing 14 output columns, Status Breakdown pills, preview filtering and PMC1_Urgent XLSB/CSV outputs use the revised whitelist. All other policies, permissions, data sources, Close Order converter and main dashboard remain unchanged.

### Historical deployment instructions (V95 to V96 only)

| Component | Action |
|---|---|
| `index.html` | No change |
| `converter_studio.html` | **Replace** |
| SQL migration | Not required |
| Edge Function | No change |
| `config.js` | No change; keep existing |
| Previously uploaded data | No change |
| User permissions | No change |
| PMC1 Urgent output | Regenerate using Upload 01; upload the new output through Data Management if you want Need Issue records in the shared dashboard |

Extract the ZIP, back up the deployed converter, replace `converter_studio.html` in the existing GitHub Pages folder, commit, and hard refresh (Ctrl+F5). Open Converter Studio → Production Data Consolidation → Policy 01, upload the PMC1 source and confirm the 11 status chips. Previously generated files are not retroactively changed. No new database migration is needed. This package assumes the V95 site is already deployed. If upgrading from an earlier version, consult the historical notes below and verify already-applied migrations/permissions; never rerun historical SQL merely because it is included.

## V96 verification

Node syntax checks passed for the embedded production scripts and actual generated Web Worker. Synthetic main-data and lookup rows exercised all ten original statuses, three Need Issue case/whitespace variants, non-urgent work orders and disallowed statuses. All original output rows and 14 headers were unchanged; the three new rows had the canonical Need Issue label and matching counts. The front-end whitelist and worker status map matched. Live XLSB parsing, actual file downloads and the deployed website were not tested in this update.

## Current system overview

- Daily Summary: month/report date and trend filters, working-day and target setup via Data Management, Management View, compact bottom setup note, five main cards and six yellow cards, combined All Dyeing row. Achievement uses combined achieved and plan-to-date quantities for the aggregate. See V79–V84 and V94–V95 history and the dedicated Target Setup guide.
- KPI Board: Overview and departmental dashboards (Delivery, Yarn Dyeing, Knitting, Dyeing, Finishing, Chemical Lab, ETL). Use existing source uploads, filters, chart tools and Management Views. V83–V88 history describes average rules and chart pairing.
- OTT Board: departmental/overall and booking status reporting; existing data sources and filters are retained. See V83 and V88 history.
- Lock Plan Details: Board and Event Detail; the latter has 15 cascading filters (including V97 Balance), unique-booking summary, Details and OTT popups, normal CSV and filtered Details CSV. The latter uses PMC1 Urgent data; bookings with both events are merged as Start&End. See V93–V94 history for exact behavior.
- Sales Update: two submenus, Sales Dashboard and Order Wise Status. Data is loaded with the normal dashboard sources (row 32); daily Admin upload and Update till declaration only in Data Management. Both views show eight balance cards; dashboard has four balance/count charts. Order view retains the separate Details, OTT and Colour Details buttons and whole-kg quantity display. See V89–V92 history, using the V90 shared-source architecture and V91–V92 display revisions as current. The historical V89 dedicated table SQL is not needed for this upgrade. V97 adds a restrictive read policy on row 32 when the new SQL is deployed. Viewer publication remains Admin-only.
- M/C Breakdown, Order Closure Updates, Target Setup, Presentation Mode and Converter Studio: dedicated guides below. These features and their source data remain in the package.
- Data Management and User Management: existing upload and permission controls; keep the deployed Supabase configuration and Edge Function. All searchable dashboard filters use bottom-left Apply (V95).
- Converter Studio: both tools are embedded in `converter_studio.html`. Processing is browser/session-only. Output can be downloaded using existing permitted controls; only a separate authorized Data Management upload publishes data to the shared dashboard.

## Dedicated guides (retained separately)

- [MC_BREAKDOWN_GUIDE.md](MC_BREAKDOWN_GUIDE.md) — Finishing machine breakdown; see the V86 section below for Dyeing machine breakdown.
- [ORDER_CLOSURE_SETUP.md](ORDER_CLOSURE_SETUP.md) — Order Closure Updates.
- [TARGET_SETUP_GUIDE.md](TARGET_SETUP_GUIDE.md) — Monthly Target Setup.
- [CONVERTER_STUDIO_GUIDE.md](CONVERTER_STUDIO_GUIDE.md) — Converter architecture.
- [CONVERTER_USER_PERMISSIONS_GUIDE.md](CONVERTER_USER_PERMISSIONS_GUIDE.md) — Converter permissions.
- [CLOSE_ORDER_CONVERTER_GUIDE.md](CLOSE_ORDER_CONVERTER_GUIDE.md) — Close Order conversion tool.
- [UPLOAD10_FAST_SCAN_GUIDE.md](UPLOAD10_FAST_SCAN_GUIDE.md) — Column Extractor.
- [PRESENTATION_MODE_GUIDE.md](PRESENTATION_MODE_GUIDE.md) — Presentation controls.

## Historical system documentation — V69 to V95

The following sections preserve prior update guides and earlier README system notes. They are **historical reference**, not instructions to repeat deployment steps. Later revisions take precedence over older descriptions. In particular, the V90 shared sales source replaces the V89 dedicated-table approach, V91–V92 revise the sales view, V95 changes Apply placement and V96 updates the Policy 01 whitelist. Old test results describe the versions tested, not a new full-system test of V96.

## v69 — Converter Studio

Added a new top-level `Converter Studio` menu.

- all uploaded converter files remain browser/session-only;
- no converter file payload is saved to Supabase or dashboard_data;
- refresh/close clears converter state;
- isolated iframe prevents access to the parent dashboard Supabase client;
- Web Worker + Quick Upload processing retained;
- lightweight binary `.xlsb` export retained;
- future converter tools can be added through `CONVERTER_TOOLS`.

Deployment requires both `index.html` and `converter_studio.html`.
No SQL or Edge Function changes are required.


## v70 — Converter Studio user permissions

Added a dedicated User Management permission group for:
- Converter Studio menu access
- Upload 01 / 02 / 03 / 07 / 08 / 10
- corresponding download permissions
- separate PMC1 Urgent and PMC1 Cleaned Workbook downloads for Upload 01

Converter file data remains session-only and never goes to Supabase.

Deployment:
- replace `index.html`
- replace `converter_studio.html`
- redeploy `manage-users`
- no SQL migration required


## v71 — Upload 10 Fast Sheet Scan

Only Upload 10 / Column Extractor changed.

Before:
- changing sheet parsed the entire selected worksheet.

Now:
- sheet change parses only a lightweight row window (normally ~260 rows);
- enough data is read for header detection, column discovery and 10-row preview;
- visited lightweight sheet windows are cached in the Web Worker;
- revisiting a sheet is essentially immediate;
- full worksheet parsing happens only when Download is clicked;
- only the most recently downloaded full worksheet is cached to control memory;
- rapid sheet selection changes are slightly debounced.

Uploads 01/02/03/07/08, permissions, policies, privacy and Supabase behavior are unchanged.

## v72 — Revised Yarn Dyeing source
- YD_Date: all daily production, twisting, sewing thread (cones), capacity, B/M/D and OTD.
- YD_Date_Buyer: Buyer, Date, Total In house Prod., Sub-Contract  Prod., Total Prod. only.
- Date and buyer source ranges are independent. Blank/all-zero buyer production rows are excluded; valid negative quantities are retained.
- Buyer selection applies only to buyer views and buyer details; overall cards and daily charts always use YD_Date. Buyer View shows total, in-house and subcontract charts. Other daily charts remain date-wise.
- Sewing Thread (Cone) is kept separate from weight quantities.
- Re-upload the revised Yarn Dyeing workbook after replacing index.html. Old daily production columns are not inferred from buyer data. No SQL/Edge Function changes.
- Validation: JavaScript syntax check and isolated tests of actual workbook values (133 daily rows; 697 active buyer/date rows; 12 active buyers); no live Supabase deployment test.

## v73 — Order Closure Updates

New shared dashboard and source row 28, independent menu/upload permissions, original report filters and exports. See ORDER_CLOSURE_SETUP.md for deployment and test scope.

## v74 — Native Order Closure Updates
Order Closure report is inside index.html; upload only through Data Management. Row 28 and permissions unchanged. See ORDER_CLOSURE_SETUP.md for upgrade instructions.

## v75
Adds Close Order GMT & Delivery Status converter as a second isolated tool. See CLOSE_ORDER_CONVERTER_GUIDE.md.

## v76 — Unified Converter Studio
Both conversion tools now reside in `converter_studio.html`. Replace `index.html` and `converter_studio.html`. No separate Close Order converter HTML is required. Backend files are unchanged from v75. See CLOSE_ORDER_CONVERTER_GUIDE.md for upgrade paths.

## v77 — Live Presentation Mode
Added a browser-side presentation overlay to reporting pages in `index.html` only. See `PRESENTATION_MODE_GUIDE.md`. All v76 converter and backend files remain unchanged.

## v78 — Monthly Target Setup
Adds Data Management → Target Setup for monthly Daily Summary targets, automatic working days, local Excel import/export, copy previous month, independent permissions and shared storage source 29. No December values guessed. Deploy index.html, target_setup_permission_migration.sql and manage-users. See TARGET_SETUP_GUIDE.md.


## v79 — Daily Summary achievement-based status
- Achievement = till-date achieved / till-date target × 100. Status uses the unrounded ratio: On Track ≥100%, Watch ≥90% and <100%, Critical <90%; No Data for no actual rows or zero/invalid target.
- Daily Summary working days elapsed are aligned with the selected Report Date, bounded by the existing Days Setup rule. The central Days Setup screen and other dashboards remain unchanged. Approved monthly targets remain fixed.
- The status column displays the achievement percentage; matching top cards and mini cards use the same ratio. CSV includes till-date target and achieved percentage. The Management View uses the same table.
- From v78, replace index.html only. No SQL or Edge Function changes.
- JavaScript syntax and isolated calculation tests passed. Live browser/Supabase deployment not tested.


## v80 — Daily Summary month-end target correction
- The latest available report of a closed month (or a report dated on the last calendar day) uses 100% of the monthly target, not the reduced elapsed-working-day target. Earlier selected dates retain as-of targets.
- Month-end gap = monthly target minus achievement; month-end average required is blank. Actual quantities, approved targets and existing working-day averages remain unchanged.
- Daily Summary only: On Track >=100%, Watch >=80% and <100%, Critical <80%; no actual rows or nonpositive target = No Data. Applies to table, related cards, management view and CSV.
- From v79, replace index.html only. No SQL, Edge Function or converter changes.
- Tested all ten supplied November target/actual examples, threshold boundaries, earlier historical and current-month reports, and month-end with no final-day row using isolated JavaScript tests. Live deployment not tested.


## v81 — Compact Daily Summary status column
- Status badge and Achieved % appear on a single line in the table and its Management View snapshot clone.
- CSS-only change; all calculations and scripts are unchanged from v80.
- Replace index.html only.
- Isolated Chromium layout test: status/percentage aligned and fit in the live table and management snapshot; row height reduced from about 45 px to 30 px. Live deployment and clipboard copying were not tested.


## v82 — M/C Breakdown
See [MC_BREAKDOWN_GUIDE.md](MC_BREAKDOWN_GUIDE.md) for Format 02, capacity/time rules, deployment and test limits.

# v83 — Dashboard Refinements
Upgrade from v82: replace index.html only. Existing SQL, Edge Functions, config and converter_studio.html are unchanged.
- Delivery Overview and Delivery KPI average: include all recorded delivered quantities when a Days Setup rule matches; use declared elapsed days (existing partial-range proration), otherwise retain the old Friday-exclusion fallback for unconfigured months.
- Chart subtitles: average per plotted series with appropriate units. Full-range daily production quantities use matching Days Setup rules; category charts and short trend previews use plotted-point averages. Missing values excluded; valid zeros included in non-buyer time series. Percentage averages are arithmetic means of plotted rates, not recalculated overall weighted rates.
- Overall OTT daily trend: five departmental overall pass/total rates on a common date axis; absent checks are null.
- Quantity-based buyer charts omit buyers with all-zero plotted quantities. True zero-percent OTT with checks remains visible as real performance.
- Finishing Breakdown: shutdown count and nine loss metrics for main machines; 22 charts with floor/type splits, and three all-floor/all-type charts which intentionally ignore floor/type/machine filters while respecting date/month/reason.
- Center and middle-align table cells in index.html (including the Order Closure shadow DOM).
Validation: Node syntax and isolated helper/renderer tests passed; live browser Chart.js rendering, Supabase and copied snapshots not tested.

---

# v84 — Completed Working Day Fix

Upgrade from v83: replace index.html only. No SQL migration, Edge Function, converter or source upload changes.

- Days Setup counts completed calendar days through yesterday in Asia/Dhaka, less Days Adjust, capped at Days Consider (minimum zero).
- Daily Summary uses its selected Report Date inclusively, applying Days Adjust once, independent of the running-month clock cap. Past-month final-report target remains the full monthly target, and previous past-month working-day policy is retained.
- Configured KPI and Delivery daily-average date-range proration uses the same completed-day cutoff. Existing fallback policies remain unchanged.
- Example: on 2 December 2026, with zero adjustment, Days Gone = 1. Days Left = 30 for 31 days considered, and 25 for 26 days considered. With a 1 December report date, MTD Avg is that day's quantity and Achieved % is calculated against one day's target.

Validation: JavaScript syntax and isolated tests using the screenshot values and both setup rules passed, including midnight in Bangladesh, future/past months, adjustments, historical report dates, all ten Daily Summary metrics, top-card statuses and KPI/Delivery day counts. Live deployment and browser rendering not tested. The screenshots alone do not identify why the prior live Daily Summary returned zero days with the displayed rules; this update removes its clock-dependent cap for selected reports.

---

# v85 — Dyeing Batch / MC / Day average

Replace index.html only when upgrading from v84.

The Dyeing card and Batch / MC / Day chart subtitle now calculate each series as the sum of the filtered daily buyer-summed values divided by Days Setup's applicable elapsed working days. Uses the existing date range and month rules, including Days Adjust and completed-day cutoff. The named card or chart topic may be selected in Days Setup; broader rules also apply. If no rule matches, the existing recorded-day average is used. The chart points and source data remain unchanged. No changes to SQL, Edge Function, or Converter Studio.

Node syntax checks and isolated calculation tests passed. Live browser and Supabase deployment not tested.

---

# v86 — Dyeing Machine Breakdown

## Upgrade from v85
1. Run `dyeing_breakdown_permission_migration.sql` in Supabase SQL Editor (after v82 migrations).
2. Redeploy `supabase/functions/manage-users/index.ts`.
3. Replace GitHub `index.html`; commit and Ctrl+F5.
4. Go to Data Management → Source Upload → M/C Breakdown → Dyeing M/C Breakdown. Upload `Dyeing Machine Breakdown.xlsx`.
5. Grant Viewer `Dyeing Breakdown` and/or `Upload Dyeing Breakdown` permissions as appropriate. Admin gets both. No change to Converter Studio, prior data, or existing permissions.

## Source and filters
- `Summary_=or >500kg MC`: daily loss kg and minutes for machines ≥500 kg.
- `Summary_<500 kg MC`: daily loss kg and minutes for machines <500 kg.
- `Loss Reason_=or >500kg MC`: aggregate reasons by floor, ≥500 kg only. It contains no dates. Floor filter applies, but month/date do not; hidden sheets contain unrelated historical summaries and are ignored. When <500 kg alone is selected, reason charts are suppressed with an explanatory message. To enable fully date/category-filtered reason analysis, the source would need Date, Floor, MC capacity/category, Reason, Loss Kg, Loss Time (min) for both categories.
- Month selection sets the date range; supports multiple months, floors and machine categories. Defaults to latest source month. Running month ends yesterday in Bangladesh time. Totals use valid recorded quantities/time. Daily average uses Days Setup (topic Loss Qty) when matched; otherwise distinct source dates. Partial periods prorate the configured completed days as in existing KPI policy. Loss hours are cumulative machine-hours, not calendar hours.
- Reason charts rank Top 10 independently by kg and minutes, combining remaining positive reasons into Others issue. Case/whitespace variants are normalized. Reason totals are not forced to reconcile to daily totals.
- Chart data, fullscreen, average subtitles and presentation mode use existing controls. Export includes filtered daily rows, floor/category summary, grouped top reasons and excluded-cell audit.

## Validation / data quality
Demo covers 153 dates, 918 floor/category rows, EFL, EKL and EFL-Ext (July 1–November 30, 2026). Source errors (#NUM!, #VALUE!, blank/invalid, negative) excluded only from the affected metric. To guard extreme positive daily errors, values exceeding 100× median positive daily value for the same floor/category/metric (at least 5 positives) are flagged and excluded; original values kept in the audit. This is a heuristic, not correction of the original workbook. Review flagged entries and correct/re-upload. Totals are partial when any values are excluded.
- 11 flagged daily-summary cells, 2 flagged reason cells; 13 total. Example: 31-Oct EFL-Ext <500 kg reports 66,712,890 minutes; 1-Nov EFL <500 kg reports -469,247,677.421875 kg.
- Valid full-period daily summary total: 2,095,639.649 kg, 3,902,643.485 minutes (65,044:03 rounded HH:MM).
- ≥500 kg: 1,600,969.829 kg, 20,795:32; <500 kg: 494,669.820 kg, 44,248:31.
- 10 chart configurations when large-machine reason data is selected, 8 if only small machines selected. JavaScript syntax and isolated parser/render tests with actual workbook cell values passed. Live Supabase and actual CDN Chart.js / SheetJS export not verified.

## Storage
Source ID 31. Store extracted records only, using existing compression codec. Each upload replaces Dyeing Breakdown only. No raw workbook saved to Supabase. SQL assumes existing dashboard_data ID range permits 31.

---

# v87 — Compact Management Views and Breakdown Filters

Upgrade from v86 by replacing index.html only. Existing database sources, migrations, Edge Functions, Converter Studio, and data uploads are unchanged.

## M/C Breakdown
Both Finishing and Dyeing open on Running Month (first day through yesterday, Asia/Dhaka). Month selection sets the matching start/end date; historical months end on their last calendar day. All clears date/month selection. Reset all returns to the running month and the existing machine defaults; Hide/Show Filters works independently on each Breakdown submenu. Filter and KPI sections no longer inherit chart-panel minimum heights. A running month without uploaded daily data is explicitly identified. The existing reason summary date limitations, machine calculations and exports are unchanged.

## Order Closure Updates
Removed Last 7 days, Last 30 days and Latest month buttons. All dates, manual date range, Drop-pcs toggle and Reset filters are retained. Removed the salutation from the covering note. Added dozen per kg = completed bulk garment pcs / (12 × completed bulk fabric kg), using the same existing Drop-pcs treatment and completed bulk basis as kg per pc. The card, covering note, copied note and Excel summary use this metric. Zero kg returns a dash.

## KPI Management Views only
The normal KPI dashboards and source tables are unchanged. Combined charts are freshly generated from the current filtered data when Management View opens, then included in the existing snapshot-copy process.
- Yarn Dyeing: combine overall, in-house and subcontract production; combine capacity utilization and YD OTD; remove the two detail tables. Buyer View uses buyer-wise production; Date View uses YD_Date.
- Dyeing: remove both detail tables.
- Delivery: combine received/delivered; combine excess without PO/additional delivery; remove both detail tables.
- Knitting: combine three production series; keep share percentages only in the share chart; remove QC Hold, Jhut Cut piece, Conditional Pass and both detail tables.
- Finishing: combine Stenter/Dryer/Compactor production, utilization and refinish into three charts; omit six Brush/Peach charts and the detail table. Existing KPI cards remain.
- Chemical Lab and ETL: remove their date detail tables.

## Verification
Inline JavaScript syntax passed. Isolated Chromium tests using a simulated Chart.js constructor passed for seven Management View panel transformations and dataset counts, retention of the source DOM, Yarn Dyeing buyer-view data, Breakdown date ranges and Hide/Show, and computed filter/summary min-height. Order Closure calculation and narrative tests passed, and the three removed quick filters were confirmed absent. Actual Chart.js merged-image rendering, clipboard copying, Excel export and live Supabase deployment were not exercised.

---

# v88 — Two-column Management Views and Standardized Search Filters
Upgrade from v87: replace index.html only. All data, calculations, permissions, SQL, Edge Function and Converter Studio retained.
- Delivery, Knitting, Finishing, Yarn Dyeing, ETL Management Views: requested chart pairs placed in explicit two-column rows. Combined charts have direct value labels; dense date ranges sample labels to avoid overlap. Delayed Reports is merged into Reports Delivered in ETL. Delivery average rule is omitted from Management View only; buyer-source explanation remains if relevant.
- Finishing and Dyeing M/C Breakdown: Management View with filtered dates, selected floors/machines, KPI cards, chart images, detail tables and source quality notices. Uses existing Copy Image function.
- Standardized searchable multi-select filters: search, Select all checkbox (matching visible options), list, Apply. Existing all/default behavior preserved; Days Setup Select all without search retains wildcard future scope. OTT result/type and Daily Summary month remain single-choice with searchable Apply controls. Order Closure Buyer uses a draft selection and Apply. Date inputs, simple setup controls and Converter Studio file-processing tools are not converted into multi-select filters.
- Validation: Node syntax and isolated Chromium tests passed for the ten chart pairs, unchanged live panel counts, two Breakdown snapshot summaries, search and selection. Chart.js was simulated; live CDN chart rendering, real Supabase deployment and clipboard image copy were not tested. Direct labels can be sampled or omitted if overlapping on dense charts.

---

# V89 — Sales Update (complete deployment package)

## Upgrade from V88
1. Back up the deployed index.html and existing manage-users Edge Function.
2. Run `sales_update_migration.sql` once in the Supabase SQL Editor. This creates a separate, access-controlled daily snapshot table; existing source rows and policies are unchanged.
3. Redeploy `supabase/functions/manage-users/index.ts` to the existing manage-users Edge Function, preserving its environment configuration and secrets.
4. Replace GitHub's `index.html` with the supplied ready-to-deploy file. Keep your existing `config.js`. Hard refresh (Ctrl+F5) after deployment. No installer or separate Sales HTML is needed.
5. In User Management, assign Sales Dashboard, Order Wise Status and Upload Sales Update permissions as required. Admin receives automatic access.
6. Go to Data Management > Source Upload, find Sales Update, choose the reporting date in Update till, select the workbook and click Validate & publish. Confirm replacement. Both Sales Update submenus use this same published date and dataset.
7. Verify the upload, both submenus, filter and Excel export, and view-only access in your deployed environment.

## Source and behavior
- Required sheet: `Sales-3`, header row 1; 16 columns: Floor, RMG Unit, PMC, OrderNo, Buyer, Color, Target, Net Delivery, Delivery  Bal., RFD, NRFD, WIP, Fabric Type, Yarn Bal., Knit Bal, Dye Bal.
- The latest daily snapshot replaces the previous sales snapshot only. The uploader explicitly declares Update till; no date is inferred from the filename. No historical sales trend is fabricated.
- Sales quantities are assumed to be kg because the workbook does not declare units. Dashboard quantities are converted to tons; detail and export preserve original quantities. Negative balances and blank values are preserved. Positive colour-level pending is reported separately. RFD, NRFD and WIP are not added together. Achievement = total Net Delivery / total Target. Open means positive colour balance above 0.01 kg, not an actual completion-date claim.
- Sales Dashboard and Order Wise Status are embedded directly in index.html, including their HTML, CSS and JavaScript. The package contains no separate sales page, installer or confidential workbook data.

## Validation
All 19 files from the supplied V88 archive are retained; only index.html, manage-users/index.ts and README.md were changed. Two files added: sales_update_migration.sql and this guide. Inline JavaScript passed Node syntax checking. Isolated Chromium tests of the integrated index.html passed for submenu navigation, highlighted shared date, KPI totals, order drill-down, pagination, searchable selection, Data Management upload control and view permission visibility. Actual workbook cells were decoded with pyxlsb and provided to a simulated SheetJS adapter: 685 rows, 316 unique orders, 1,020,954.421364 target kg, 449,016.1 net delivery kg, 571,938.321364 net balance kg, 43.9800% achievement. Remote libraries and Supabase were mocked; live database policy execution, real browser XLSB decoding and Excel export still require owner verification.

## What You Need to Do
| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Run sales_update_migration.sql only for V88 upgrade |
| Edge Function | Redeploy included manage-users/index.ts |
| config.js | No change (retain existing; original V88 ZIP did not include it) |
| Previously uploaded data | No change |
| Sales Update workbook | Upload with Update till date |
| User permissions | Assign new permissions as needed |

---

# V90 — Sales Update / native Lock Plan layout and shared source

## Deployment (upgrade from V89)
1. Back up deployed `index.html`. Replace it with this package's `index.html`, commit, and hard refresh (Ctrl+F5).
2. No new SQL migration is required. Do not run `sales_update_migration.sql` for this upgrade; it is retained only as a previous-version reference. The current source uses existing `dashboard_data` row 32 and the existing `saveDashboardSource` / `loadData` engine. Confirm your deployed database permits admin insertion of new source rows (as in the preceding migrations). No table deletion is needed.
3. No Edge Function changes relative to V89; if upgrading directly from V88 and needing viewer Sales menu permissions, redeploy the included V89 manage-users Edge Function once to recognize those keys. Keep existing config.js and environment/secrets.
4. Admin: Data Management → Sales Update → declare Update till, choose `Color Wise Sales File-PMC_extracted.xlsb`, Upload / Replace. No sales upload buttons in Sales Dashboard or Order Wise Status. All other sources remain unchanged.
5. If a V89 snapshot exists in the old `sales_update_snapshot` table, V90 reads it once during the standard data load only when row 32 is absent. The next daily admin upload publishes row 32; the old table/data is not deleted. If the old table does not exist, V90 continues normally. Once row 32 exists, the old table is no longer queried.

## Changes
- Both sales submenus render synchronously from the already-loaded state, like Lock Plan Details. There is no menu-specific fetch or loading screen; initial sign-in and a normal refresh still load shared data.
- Native Lock Plan heading, compact cards, chart panels, colors, typography, searchable cascading Select all / Apply filters, Hide Filters, Reset all, chart data / chart full-screen and Management View with existing Copy Image workflow. Four charts and buyer summary retain existing sales calculations. Highlighted Update till in both views and management snapshot.
- CSV exports: Dashboard buyer summary, Order Wise Status consolidated orders, optional Colour CSV for source detail. Quantities in exports are original kg, headings identify units; date included. Dashboard shows Ton; underlying source units assumed kg as in V89. Blank and signed quantities remain preserved.
- Order Wise Status uses native Event Detail action styling, pagination and sorting. Details opens the exact existing PMC1 Urgent popup and source, OTT opens the existing Lock Plan event-reason and departmental OTT component, with a START/END event switch when multiple matching events exist. If no lock event matches, show an explicit no-event message and actual departmental booking status. Matching uses existing exact normalized OrderNo / Booking No. key (no suffix stripping); missing matches are not fabricated.
- Colour Details opens a separate PMC-style popup showing all 16 source columns for the chosen order, including all colours for that order regardless of parent filters. Both popups are backed by the current shared data, not a separate upload. Details / OTT buttons require existing Event Detail access; Colour Details requires Order Wise Status access.

## Permissions and no-SQL tradeoff
New Sales uploads are Admin-only because the existing source-upload helper has no viewer permission rule for row 32. The old V89 upload permission key is retained for legacy read compatibility, not for publishing. Sales menu permissions still control application access; V90 excludes row 32 from the normal client query for unassigned users. The database read rules for row 32 are the existing shared dashboard_data rules, not the dedicated V89 table's stricter source-specific RLS. If sales data must be restricted at the database/API level or viewers must publish, a database policy change is needed. Do not treat menu hiding as database security. No new policy is installed in V90, per request.

## Verification
Node syntax checks passed. Isolated Chromium tests use real 685 extracted source rows (316 unique orders) with mock SheetJS/Chart.js/Supabase: shared loading, no fetch on switching, compact card and chart configuration, searchable filters, native management view, matched Details and OTT popups with test booking records, all-colour popup, CSV download, Data Management upload to row 32, legacy fallback, missing old table, viewer restrictions. Live Supabase RLS and actual browser XLSB/CDN chart rendering/CSV generation require deployed verification. No source workbook or test data is included.

## What you need to do
| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Not required (existing SQL files retained for reference) |
| Edge Function | No change from V89; redeploy included version if still on V88 and assigning new viewer permissions |
| config.js | No change |
| Previously uploaded data | No change; existing V89 snapshot is read until first V90 upload |
| Sales Update workbook | Admin: upload normally in Data Management with Update till date |

---

# V91 — Sales Balance Dashboard
Upgrade from V90: replace `index.html` only, then hard refresh (Ctrl+F5). All previous package files, shared source storage, upload procedure, existing permissions, Update till date, converter and other menus are retained. No new SQL migration or Edge Function change is needed.

## Sales Update — both submenus
Eight cards in the same sequence: Delivery Balance, Dye Balance, Knit Balance, Yarn Balance, RFD, NRFD, WIP, Orders. Removed Sales Target, Net Delivery, Sales Achievement and Open Colour Balance cards. Quantities are the signed sums of filtered source quantities (kg converted to Ton), with all-blank columns remaining unavailable. Orders counts distinct OrderNo; its subline counts distinct nonblank OrderNo + Color pairs. No order table columns or popup contents were removed.

## Sales Dashboard
Four new chart panels, in a two-column responsive grid: Floor wise balance, Buyer wise Balance, PMC wise balance, RMG Unit wise balance. Each chart displays the exact series names Delivery, Dye, Knit, Total Orders and Total Colours. Delivery, Dye and Knit use the left Ton axis (bars); order and colour counts use the right count axis (markers). Groups are ranked by signed delivery balance, with all filtered groups included (no top-N truncation). Total Orders is distinct OrderNo per group; Total Colours is distinct OrderNo + nonblank Color per group, avoiding multiple fabric rows counting a colour twice. Counts across groups need not add to the unique overall count when orders or colours span groups. Value labels may be omitted where they would overlap; the native Show Chart Data and tooltips show all values. The existing four target/delivery/open balance charts and Buyer-wise sales summary table are removed. The existing Management View reflects the new cards and charts. Dashboard CSV now exports all four group breakdowns with the same five metrics, group type, group name, and declared Update till. CSV quantities stay in original kg with explicit units in the headers. Order and colour CSV exports are unchanged.

## Verification
Inline JavaScript syntax checks passed. Isolated Chromium tests with simulated Chart.js and SheetJS, using all 685 source rows (316 unique orders), verified eight-card order in both views, four chart definitions and five correctly named series, signed group totals, all groups (6 floors, 15 buyers, 10 PMCs, 8 RMG units), distinct order/colour counts including repeated/blank colour cases, filtering, chart control buttons, retained order popup buttons and dashboard/order/colour CSV data. Live Chart.js rendering, live Supabase and actual browser export downloads were not tested. No source data included in the ZIP.

## What you need to do
| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Not required |
| Edge Function | No change |
| config.js | No change |
| Previously uploaded data | No change |

---

# V92 — Sales Order Table & Corporate Chart Colours
Upgrade from V91: replace `index.html` only, then hard refresh (Ctrl+F5). No new SQL, Edge Function, configuration or data upload changes.

## Order Wise Status
- Removed Target, Net Delivery, Ach. %, Open Bal. and Status from the main order table.
- OrderNo is plain text, without a popup trigger or interactive sorting. The previous default descending open-balance row ordering remains; no sorting controls remain in this table.
- Delivery Bal., RFD, NRFD, WIP, Yarn Bal., Knit Bal. and Dye Bal. are displayed as rounded whole kg with thousands separators. Missing values display a dash. Negative values are preserved when rounded to nonzero, and negative zero is displayed as zero.
- OTT, Details and Colour Details remain as separate popup buttons. Existing filters, eight KPI cards, pagination and original popup contents are unchanged.
- Display changes only: full-precision source values, calculations and existing CSV exports (including the removed display columns) are unchanged.

## Sales Dashboard
All four Sales balance charts retain their series, axes, quantities, counts, chart tools and Management View. The consistent muted corporate palette is navy blue (Delivery), teal (Dye), steel grey-blue (Knit), bronze (Total Orders), muted plum (Total Colours), with lighter matching colours for dark mode. Other dashboards and KPI card colours are unchanged.

## Verification
Both inline JavaScript blocks passed Node syntax checking. Isolated Chromium tests using the existing 685 source rows, simulated Chart.js and SheetJS verified the 16 table headings, whole-kg formatting, signed/blank formatting, no order-number popup or sorting control, separate popup buttons, pagination, eight card sequence, four chart series and both theme palettes, group totals, filter behaviour and CSV data. Real CDN Chart.js rendering, popup internals, live Supabase and actual export downloads were not retested. All prior package files retained; only index.html and README.md changed, plus this new guide.

## What you need to do
| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Not required |
| Edge Function | No change |
| config.js | No change |
| Previously uploaded data | No change |

---

# V93 — Lock Plan Event Detail: Details CSV

Upgrade from V92: replace `index.html` only and hard refresh (Ctrl+F5). No new SQL migration, Edge Function, converter, configuration, permissions or source uploads are required.

## New option
Lock Plan Details → Event Detail → **Details CSV**, beside the existing Export CSV button. It uses the existing applied Event Detail filters (including date range, booking, buyer, floor and event). All matching bookings are included, even beyond the table's 600 visible rows; meeting-selection checkboxes do not limit the export. The existing Export CSV and Details popup are unchanged.

## Output
18 columns, in order: EVENT, Booking No., FLOOR, Buyer, LOCK PLAN, Batch, Shade, BPTotal, Issue Date, IssueTotal, Dye Date, Dye Qty, Finish Date, Finish Qty, Delivery Date, T.Delivery, Status, Remarks.

The report reads the same PMC1 Urgent source and uses the same booking-key matching rule as the Details popup. Every matching detail row is retained once per booking, including distinct batch/shade rows. If no popup rows match, output one row with only Booking No. populated. If both START and END satisfy all applied filters, output the details once and label EVENT `Start&End`; use the END event's FLOOR, Buyer and LOCK PLAN. If several rows of the chosen event qualify, use the latest Lock Plan date, with source order as tie-breaker. If only one event qualifies, keep that event. Dates are exported as stored (normally YYYY-MM-DD), and numeric quantities retain their original precision. Text that could execute as a spreadsheet formula is escaped. The CSV uses UTF-8 BOM and quotes to preserve commas, quotes and multiline remarks.

## Verification
Both inline scripts passed Node syntax checking. An isolated Chromium test using synthetic Lock Plan and PMC1 Urgent data exercised the actual browser CSV download, all 18 headers, the existing event/date/buyer/booking filtering functions, START/END merging, repeated events, multiple detail rows, missing detail data, case-insensitive booking matching, signed numeric and zero values, embedded commas/quotes/newlines, formula-like text, and more than 600 matching rows. The original Export CSV binding remained intact and the board did not gain the new button. The complete ZIP was checked against V92; all previous files retained, only `index.html` and README.md updated, with this guide added. Live Supabase and actual customer Lock Plan/PMC1 data were not tested.

## What you need to do
| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Not required |
| Edge Function | No change |
| config.js | No change |
| Previously uploaded data | No change |

---

# V94 — Event Detail filtered totals & Daily Summary

Upgrade from V93: replace `index.html` only, then hard refresh (Ctrl+F5). All original package files are retained. No new SQL migration, Edge Function, converter, configuration, permissions or uploads are required.

## Lock Plan Details → Event Detail
- Display and cascading filter sequence: Month → Lock Plan From → Lock Plan To → Actual → OTD → Floor → PMC → Buyer → Event → Week → Status → Responsible → Detail Reason → Booking No.
- Every later picker contains values available after earlier filters, using the original search, selection and Apply behavior. The Lock Plan Details Board keeps its original order.
- Eleven compact totals beside the existing selection/meeting controls: Booking, Delivery, Del. Bal, RFD, NRFD, WIP, Knit ok, Knit Bal, Dye Ok, Dye Bal, No. of Booking. They use all applied filtered rows, not the display limit or meeting checkboxes. Quantities are in the same source units and whole-number display as the Event Detail table. All-missing totals show a dash. Signed balances and zeros remain intact.
- Booking quantities in the original workbook are copied to both START and END events. Therefore the summary counts each normalized Booking No. once, preferring the filtered END row if both events qualify (latest date within that event, source-order tie-breaker). Rows with no booking number are excluded from booking totals. No underlying table or export rows are removed or modified.
- Existing Export CSV, Details CSV, Details/OTT popups and meeting controls remain intact.

## Daily Summary (including Management View)
- Main row: Fabric Delivery, FFS Receive, In House Dyeing, Pluvia, Greige Supply. Fabric Delivery moves from the yellow strip to the first main-card position.
- Yellow row: Weight Sheet Release, Handedover to QAD, Dyeing EFL, Dyeing EKL+Ext, Outside Dyeing, YD In-house. EKL+Ext uses the existing EKL + EFL-Ext mapping and its existing target/achievement rule.
- New highlighted row immediately after Pluvia: All Dyeing (EFL+EKL+Ext+Pluvia). Target, MTD achieved, selected-day quantity, plan-to-date target and gap are combined from the three component metrics. MTD average and now-required rate sum the component daily rates (each keeps its existing Days Setup). Missing rates are excluded; all-missing rates remain blank. Achievement is combined achieved divided by combined plan-to-date target, using existing status thresholds; percentages are not added. No independent editable target is introduced. The existing Daily Summary CSV also includes this derived row; differing component working-day counts are left blank for the aggregate CSV row rather than inventing a shared basis.
- Management View clones the revised layout and combined row. Existing source data, chart series, individual targets and calculation policies are retained.

## Verification
Node syntax check of both inline scripts; isolated Chromium with synthetic Lock Plan and Daily Summary records, simulated Chart.js and Supabase: exact filter order and cascade, original board order, unique booking totals with START/END, blank and signed quantities, 650-row summary calculation, five main and six yellow cards, combined target/selected-day/achievement calculations and Management View clone passed. Live production data and Supabase deployment were not tested.

## What you need to do
| Component | Action |
|---|---|
| index.html | Replace |
| converter_studio.html | No change |
| SQL migration | Not required |
| Edge Function | No change |
| config.js | No change |
| Previously uploaded data | No change |

---

# V95 — Filter Apply alignment & compact Daily Summary footer

Upgrade from V94 by replacing `index.html` only.

- All existing searchable dashboard filter dropdowns now place Apply at the bottom-left: KPI, OTT (including month and booking), Lock Plan Details, Sales Update, M/C Breakdown, Days Setup scope selectors, single-selection filters (Daily Summary month and OTT result/type), and the independent Order Closure buyer filter. Existing search, Select all, draft selection and Apply semantics are unchanged. Converter Studio contains no such filter Apply buttons and is unchanged.
- Daily Summary: remove the Working Days and Monthly targets panels and their shortcut buttons from the top filter area. A compact, single-line footer below the dashboard displays the current month's rule count, approved-target count, and the Data Management setup locations. On narrow screens it may wrap to avoid overflow. Days Setup and Target Setup are still available through Data Management according to existing permissions. The footer remains outside the existing Management View capture; no change to its cards, tables, charts or calculations.
- No changes to source files, working-day/target calculations, existing data, permissions, SQL or Edge Function.

## Validation
Node syntax check of all inline scripts passed. Isolated Chromium tests of actual picker code and styles passed for six shared multi-select types, searchable single-select, Order Closure shadow-DOM buyer picker, light/dark alignment, search and Apply, and footer placement/counts. Tests used synthetic inputs; live Supabase and the full deployed website were not tested.

## Deployment
Replace `index.html` on GitHub and hard refresh (Ctrl+F5). Do not rerun historical SQL migrations. No data re-upload required.
