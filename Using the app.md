# Using the app

How to do the everyday things: add a show, add a festival, import a setlist, find a show again. For a list of everything the app can do, see [[Features]].

---

## Adding a show

Tap **+** (top right of the Shows list). It asks three quick questions:

1. **What are you logging?** — Offline show / Online show / Festival
2. **When is it?** — Already happened / Coming up
3. *(if coming up)* **Got a ticket?** — Yes opens the full form; No saves it as **Want to go**

Want-to-go entries skip rating, setlist, and ticket fields since none of that exists yet. You can mark tickets as bought later, which brings the rest of the form back.

**In the full form, fill in:**

- **Artist** — the headliner's name. Start typing and suggestions appear from your existing concerts.
- **Date** — when it was (or will be)
- **Venue** — the venue name
- **City + Country** — where it was
- **Tour** *(optional)* — the tour name
- **Support acts** *(optional)* — tap the field and type a name, press Enter to add. You can give each act a role: Support, Guest, or Headliner.
- **Genre / Subgenre** *(optional)* — helps with stats and filtering
- **Language** *(optional)* — what language the artist performed in
- **Venue size** *(optional)* — Club / Small hall / Mid-venue / Arena / Stadium
- **Rating** — tap a star to rate the night (once it's happened)
- **Tickets** — add one or more priced line items (e.g. base ticket + a fan-club add-on); they're summed automatically
- **Friends** — who you went with. Tap a name to add, or type a new one.
- **Solo** — toggle on if you went alone
- **Notes** — anything you want to remember
- **Merch** — tap **+ merch item** to log what you bought and what you paid

Tap **Save** when done.

---

## Adding a festival

Pick **Festival** in step 1 of the add flow. A festival works differently from a concert:

- **Festival name** — goes in the Artist field (e.g. "Lowlands 2024")
- **Start date + End date** — for multi-day festivals
- **Venue / Grounds** — the festival site name
- **Acts** — this is the important part. Tap **+ artist** or paste a setlist.fm festival URL to import the lineup automatically. Each act has:
  - A **name**
  - A **day** (if it's a multi-day festival)
  - A **♥ highlight** — mark your favourites

The acts you add here are what appear in your **Artists** tab. A festival called "Lowlands 2024" won't show up as an artist; only the individual acts do.

> **Tip:** If you saw an artist at a festival AND at their own concert, add them in both places. The app combines all their appearances into one artist page.

---

## Viewing and editing a show

Tap any show to open it. You'll see all the details you entered, plus any setlist.

To make changes, tap **Edit** (top right). Change whatever you need, then tap **Save**.

To delete, open a show → tap **Edit** → scroll to the bottom → **Delete**.

---

## Importing a setlist

Inside a show, open the **Setlist** section.

**Option 1 — From setlist.fm:**

1. Find the show on setlist.fm in your browser
2. Copy the URL from the address bar
3. Paste it into the setlist field in the app, and the songs load automatically

If you run your own copy, setlist import needs a setlist.fm key set in Vercel. See [[How it works]].

**Option 2 — Manually:**

Type song names one by one. Press Enter after each one.

---

## Finding a show again

On the **Shows** tab:

- **Upcoming** shows sit at the top, separate from past shows
- The **search bar** finds a show by artist, venue, city, friend name, or tour name
- The **All / Shows / Festivals** dropdown filters by type
- **Sort** orders by newest, oldest, A→Z, price, or rating
- **Filters** narrows by friend, venue, rating, genre, country, or solo shows
- The **☰** button toggles compact view (smaller cards, more shows visible)

---

## How artists are counted

The **Artists** tab lists every artist you've seen, with how many times. It combines:

- Shows where they were the headliner
- Times they appeared as a support or guest act
- Times they were listed as a festival act

Tap an artist for their full page: when you first saw them, average rating, and every show they appeared in.

---

## On more than one device

Open the app on any device and sign in with the same email. Your shows sync automatically. Ticket files are the exception: they stay on the device you added them on.
