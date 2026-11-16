# Features

The app has five tabs at the bottom: **Shows, Artists, Songs, Venues, Friends**. Stats live behind a small icon at the top-left of the header, and Settings behind the **⋯** icon at the top-right — both are reachable from any tab.

For step-by-step instructions, see [[Using the app]].

## Logging a show

Tap the **+** button (top right of the Shows list) to start. It walks you through three quick questions instead of one long form:

1. **What are you logging?** — Offline show / Online show / Festival
2. **When is it?** — Already happened / Coming up
3. *(if coming up)* **Got a ticket?** — Yes takes you to the full form; No saves it as **Want to go** instead

Want-to-go entries skip the fields that don't apply yet — no rating, no setlist tools, no ticket details — since none of that exists before you've actually been. You can come back later and mark tickets as bought, which brings the rest of the form back.

The form itself opens with just the essentials (artist, date, venue) and tucks setlist, financial, friends, and notes into labelled sections you open only if you need them.

## Shows tab

- One list covering Want to go, Upcoming, and Past shows together, with filters to isolate any of them
- Filter by year (multi-select), type (concert/festival/online), friend, venue, rating, genre, country, solo, has photo
- Sort by newest / oldest / A-Z / rating / price
- Compact/expanded list view toggle, plus a calendar view
- An **Activity** section with a shows-per-year bar/line chart -- tap a bar to filter the list to that year (tap more than one to combine years)

## Artists tab

- Every artist you've seen, aggregated across concerts, festival lineups, and support slots
- Track artists you want to see live, separate from ones you've actually seen
- Tap an artist for their full history: times seen, avg rating, top friend, money spent, songs heard live
- Filter by genre, times seen, has upcoming

## Songs tab

- Every song heard live, pulled from setlists
- Ranked by times heard, with gold/silver/bronze markers for your top 3
- Link songs to Spotify for album art, duration, and popularity
- Filter by linked/unlinked, concert/festival

## Venues tab

- Every venue you've been to, with a real map (pins, tap to open in Google Maps) -- new venues are geocoded automatically as you add them
- Track venues you want to visit, separate from ones you've been to -- shown on the map in their own colour
- Tap a venue for parking info, public transport notes, website, rooms/stages, and tags you've added yourself
- Filter by country, minimum visits, want-to-go only

## Friends tab

- Everyone you've been to concerts with
- Add a friend manually even before you've logged a show with them
- Tap a friend for shows together, upcoming plans, and a taste-overlap breakdown
- Filter by minimum shows together, has upcoming
- Sort by most shows / A-Z / most recent

## Stats

- **Summary** -- total shows/festivals/countries (with a "+N upcoming" badge on each), cumulative shows over time, spending per year, genre and venue-size breakdowns
- A year filter at the top of Summary scopes everything on the page, including the spending chart

## Settings

- Light or dark mode, six colour themes
- Rating system (5-star or 10-star) -- converts your existing ratings automatically if you switch
- Manage genres, subgenres, languages, venue sizes, merch categories
- Show/hide parking, transit, rooms, and tags on venue pages individually
- Export / import data (JSON and CSV)
- Push notifications for ticket on-sale reminders
- Log out

## Other

- Works offline once loaded, installable as a PWA (add to home screen) -- changes made offline are sent when you're back online (see [[How it works]])
- Android back button navigates within the app instead of closing it
- Guest mode -- try the app with sample concerts, no account needed
- "Database is napping" screen if Supabase is paused, with a direct restore link
- Costs (tickets, merch) can be itemised -- e.g. a base ticket plus a fan-club add-on -- and they're summed automatically everywhere stats are shown
