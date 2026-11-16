# Setup guide

Everything you need to get settracker running on your phone. No technical experience needed. Takes about 20–30 minutes.

---

## What you'll need

- A computer (Windows or Mac)
- A phone
- An email address
- All free — no costs involved

---

## Step 1 — Install Node.js (one time only)

Node.js lets you run the project on your computer.

1. Go to **nodejs.org**
2. Click the big **LTS** download button
3. Run the installer → keep clicking Next → Finish
4. Open **Terminal** (Mac) or **PowerShell** (Windows: press Start, type `PowerShell`, press Enter)
5. Confirm it worked — type this and press Enter:
   ```
   node -v
   ```
   You should see something like `v20.x.x`

---

## Step 2 — Fork and download the project

1. Go to **github.com** and create a free account if you don't have one
2. Go to [github.com/HoltropAF/concert_tracker](https://github.com/HoltropAF/concert_tracker)
3. Click **Fork** (top right) → **Create fork** — this makes your own copy
4. On your fork, click the green **Code** button → **Download ZIP**
5. Unzip it on your computer (e.g. your Desktop)
6. In PowerShell/Terminal, navigate to the folder:
   ```
   cd C:\Users\YOUR_NAME\Desktop\concert_tracker-main
   ```
   Replace `YOUR_NAME` with your Windows username. On Mac: `~/Desktop/concert_tracker-main`
7. Install dependencies:
   ```
   npm install
   ```
   Wait about a minute.

---

## Step 3 — Set up Supabase (your database)

Supabase stores all your concert data in the cloud. Free tier is more than enough.

1. Go to **supabase.com** → create a free account
2. Click **New project** → give it a name (e.g. `settracker`) → set any password → **Create project**
3. Wait about 2 minutes for it to set up
4. In the left sidebar → **SQL Editor**
5. Open `supabase-schema.sql` from your project folder in Notepad/TextEdit
6. Copy everything → paste into the SQL Editor → click **Run**
   You should see "Success. No rows returned"
7. Go to **Project Settings → API** in the sidebar
8. Copy and save these two things:
   - **Project URL** — looks like `https://xxxxxxxx.supabase.co`
   - **anon public** key — long string starting with `eyJ...`

---

## Step 4 — Create your .env file

This file tells the app where your database is. It never gets shared publicly.

1. In your project folder, find `.env.example`
2. Copy it and rename the copy to `.env` (remove `.example`)
3. Open `.env` in Notepad/TextEdit and fill in your values:
   ```
   VITE_SUPABASE_URL=https://xxxxxxxx.supabase.co
   VITE_SUPABASE_ANON_KEY=eyJ...your key here...
   ```
4. Save and close

---

## Step 5 — Push your code to GitHub

1. Run these commands one by one in PowerShell/Terminal:
   ```
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_GITHUB_USERNAME/concert_tracker.git
   git push -u origin main
   ```
2. When asked for a password, you need a **Personal Access Token**:
   - GitHub → your profile → **Settings** → scroll to bottom → **Developer settings**
   - **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**
   - Give it any name, check the **repo** box → **Generate token** → copy it
   - Paste the token when PowerShell asks for your password

---

## Step 6 — Deploy to Vercel

Vercel puts your app online for free.

1. Go to **vercel.com** → sign up with your GitHub account
2. Click **Add New Project** → select your `concert_tracker` repo
3. Scroll down to **Environment Variables** and add:
   - Key: `VITE_SUPABASE_URL` → Value: your `.supabase.co` URL
   - Key: `VITE_SUPABASE_ANON_KEY` → Value: your `eyJ...` key
4. Click **Deploy** → wait about 60 seconds
5. You get a URL like `concert-tracker-xyz.vercel.app` — this is your app!

> **Optional extras.** Setlist import, venue lookup and artist photo search each need their own key, added here in the same way (`SETLISTFM_API_KEY`, `TICKETMASTER_API_KEY`, `SERPAPI_API_KEY`). The app works without them. See [[How it works]] for what each one unlocks.

---

## Step 7 — Finish Supabase auth setup

1. Back in Supabase → **Authentication → URL Configuration**
2. **Site URL** → your Vercel URL (e.g. `https://concert-tracker-xyz.vercel.app`)
3. **Redirect URLs** → add `https://concert-tracker-xyz.vercel.app/**`
4. **Save**

---

## Step 8 — Sign in

1. Open your Vercel URL
2. Enter your email → **send magic link**
3. Check your inbox (and spam!) for an email from Supabase
4. Click the link → you're in!

> Magic links are limited to **twice per hour** on the free plan. If you get a rate limit error, wait an hour.

---

## Step 9 — Install on your phone

**Android (Chrome):**
- Tap the ⋮ menu → **Add to Home screen** → **Add**

**iPhone (Safari):**
- Tap the Share button → **Add to Home Screen** → **Add**

The app opens fullscreen like a native app.

---

## Next steps

- [[Personalising your fork]] — update the social links to your own profiles
- [[Keeping your database alive]] — prevent Supabase from sleeping
- [[Backing up your data]] — export your concerts regularly
- [[How it works]] — where everything lives, and the optional keys for setlist, venue and photo search
