# v76 — Combined Converter Studio

Both existing v75 conversion tools are now embedded in `converter_studio.html`: Production Data Consolidation (including Upload 10) and Close Order GMT & Delivery Status. The existing dashboard tool selector is unchanged visually. It opens the selected embedded document using the `tool` URL parameter. Only the selected tool initializes. Both v75 tool documents are preserved exactly in the combined file. Their workers, rules, previews, download formats and UI remain unchanged.

## Deployment
- From v75: replace both `index.html` and `converter_studio.html` in the GitHub root. No Edge Function or SQL change. The old `close_order_converter.html` is no longer referenced and may be removed.
- From v74: replace the same two files and redeploy the included `supabase/functions/manage-users/index.ts` once to enable the new Close Order converter permissions. No new SQL migration.
- From v72: additionally apply the existing `order_closure_permission_migration.sql` once, if not yet applied.

## Privacy and permissions
The selected embedded document runs in a sandboxed iframe with the same CSP and workers as v75. The containing page relays only the existing allowlisted boolean permission flags. File bytes and output never pass through the bridge or to Supabase; ordinary dashboard/auth traffic is unchanged. Switching tools, refreshing, or leaving the menu destroys that temporary tool session. Permissions are local workflow controls, not server enforcement over users' own files.

Close Order output remains compatible with Data Management > Source Upload > Order Closure Updates. Publishing the output is a separate manual upload.

## Verification
Both embedded v75 documents were compared exactly to their original source. Inline JavaScript syntax checks passed. Offline Chromium tests (using stubbed external libraries and a simulated parent) checked initialization of both tools, switching after frame teardown, permission forwarding/revocation, worker creation and a sample Close Order quantity join. Live GitHub/Supabase deployment, real workbook parsing and XLSB/XLSX downloads were not tested.
