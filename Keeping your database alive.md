# Keeping your database alive

This page only matters if you run your own copy of settracker.

A free Supabase project goes to sleep after seven days without activity. Nothing is deleted. But Supabase is the one place your shows, settings and photos are kept, so while it sleeps the app can only show the copy that is already on your device, along with a "database is napping" screen.

To wake it up, sign in at **supabase.com**, open your project and click **Restore project**. After about thirty seconds, go back to the app and tap **try again**.

To stop it from happening, a small automatic visit every few days is enough. [cron-job.org](https://cron-job.org) does this for free: create an account, add a new cronjob, give it your Supabase project address (the one ending in `.supabase.co`) and set it to run every five days. If you'd rather not think about it at all, Supabase's paid plan never pauses, but for a personal concert log that is more than you need.
