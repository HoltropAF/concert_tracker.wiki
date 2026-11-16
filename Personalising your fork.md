# Personalising your fork

When you run your own copy, a few things still carry the original creator's details. This page shows where they are.

## Your social links

The row of social icons appears twice: at the bottom of the sign-in screen and at the bottom of Settings. Each place has its own list.

For the sign-in screen, open `src/components/AuthScreen.jsx` and search for the comment `social links`. You'll find entries like this one:

```js
{ href: 'https://www.threads.com/@annuhfloor', label: 'Threads', icon: ... },
```

Replace each `href` with your own profile, and remove the entries you don't want. Then do the same in `src/components/ConcertTracker.jsx`, where the list sits under the comment `follow me on`.

## The demo concerts

Someone who taps **Try the demo** sees a set of made-up sample concerts. They live in `src/lib/data.js`, in the list called `SAMPLE_CONCERTS`. Each one looks like this:

```js
{
  id: 'demo-1',           // any unique text
  artist: 'Taylor Swift',
  date: '2023-07-04',     // year-month-day
  venue: 'Johan Cruyff Arena',
  city: 'Amsterdam',
  country: 'Netherlands',
  type: 'concert',        // 'concert' or 'festival'
  friends: ['Sarah'],
  rating: 5,
  tickets: [{ name: 'Ticket', price: 149 }],
  merch: [{ item: 'T-shirt', price: '45' }],
  genre: 'Pop',
}
```

## Putting your changes online

Save your files and push them to GitHub. Vercel notices and updates the live app within about a minute.

```sh
git add .
git commit -m "personalise"
git push
```

If you'd like to see your changes before they go live, [[Local development]] shows how.
