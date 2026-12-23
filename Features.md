This page describes everything settracker can do. The app has a bar along the bottom: **Shows**, **Library** (Artists, Songs, Venues and Friends, in a purple bar across the top), the round compass button in the middle, which is Home (**all the music**), **Stats** (Year and Badges) and **Settings**. A round **+** floating at the bottom right of Shows adds a show. The other buttons have their names under them, and the bar follows your accent colour and theme, in dark and light. On Shows, one line under the title gives your number of shows and the days until the next one; tap it to open that show. Swipe left or right to move between the sections of Library and of Stats (on Venues, swipe above or below the map, since dragging on it moves the map). If you just want to get started, [[Using the app]] shows how to add your first show.

## Your shows

<img src="images/tab-shows.jpg" align="right" hspace="14" width="200" alt="The Shows tab with the demo library: the title with its icons, the type tabs, Upcoming and Want to go, and past shows grouped by year, each with a square picture">

**Shows** is the heart of the app: one list with everything you've been to, everything you have a ticket for, and everything you'd still like to see. A show can be a concert, a festival or a livestream, and it holds as much or as little as you want: the tour, support acts, a rating, a photo, what the ticket and merch cost, who came along, the setlist and your notes.

Past shows are grouped by year, each on a card with a square picture (or the artist's first letter), tinted by what it was: concert, festival or online, which also gets a 📺. A 💧 marks a night you cried. **Upcoming** and **Want to go** are two buttons above the list; each opens in the middle of the screen. The icons beside the title open the search bar with **Sort** and **Filters** inside, the photo wall, and the compact view, which fits more shows on the screen.

A **festival** is one entry with a list of acts underneath. You say which day each act played and mark your favourites with a heart, and every act then counts under Library → Artists as if you'd seen them at their own show.

<br clear="all">

## Getting shows in without typing

<img src="images/how-add-form.png" align="left" hspace="14" width="210" alt="The Add concert form: 1 the artist field, 2 the setlist.fm link box with the Fill button, 3 the four tabs, 4 the Save button">

You rarely have to type a whole show. If it is on setlist.fm, paste its link into the box under the date (**2** in the figure) and tap **Fill**: the app fills in the artist, date, venue, tour and the complete setlist. Without a link, **Auto-fill from setlist.fm** looks the show up from the artist and date you entered. A festival's setlist.fm link imports its whole line-up in one go.

The app also helps while you type. Artists, venues and friends you've used before appear as suggestions, your most visited venues are one tap away, and a new venue is placed on the map automatically.

<img src="images/import-export.png" align="right" hspace="14" width="210" alt="Settings, Data: 1 download a backup, 2 export a spreadsheet, 3 import from a file or AI">

If your concert history already lives somewhere else, you can bring it in at once. Under Settings → Data, **Import from a file or AI** (**3**) reads a spreadsheet (XLSX or CSV) or a JSON file and shows you what will be added before anything is saved. The same list exports your shows as a spreadsheet (**2**) and downloads a complete backup, photos included (**1**). [[Using the app]] explains those in more detail.

<br clear="all">

## Setlists and songs

<img src="images/setlist-view.png" align="right" hspace="14" width="220" alt="A show's Setlist tab as a timeline of the night: the doors and show times, the support act opening, then the show and a moment in the middle of it">

A setlist is the list of songs played at a show. It turns your log from a list of dates into a record of what you actually heard. You find it on the **Setlist** tab of a past show, with a separate list for the headliner and for each support act. For a DJ set, tick **DJ set, no setlist** when you edit the show; it then stops showing under **Finish your shows**.

Besides importing from setlist.fm (**4** in the figure), you can build or correct a setlist by hand. In the editor you add songs one by one with the buttons under the list (**5**) and choose where each goes, add **sections** such as "Encore" or a note about where on stage something happened, and group songs that were played together as a **medley**. Songs can be dragged into a different order by their handles (**1**).

<img src="images/setlist-edit.png" align="left" hspace="14" width="220" alt="The setlist editor: 1 the handles for reordering, 2 the Edit button of a song, 3 a song's extra options, 4 the setlist.fm link box, 5 the Song, Section and Medley buttons">

Every song can carry a few extras, which open with its **Edit** button (**2**, **3**): whether it was a remix or unreleased at the time, a note such as "acoustic version", whose song it was if it was a cover, and which guest joined for it. A few small markers are there for the memories: **Cried here**, **Changes nightly** for the slot in the set that is different at every show, and **Knew it already** or **Discovered live** for whether the song was new to you.

All of this comes together under **Library → Songs**, which ranks every song you've heard live by how many times you've heard it, with gold, silver and bronze for your top three. If you connect Spotify in Settings → Links, you can link songs to their Spotify versions for album art, and make a playlist of the night.

<br clear="all">

## Connecting Spotify

Spotify is optional, and connecting it takes a few minutes the first time, because Spotify asks every person to register a small "app" of their own. It is free and you only do it once.

1. In settracker, open Settings → **Links** and tap **Set up** next to Spotify. The guide there shows the exact web address of your settracker; keep it at hand.
2. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard), sign in with your normal Spotify account, and create an app. The name and description can be anything.
3. In that app's settings, add the address from step 1 as a **Redirect URI**, exactly as shown, and save.
4. Copy the app's **Client ID**, paste it into the box in settracker, and save.
5. Tap **Connect Spotify** and approve the request.

