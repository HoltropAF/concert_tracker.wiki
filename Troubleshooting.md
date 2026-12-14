The first half of this page is for everyone. The second half only applies if you run your own copy. If your problem isn't here, open an issue at [github.com/HoltropAF/concert_tracker/issues](https://github.com/HoltropAF/concert_tracker/issues) and describe what happened.

## Using the app

**The sign-in email never arrived.** Check your spam folder first, and make sure the address was typed correctly. If you asked for several links in a row, wait a while before trying again; only a few emails can be sent per hour.

**A show I added isn't in the list.** It is most likely there, just not where you're looking. A show with a date in the future sits in the Upcoming section at the top, apart from past shows. If it really is missing, the form was probably closed before tapping **Save**.

**An artist shows up twice.** The name was typed slightly differently in two shows, for example `nick cave` and `Nick Cave`. Open each of the two entries in the Artists tab to see which shows belong to it, then edit the shows with the wrong spelling. Once the names match, the entries merge by themselves.

**A festival act isn't in the Artists tab.** Only artists listed on a festival's **Lineup** tab are counted, so mentioning them in the notes isn't enough. Edit the festival and add them on its Lineup tab.

**A ticket I added isn't on my other device.** That is how ticket files work: they are stored only on the device you added them on. Add the file again on the other device.

**Changes in Settings aren't saving.** Tap **Save** in the bar that appears at the bottom of the screen; leaving Settings without it discards your changes. Light mode and the colour theme show straight away so you can compare them, but they are only kept once you save. A few actions don't wait for Save, such as switching between 5 and 10 stars.

## Running your own copy

**The app says the database is napping.** Your Supabase project was paused after a week without activity. Sign in at supabase.com, open the project, click **Restore project**, wait half a minute, and tap **try again** in the app. [[Setup guide]] shows how to prevent it.

**"Failed to fetch" when signing in.** The app can't reach your database, which nearly always means one of the two Supabase values in Vercel is wrong. In Vercel, open **Settings → Environment Variables** and check that the address ends in `.supabase.co`, that you used the **anon public** key, and that neither value has a stray space. Then open **Deployments** and redeploy.

**The sign-in link is invalid or leads nowhere.** Supabase doesn't know your app's address. In Supabase, open **Authentication → URL Configuration**, set **Site URL** to your exact Vercel address, and add that address followed by `/**` under **Redirect URLs**.

**Setlist import, venue lookup or photo search doesn't work.** Each of these needs its own key in Vercel: `SETLISTFM_API_KEY`, `TICKETMASTER_API_KEY` or `SERPAPI_API_KEY`. Add the missing one under **Settings → Environment Variables**, without a `VITE_` prefix, and redeploy. [[Developer guide]] lists which feature uses which key.

**"Sign in to use online lookups" or "You have used your demo tries".** Online lookups use paid services, so they are for signed-in people. In the demo you can try setlist search and show discovery three times each (all demo visitors also share a daily limit); after that, or for anything else, sign in with your email (it's free) and everything works. If you see this message while you *are* signed in, your sign-in has probably expired: sign out and in again.

**I pushed a change and the app looks broken.** Give Vercel a minute to finish. If it's still broken, open **Deployments** in Vercel, find the last version that worked, and choose **Promote to Production** from its menu. Your app is back while you look for the cause.

**I edited the code and now it won't start.** The browser can usually tell you what's wrong. Open the app on a computer, press **F12** (or Cmd + Option + I on a Mac) and click the **Console** tab. Errors are shown in red and usually name a file and a line number; a missing comma, bracket or quote mark is the usual culprit. If you can't find it, put the file back the way it was with `git restore` followed by the file's name, for example `git restore src/components/ConcertTracker.jsx`.

**I lost my data.** A paused project keeps everything, but a deleted one is gone for good. If you have a complete backup, put it back under Settings → Offline & data → Backup & import, with **Restore** under Complete backup. This is the reason to make one now and then; see [[Using the app]].
