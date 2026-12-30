# Contributing to Hello Ibadan

Hello Ibadan is a prototype. Contributions that keep the status honest and the role split enforced in the database are welcome.

## Local setup

Follow the Setup section in [README.md](README.md): install dependencies, create your own Supabase project, run `supabase/schema.sql`, copy `.env.example` to `.env.local` and fill in your own Project URL and anon public key.

Never commit a filled-in `.env.local` or any real key. `.env.example` carries placeholder names only.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Run the app locally at http://localhost:3000 |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |

There is no test script in this repository yet. If you add tests, add the script to `package.json` in the same change.

## Rules that must hold

1. Role rules live in the database. Regular accounts post text reviews only; business accounts create and edit their own venue and upload its photos. Do not move that enforcement into the interface only.
2. Reviews have no image column. Do not add review photos without changing the database rules and this note together.
3. No invented numbers. Venue data starts from the three sample venues in the schema, and the README claims no user numbers.
4. Keep status labels honest. This is a prototype with no public demo link until one is verified working.

## Licence

No licence has been chosen for this repository yet.
