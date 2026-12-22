# v71 — Upload 10 Fast Sheet Scan

The slow sheet switching was caused by Upload 10 parsing the complete selected worksheet every time the Sheet dropdown changed.

v71 separates preview and export work.

## Sheet change
Only a small row window is parsed, normally about 260 rows.

That window covers:
- automatic header detection in the first 30 rows;
- up to 200 rows for detecting used columns without a header;
- the first 10 data rows for preview.

The lightweight parsed sheet is cached, so returning to a previously opened sheet is effectively immediate.

## Download
The full selected worksheet is parsed only after the user clicks Download.

This moves the expensive work to the point where the user actually needs the complete data.

Only one full worksheet is retained at a time to prevent excessive browser memory use with very large workbooks.

## Unchanged
- Upload 01 / 02 / 03 / 07 / 08
- Converter permissions
- All predefined policies
- Session-only privacy design
- No Supabase file storage
- XLSB/XLSX/CSV output logic

## Deployment
Replace only `converter_studio.html`.

No `index.html` change.
No SQL.
No Edge Function redeployment.
