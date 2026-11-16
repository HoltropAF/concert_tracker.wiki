# Personalising your copy

When you have your own copy, two things still carry the original creator's details: the social links and the demo concerts. You can change both on the GitHub website, without installing anything.

Your copy of the code is in your GitHub account, in the repository Vercel created during setup. To edit a file there, open it, click the pencil icon at the top right, make your change, and click **Commit changes**. Vercel notices and updates your live app within about a minute.

The row of social icons appears twice, at the bottom of the sign-in screen and at the bottom of Settings, and each place has its own list. For the sign-in screen, open `src/components/AuthScreen.jsx` and search for the comment `social links`. You'll find entries like this one:

```js
{ href: 'https://www.threads.com/@annuhfloor', label: 'Threads', icon: ... },
```

Replace each `href` with your own profile, and remove the entries you don't want. Then do the same in `src/components/ConcertTracker.jsx`, where the list sits under the comment `follow me on`.

The demo concerts are what someone sees after tapping **Try the demo**. They live in `src/lib/data.js`, in the list called `SAMPLE_CONCERTS`, and each one looks like this:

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

If you'd like to go further than this, or see your changes before they go live, the [[Developer guide]] shows how.
