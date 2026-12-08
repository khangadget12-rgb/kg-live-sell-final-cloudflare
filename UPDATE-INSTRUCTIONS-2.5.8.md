# Update Instructions — 2.5.8

1. Back up the current KG Live Sell database.
2. Replace the complete repository contents with this package.
3. Keep the existing Worker name, Durable Object class/binding, migration identity, environment variables, and secrets.
4. Push to the same production branch.
5. Confirm `/api/health` reports version `2.5.8`.
6. Run one manual Rajshahi scan from Laptop Finder or Settings.
7. Confirm the scanner summary reports a valid model count and RG/NM/JSM/CC values. Do not enable automatic scanning until the manual scan succeeds.
8. Verify the Laptop Finder shows and uses both price sorting buttons.

If Google still returns HTTP 400, verify the exact tab exists and the file is shared as **Anyone with the link — Viewer** or published to the web. The revised scanner error includes the HTTP response details.
