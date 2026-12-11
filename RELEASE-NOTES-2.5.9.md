# KG Live Sell 2.5.9 — Laptop Finder Copy Improvements

## What's new

- Added **Copy Salam** in Laptop Finder → Copy List. It copies `Assalamu Alaikum`.
- Added **Copy Salam Reply**. It copies `Wa Alaikumus Salam wa Rahmatullahi wa Barakatuh`.
- Laptop list text now automatically uses a singular introduction for one selected laptop: `This One Is Available Brother.....`.
- Laptop list text automatically uses a plural introduction for multiple laptops: `These Are Available Brother.....`.
- Added a blank line after the introduction and between each numbered laptop so copied messages are easier to read in WhatsApp and Messenger.
- The preview, clipboard copy, and downloaded TXT file all use the same formatted text.

## Compatibility and data safety

- Feature-only release; no database migration is included.
- Existing inventory, sales, user accounts, calibration, sheet scanner, and price filters are unchanged.
- No database reset or Durable Object replacement is required.

## Validation

- Added tests for singular and plural message introductions, blank-line spacing, empty lists, and both salam copy strings.
- Run `npm test`, `npm run typecheck`, and `npm run build` in the connected GitHub/Cloudflare build environment before production deployment.
