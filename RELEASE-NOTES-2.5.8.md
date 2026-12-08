# KG Live Sell 2.5.8 — Rajshahi Sheet + Price Sorting Repair

## Rajshahi Google Sheet
- Sets the owner-provided spreadsheet URL and exact tab `gid=1520402465` through one-time schema migration 8.
- Tries the standard CSV export endpoint, Google Visualization CSV endpoint, and single-tab export variant. Every attempt keeps the selected GID; the scanner never silently falls back to tab 0.
- Includes Google response details in the final scanner error so HTTP 400 can be diagnosed.
- Improves recognition of common renamed headers, including Laptop Brand, Product Name, Rail Gate, New Market, Jamal Super Market, and City Centre.
- Supports grouped/two-row headers while retaining safe validation of all four branch stock columns.
- Existing inventory is preserved whenever download or validation fails.

## Laptop Finder
- Adds visible `Price: Low to High` and `Price: High to Low` buttons.
- Sorting uses the effective price basis (Discounted, Asking, or Border), including the price field recognized from a natural-language query.
- Laptops without a usable price remain at the bottom in either direction.
- Default order can be restored; Reset Filters also resets sorting.

## Compatibility and validation
- Preserves the existing Cloudflare Worker and `APP_DB` / `KGAppDatabase` Durable Object binding.
- Keeps all existing database migrations and application data.
- Bumps `/api/health` version to `2.5.8`.
- Pure TypeScript library modules compile successfully. Full app typecheck and Vite build require project dependencies; these were not available in this environment.
