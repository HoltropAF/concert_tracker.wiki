# Developer guide

This page is for people who want to change the code, whether to tweak their own copy or to help improve settracker. If you only want the app running, the [[Setup guide]] is all you need.

The simplest way to make a change is to edit a file on GitHub and wait a minute for Vercel to update the live app. That works for a one-line fix, but it is slow for anything more, and every mistake goes straight to the app you use. Running the app on your own computer lets you see each change the moment you save, before anything goes live.

## Getting set up

First you need the code in a GitHub repository of your own. If you followed the Setup guide, you already have one: Vercel created it in your account, usually named `settracker`. If you plan to send improvements back, or want to pull in later updates with one click, make a **fork** instead: open [github.com/HoltropAF/concert_tracker](https://github.com/HoltropAF/concert_tracker) and click **Fork**. A fork stays linked to the original, so GitHub can offer **Sync fork** when there is something new, and you can propose your changes with a pull request.

Then install two free programs, **Node.js** (the LTS version from nodejs.org) and **Git** (from git-scm.com), both with the default options. Open Terminal on a Mac or PowerShell on Windows, and download your repository:

```sh
git clone https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPOSITORY.git
cd YOUR_REPOSITORY
npm install
```

The app needs to know where your database is. In the project folder, copy the file `.env.example`, name the copy `.env`, and fill in the same two values you gave Vercel. This file stays on your computer and is never uploaded.

```
VITE_SUPABASE_URL=https://xxxxxxxx.supabase.co
VITE_SUPABASE_ANON_KEY=eyJ...your key here...
```

## Making a change

Start a separate branch, so your work stays apart from the live version until it's ready, and start the app:

```sh
git checkout -b dev
npm run dev
```

It prints a local address, usually `http://localhost:5173/`. Open that in your browser. Now edit a file and save, and the page updates within a second. [[How it works]] tells you what lives in which file. Save your progress as you go with `git add .` followed by `git commit -m "what you changed"`. If you want to try the change on your phone first, push the branch with `git push -u origin dev`; Vercel gives every branch its own preview address, separate from the live app.

When you're happy, merge the branch into `main` and push. This is the step that updates your live app. The project's tests run automatically before every deploy, so a failing test stops a broken version from going live; you can run them yourself with `npm test`.

```sh
git checkout main
git merge dev
git push
```

If your change would be useful to everyone, open a pull request from your fork on GitHub, or start with an [issue](https://github.com/HoltropAF/concert_tracker/issues) to talk it through.

One thing to be careful with: the app on your computer talks to the same database as your live app, because it uses the same two values. That's fine for layout and design work, but anything that changes or deletes data does so for real. If you want a safe playground, create a second free Supabase project, run `supabase-schema.sql` in it, and put its values in your `.env` instead.

If a change breaks something, [[Troubleshooting]] covers a broken deploy, a crash on startup, and how to read error messages in the browser.
