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

## I lost my data

If your Supabase project was deleted (not just paused), data can't be recovered from there. This is why regular exports are important.

If you have a backup JSON file: **Settings → Data → Restore from backup**.

See [[Backing up your data]] for how to export regularly.

---

## Something else

Open an issue at [github.com/HoltropAF/concert_tracker/issues](https://github.com/HoltropAF/concert_tracker/issues) and describe what happened.
