# How it works

This page explains where settracker runs, where your data is kept, and how the code is laid out. It's useful if you want to change something in your own copy, or if you're simply curious where your concerts actually are.

![System map: the settracker app on your device, Supabase, Vercel, GitHub and the outside services each one calls](https://raw.githubusercontent.com/HoltropAF/concert_tracker/main/docs/readme/system-map.png)

## The three parts

The app itself runs on your phone or in your browser. It is a web app that installs like a normal app and keeps a copy of your shows on the device, which is why it opens and works without a connection.

**Supabase** is the home of your account and your data. It handles sign-in by emailing you a link, stores your shows and settings in a database, and keeps your photos in private storage.

**Vercel** serves the app to your device and runs a handful of small server functions. Those functions do the things a phone shouldn't do itself: they hold the keys for outside services, and they read websites such as setlist.fm, Ticketmaster and venue agendas on the app's behalf. A few services are simple enough that the app talks to them directly: Spotify, MusicBrainz and OpenStreetMap.

The code lives on GitHub. Every push runs the tests, and Vercel publishes the new version.

## Where your data lives

Each show is stored in Supabase as a single record holding everything about that night: the setlist, support acts, friends, costs and notes. Your settings are one more record. There are no separate lists of artists, venues, friends or songs anywhere. The app works those out from your shows every time it draws a screen, which is why fixing a misspelled artist in one show immediately fixes the Artists tab too.

Photos are shrunk before upload and stored in a private folder that only your account can open. Every read and write in Supabase is limited to the signed-in person's own data, so one user can never see another's log.

Two things never leave your device. Ticket files, the PDFs and images you attach as tickets, are stored only where you added them. And if you use the demo without signing in, everything you do stays in that one browser.

For keeping your own copy of all this, see [[Backing up your data]].

## What happens when you save

When you edit a show, the app first writes the change to your device and updates the screen, so it feels instant and works offline. As soon as there is a connection it sends the change to Supabase. It sends only the fields you touched, and it checks that the show hasn't been changed from another device in the meantime; if it has, it fetches the latest version and applies your change on top. Changes made offline simply wait on the device until you're back online.

## The server functions

Each file in the `api/` folder is one function. The three keys are optional and are set in Vercel, never in the app itself. Without a key, the feature that needs it stops working and the rest of the app carries on.

| Function | What it does | Key |
|---|---|---|
| `/api/setlist` | Searches setlist.fm and imports a setlist | `SETLISTFM_API_KEY` |
| `/api/festival` | Reads a festival's line-up from setlist.fm | none |
| `/api/upcoming` | Finds upcoming shows on Ticketmaster and Mojo | `TICKETMASTER_API_KEY`, optional |
| `/api/venues` | Looks up a venue by name and city | `TICKETMASTER_API_KEY` |
| `/api/show-times` | Finds door and stage times for a show | `TICKETMASTER_API_KEY`, optional |
| `/api/venue-updates` | Checks a venue's website for an artist you're waiting on | none |
| `/api/artist-images` | Searches for an artist photo | `SERPAPI_API_KEY` |

The two Supabase values the app needs, `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`, are a different kind of key. They are built into the app and visible to anyone, which is safe because Supabase only ever hands out a person's own data. Server keys must never get the `VITE_` prefix, since that would publish them the same way.

## How the code is organised

Almost everything you see on screen is in one large file, `src/components/ConcertTracker.jsx`: the tabs, the show editor, the stats and the settings. Smaller pieces that were split off sit next to it in `src/components/`, such as the sign-in screen, the venue map and the Spotify matcher. `src/App.jsx` is the front door that decides whether to show sign-in, the demo or your log.

All reading and writing of your data goes through `src/hooks/useSupabase.js`, with `useOfflineLibrary.js` looking after the copy on your device. The `src/lib/` folder holds logic that has no screen of its own, like setlist handling, backups and photos, and most of it comes with tests.

On the server side, `api/` holds the functions from the table above and `server/` the helpers they share. `supabase-schema.sql` describes the database and is run once when you set up your own copy.

If you want to start changing things, [[Local development]] is the next page to read.
