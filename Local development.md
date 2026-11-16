# Local development

This page is for changing the code of your own copy. If you only use the app, you can skip it.

The simplest way to make a change is to edit a file, push it to GitHub, wait a minute for Vercel, and look at the live app. That works for a one-line fix, but it is slow for anything more, and every mistake goes straight to the app you use. Running the app on your own computer lets you see each change the moment you save, before anything goes live.

## Getting set up

You need two free programs: **Node.js** (the LTS version from nodejs.org) and **Git** (from git-scm.com). Install both with the default options. Then open Terminal on a Mac or PowerShell on Windows, and download your fork:

```sh
git clone https://github.com/YOUR_GITHUB_USERNAME/concert_tracker.git
cd concert_tracker
npm install
```

The app needs to know where your database is. In the project folder, copy the file `.env.example`, name the copy `.env`, and fill in the same two values you gave Vercel in the [[Setup guide]]:

```
VITE_SUPABASE_URL=https://xxxxxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...your key here...
```

This file stays on your computer and is never uploaded.

## Working on a change

Start a separate branch, so your work stays apart from the live version until it's ready, and start the app:

```sh
git checkout -b dev
npm run dev
```

It prints a local address, usually `http://localhost:5173/`. Open that in your browser. Now edit a file and save, and the page updates within a second. [[How it works]] tells you what lives in which file.

Save your progress as you go:

```sh
git add .
git commit -m "tweak stats chart layout"
```

If you want to try the change on your phone first, push the branch with `git push -u origin dev`. Vercel gives every branch its own preview address, separate from the live app.

## Making it live

When you're happy, merge the branch into `main` and push. This is the step that updates the live app.

```sh
git checkout main
git merge dev
git push
```

The project has tests, which you can run with `npm test`. They also run automatically before every deploy, so a failing test stops a broken version from going live.

## One thing to be careful with

The app on your computer talks to the same database as the live app, because it uses the same two values. That's fine for layout and design work, but anything that changes or deletes data does so for real. If you want a safe playground, create a second free Supabase project, run `supabase-schema.sql` in it, and put its values in your `.env` instead.

If a change breaks something, [[Troubleshooting]] covers a broken deploy, a crash on startup, and how to read error messages in the browser.
