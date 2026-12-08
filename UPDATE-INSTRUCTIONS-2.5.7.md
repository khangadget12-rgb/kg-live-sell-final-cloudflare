# Update Instructions — KG Live Sell 2.5.7

1. Export a full backup from the existing app and keep a separate copy of the current Cloudflare database if available.
2. Replace the project files in the same GitHub repository used by the existing production Worker.
3. Preserve the existing Worker name, `APP_DB` binding, Durable Object class and database instance.
4. Allow the GitHub-to-Cloudflare deployment to finish.
5. Verify Login, Live Sell, Sales Ledger and Inventory before enabling automatic scanning.
6. In Settings, re-save the current Rajshahi sheet URL if its main tab or published link changed. Enable Continuous Scan and click Save & Sync.
7. Verify the displayed RG/NM/JSM/CC totals against the live sheet.
8. Test Laptop Finder Low to High and High to Low using each price basis.

This update has no database migration. It must not delete, reset or replace existing application records.
