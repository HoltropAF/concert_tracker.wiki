# Troubleshooting

---

## "Failed to fetch" on login

Your Supabase URL must end in `.co` — not `.com`. Double-check the `VITE_SUPABASE_URL` value in Vercel's environment variables.

**Fix:**
1. Vercel → your project → **Settings → Environment Variables**
2. Make sure the URL ends in `.supabase.co`
3. Go to **Deployments** → **Redeploy**

---

## Magic link doesn't work / login link is invalid

The Supabase auth redirect isn't configured correctly.

**Fix:**
1. Supabase → your project → **Authentication → URL Configuration**
2. Set **Site URL** to your exact Vercel URL (e.g. `https://concert-tracker-xyz.vercel.app`)
3. Under **Redirect URLs**, add `https://concert-tracker-xyz.vercel.app/**`
4. Save

---

## "Email rate limit exceeded"

Supabase limits magic link emails to **twice per hour** on the free plan.

**Fix:** Wait an hour and try again. The app also shows this note on the login screen.

---

## Database is napping / blank loading screen

Your Supabase project has been paused due to 7 days of inactivity.

**Fix:**
1. Go to **supabase.com** → your project
2. Click **Restore project**
3. Wait 30 seconds
4. Tap **try again** in the app

See [[Keeping your database alive]] to prevent this.

---

## App looks broken or outdated after an update

Vercel may be serving an old deployment.

**Fix:** Vercel → your project → **Deployments** → click the latest one → **Redeploy**

---

## Changes I made in Settings aren't saving

Make sure you tap the **Save** button at the top of the Settings page after making changes. Some settings (like color theme) save instantly, but most require the Save button.

---

## Concert opens as a black screen

This can happen if a concert has an invalid rating value (e.g. from an old import). The app now handles this gracefully — open the concert, tap **Edit**, and set the rating to a valid value.

---

## A ticket I added isn't on my other device

Ticket files are stored only on the device you added them on. They don't sync through Supabase.

**Fix:** Add the file again on the other device. See [[How it works]] for what is stored where.

---

## Setlist import, venue lookup or artist photo search doesn't work

Each of these goes through a server function that needs its own key in Vercel.

**Fix:**
1. Vercel → your project → **Settings → Environment Variables**
2. Add the missing key: `SETLISTFM_API_KEY`, `TICKETMASTER_API_KEY` or `SERPAPI_API_KEY` (no `VITE_` prefix)
3. Go to **Deployments** → **Redeploy**

See [[How it works]] for which feature uses which key.

---

## I lost my data

If your Supabase project was deleted (not just paused), data can't be recovered from there. This is why regular exports are important.

If you have a backup JSON file: **Settings → Data → Restore from backup**.

See [[Backing up your data]] for how to export regularly.

---

## Magic link email never arrived

1. Check your spam folder
2. Make sure you typed your email correctly
3. If you requested several links, wait before trying again
4. If you host the app yourself, check the project's email delivery and signup settings in Supabase

---

## A concert I added isn't showing up

The most common reason: the date is in the future, so it's in the Upcoming section at the top of the Shows list, not among the past shows.

If the date is correct and it's still missing, check that you tapped **Save** before leaving the form.

---

## An artist shows up twice in the Artists tab

The name was typed slightly differently in two places, like `nick cave` and `Nick Cave`.

**Fix:**
1. Find both entries in the Artists tab
2. Tap each one to see which shows are linked
3. Open the shows with the wrong version → tap **Edit** → fix the name → **Save**

The app ignores spaces at the end of a name, but extra spaces in the middle or different capitalisation still create duplicates.

---

## A festival act isn't appearing in the Artists tab

Check that you added them as an **Act** inside the festival, not just mentioned them in the notes.

**Fix:** Open the festival → tap **Edit** → find the Acts section → make sure the artist is listed there.

---

## I pushed a change and the app looks broken

Wait about 60 seconds for Vercel to redeploy. If it's still broken:

**Fix:** Vercel → your project → **Deployments** → find the last working deployment → click the three dots → **Promote to Production**.

Then look for the cause with the browser console, described below.

---

## I edited the code and now it crashes on startup

1. Open the browser console (see below) and read the red error message
2. It usually names a file and a line number, often with `SyntaxError`
3. Open that file and look at that line. A missing comma, bracket, or quote mark is the usual culprit.
4. Fix it → save → push again

If you can't figure it out, undo your last change:

```sh
git restore src/components/ConcertTracker.jsx
```

Replace the filename with whichever file you edited. This puts it back to how it was.

---

## How to find errors in the browser

If something isn't working, the browser's developer tools can tell you what went wrong.

1. Open the app in Chrome or Firefox on a computer
2. Press **F12** (Windows) or **Cmd + Option + I** (Mac)
3. Click the **Console** tab
4. Red text is an error. Copy the message and search for it online, or include it when asking for help.

What to look for:

- `TypeError` or `ReferenceError` — something in the code broke
- `403` or `401` — usually a Supabase permission problem
- `Failed to fetch` — usually a wrong URL in your `.env` file or Vercel settings

---

## Something else

Open an issue at [github.com/HoltropAF/concert_tracker/issues](https://github.com/HoltropAF/concert_tracker/issues) and describe what happened.
