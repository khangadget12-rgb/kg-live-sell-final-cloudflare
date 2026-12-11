# Start Here — KG Live Sell 2.5.9

This release updates the Laptop Finder copy section only.

## New Laptop Finder copy controls

Open **Laptop Finder → Copy List**.

- **Copy Salam** copies: `Assalamu Alaikum`
- **Copy Salam Reply** copies: `Wa Alaikumus Salam wa Rahmatullahi wa Barakatuh`
- One selected laptop starts with: `This One Is Available Brother.....`
- More than one selected laptop starts with: `These Are Available Brother.....`
- A blank line is inserted between each numbered laptop.

The preview, clipboard copy buttons, and downloaded TXT file share the same formatting.

## Deploy

1. Back up the existing production database as usual.
2. Replace the source in the same GitHub repository/production branch with this complete package.
3. Keep the existing Cloudflare Worker name, `APP_DB` binding, and Durable Object migration history unchanged.
4. Let the connected Cloudflare build/deployment pipeline run.
5. Test the Laptop Finder copy modal with one laptop and then with multiple laptops.

This is a feature-only release. It does not include a database migration and does not require deleting or recreating any Cloudflare resource.

## Build validation

Run these commands in the project environment:

```bash
npm ci
npm test
npm run typecheck
npm run build
```

Deploy only after the dependency-backed build completes successfully.
