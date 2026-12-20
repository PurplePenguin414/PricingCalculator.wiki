# Setup

1. Clone the repository.
2. Create `.env` with a `SESSION_SECRET`. Generate it on the server straight into the file, for example `echo "SESSION_SECRET=$(openssl rand -hex 32)" > .env`, so it never appears in a chat or a screen share.
3. `docker compose up -d --build`
4. **Visit the app right away.** The first visit lets you create the single account (password at least 12 characters), and then sign-up locks. No password is stored in `.env` or in the repository.
5. Fill in your prices and costs.
