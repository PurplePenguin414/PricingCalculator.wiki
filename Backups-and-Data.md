# Backups and Data

Data is in `data/pricing.db`. Two ways to back it up:

1. **Settings, then Download all data (JSON)** for a human-readable copy.
2. A nightly `sqlite3 .backup` of `data/pricing.db` into a dated file, with that backups folder (not the live database) included in your server backup.

Do not copy the live database file while the app is running.
