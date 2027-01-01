# Troubleshooting a local run

Hello Ibadan runs locally against your own Supabase project. Most setup
problems come from the environment file, the database schema, or the
account role. Work through these in order.

## The app loads but no venues appear

1. Check `.env.local` exists and holds both values from your Supabase
   project under Project Settings, then API:
   `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
   Copy `.env.example` to `.env.local` if you have not yet.
2. Restart `npm run dev` after changing `.env.local`. Next.js reads
   environment variables at start up, not while running.
3. Confirm the schema ran. In Supabase, open the SQL Editor and run the
   full contents of `supabase/schema.sql`. It creates the tables, the
   security policies, the sign up trigger, the public `venue-images`
   storage bucket and three sample venues. Without it, there is nothing
   for the venue list to show.

## Sign up works but the dashboard will not let me add a venue

Only business accounts can create and edit a venue and upload photos.
That rule is enforced in the database, not only in the interface.

Sign up again with "I am a business owner" checked so the account gets
the `is_business` flag. A regular account can browse and post text
reviews, and the database will refuse venue writes from it. That refusal
is the role split working, not a bug.

## Photo upload fails

Venue photos go to the public `venue-images` storage bucket created by
`supabase/schema.sql`. If the bucket is missing, the schema did not run
to completion. Run the full file again in the SQL Editor, then retry as
a business owner. Regular accounts cannot upload images at all.

## I cannot attach a photo to a review

That is by design. Reviews have no image column, so a regular user
cannot attach a photo to a review even by working around the page.
Business owners control their own venue photos; reviewers write text.

## Still stuck

Open an issue with the bug report template. Say which account type you
used and which page failed. Never paste keys, tokens or a filled-in
`.env.local` into an issue.
