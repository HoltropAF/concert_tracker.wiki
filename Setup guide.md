You don't need this page to use settracker. Anyone can sign in to the [shared app](https://settracker-theta.vercel.app/) with an email address and start logging shows.

This guide is for having your own copy, with your own database and your own web address. It takes about twenty minutes, costs nothing, and involves no coding: you click through three websites and copy two values from one to the other. The one thing to arrange first is a free **GitHub** account. GitHub is where your copy of the app is kept, and Vercel needs it to put that copy online. If you don't have one, go to [github.com/signup](https://github.com/signup), enter your email, choose a password and a username, and confirm with the code GitHub emails you. That's all; you never have to do anything on GitHub itself. For Supabase and Vercel you can then simply choose **Continue with GitHub**, so there are no extra passwords to remember. Supabase also lets you sign up with just an email address if you prefer.

## 1. Create your database

1. Go to **supabase.com**, sign in, and click **New project**. Give it a name such as `settracker`, choose any password, and create it. It takes a couple of minutes to get ready.
2. Open [this file](https://github.com/HoltropAF/concert_tracker/blob/main/supabase-schema.sql) and copy everything in it, using the copy button at the top right of the text.
3. In Supabase, open **SQL Editor** in the left sidebar, paste, and click **Run**. You should see "Success. No rows returned".
4. Open **Project Settings → API** and leave that page open. You need two values from it in a moment: the **Project URL** and the **anon public** key.

## 2. Put your app online

Click this button:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FHoltropAF%2Fconcert_tracker&env=VITE_SUPABASE_URL,VITE_SUPABASE_ANON_KEY&envDescription=The%20Project%20URL%20and%20anon%20public%20key%20from%20your%20Supabase%20project&envLink=https%3A%2F%2Fgithub.com%2FHoltropAF%2Fconcert_tracker%2Fwiki%2FSetup-guide&project-name=settracker&repository-name=settracker)

Vercel asks you to sign in with GitHub and then makes your own copy of the app. When it asks for `VITE_SUPABASE_URL`, paste your Project URL, and for `VITE_SUPABASE_ANON_KEY`, paste your anon public key. Click **Deploy**. After about a minute you get an address like `settracker-xyz.vercel.app`. That is your app.

## 3. Connect sign-in

Sign-in works by emailing you a link, and Supabase needs to know where that link should lead. In Supabase, open **Authentication → URL Configuration**. Set **Site URL** to your new address, for example `https://settracker-xyz.vercel.app`, add the same address followed by `/**` under **Redirect URLs**, and save.

That's it. Open your address, enter your email, and tap the link you receive; it comes from Supabase and sometimes lands in spam. To put the app on your phone, open the address there and choose **Add to Home screen** from the Chrome menu on Android, or from the Share menu in Safari on iPhone.

Two things are worth doing afterwards. A free database goes to sleep when it isn't used for a week, and [[Keeping your database alive]] shows how to prevent that. And your copy still shows the original creator's links and demo concerts, which [[Personalising your copy]] explains how to change.

Setlist import, venue lookup and artist photo search need extra keys, which are optional; [[How it works]] lists them. If you want to change the code or help improve settracker, the [[Developer guide]] takes it from here.
