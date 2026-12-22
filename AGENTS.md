# Repository Guidelines

## Project Structure

- `server.js` serves `public/`, mounts the four Express routers in `routes/` under `/api`, and handles `GET /orders/:id/invoice` directly.
- Keep request validation and HTTP responses in `routes/`. Put reusable business logic in `lib/`, including pricing, GST, coupons, invoices, inventory, Khata balances, and reports.
- Edit the browser UI in `public/index.html`, `public/js/app.js`, and `public/css/style.css`. Express serves these files without a build step.
- `config.js` defines shop details, GST slabs, coupons, and inventory settings. `lib/store.js` reads and rewrites the tracked `data/db.json` file.

## Local Development

Run commands from the repository root.

- `npm install` installs the dependencies declared in `package.json`.
- `npm start` runs `node server.js` at `http://localhost:3000` by default. Use `PORT=3001 npm start` to change the port.
- `npm test` is a placeholder that exits with an error. No automated test suite, coverage threshold, or build script is configured.

## Coding Style

Match the surrounding JavaScript with two-space indentation, single quotes, semicolons, and CommonJS modules. Use lowercase filenames such as `pricing.js` and camelCase functions such as `computeTotals`. Existing code uses `var` and function expressions. No formatter or linter is configured.

## Testing Guidelines

Use a disposable checkout for orders, cancellations, and settlements. These operations change the tracked database. Review `git diff -- data/db.json` before committing.

For billing changes, compare `lib/pricing.js` checkout figures with `lib/invoice.js` print figures. Check discount, GST, and total separately through `/api/reports/gst-reconciliation`. In the original data, order #1004 exercises the SAVE10 cap and 5% GST. Order #1008 covers 18% GST without a coupon.

## Commits and Pull Requests

Follow the short, descriptive, lowercase subjects used in Git history, such as `invoice page for accountant`. Keep each commit focused.

In the PR, describe the behavior change, link any related issue, and list manual checks and results. Include before-and-after amounts for billing changes or redacted screenshots for UI changes. Exclude incidental database edits, customer details, and credentials.
