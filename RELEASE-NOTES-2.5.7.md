# KG Live Sell 2.5.7 — Rajshahi Sheet & Laptop Finder Update

## Rajshahi Live Sheet scanner
- Tries both Google Sheets CSV export and Google Visualization CSV endpoints for the configured spreadsheet tab.
- Supports normal `/d/<id>/edit` and published `/d/e/<published-id>/pubhtml` URLs.
- Keeps the configured `gid`; it deliberately does not silently fall back to another tab, which could import an archive or unrelated inventory.
- Reports actionable distinctions for HTTP 400, 403 and 404 responses.
- Expands header recognition for common renamed brand/model headings and branch names such as Rail Gate, New Market, Jamal Supermarket and City Center.
- Supports grouped two-row branch headings where each branch name is above a Stock/Qty subheading.
- Rejects malformed or incomplete sheets without replacing the last known-good inventory.

## Laptop Finder
- Adds visible **Low to High** and **High to Low** price sorting buttons.
- Sorting follows the selected price basis: Discounted, Asking or Border.
- Missing/zero prices remain after priced laptops in either direction.
- Sorting applies to the filtered result set and does not mutate inventory data.

## Safety
- Existing database schema and records are unchanged.
- No sales, inventory, branch calibration or user data migration is included.
- Existing Cloudflare Worker and Durable Object bindings remain unchanged.
