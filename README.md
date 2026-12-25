# Hello Ibadan

![Status: Prototype](https://img.shields.io/badge/status-prototype-blue)
![Demo in development](https://img.shields.io/badge/demo-in%20development-lightgrey)

A web app for discovering and reviewing places in Ibadan: inns, pizza spots, fine dining, hotels, lounges, bars and takeouts.

Regular users browse venues and post text reviews. Business owners create and edit their own venue and upload its photos. The split is enforced in the database, not only in the interface. Reviews have no image column at all, so a regular user cannot attach a photo to a review even by working around the page.

## The problem

Finding a good place to eat, stay or go out in Ibadan usually means asking around or scrolling social media posts that are out of date. Hello Ibadan puts venues in one searchable place, with reviews from regular users and listings controlled by the businesses themselves.

The hard part is trust. A venue listing is only useful if the business controls its own photos and details, and reviews stay honest because reviewers cannot dress them up. That split is enforced in the database, so it holds even if someone works around the interface.

## Stack

![Next.js](https://img.shields.io/badge/Next.js%2014-black?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React%2018-20232a?logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0f172a?logo=tailwindcss&logoColor=38bdf8)
![Supabase](https://img.shields.io/badge/Supabase-1c1c1c?logo=supabase&logoColor=3ecf8e)

Next.js 14 with the App Router, React 18, TypeScript and Tailwind CSS on the front end. Supabase provides the database, sign in and image storage.

## What is built

1. Landing page with hero search, categories and how it works.
2. Venue browsing with category filters and search.
3. Venue pages with photos, details and text reviews.
4. Sign up and sign in, with a business owner option at sign up.
5. A business dashboard to create and edit a venue and upload images.
6. Role rules in the database. Only business accounts can upload images and edit a venue. Regular accounts can post text reviews only.

## Architecture

The front end is a Next.js App Router application. Supabase holds the data, the sign in system and the venue images. Row level security policies in the database decide who can write what, so the interface is never the only guard.

```mermaid
flowchart LR
    A[Regular user] -->|browse and text reviews| D[(Supabase database)]
    B[Business owner] -->|create and edit own venue, upload photos| D
    B --> S[Venue image storage]
    D -->|security policies enforce the split| D
```

## Pages

| Route | What it does |
|---|---|
| `/` | Landing page with hero search, categories and how it works |
| `/venues` | Browse and filter all spots by category and search |
| `/venues/[id]` | Venue detail with photos, information and text reviews |
| `/login` | Sign in and sign up, with the business owner option |
| `/dashboard` | Business owners create and edit venues and upload images |

## Setup

1. Install dependencies.

   ```bash
   npm install
   ```

2. Create a Supabase project at https://supabase.com. The free tier is fine.

3. Run the database schema. In Supabase, open the SQL Editor, start a new query, paste the full contents of `supabase/schema.sql` and run it. This creates the tables, the security policies, the sign up trigger, a public `venue-images` storage bucket and three sample venues.

4. Get your keys. In Supabase, open Project Settings, then API. Copy the Project URL and the anon public key.

5. Set up environment variables. Copy the example file and fill in the two values in `.env.local`.

   ```bash
   cp .env.example .env.local
   ```

6. Run it.

   ```bash
   npm run dev
   ```

   Open http://localhost:3000.

## How the roles work

Sign up normally and you can browse and post text reviews on any venue page.

Sign up with "I am a business owner" checked and your account gets the `is_business` flag. That flag lets you create a venue on `/dashboard`, edit it and upload photos to it.

## Status and roadmap

This is a prototype and a starter codebase. It is not deployed as a live product, and there is no public demo link yet.

Next steps, in order:

1. Add the missing `.env.example` file so step 5 of the setup works as written.
2. Add screenshots of the landing page, venue list and venue page to this README.
3. Deploy a public demo and link it here once it is verified working.

## Limits

1. No public demo yet. The app runs locally against your own Supabase project.
2. No screenshots in this README yet. They come from a local run, labelled with the state shown.
3. Venue data starts from three sample venues in the schema. There are no real user numbers to report, and none are claimed.

## Licence

No licence has been chosen for this repository yet.
