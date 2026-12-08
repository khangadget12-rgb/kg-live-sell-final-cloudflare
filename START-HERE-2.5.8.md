# Start Here — KG Live Sell 2.5.8

This package repairs the Rajshahi Google Sheets scanner and adds the missing Laptop Finder price-sort buttons.

## Important
- Deploy to the existing Worker `kg-live-sell-final-cloudflare`.
- Preserve the existing `APP_DB` binding to `KGAppDatabase`, migration tag `v1`, secrets, and database.
- Do not delete or recreate the Worker or Durable Object.
- Back up the application database before deployment.

## Rajshahi sheet URL
Migration 8 sets the Rajshahi scanner URL to the exact URL supplied by the owner:

`https://docs.google.com/spreadsheets/d/16NK8gtS4v717mkxYRiASWc4qYfYSurHuDvWWNjZpEmY/edit?gid=1520402465#gid=1520402465`

The scanner tries three CSV export methods for the same spreadsheet tab. It does not switch to a different tab if the selected tab fails.

The Google spreadsheet still must be accessible to the Worker without an interactive Google login. Set General access to **Anyone with the link — Viewer**, or publish the selected tab to the web. The code cannot override Google Drive permissions.

## Deploy
1. Back up current database data.
2. Replace the source in the same GitHub repository and production branch.
3. Let Cloudflare Workers Builds deploy the full project.
4. Open `/api/health` and confirm `version` is `2.5.8`.
5. Open Settings and run a manual Rajshahi scan. Confirm all four branch columns and a positive laptop row count before enabling automatic scans.
6. In Laptop Finder, confirm both price-sort buttons are visible in the catalog toolbar.

## Build
Run `npm install`, `npm test`, `npm run typecheck`, and `npm run build` in GitHub/Cloudflare's dependency-enabled build environment.