From then on you can link the songs in your setlists to their Spotify versions, which adds album art, and make a private playlist of a night in your Spotify account. settracker only asks for permission to create playlists; it cannot see what you listen to. Spotify has its own limits for these personal apps: the account that owns the app needs Premium, and at most five accounts can use it.

<br clear="all">

## Shows you're going to

<img src="images/upcoming.png" align="right" hspace="14" width="330" alt="An upcoming show. a: the General tab with 1 the tabs, 2 the pencil that adds to Your evening, 3 the faces of the people you go with, under the steps strip Want to go, Tickets, Went. b: the Timetable tab with the times">

A show you have a ticket for looks different from one you've already seen. Instead of a rating and a setlist, it gives you what you need before and on the night, spread over a few tabs.

**General** (panel **a**) is your plan: **Your evening** with where and when you meet, a link that opens directions to the venue and the times of the night, and the faces of who you're going with. **Timetable** (panel **b**) holds the times of the evening: doors, show start, expected end and a VIP start. If you don't need the VIP row, switch it off under Settings → Shows → **Show day**, or for a single show. The app can look these up on Ticketmaster, MOJO and the venue's own website and shows what each one says, or you type them in yourself. From there you can also add the show to your phone's calendar.


<img src="images/tickets.png" align="left" hspace="14" width="230" alt="The Tickets tab: a Your ticket box with type, price, seller, order number and seat map, and a box that says where your ticket is">

**Tickets** is where your ticket lives. **Your ticket** lists the type and block, price, where you bought it, the order number and a seat map picture you add yourself; tap a row to change it. **Where your ticket is** holds a PDF or photo, a link, or the name of the app it is in. Ticket files and the seat map stay on the device you added them on. While the ticket is your only cost there is no **Costs** tab; add more with **Other costs**. **Costs** then shows the total with a coloured bar for tickets, merch, travel and the rest, and what is left of your budget.

On the day itself, a floating **Today** button appears. It opens a panel for tonight's show with your ticket, your plan, your companions and your checklist, so everything is one tap away at the door. Afterwards the entry becomes a normal past show, ready for a rating, photos and the setlist.

<br clear="all">

## Your wishlist and finding new shows

<img src="images/discover.png" align="right" hspace="14" width="210" alt="Discover upcoming shows: 1 the search fields, 2 the Find upcoming shows button, 3 Review show on a result">

<img src="images/want-to-go.png" align="right" hspace="14" width="230" alt="A Want to go show: the steps strip, a Tickets box and a Decide box, and the buttons I got tickets and Not going">

