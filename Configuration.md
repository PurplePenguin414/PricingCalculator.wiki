
Environment variables:

| Variable | Purpose |
|---|---|
| `SESSION_SECRET` | Required. Signs the session cookie. The app exits at start without it. |
| `PORT` | Port inside the container, default 3000 |

Everything else is set inside the app.

# Settings screen

| Setting | What it is | Seeded value |
|---|---|---|
| Tax markup | Added to every billed price (billed price = price x (1 + markup)) | 6% |
| Tax set-aside | Share of gross profit set aside for tax | 30% |
| Burden multiplier | Multiplies each salary to get the payroll cost | 1.4 |
| Endpoint steps | The endpoint counts shown in projections, comma separated | 30, 50, 75, 100, 125, 150 |
| Projection horizons | Years shown in projections, comma separated | 1, 3, 5, 10 |

The active scenario and active mix are also stored as settings, so the app reopens on the one you last used.

# Placeholders

Costs you have not priced yet start at $0 and are flagged as placeholders. Fill them in before trusting any margin, breakeven or projection, because a $0 cost makes everything look better than it is. The Dashboard lists what is still missing.
