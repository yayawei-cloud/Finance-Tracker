[README.md](https://github.com/user-attachments/files/35780295/README.md)
# My Finances – MYR Budget Tracker (starter v1)

A subscription-free, offline-first personal finance tracker. It stores data in the browser's local storage on each device.

## Included
- Monthly income and expense tracking
- Savings and investment entries
- Category budgets
- Spending breakdown chart and six-month cash-flow view
- CSV export for Excel / Numbers
- Full JSON backup and restore
- Quick Add buttons for income and expenses
- User-defined categories for all transaction types
- CSV import with column mapping

## Important synchronisation limitation
This version 2 starter still does **not** automatically synchronise between iPhone and Mac. Each device has its own browser storage. Use **Data → Export backup** on one device, save the JSON file in iCloud Drive, then use **Data → Import backup** on the other device. Import replaces that device's current data, so export a backup first. Avoid editing on both devices independently and importing an older backup over newer data.

## Install as an iPhone Home Screen app
1. Publish the contents of this folder to a private or public HTTPS static host (for example, a GitHub Pages site). The app does not upload financial records to that host; the host serves the app files only.
2. Open the HTTPS site in Safari on your iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Launch it from the new Home Screen icon. Add a bookmark on your Mac using the same URL.

GitHub Pages setup (free, but requires a GitHub account):
1. Create a repository, e.g. `my-finance-tracker`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In repository Settings → Pages, choose deploy from branch, select `main` and `/ (root)`, then save.
4. Wait for the published HTTPS URL, then follow the iPhone steps above.

## Automatic sync roadmap

Automatic sync is not enabled in this package yet. It requires a cloud backend, authentication, database access policies, and conflict handling. A no-subscription option to evaluate is Supabase Free. Do not put service-role secrets in the browser app; only a publishable/anon key with correctly configured row-level security may be used client-side. The app currently labels cloud sync as not connected rather than implying it is active.

## First use
- Add income, expenses, savings contributions and investment contributions.
- Set budgets for expense categories.
- Export CSV for spreadsheet analysis.
- Export a JSON backup regularly and store it in iCloud Drive.

## Financial tracking note
This is a manual record-keeping tool, not a bank aggregator or investment valuation service. The net-worth figure is calculated from recorded income, expenses, savings, investment and liability entries; it is not a live portfolio valuation. For accurate net worth, record current balances/valuations carefully. Transfers between your own accounts should not be treated as income or expenses; this starter does not yet include a dedicated transfer or account-balance ledger.
