```
git pull
docker compose build && docker compose up -d
```

`data/` and `.env` are not tracked by git. Take a backup first; see [[Backups and Data|Backups-and-Data]]. If you change files in `public/`, bump the `?v=N` on their references in `index.html` and `login.html` so browsers load the new versions.

Tables are created if missing when the app starts. The starting data is added only when the tools table is empty, so an update never re-seeds over your edits.