Shows you only hope to go to are saved as **Want to go**. They need just an artist and whatever else you already know, and they skip everything that doesn't exist yet. The app keeps an eye on them: when it finds new details, such as a date or a venue, it shows a notice on that show, and nothing changes until you accept it. The page is two soft boxes: **Tickets** (on sale, buy at, price, ticket options, and **Advanced** for missing details, sources and updates) and **Decide** (going with, budget, notes). Tap a row to change it. **I got tickets** moves the show on; **Not going** asks first, then removes it. **Edit** opens the same steps as adding a show (who, where, then the ticket sale, or your ticket for an upcoming show), and you can save from any step.

On the Tickets page the evening counts down the days, **Take with you** appears the day before, and **I went** shows up from 23:00 on the day. The people you go with sit as small faces beside the title (or "just me"). **Your evening** has a small pencil to add a stop (Leave home, Dinner, VIP entry …) or to pick a row from the timetable.

To find shows you don't know about yet, tap the round **+** on the Shows tab and choose **Discover upcoming shows**. Search by artist, venue or city and the app lists what Ticketmaster and MOJO have, with the date, the venue and whether tickets are on sale. **Review show** adds one to your log, and **Copy invite** gives you a short message to send to a friend. settracker doesn't sell tickets; the link under each result opens the seller.

You can keep a wishlist of artists you still want to see and venues you still want to visit in the same way, on their own tabs.

<br clear="all">

## Photos, ratings and favourites

<img src="images/card-icons.png" align="right" hspace="14" width="230" alt="The Shows page with small icons under the stars of each show">

**Card icons** sit under the stars on the Shows page: your tags (such as Cried), ticket add-ons (barricade, VIP, soundcheck, hi-touch, send-off, early entry) and things the app notices itself (surprise song, live debut, online, abroad, festival, ticket sale). A card shows up to two; pick which when you edit, add or log a show. For a show still to come, the choice is on the last step (**Tickets** or **Sale**), where you can also add your tags. Barricade is always one of the choices; picking it also ticks the add-on on your ticket. VIP is a standard ticket type and gets the same icon as the VIP add-on. **+ Add** makes a new ticket type or add-on while you add or edit a show. Under **Settings → Look → Tags & icons** you choose colourful or theme icons and make your own tags. Abroad needs a default country in your settings. Add-ons you name yourself get an icon too, and Cried is always a tag. Festivals have a ticket type and add-ons as well, once you are going.

<br clear="all">

<img src="images/memories.png" align="left" hspace="14" width="210" alt="The Night step when editing a past show: 1 the rating, 2 who you went with, 3 notes">

The **Memories** tab of a show you attended shows your notes, the song of the night and the song you cried at, and the Spotify playlist button. Frame a photo once for both shapes: a square and a wide box, each dragged on the whole picture. **Edit** on a past show walks the same six steps as adding one (Who, Where, Night, Photo, Songs, Costs); tap a step to jump to it and save from any of them. Who was there, your rating and your notes are on **Night**, the photo on **Photo**. A show without a photo of its own uses the artist's picture on its card. The photo appears on the show's card and at the top of its page. All your show photos together form the **Memories** wall, reachable from the camera icon on the Shows tab. Photos are private to your account, and a copy stays on your device so they show offline too.

Ratings start at five stars; you can switch to ten in Settings → Shows and your existing ratings are converted. For the nights that deserve more than a rating there is the **all-time favourite**, ATF for short: mark it under **Tags** on the **Night** step, and the **ATF** button among the year filters shows only those.

<img src="images/favourite-tags.png" align="right" hspace="14" width="300" alt="The Tags card on the Night step: 1 a tag, 2 the all-time favourite button">

**Tags** are free labels for anything else you want to find again. The app comes with one, **Cried**, and you can add your own, such as "front row" or "birthday". Next to tags, each show has fixed labels for genre, subgenre, language, venue size and the kind of ticket you had. You pick each from a list, and the lists are yours to change in Settings.

