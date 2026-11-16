# How it works

Where the app runs, where your data is kept, which outside services it talks to, and how the code is laid out. Useful if you want to change something in your fork, or just want to know where your concerts actually are.

---

## The big picture

The app itself runs in your browser. **Supabase** holds your account and your data. **Vercel** serves the app and runs a handful of small server functions. Everything else is an outside service that one of those reaches.

```mermaid
flowchart LR
  subgraph Device["Your phone or browser"]
    App["settracker app<br/>React + Vite, installable PWA"]
    SW["Service worker<br/>keeps the app opening offline"]
    Local["On-device storage<br/>library copy, unsent saves,<br/>ticket files, photo cache"]
  end

  subgraph Supabase
    Auth["Auth<br/>emailed magic link"]
    DB["Postgres<br/>concerts, settings"]
    Photos["Storage<br/>private photos bucket"]
  end

  subgraph Vercel
    Site["Static site<br/>the built app"]
    Api["Serverless functions<br/>7 /api endpoints"]
  end

  GitHub["GitHub<br/>source, tests on every push"]
  Direct["Spotify, MusicBrainz,<br/>OpenStreetMap"]
  ViaApi["setlist.fm, Ticketmaster, SerpAPI,<br/>venue and promoter websites"]
  Cron["cron-job.org<br/>optional keep-alive ping"]

  App <-->|"sign-in, sync, photos"| Supabase
  App -->|"loads the app, calls /api"| Vercel
  App -->|"called straight from the app"| Direct
  Api --> ViaApi
  GitHub -->|"deploys on push"| Vercel
  Cron --> Supabase
```

---

## Where each kind of data lives

| Data | Kept in | Good to know |
|---|---|---|
| Shows | Supabase table `concerts`, one row per show | The whole show is one JSON blob: setlist, support acts, friends, merch, notes. A copy sits on your device so the app works offline. |
| Settings | Supabase table `settings`, one row per user | Also one JSON blob: tag lists, saved venues, friend groups, display choices. |
| Artists, venues, friends, songs | Nowhere of their own | There are no tables for these. The app works them out from the text inside your shows each time it draws a screen. |
| Photos | Supabase Storage, private `photos` bucket | Resized to 1280px before upload, stored under your user id, shown through temporary signed links. |
| Ticket files | On the device only | Not synced to Supabase, so a ticket added on your phone is not on your laptop. |
| Guest mode data | The browser's `localStorage` | Used when nobody is signed in. Stays in that one browser. |
| Unsent changes | On the device | Edits made offline wait here and are sent when the connection returns. |

Row-level security in Supabase limits every read and write to the signed-in user's own rows. That is why the Supabase URL and anon key can safely be built into the app.

See [[Backing up your data]] for getting a copy out, and [[Keeping your database alive]] for the free-plan pause.

---

## How a saved change travels

1. You edit a show. The app works out which fields changed, not the whole show.
2. That change is written to the device first, and the screen updates straight away.
3. When there is a connection, the app reads the current row from Supabase and applies only the changed fields to it.
4. It writes the row back only if nothing else changed it in the meantime. If another device got there first, it re-reads and tries again, up to three times.
5. Once Supabase confirms, the change is removed from the waiting list on the device.

---

## The server functions on Vercel

Each file in `api/` becomes one web address. They exist so API keys stay off the phone, and so the app can read websites that would refuse a browser.

| Endpoint | What it is for | Reaches | Key needed |
|---|---|---|---|
| `/api/setlist` | Search for a concert, import a setlist by link or by artist and date | setlist.fm | `SETLISTFM_API_KEY` |
| `/api/festival` | Read a festival page to import its line-up | setlist.fm | none |
| `/api/upcoming` | Find upcoming shows | Ticketmaster, Mojo | `TICKETMASTER_API_KEY` (optional) |
| `/api/venues` | Look up a venue by name and city | Ticketmaster | `TICKETMASTER_API_KEY` |
| `/api/show-times` | Find door and stage times for a show | Ticketmaster, Mojo, venue websites | `TICKETMASTER_API_KEY` (optional) |
| `/api/venue-updates` | Check a venue's own website for an artist you are waiting on | The venue's website | none |
| `/api/artist-images` | Search for an artist photo and import the chosen one | SerpAPI | `SERPAPI_API_KEY` |

### Keys and where they go

| Key | Set in | Needed for |
|---|---|---|
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Vercel and your local `.env` | The app itself. Public by design. |
| `SETLISTFM_API_KEY` | Vercel only | Setlist search and import |
| `TICKETMASTER_API_KEY` | Vercel only | Venue lookup; better results for upcoming shows and show times |
| `SERPAPI_API_KEY` | Vercel only | Artist photo search |
| Spotify client ID | Settings, inside the app | Linking songs and making playlists. No secret is needed. |

The three server keys are optional. Without one, that feature stops and the rest of the app carries on. Never give them a `VITE_` prefix: anything starting with `VITE_` is built into the app and visible to everyone.

---

## How the code is organised

| Path | What is in it |
|---|---|
| `src/main.jsx`, `src/App.jsx` | Start-up. Decides between the sign-in screen, guest mode and the app, and hands the data down. |
| `src/components/ConcertTracker.jsx` | Most of the app in one large file: shows list and calendar, show detail and editor, artists, songs, venues, friends, stats, photo wall and settings. |
| `src/components/` | Smaller pieces pulled out on their own: Spotify matching, ticket files, venue map, wishlist updates, sign-in screen, welcome flow. |
| `src/hooks/` | `useSupabase.js` is the only place that reads and writes user data. `useOfflineLibrary.js` handles the device copy and the waiting list. |
| `src/lib/` | Plain logic with no screen attached: setlist rows, show times, calendar export, backup, photos, Spotify login. Most files have a test file beside them. |
| `api/` | The seven Vercel functions listed above. |
| `server/` | Helpers the functions share: the Ticketmaster client, and readers for Mojo, Ziggo Dome, AFAS Live and other venue websites. |
| `scripts/test.mjs` | Runs the tests. `npm run build` runs them first, so a failing test stops a deploy. |
| `supabase-schema.sql` | The two tables, the photos bucket and the access rules. Run once when setting up a new Supabase project. |
| `public/`, `docs/` | Icons, the changelog and the setup page; plans and audits. |

Changing how a screen looks almost always means working in `ConcertTracker.jsx`. See [[Personalising your fork]] for the most common edits.
