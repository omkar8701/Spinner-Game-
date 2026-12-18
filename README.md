# 🎅 Secret Santa – GAME app (players)
Repo 1 of 2. Contains the player site only: login, wheel, spin, winner popup.
Has NO admin page and NO admin code.

## Deploy
1. Supabase: run `supabase/schema.sql` ONCE (same project is shared with the admin app – don't run it twice, it wipes data).
2. Push this folder to its own GitHub repo, import it in Vercel as project "secret-santa-game".
3. Environment variables: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SESSION_SECRET`.
4. Share the Vercel link with the team.

Tests: `DATABASE_URL=postgres://... node test/run-tests.js` (after `npm install`).
