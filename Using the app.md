This page covers the things you'll do most: adding shows and festivals, and finding a show again. For an overview of what's in each tab, see [[Features]].

## Adding shows

<img src="images/how-add-button.jpg" align="right" hspace="14" width="230" alt="The Shows tab with 1 the round plus button at the bottom right, which adds a show, and 2 the compass in the middle of the bottom bar, which opens Home">

Everything starts with the round **+** button (**1**) at the bottom right of the Shows tab. The compass (**2**) in the middle of the bottom bar is Home. Every button in the bar works from anywhere, also from inside a show; tap the tab you are on to go back to its start.

<img src="images/how-add-choice.png" align="left" hspace="14" width="230" alt="The Add a show screen: 1 marks the show type row, 2 marks the three choices Want to go, I have tickets and I went">

The next screen asks two things. First pick the kind of show (**1**): a concert, an online show or a festival. Then say where it stands (**2**). **Want to go** is for your wishlist, **I have tickets** for one you have a ticket for, and **I went** for a show you've already seen. A show then walks three steps, shown in a small strip at the top of its page: Want to go, Tickets, Went.

<img src="images/how-add-steps.png" align="right" hspace="14" width="230" alt="Adding a concert: six numbered steps at the top, Who, Where, Night, Photo, Songs and Costs, with the Who step open">

Then a concert is filled in a few short steps, with **Next** and **Back** at the bottom. You can tap any step at the top to jump to it, and **Save** works as soon as the required fields are there.

- **I went:** Who, Where, Night (rating, who you went with, tags, notes), Photo, Songs and Costs. Only the artist, date, venue, city and country are required.
- **Want to go:** Who, Where and Sale. Only the artist is required.
- **I have tickets:** Who, Where and Tickets (price, type, seat, a ticket file and who is going).

Later you don't type things twice. **I got tickets** on a Want to go show, and **Log this show** after the night, open the same steps with **Already filled in** at the top.

For the setlist, the **Songs** step walks you through it: search on setlist.fm, copy the link of the right show, paste it and tap **Import**. You can also add songs yourself.

A photo is framed on the whole picture: tap **Square** (lists, ATF and Memories) or **Wide** (the show page), then drag the frame.

Festivals are still filled in on one form with tabs.

As you type an artist or friend, the app suggests names you've used before. Picking the suggestion keeps your lists free of duplicates.

<img src="images/lineup.png" align="left" hspace="14" width="230" alt="A festival's Lineup tab: six acts seen over three days, listed per day, with the hearted ones marked">

A **festival** works a little differently. It has a name, a start and end date, and a site, but the part that matters is the list of acts. Add each artist you saw, or paste the festival's setlist.fm link to import the line-up in one go. For a multi-day festival you can say which day each act played, and mark your favourites with a heart. The acts are what count: a festival called "Lowlands 2023" never appears under Library → Artists, but every act you list under it does, combined with any other time you saw them.

To change a show later, tap it to open it and then tap **Edit** at the top right. Delete is at the bottom of the edit screen.

<br clear="all">

### Importing a list of shows with an AI

On **Add a show**, **Import from an AI** helps when your concerts live in a list, a spreadsheet or your memory. The app gives you a ready-made prompt: copy it, give it to an AI together with your list, and paste the answer into the box. The app sends nothing anywhere.

It works in four small steps: **choose what the shows are** (**I went**, **I have tickets** or **Want to go**), **copy the prompt**, **paste the answer**, then **check and save**. The preview shows what is ready, what is already in your log (left out unless you tick the box) and which lines need a fix, with the reason. Nothing is saved until you tap **Save**.

**Want to go** has its own prompt. Give the AI some artists, a tour post or a screenshot; artists without a date yet are kept, and if it knows when tickets go on sale, that time is saved with the show.

The format is one show per line, fields separated by `|`:

```
settracker import v1
date | artist | venue | city | country | type | rating | notes
2023-10-14 | The National | AFAS Live | Amsterdam | Netherlands | concert | 4 | Great night
2023-08-18 | Lowlands | Walibi Holland | Biddinghuizen | Netherlands | festival | 5 |
```

