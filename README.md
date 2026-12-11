# Great Dane Paddle Fest 2026 · Player Portal

Published with GitHub Pages at `https://qourts.github.io/gdpf2026/`.

- `index.html` is the public portal: schedule, live courts, My Matches, standings and playoffs. Results load live and refresh by themselves.
- `qourtsadmin/` is **Match Control** (`https://qourts.github.io/gdpf2026/qourtsadmin/`), where organizers sign in to score. Only accounts with a staff role in the database can see or change anything.
- `config.js` holds the Supabase project URL and publishable key (both public by design). Never put a secret or service_role key here. Left empty, the portal shows the official schedule without results and Match Control says it is not set up.

Do not edit `index.html`, `assets/` or `qourtsadmin/` by hand: they are built from the private admin source repository (`npm run build:site -- --out "../player-portal"`, see its `docs/DEPLOYMENT.md` §11).
