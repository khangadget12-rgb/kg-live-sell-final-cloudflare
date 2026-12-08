# Start Here — KG Live Sell 2.5.7

This release repairs the Rajshahi Google Sheets scanner and adds Laptop Finder price sorting.

## Deploy
1. Back up the existing Cloudflare Durable Object database before deployment.
2. Replace the source in the same GitHub repository and production branch connected to the existing Worker.
3. Do not create a new Worker, rename the Worker, delete the Durable Object, change the `APP_DB` binding, or reset the database.
4. Let Cloudflare deploy the application.
5. Open Laptop Finder and confirm the **Low to High** and **High to Low** controls appear.

## Restore Rajshahi scanning
1. Open Settings → Rajshahi Live Sheet Auto-Scanner.
2. If the spreadsheet tab was renamed, deleted, copied or republished, open the current Rajshahi tab in Google Sheets and copy its latest link (including its current `gid`).
3. Paste the latest URL into the Rajshahi Sheet URL field.
4. Turn on **Continuous Scan** and choose the desired interval.
5. Click **Save & Sync**.
6. Confirm the status shows Active and that the branch totals match the source sheet.

The scanner tries the regular CSV export and Google's Visualization CSV endpoint for the selected tab. It does not silently switch to `gid=0` if a different tab was configured. This is intentional: a different tab might be an archive with similar column headings.

## Supported sheet headings
The scanner accepts common equivalents of Brand/Manufacturer/Company/Make and Model/Product Model/Device Name. Branch headings may use RG/Rail Gate, NM/New Market, JSM/Jamal Supermarket and CC/City Center, followed by Stock, Qty, Balance, Available or similar quantity labels. Grouped two-row branch headers are supported.

The sheet must still contain one identifiable brand column, one model column, and four branch stock columns. If your revised sheet uses a substantially different layout, the scanner will keep the previous inventory and show which headers it could not identify. Do not delete the old inventory to resolve a sheet parsing error.

## If HTTP 400 continues
A persistent HTTP 400 after this update usually means Google no longer accepts the saved spreadsheet/published ID or selected tab `gid`. Re-save the latest Share/Publish-to-web link for the correct Rajshahi tab. Verify that the exact tab is published to the web or available to viewers. The old inventory remains intact until a valid sheet is received and parsed.
