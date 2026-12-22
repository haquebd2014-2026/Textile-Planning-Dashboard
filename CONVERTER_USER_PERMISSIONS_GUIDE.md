# v70 — Converter Studio User Permissions

## New User Management group

User Management now contains a dedicated **Converter Studio** permission group.

Permissions are granular:

### Menu
- Converter Studio Access

### Upload 01 — PMC 1
- Upload 01 — PMC 1 File
- Download 01A — PMC1 Urgent
- Download 01B — PMC1 Cleaned Workbook

### Upload 02 — Yarn Summary
- Upload 02 — Yarn Summary
- Download 02 — Yarn Summary

### Upload 03 — Yarn Allocation
- Upload 03 — Yarn Allocation
- Download 03 — Yarn Allocation

### Upload 07 — Textile Lock Plan
- Upload 07 — Textile Lock Plan
- Download 07 — Lock Plan Details

### Upload 08 — Daily Report
- Upload 08 — Daily Report
- Download 08 — Daily Report

### Upload 10 — Column Extractor
- Upload 10 — Column Extractor
- Download 10 — Extracted File

## Enforcement

Permissions are enforced twice:

1. Dashboard/User Management controls whether Converter Studio is available.
2. The sandboxed converter itself checks every upload and download action.

The parent dashboard sends only boolean permission flags to the iframe using `postMessage`.

It does NOT send:
- Supabase token
- Supabase client
- workbook bytes
- generated output
- database records

## Data/privacy behavior unchanged

Converter workbooks remain browser-memory-only.

No converter file data is stored in:
- Supabase Database
- Supabase Storage
- dashboard_data
- localStorage
- sessionStorage
- IndexedDB

Refresh/close clears the converter session.

## Admin

Admin users automatically receive all Converter Studio permissions.

## Viewer

Viewer users receive only the Converter Studio permissions explicitly saved in User Management.

Existing Viewer users will not see Converter Studio until `Converter Studio Access` is enabled.

## Deployment

Upload/update:
1. `index.html`
2. `converter_studio.html`

Also redeploy:
3. `supabase/functions/manage-users/index.ts`

No SQL migration is required because these permissions are stored inside the existing `profiles.permissions` JSONB object.

## V105 — Delivery Load Upload 03

General Information & Planning is available when Converter Studio Access and both existing Delivery Load Upload 01 and Upload 02 permissions are enabled. Delivery Load export still requires its existing Download permission. No new user permission key, index.html replacement, SQL or Edge Function redeployment is needed for the V104 → V105 update.


## CP File (V107)

Grant Converter Studio Access and the six CP File upload permissions plus CP File Download output to viewers who need to create and download the workbook. These seven settings are independently controlled in User Management and default to off for viewers. Admins have all permissions. To save the new viewer settings, deploy the included V107 manage-users Edge Function. No new SQL is required. Removing any source-upload permission clears the CP session; removing the download permission disables export. Previous converter permission keys remain unchanged.


## V114 — Upload 11 / Slow Moving

Grant Converter Studio Access, Upload 11 — Finished Fabric Slow Moving (converter_upload_11), and Download 11 — Slow Moving (converter_download_11) to viewers who need the new policy. The two action permissions are independently controlled and default to off; admins have both. Redeploy the included manage-users Edge Function to save the new settings. No SQL is required. Revoking upload permission clears the new policy session; revoking download permission blocks export.


## V115 — Slow Moving dashboard source permission

The V114 Upload 11 / Download 11 converter permissions are unchanged. To publish the resulting Slow Moving.xlsb to the dashboard, assign the separate **Upload Slow Moving** (upload_slow_moving) permission in Data Management — Lock Plan Details. Event Detail viewers may read the uploaded Slow Moving source through their existing Lock Plan Event Detail permission. Admins may publish automatically. Follow V115_UPDATE_GUIDE.md for the new SQL and manage-users Edge Function deployment.


## V117 — Delivery Load Upload 02

The existing converter_load_upload_02 permission is now labeled Weekly Lock Plan and controls the replacement Upload 02 workbook. User access, all permission keys, and Upload 03/download dependencies are unchanged. No SQL or permission reassignment is required.
