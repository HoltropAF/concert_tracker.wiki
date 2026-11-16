# Local development

For people changing the code in their own copy. If you only want to use the app, you can skip this page.

The basic way to make a change is: edit → commit → push → wait about 60 seconds for Vercel → check the live site. For anything more than a one-liner, that loop is slow. This page describes a faster one, using a `dev` branch and the local dev server, so you see changes instantly before anything touches `main` or the live app.

You need Node.js installed and a filled-in `.env` file. Both are covered in the [[Setup guide]].

---

## 1. Create a dev branch

Branch off `main` so your work stays separate until it's ready:

```sh
git checkout -b dev
```

## 2. Start the local dev server

```sh
npm run dev
```

It prints a local address, usually `http://localhost:5173/`. Open it in your browser. This copy reads your `.env`, so it is connected to your real Supabase project: sign-in and your shows work as they do on the live app.

## 3. Edit and see it update

Edit a file, for example `src/components/ConcertTracker.jsx` or `src/components/AuthScreen.jsx`, and save. The browser updates in under a second. See [[How it works]] for what lives in which file.

## 4. Commit on dev as you go

```sh
git add .
git commit -m "tweak stats chart layout"
```

## 5. Optional: push dev for a preview

Pushing a branch other than `main` gives you a separate Vercel preview address. That's handy for testing on your phone without touching the live app:

```sh
git push -u origin dev
```

## 6. Merge into main to update the live app

When the work is ready, merge it. This is the step that redeploys the live site:

```sh
git checkout main
git merge dev
git push
```

---

## Tests

```sh
npm test
```

`npm run build` runs the tests first, and GitHub runs the same build on every push, so a failing test stops a deploy.

---

## A note on the shared database

`npm run dev` uses the same Supabase database as the live app, because it reads the same `.env`. That's fine for layout and design work, but risky for anything that changes real data. If you want a true sandbox, create a second free Supabase project, run `supabase-schema.sql` in it, and point a separate `.env` at it.

---

## When your change breaks something

See [[Troubleshooting]], which covers a broken deploy, a crash on startup, and how to read errors in the browser.