Only the date and the artist are needed (for **Want to go** the date may be empty). `type` is `concert` or `festival`, `rating` a whole number from 1 to 5 and `notes` a short text. Dates are best as YYYY-MM-DD; day-month-year (14-10-2023) and "14 Oct 2023" are understood too. Code fences, the header line, bullets and markdown tables in the AI's answer are fine. **Restore a backup** on the same screen restores a complete backup, just like **Settings → Data**.

## Finding them again

<img src="images/how-find.png" align="right" hspace="14" width="230" alt="The Shows list: 1 the search bar, 2 Sort and Filters inside it, 3 the compact view button">

Shows you have a ticket for are behind the **Upcoming** button, and your wishlist behind **Want to go**. Tap the magnifier to open the search bar (**1**); it looks through artists, venues, cities, friends and tour names. **Sort** and **Filters** (**2**) narrow the list further, and the icon at the top right (**3**) switches to smaller cards so more shows fit on the screen.

Your log follows you: sign in with the same email on any phone or computer and your shows are there. The one exception is ticket files. A PDF or image you attach as a ticket stays on the device you added it on.

<br clear="all">

## Keeping your data safe

Your shows are stored online, so losing your phone doesn't lose your log. It's still worth keeping a copy of your own, especially before a big import or before trying something new.

<img src="images/import-export.png" align="right" hspace="14" width="230" alt="Settings, Data: 1 download a backup, 2 export a spreadsheet, 3 import from a file or AI">

Everything is in one list: tap **Settings** (bottom right) and open the **Data** tab. Tap a row to open it. **Download a backup** shows when you last made one.

A **complete backup** (**1**) is the one to make now and then. **Download** saves a single file with your shows, your preferences, the details of your friends and venues, and your uploaded photos. Put it somewhere safe, like Google Drive or iCloud. To put it back, tap **Restore** next to it and choose the file.

**Export** (**2**) is for looking at your shows somewhere else. It gives you a spreadsheet you can open in Excel or Google Sheets, for everything or for one year. It holds the show records only, without your settings and photos, so it is not a replacement for the complete backup.

**Import** (**3**) goes the other way. If your concert history already lives in a spreadsheet or another file, the app can read XLSX, CSV and JSON files, and shows you what it found before anything is added.

One thing a backup doesn't include is your ticket files. They are stored only on the device you added them on and are never sent anywhere, so keep the original PDFs and images. [[Developer guide]] explains what is stored where.

## Who can see your data

On the shared app, your log is yours alone. You sign in with your email address, and the database only ever hands a signed-in person their own shows, settings and photos, so no other user can see or change them. There is no advertising or tracking code in the app. If you add an optional birthday in Settings → Profile, it is stored with your other settings (on this device in guest mode, in your own account otherwise) and used only for a small surprise on the day.

What is stored about you is your email address, for signing in, and whatever you put in your log. The shared app runs on a database owned by its maker, [@annuhfloor](https://www.threads.com/@annuhfloor). As with any online service, the person who runs the database is technically able to look inside it. If that matters to you, the [[Setup guide]] shows how to run your own copy, where you are the only one with access.

A few features ask outside services for information, and to do that they send the name you're looking up: setlist.fm for setlists, Ticketmaster and MOJO for upcoming shows and times, OpenStreetMap to place a venue on the map and to draw the map itself, MusicBrainz for facts about an artist such as their debut and members, and an image search when you look for an artist photo. Spotify is only involved if you connect it yourself. Ticket files never leave your device.

To remove your data, go to Settings → Data → **Advanced** → **Delete all data**. It deletes all your shows, your photos and every setting, and it cannot be undone, so make a backup first if you might want them back. Your sign-in email itself stays registered; ask the app's maker if you want that removed too.

That is all you need to get going. [[Features]] describes everything else the app can do: setlists, shows you have tickets for, your wishlist, photos, favourites, costs, sharing and settings.
