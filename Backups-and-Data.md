Everything is in `data/pricing.db` (SQLite in WAL mode). Two ways to back it up:

1. **Settings, then Download all data (JSON)**: a readable copy of every table and setting. It does not include the login.
2. SQLite's own online backup (`.backup`) of `data/pricing.db` into a dated file on a schedule, then include that backups folder, not the live database, in your server backup.

Do not copy the live database file while the app is running.

The data holds your pricing and cost structure, so keep backups private.

