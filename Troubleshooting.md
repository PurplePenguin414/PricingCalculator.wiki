## The app exits at start
`SESSION_SECRET` is not set. The log says "SESSION_SECRET is not set. Refusing to start."

## I cannot create the account
Sign-up is only open while there are no users, and the password must be at least 12 characters. Once an account exists, the sign-up route answers "Already set up", so log in instead.

## "Too many attempts. Try again in 10 minutes."
The login allows 8 failed attempts per address in 10 minutes. The counter is held in memory, so restarting the app clears it.

## Numbers look too good
Cost lines still at $0 (placeholders). The Dashboard lists them.

## Totals do not match the old spreadsheet
Compare the tax markup, tax set-aside and burden multiplier settings first.

## A projection or breakeven shows n/a
The plan's margin is zero or negative, so no number of customers covers the costs.