Sometimes the app brings a memory to you. When today is the anniversary of a show you went to, an **On this day** bubble appears, and tapping it takes you back to that night.

<br clear="all">

## Artists

<img src="images/artist-page.png" align="right" hspace="14" width="200" alt="An artist page: the name, times seen live, tabs for Overview, Shows, Songs and Info, and your rating, their country, debut year and fandom">

You never add an artist on its own. **Artists** collects everyone you've seen live, whether they headlined, opened for someone else, or played a festival you went to. Tap one for their page: how often you've seen them, your average rating, where they're from, when they debuted, how many albums they have and what a ticket cost you on average. Further tabs list every show you saw them at and every song you've heard them play.

The **Info** tab is for what you know about the artist. You can say whether they are a solo artist, a group, a duo or a side project, and list a group's members. From then on you can record for each show whether the full group played or someone was missing. Info also keeps important dates, such as the debut or members' birthdays, and the app can remind you with a small bubble on the day itself. Each artist can have a photo of their own, which you upload or pick from an online search.

<br clear="all">

## Friends

<img src="images/friend-page.png" align="left" hspace="14" width="220" alt="A friend's page: tabs for Overview, History, Photos and Stats, with shows and venues together, the average rating and details such as your first show">

**Friends** shows everyone you've been to shows with, with your most frequent companions on top. A friend's page tells the story of going to shows with that one person: the totals, every night together on one timeline, the photos, what you've spent together, and how much your tastes overlap. You can share that history with them as an image or as text.

If the same person ended up in your log under two names, such as "Sophie" and "Soph", you can merge them. You can add a friend before you've logged a show together, and put friends into groups, which makes filtering by "work friends" a single tap.

<br clear="all">

## Venues

<img src="images/tab-venues.jpg" align="right" hspace="14" width="200" alt="Library with Venues selected in the purple bar: venues visited, shown as pins on a map of north-west Europe">

**Venues** lists every place you've been and puts them on a map, with venues you'd still like to visit in their own colour. A venue's page shows how often you've been, what you've spent there, your average rating and how many artists you've seen, with a link that opens it in your maps app.

The pins drop onto the map one after another (they just appear with Reduce Motion on). Under the map, a line tells you roughly how many kilometres lie between your venues, show to show, counted as a straight line in date order. It only uses map positions already saved in the app, so shows whose venue has no position yet are left out, and it needs no home address. As before, the map itself is drawn from OpenStreetMap tiles, which your device downloads from OpenStreetMap.

There is room for the practical notes you'll want next time: parking, public transport, the website and the rooms inside the building. If a venue is missing from the map, a **Map positions** line appears in Library → Venues, where you let the app look the place up or put the pin there yourself.

<br clear="all">

## Costs and stats

<img src="images/costs-edit.png" align="left" hspace="14" width="200" alt="The Costs step: 1 ticket type and add-ons, 2 the tickets line, 3 the merch line, 4 add another cost">

On the **Costs** step, when you add or edit a show, you record what kind of ticket you had and what it cost; tap the tickets or merch line to change its amounts. A ticket can have several lines, such as the ticket itself, a fee and an add-on, and the app adds them up. Merch works the same way, and anything else, like travel or a hotel, goes under other costs. The show's **Financial** tab then gives you the total, the cost per song, and a one-line verdict that sets the price against your rating.

**Home** (the compass) is **all the music**: one line with your concerts, festivals and the days until your next show, and one plot with your shows above and your spending below. **All** shows it per year and a year shows it per month; swipe to move between them. **ATF** shows your all-time favourites as a ranking with number 1 on top, each with a gold, silver, bronze or plain number, its photo, tour name and year; the pen picks up to five and moves each one up or down. Under the plot are shortcuts to add a show, log last night, open your library and finish shows that miss a setlist, rating or photo.

<br clear="all">

## The night as a timeline

On a show you attended, the **Setlist** tab reads as the evening: the support act opens, then the show, a moment somewhere in the venue, back on stage and the encore, each as a chapter on a line. Tap **Share** and choose **Setlist sheet** for a picture of the whole night, as the paper taped on stage; a very long night is split over two pictures.

