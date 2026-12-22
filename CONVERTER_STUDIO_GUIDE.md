# v69 — Converter Studio

## New menu
`Converter Studio`

This is a top-level dashboard menu for temporary file conversion tools.

The first tool is:
`Production Data Consolidation`

It is based on the supplied Textile Production Data Consolidation Studio.

## Data/privacy architecture

Converter file payloads are NOT saved to Supabase.

The converter runs inside an isolated iframe and processes files in the browser:
- FileReader
- Web Workers
- SheetJS
- Blob/Object URL downloads

The iframe is sandboxed without `allow-same-origin`, so it cannot access the parent dashboard's Supabase client/session objects.

Its CSP blocks normal network connections (`connect-src 'none'`).

The only external code request allowed is the SheetJS library itself from `cdn.sheetjs.com`.
Uploaded workbook bytes are not posted to that CDN.

The converter does not use:
- Supabase
- fetch / XMLHttpRequest
- localStorage
- sessionStorage
- IndexedDB
- WebSocket
- sendBeacon

Refreshing or closing the dashboard destroys the in-memory converter state.

## Multi-user behavior

Each browser tab/session has its own iframe memory.
There is no shared converter state in `dashboard_data`, so simultaneous users do not conflict with one another.

## Performance

The supplied studio already uses:
- Quick Upload mode by default;
- target-sheet parsing for known source types;
- Web Workers;
- binary `.xlsb` export with compression.

## Future features

The dashboard uses a `CONVERTER_TOOLS` registry.

To add a future converter:
1. add its HTML tool file;
2. append an entry to `CONVERTER_TOOLS`;
3. it will appear inside the Converter Studio tool navigator.

No database source row is required for converter tools.

## Deployment

Upload both files to the SAME GitHub Pages folder:
- `index.html`
- `converter_studio.html`

Do not upload only `index.html`, because the new menu loads `converter_studio.html` as an isolated tool page.

No SQL migration is required.
No Supabase Edge Function redeployment is required.

## v76 update
Both tools are now embedded in the single `converter_studio.html` file; the index tool registry selects a tool via the `tool` query parameter. For the current deployment steps see CLOSE_ORDER_CONVERTER_GUIDE.md.


## V100: Delivery Load
See V119_UPDATE_GUIDE.md for source columns, date rules, corrected output and deployment. Both sources remain browser-memory-only. New upload and download permissions are independent of the previous converters.

## V101: Delivery Load output correction
Separate Delivery Start Date and Delivery End Date columns (F/G), one row per eligible source row, eight columns total. All source filters, date priority and permissions retained. Replace converter_studio.html only when upgrading from V100.


## V104: Delivery Load expanded output
18 columns in the attached template order, including BOOKING, DELIVERED, Slow Moving, RFD, K-REQ, KNIT, K-BAL, GREY REQ, Dyeing and D-Bal. Delivery Start Date / End Date move to H/I. All existing rules remain unchanged. See V119_UPDATE_GUIDE.md for the full mapping. Replace converter_studio.html only.

## V105: Delivery Load Program type

Three input workbooks are now required. The third, General Information & Planning, uses the General Info worksheet, row 1 headers, Column A (OrderNo) and Column AD (Program type). Append the classified text in output column S: Solid + YD if both keywords occur, YD if only YD occurs, otherwise Solid (including missing bookings). First matching source row wins. All previous 18 columns remain unchanged. Upload 03 requires the existing Delivery Load Upload 01 and 02 permissions; all three files remain local to the browser session. Replace converter_studio.html only. See V119_UPDATE_GUIDE.md.


## CP File (V110)

Open **Converter Studio → CP File**. Select the six workbooks: PMC Monitoring, FFS Data, Knitting_Summary, Yarn Allocation, Event wise ott and Dyeing Production Summary. The template is embedded; no seventh upload is required. The converter selects PMC sheet 1 rows from row 3 onward, A = booking, I = URGENT, H = Bulk or Add, AS not SMS. It resolves the supplied template's booking-based formulas from the six sources locally, exporting every cell as a calculated value only. V108 revises AC to MIN(AL,MAX(0,AA-AB)), AL to MAX(0,AF-MAX(BB,AK)), and AK to MAX(AZ, SUM of PMC maindata AE rows 2–100000 for matching F and AR not BOOKING). All other calculations, permissions and layout remain as before. Download `01. FABRIC DELIVERY PLAN FOR CP.xlsx`, MAINDATA, A3:BI3 header, data from A4. Rows 1 and 2 retain their layout and recalculate the applicable date/subtotals/source lookups. Manual columns I, J, AY, BA, BC, BD and BF remain blank. No source content or output is stored in Supabase. See [V119_UPDATE_GUIDE.md](V119_UPDATE_GUIDE.md) for exact source mapping, validation, deployment and limits.

V109 explicitly calculates AK, then AL, then AC, and uses a versioned CP File URL. Confirm the V110 label in the CP header, select all six source files, then download a fresh data-only workbook. The rest of the CP logic is unchanged.

V110 uses the attached workbook’s AL = MAX(0,AF-MAX(BB,AK)), while retaining the existing AC and AK rules and values-only output.


## V114 — Slow Moving (Production Data Consolidation)

Policy 08 / Upload 11 accepts Finished Fabric Slow Moving (Date Wise) Excel files. Original row 3 becomes header A1; rows 1–2 and original columns A, B, E, F, J, K, L, P, S are removed. Other data remains in the same order as values. Download **Slow Moving.xlsb** (sheet Slow Moving). No database persistence. See V114_UPDATE_GUIDE.md for the current deployment steps.


## V117 — Delivery Load: Weekly Lock Plan

Upload 02 now uses **Weekly Lock Plan-EFL-PMC-116…**, worksheet Weekly Plan, row 3 headers. Match D (EWO) to the full booking number. Hold or Block in either AI/AJ sets both dates to TODAY()+1800, type Hold. Otherwise valid AI/AJ dates = Locked; if neither is a date, valid AO/AP = CP Asking; if neither is a date, use Upload 01 T&A. A missing endpoint in a partially available pair falls back to Upload 01. Output layout, other uploads, stateless processing and permission keys remain unchanged. See [V119_UPDATE_GUIDE.md](V119_UPDATE_GUIDE.md) for exact mapping, duplicate handling, dashboard compatibility and deployment.
