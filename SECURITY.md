# Security policy

Hello Ibadan is a prototype. It is not deployed as a live product, and it
holds no production user data in this repository.

## Reporting a problem

If you find a security problem, please do not post keys, tokens, passwords
or personal data in a public issue.

Open an issue that describes the problem in general terms, without secrets
or exploit details that would put other people's local setups at risk, and
the repository owner will follow up on how to share the detail safely.

## Rules that protect this project

1. Never commit a filled-in `.env.local` or any real key. `.env.example`
   carries placeholder names only, and `.gitignore` keeps real environment
   files out of the repository.
2. The Supabase anon public key is safe in the browser only because Row
   Level Security in `supabase/schema.sql` controls who can read and write.
   Do not weaken those policies, and do not add a service role key to the
   front end. A service role key bypasses Row Level Security.
3. Role rules live in the database. Regular accounts post text reviews
   only; business accounts create and edit their own venue and upload its
   photos. Interface checks are a convenience, never the only guard.
4. Reviews have no image column. Adding review photos means changing the
   database rules first, with the same care as any other write permission.

## Supported versions

Only the current `main` branch is maintained. There are no released
versions to patch.
