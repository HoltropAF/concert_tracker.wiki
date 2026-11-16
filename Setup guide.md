# Setup guide

You don't need this page to use settracker. Anyone can sign in to the [shared app](https://settracker-theta.vercel.app/) with an email address and start logging shows.

This guide is for running your own copy: your own database, your own web address, your own name on it. It takes about half an hour, costs nothing, and needs no technical experience. Everything happens in your browser, on three free services: GitHub holds your copy of the code, Supabase is the database, and Vercel puts the app online.

## Part 1: Your copy and your database

Create a free account at **github.com** if you don't have one. Then open [github.com/HoltropAF/concert_tracker](https://github.com/HoltropAF/concert_tracker), click **Fork** at the top right, and confirm with **Create fork**. You now have your own copy of the code, called a fork.

Next comes the database, which stores your shows, settings and photos. The free plan is plenty.

1. Go to **supabase.com** and create a free account.
2. Click **New project**, give it a name such as `settracker`, choose any password, and click **Create project**. It takes a couple of minutes to get ready.
3. In your fork on GitHub, open the file `supabase-schema.sql` and copy everything in it.
4. Back in Supabase, open **SQL Editor** in the left sidebar, paste, and click **Run**. You should see "Success. No rows returned".
5. Open **Project Settings → API** and keep two values at hand: the **Project URL**, which looks like `https://xxxxxxxx.supabase.co`, and the **anon public** key, a long string starting with `eyJ`.

## Part 2: Putting it online

1. Go to **vercel.com** and sign up with your GitHub account.
2. Click **Add New Project** and select your `concert_tracker` fork.
3. Under **Environment Variables**, add `VITE_SUPABASE_URL` with your Project URL, and `VITE_SUPABASE_ANON_KEY` with your anon public key.
4. Click **Deploy**. After about a minute you get an address like `concert-tracker-xyz.vercel.app`. That is your app.
5. Back in Supabase, open **Authentication → URL Configuration**. Set **Site URL** to that address, add the same address followed by `/**` under **Redirect URLs**, and save. Sign-in works by emailing you a link, and this tells Supabase where the link should lead.

Setlist import, venue lookup and artist photo search each need a key of their own, added in the same place as the two values above. The app works fine without them, and you can add them later. [[How it works]] lists which key unlocks what.

## Part 3: Signing in

Open your app's address, enter your email and ask for a link. The email comes from Supabase and sometimes lands in spam. Tap the link and you're in. The free plan sends only a couple of these emails per hour, so if you hit a limit, wait a while before trying again.

To put the app on your phone, open the same address there. On Android, open the Chrome menu and choose **Add to Home screen**. On iPhone, open it in Safari, tap Share, and choose **Add to Home Screen**. From then on it opens full screen like any other app.

Your copy still shows the original creator's social links and demo concerts; [[Personalising your fork]] explains how to change them. A free database goes to sleep when it isn't used for a week, and [[Keeping your database alive]] shows how to prevent that. If you want to change the code itself, start with [[Local development]].
