# My Finance – Personal Finance Tracker

A mobile-friendly personal finance tracker for iPhone Safari and desktop browsers, hosted as a static site with GitHub Pages.

## Features
- Income and expense tracking, including batches of up to five entries.
- Customisable categories and budgets. The current expense category set is: Food & Dining, Groceries, Transport, Fuel, Car, Housing, Utilities, Shopping, Healthcare, Insurance, Entertainment, Travel, Education, Family, Personal Care and Other.
- Daily, weekly, monthly and yearly recurring income/expense schedules, with configurable intervals and optional end dates. Due entries are generated when the app opens; the browser does not run background jobs.
- Fixed-deposit records, maturity tracking and CSV/Excel import/export tools where enabled in the app.
- Savings and investment records, reports, monthly cash flow and To-Do list.
- JSON backup/restore and transaction CSV export.
- Optional Firebase Authentication and Cloud Firestore sync across devices.
- Light and dark appearance; installable PWA.

## Deploy with GitHub Pages
1. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the existing icon assets in the repository root.
2. Commit related changes together where practical.
3. Wait for the GitHub Pages build and deployment workflow to finish successfully.
4. When changing cached app files, increment the cache name in `sw.js` to prompt browsers to fetch the new version.

## Install on iPhone
1. Open the deployed HTTPS GitHub Pages address in Safari.
2. Tap Share → Add to Home Screen.
3. Confirm the app name and tap Add. If the icon/name does not refresh, remove the old Home Screen shortcut and add it again after deployment.

## Data storage and privacy
- Without cloud sign-in, records are stored in the browser's local storage on that device.
- With Firebase sign-in configured, the app syncs its saved data to the signed-in user's Firestore document. Firebase client configuration is not a password; protect data with Firebase Authentication and restrictive Firestore Security Rules.
- GitHub Pages hosts the application files; it does not receive finance records just because the app is hosted there.
- JSON backups are generated when you export them. Keep periodic backups in a private location such as iCloud Drive.
- Do not store bank passwords, card PINs or other authentication secrets in transaction notes.

## Recurring transactions
Create a new income or expense and choose a repeat frequency, interval and optional end date. The first transaction is saved immediately. On subsequent app openings, due occurrences are generated up to today and duplicates are avoided using the schedule ID and occurrence date. Future transactions are not pre-created. Schedules can be paused, resumed or removed under Data → Recurring transactions. Removing a schedule does not delete entries already generated. The app must be opened for due entries to be generated; recurring entries do not trigger push notifications.

## Backups
Use Data → Backup / Restore → Export JSON to create a complete app backup. CSV is for spreadsheet viewing and analysis; JSON is the full restore format. Export a backup before significant changes.

## Main files
- `index.html` – app interface and logic.
- `manifest.webmanifest` – installable app metadata.
- `sw.js` – service worker and cache configuration.
- Icon assets – referenced by the web app manifest and/or iOS metadata.

## Disclaimer
This is a personal record-keeping tool, not a bank service or accounting system. Verify balances, deposit maturity amounts and tax-related information against official records.
