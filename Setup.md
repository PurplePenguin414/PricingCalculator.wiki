
1. Clone the repository.
2. Create `.env` from `.env.example` and set `SESSION_SECRET`. The example file says to generate it on the server with `openssl rand -hex 32`. The app **refuses to start** without it. Generate it straight into the file so it never appears in chat or on a screen.
3. Start it:
   ```
   docker compose up -d --build
   ```
4. **Open the app right away.** The first visit asks you to create the single account, with a username and a password of at least 12 characters, and then sign-up locks. No password is stored in `.env` or in the repository.
5. Put an HTTPS reverse proxy in front of it, then fill in your own prices and costs.

## Container details

- Image `node:22-slim`, container `nextwave-pricing`.
- Published on `127.0.0.1:3100`, port 3000 inside the container.
- `./data` is mounted; the database is `data/pricing.db`.
- The app trusts one reverse proxy (`trust proxy` is 1), so the login throttle sees the visitor's address behind a proxy.

## The starting data

On the first start the app fills the database with the author's own starting data: example plans and tools, operating-cost lines, payroll roles and three scenarios. **Replace all of it with your own numbers**, and delete the rows that do not apply.
