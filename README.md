# Sky Hop — Flappy-style arcade game for Cloudflare

A small original side-scrolling tap-to-fly game with accounts and a D1 leaderboard.

## Included
- Canvas game with tap/click/Space controls
- Register and log in
- PBKDF2 password hashing with a unique salt
- Random session tokens stored as hashes in D1
- HttpOnly, Secure, SameSite=Lax session cookie
- D1 tables for users, sessions, runs, and leaderboard
- Top 10 leaderboard with each player's best score

## Deploy to Cloudflare

1. Install Node.js.
2. Install Wrangler and sign in:
   ```bash
   npm install -g wrangler
   npx wrangler login
   ```
3. Create the D1 database:
   ```bash
   npx wrangler d1 create sky-hop-db
   ```
4. Copy the `database_id` returned by Cloudflare into `wrangler.toml`, replacing `REPLACE_WITH_YOUR_D1_DATABASE_ID`.
5. Create the database tables:
   ```bash
   npx wrangler d1 execute sky-hop-db --remote --file=./schema.sql
   ```
6. Deploy:
   ```bash
   npx wrangler deploy
   ```
7. Open the Worker URL Wrangler prints.

For local testing:
```bash
npx wrangler d1 execute sky-hop-db --local --file=./schema.sql
npx wrangler dev
```

## Important score-integrity note
This starter validates that a score is within a plausible range for the elapsed run time, and prevents submitting a run twice. However, the game simulation runs in the browser, so a determined player could modify the browser and submit a fabricated score. For a serious public competition, move authoritative game simulation/verification to a server or add signed, replayable input/event verification, plus Cloudflare rate limiting and abuse monitoring. Do not advertise this starter as cheat-proof.

## Before public launch
Add rate limiting for login/register/run endpoints, CSRF/origin protections for state-changing requests, account recovery if required, and monitoring. This is a learning-project starter rather than a fully audited production authentication system.
