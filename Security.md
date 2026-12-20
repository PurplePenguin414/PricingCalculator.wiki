
See `SECURITY.md` in the repository for how to report a problem.

- **One account**, created on first visit, with a password of at least 12 characters (hashed with bcrypt). Sign-up locks once an account exists. Changing the password also needs the current one and 12 characters.
- Sessions are stored in the database, last 14 days, use an HTTP-only SameSite=lax cookie, and are marked secure when the request arrives over HTTPS.
- **Login throttle:** 8 failed attempts per address per 10 minutes, then a 429.
- Every data route requires a login and answers 401 otherwise. The data API only accepts the whitelisted tables and columns.
- Use HTTPS, and keep the container port bound to `127.0.0.1`.
- Only `SESSION_SECRET` is in `.env`. Never commit it.
- The database contains your pricing, costs and payroll figures. Keep backups private.
- **The repo contains the author's own starting data** (prices, costs and salaries) in `db.js`, so anyone who clones a public copy can read them. If your fork is public, replace those values before pushing.
