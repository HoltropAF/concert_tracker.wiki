# Personalising your fork

Since settracker is a fork of someone else's app, a few things contain the original creator's details. Here's what to update.

---

## Social links

Social media icons appear in two places:
- The **login screen** (bottom of the page)
- The **Settings page** (bottom, "follow me on" section)

### Update the login screen

Open `src/components/AuthScreen.jsx` in a text editor.

Find the section with the comment `social links` — it contains 5 entries like this:

```js
{ href: 'https://www.threads.com/@annuhfloor', label: 'Threads', icon: ... },
```

Replace each `href` with your own profile URL. Remove any entries you don't want, or add new ones.

### Update the Settings page

Open `src/components/ConcertTracker.jsx` in a text editor.

Search for the comment `follow me on` — it has the same 5 entries. Update the `href` values the same way.

---

## Sample concerts (guest mode)

When someone taps "or explore it first" on the login screen, they see 10 pre-loaded sample concerts. These are fictional but realistic.

To change them, open `src/lib/data.js` and edit the `SAMPLE_CONCERTS` array. Each concert follows this shape:

```js
{
  id: 'demo-1',           // unique ID, any string
  artist: 'Taylor Swift',
  date: '2023-07-04',     // YYYY-MM-DD
  venue: 'Johan Cruyff Arena',
  city: 'Amsterdam',
  country: 'Netherlands',
  type: 'concert',        // 'concert' or 'festival'
  friends: ['Sarah'],
  rating: 5,              // 1-5 (or 1-10 if you change the setting)
  tickets: [{ name: 'Ticket', price: 149 }],
  merch: [{ item: 'T-shirt', price: '45' }],
  genre: 'Pop',
  // ... and more optional fields
}
```

---

## Pushing your changes

After editing any files, push to GitHub and Vercel will redeploy automatically:

```sh
git add .
git commit -m "personalise"
git push
```
