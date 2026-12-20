# Replace the spreadsheet

A hand-built master plan went out of date every time pricing changed. Editable plans and scenarios in one place stay current.

# First-run account instead of a password in a file

No password is written to `.env`, a README or a chat. You create the account yourself, and sign-up locks afterwards.

# Tax markup and set-aside are settings, not constants

They were hard-coded numbers in the old spreadsheet. They are editable so they can change with your situation.

# Scenarios over a single forecast

Current, Future and Future with employees show how decisions change the picture.

# Backups use the database's own online backup

A copy of a live SQLite file can be corrupt, so a dated `.backup` file is what gets backed up.