<img src="images/setlist-sheet.jpg" align="right" hspace="14" width="200" alt="The Setlist sheet preview: the night's songs on one sheet of paper, with a Share button">

Tap the star on one song to make it the **song of the night** and write why. Moments you noted between songs sit on the line too, and doors and show time show when you logged them.

**Make a Spotify playlist of this night** (with Spotify connected; the button is on the show's **Memories** tab) shows what goes in, in the order of the night, and lists the songs that are not linked. Nothing is made until you tap **Create private playlist**. A night has one playlist: afterwards you get **Open playlist** and **Update playlist**, which replaces its songs.

<img src="images/where-you-were.jpg" align="left" hspace="14" width="200" alt="Where you were: the layout choice, the venue drawing with a map pin, the arrow buttons and the block and row boxes">

**Where you were:** on a past show, tap the picture at the top (it says **Tap**) and it turns into the venue drawing; tap **Add your pin** or **Edit pin**, then tap the drawing to drop your pin, then drag it or nudge it with the arrows, and add block and row if you like. The simple drawings are Standing only (the one you start with), Golden circle, Runway and golden circle, Standing and seats, Stage in the middle and Festival field. There are also an end stage with seats around it and two arena stages, Ziggo Dome drawings with its section numbers, and the centre stage from Paris for BTS shows. You can add your own by pasting a layout code. Tap the drawing again to go back to the picture, and **Add a picture of where I was** puts it next to the setlist sheet when you share.

<br clear="all">

## Share a show as a collage

Tap **Share** on a show you attended and a small pop-up asks what to share: the **Receipt** (below), the **Collage** or, when there is a setlist, the **Setlist sheet**. The collage is a preview of a picture of the show: the cover photo (when there is one), the date and place, your rating and the setlist. Pick a **Square** or a **Story** format. A long setlist always fits: the text gets smaller and moves into more columns, and if it is still too long it is split over two pictures that you share together (use **Previous** and **Next** to look at each). Only an enormous setlist ends with "+N more". Nothing is shared until you tap **Share**. The pictures are made on your device and handed to your phone's share sheet, or downloaded when sharing is not available. Nothing is uploaded by the app.

## Mood colours

A show page with a cover photo gets a soft stage-light glow at the top, in the main colour of that photo. The colour is worked out on your own device from the photo the app already shows; nothing extra is sent anywhere. It sways slowly, and stays still when Reduce Motion is on. The **Mood colours** switch under **Fun & motion** turns it off.

## Year in review

On **Stats**, **Year** shows one year at a time with its shows, festivals, cities, countries, genres, venue sizes, costs and highlights; swipe or tap a year to change it. Tap a number or a line to see what is behind it: **shows** and **festivals** open a list, **cities** and **countries** a list you can open to see its shows, **priciest** and **best night** open that show, and **most seen**, **home venue** and **most with** open the artist, venue and friend. In the genre and venue circles a name keeps its colour in every year (your four biggest of all time get one each, the rest is grey Others), and the legend stays the same. When you switch years the circles glide to their new size and the numbers count from the old number to the new one (instant with Reduce Motion on). Tap the record to play your year. It opens a story of full-screen slides in bright, plain colours: how many shows you went to, your top artists, the act you saw most, your top venues, the cities, countries and kilometres between your venues, songs you heard live again and again, the friends you went out with most, your average and best ratings, your busiest month and longest run of months, your first and last show, and what you spent on tickets if you saved prices. Slides with nothing to say are skipped. Tap **Next** and **Back**, swipe or use the arrow keys, and tap **Share** on any slide to make a picture of it on your device and hand it to your phone's share sheet (or download it). Numbers count up, and with Reduce Motion on they just appear. Only shows you attended count, and nothing is uploaded by the app.

When your shows have cover photos, the story uses them: the most-seen act and the best-rated show put their cover behind the text, and a last slide, **Your year in pictures**, shows one big cover with three small ones (plain tiles when there are fewer). The best show is the one rated 5 stars; if several are, the one you cried at, then an all-time favourite, otherwise the first of the year. Only photos you already stored are used, and a slide without a photo looks as before.

## Festival wristbands

<img src="images/festival-bands.jpg" align="right" hspace="14" width="200" alt="Shows, Fest: one wristband per festival">

On **Shows**, the **Fest** tab shows one wristband for every festival you attended, with the number of editions, days and acts. Tap a band to open the festival page. A year at the end of the name is ignored, so "Lowlands 2023" and "Lowlands" are the same festival. The bands come in three colour families, Sunset, Dusk and Meadow, under Settings → Look → Wristband colours.

<img src="images/festival-page.jpg" align="right" hspace="14" width="200" alt="A festival page: the wristband with the year, the four tabs and the General tab with a photo and the basics">

The year sits on the wristband with arrows to move between editions, and each year has its own colour. Under it are four tabs:

- **General**: a photo, when, where, who with, your rating and **how it was**, with tags such as Camped, Muddy or Sunny.
- **Line-up**: one day at a time, grouped by stage. Tap an act to add a time, a stage and a one-line note.
- **Stats**: acts, days, artists new to you, a bar per year, your favourite stage, best day, who you went with most and a row of festival badges; tap one to see what it is for.
- **Memories**: each day on a timeline with one sentence and a photo, and a "My Lowlands 2023" picture with your top 5 acts to share. **Use on General** picks which day's photo shows first. Adding photos needs an account.

<img src="images/festival-memories.jpg" align="right" hspace="14" width="200" alt="The Memories tab of a festival: a timeline with a sentence and a photo for each day">

The times, stages, notes, sentences, tags and day photos are saved with your settings: they are in the complete backup and are removed by **Delete all data**. They are not in the spreadsheet export.

<br clear="all">

## Countdown to a show

Upcoming shows carry a small countdown: "in 12 days", then "Tomorrow", and on the day itself "Tonight!" with a soft glow. If you saved a show time, it also says how long is left (for example "in 2h 30m"). It shows in the line under the Shows title, on **all the music** and in the Upcoming list, and it follows your phone's clock and time zone. With Reduce Motion on, the glow does not pulse.

## Badges

<img src="images/badges.jpg" align="right" hspace="14" width="200" alt="Stats, Badges: your level on a record with pinned badges beside it, what is nearly yours and the badges you are working on">

Badges live in **Stats → Badges**. There are 108 of them, all worked out from the shows you have logged and a few things you do in the app, in twelve categories: **Shows**, **Festivals**, **Artists**, **Venues & cities**, **Travel**, **Songs & setlists**, **Ratings & notes**, **Friends**, **Streaks & dates**, **Collector**, **Seasonal** and **Secret**. Most badges have levels (bronze, silver, gold and, for the big ladders, platinum and diamond); a locked badge shows as a silhouette with a hint on how to earn it. Secret badges stay hidden as ??? until you unlock them.

Every level you reach earns XP, and XP lifts you through levels. Each title covers a few levels: Newcomer (1 to 3), Ticket holder (4 to 6), Front row (7 to 10), Backstage pass (11 to 15), Headliner (16 to 20) and Living legend (21 and up). Many badges go up to platinum and diamond. At the top your level sits on a record, with up to three pinned badges beside it (open an earned badge and tap **Pin it**). Under it are the three that are nearly yours and a collage of the ones you are working on; **all 108 badges** opens the full list with search and filters. Below that you can search and filter by category, or by earned and locked. Open any badge to see its levels, and share an earned one as a picture made on your device.

Only shows you attended count: not your wishlist, not shows still to come, not cancelled shows, and a show entered twice counts once. When you unlock a badge you get a small pop, a burst of confetti and a message, once; if several unlock at once (for example after a restore) you get one summary message instead. Because badges come from your shows, they come back after you restore a backup; the app only remembers on each device which ones it has already celebrated, and **Delete all data** starts a fresh log that can celebrate again. The **Celebrations** switch under **Fun & motion** turns the confetti and messages off. Nothing about money counts towards a badge.

<br clear="all">

## Sharing a show

<img src="images/share-popup.jpg" align="left" hspace="14" width="190" alt="The Share pop-up: Receipt, Collage or Setlist sheet, a centred card with the show dimmed behind it">

<img src="images/share.png" align="right" hspace="14" width="210" alt="The share screen: 1 image colours, 2 Customize export, 3 Copy as text and Copy as image, around a receipt-style preview">

Tap **Share** on any show (on a show you attended, choose **Receipt** in the pop-up) and the app turns it into a receipt: the artist, date and venue on top, then the details and the setlist. You decide what goes on it by combining the general details, the setlist, the costs and your notes, and you choose whether the songs appear in the order they were played, grouped by album or from A to Z. The receipt comes in light, dark, purple and blue.

When it looks right, copy it as an image to paste into a chat or a post, or as plain text.

<br clear="all">

## Settings

<img src="images/settings.jpg" align="left" hspace="14" width="220" alt="The Settings page with tabs Profile, Shows, Look, Links and Data, here on the Look tab with Fun & motion open">

**Settings** (the gear) is one page with five tabs: **Profile** (your name, optional birthday, sign-out, help and links), **Shows** (shows and logging), **Look** (appearance and layout), **Links** (connections) and **Data** (backup, import, storage and privacy). **Shows** covers how you record shows: 5 or 10 stars, the lists of genres and other categories, which notification bubbles you want (tonight's show, birthdays, On this day), and what is on your Ready to go checklist. **Look** is about looks: light or dark mode, the colour theme, which screen the app opens on, and what is shown on cards and pages. It also holds **Fun & motion**, with five switches: Animations, Haptics (a short buzz on supported phones), Mood colours (a stage-light glow on show pages), Celebrations (confetti and friendly messages for milestones such as your 10th show) and Seasonal touches (small touches through the year, described below). They take effect at once and are remembered on that device, and nothing moves, buzzes or snows while your device's Reduce Motion is on. Not sure where a setting lives? Type it in the search box at the top of Settings.

When you delete a show, a bar at the bottom offers **Undo** for a few seconds.

**Seasonal touches** are small surprises tied to the calendar, all behind the one switch and all off while Reduce Motion is on: snow (1 December to 31 January), a fireworks burst when you first open the app on New Year's Day, hearts when you give a top rating during Valentine's week (8 to 14 February), an orange tint on King's Day (27 April), a hidden egg at the bottom of Settings → Profile around Easter, wristband-shaped confetti when you add or attend a festival from June to August, a spooky tint and an occasional bat from 25 to 31 October, and a greeting on 5 December.

To see which touches are on right now and which come next, open **Seasons** in Settings → Look → Fun & motion. Every season is listed with its dates, **ACTIVE NOW** when it is on, when it starts next, its own switch and a **Preview** button that plays it for a few seconds; one switch at the top turns them all off. Previews are off while Reduce Motion is on, and the switches are saved on that device only.

The first tab, **Profile**, starts with your account: tap the **…** button for your name and initials, your optional **Birthday** (the pen button) and logging out. Under it are your numbers and quick links. Day and month are enough; the year is optional. On the day the title wears a party hat and you get a burst of confetti. The birthday is stored with your other settings, so it is part of your complete backup and is removed by **Delete all data**.

**Links** connects settracker to Spotify and decides which sites the app may consult for shows and times. **Data** holds sync, photos, backups, the spreadsheet, import and saved tickets, a note on privacy, and **Delete all data** under **Advanced**. **Profile** shows who is signed in and is where you sign out. Changes to settings are kept when you tap **Save**; the Fun & motion and Seasons switches take effect at once.

<br clear="all">

## Everywhere, also offline

The app installs on your phone's home screen like any other app and keeps working without a connection. Changes you make offline are sent once you're back online. Sign in with the same email on another phone or computer and your shows are there too; only ticket files stay on the device you added them on.
