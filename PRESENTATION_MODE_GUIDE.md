# v77 — Live Presentation Mode

## Deployment
Replace `index.html` in the GitHub Pages root. No other files need replacing if v76 is already deployed. No new SQL, Edge Function, or configuration changes. The unified `converter_studio.html` and all v76 backend files are unchanged.

## Use
Sign in and open a reporting dashboard. Click **▶ Present** in the top utility bar. The first automatically discovered report view opens. Use **Overview** to return to the normal live report, including its menu and filters. **Exit** restores the ordinary dashboard. Switching dashboard menus exits the current presentation; start again on the new dashboard.

- **‹ / ›**: move through the current dashboard's views.
- **Select area**: drag a rectangle over the live report, then move it or resize it with eight handles. Choose Focus or Save view.
- **Save view**: save the current focus. Open Views to jump, rename, edit, delete, move up/down, or drag to reorder. Restore automatic views replaces the saved list for this report.
- **− / +**: manual zoom; Overview resets the zoom.
- **Spotlight**: change blur (0–20 px), dimness (0–90%), or turn the spotlight off.
- **Pointer**: toggle the red laser pointer.
- **Full**: browser fullscreen; **Exit** leaves fullscreen if started by the presentation controller.
- Keyboard: Left/Right, Space, S, +/−, F, L, Escape. Shortcuts are suspended in typing controls.

## Scope and privacy
Daily Summary, KPI Board, OTT Board, Lock Plan Details, and Order Closure Updates can use the new mode, subject to existing dashboard permissions. The Converter Studio's isolated frames, Data Management, User Management, and Supabase Monitor are intentionally unchanged and not presentation targets. Existing modal windows and individual chart fullscreen remain separate: the presentation overlay pauses and resets focus when they open. Normal filters, live charts and report controls are not cloned into screenshots. Automatic views are located by live DOM structure; custom multi-section coordinates can need adjustment after significant layout changes. View lists are local browser metadata, scoped to the signed-in account and dashboard, not shared or backed up to Supabase. No new network requests, database rows, dependencies, or workbook storage are introduced by presentation mode. Chart canvases retain their existing rendering behavior, not a new SVG/vector engine.

## Validation
Both inline scripts passed Node syntax checks. Offline Chromium with simulated admin state, chart library stub and local storage stub passed Overview navigation, area selection/save, manual zoom, dimness adjustment, reopening saved views, exit restoration and Data Management exclusion. Live Supabase, real chart rendering at zoom, and projection hardware have not been tested.
