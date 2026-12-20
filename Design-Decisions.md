From the code, its comments and the build notes.

## Replace the spreadsheet
The app replaces a hand-built master plan. Plans, prices, costs and scenarios are data you edit, and every figure is computed from them.

## A first-run account, not a password in a file
The first visit creates the one account and then locks sign-up, so no password sits in `.env`, the repo or a chat. Only `SESSION_SECRET` is in `.env`.

## The tax markup and set-aside are settings
They are editable settings, not constants. The seeded values are 6% and 30%.

## Scenarios
The old Current, Future and Future-with-employees sheets became three scenarios on one set of cost lines.

## Placeholders
Unpriced items are flagged so the Dashboard can list them.

## Sessions in the database
Sessions are stored in the SQLite file with a 14-day expiry, so a restart does not log you out.

## Whitelisted API
The data API only accepts the table and column names listed in `server.js`.

## Backups use SQLite's online backup
A copy of a live SQLite file can be inconsistent, so a dated `.backup` file is what gets backed up.