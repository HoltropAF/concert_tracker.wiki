# Keeping your database alive

Supabase free tier **pauses projects after 7 days of no activity**. Your data is never deleted — the project just sleeps to save resources.

Supabase is the one place your shows, settings and photos are kept long term (see [[How it works]]), so while it sleeps the app can only show the copy already on your device.

---

## If the app shows "database is napping"

1. Go to **supabase.com** and sign in
2. Open your project
3. Click **Restore project**
4. Wait about 30 seconds
5. Go back to the app and tap **try again**

---

## Preventing it from happening

Set up a free automatic ping every 5 days using [cron-job.org](https://cron-job.org):

1. Create a free account at **cron-job.org**
2. Click **Create cronjob**
3. Set the URL to your Supabase project URL (the `https://xxxxxxxx.supabase.co` one)
4. Set the schedule to every 5 days
5. Save

This sends a tiny request every 5 days which keeps the project awake indefinitely.

---

## Upgrading Supabase

If you want to never worry about this, Supabase Pro is $25/month and removes the pause entirely. For a personal concert tracker this is overkill — the free ping approach works fine.
