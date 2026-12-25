# Global ranking and takes

This small service powers the **Global** page and everyone's takes. Until it is switched on, the site says the global ranking isn't open yet and nothing is sent anywhere.

It runs on Cloudflare's free plan as one Worker with one D1 database.

## Switch it on

These files have to be on GitHub first.

1. Open the [deploy page](https://deploy.workers.cloudflare.com/?url=https://github.com/adamadlerdesign-sys/marvel-ranker/tree/main/community), sign in to Cloudflare or make a free account, connect GitHub when it asks, and press the deploy button. It makes the database for you.
2. Copy the address it gives you. It ends in `workers.dev`.
3. In `index.html`, paste the address between the quotes after `communityUrl` and commit.

To be able to remove takes, open the Worker's settings in Cloudflare, add a secret named `ADMIN_KEY` with a long password of your own, and then open your address with `/admin` at the end. Without it nobody can open that page. Do this before you share the site widely.

If the site moves to another address, change `ALLOWED_ORIGINS` in the Worker's settings. Several addresses can be listed with commas.

## What it stores

- One ranking per person who pressed **Count my list**: title numbers in order, and the day it last changed.
- Takes people chose to post: the words, the name they typed, their rank and grade, and the day.
- Agrees and reports.
- All of it sits under a scrambled form of a random code that only that person's browser holds. The code lets them change it or take it down. There is no email and no account.
- To limit misuse, the connection a change came from is counted in scrambled form. The scrambling secret is made new each day, and yesterday's is deleted. A report keeps that day's scrambled form, so one connection can't report the same take twice in a day.
- Anything nobody has touched for 18 months is deleted.

## Rules

- A person counts once: sending a list again replaces the old one.
- A title's score leaves the service only from 20 rankings.
- A take is plain text, 280 characters at most, with no links, and one per person per title. Changing its words clears its agrees.
- Three reports hide a take until you look at it on `/admin`. There you can keep it, remove it, or remove it and block its writer.
- Each connection gets 60 list changes, 10 new lists, 20 takes, 200 agrees and 20 reports a day.
- Changes are accepted only from the addresses in `ALLOWED_ORIGINS`.

Someone determined could still send made-up lists or takes from many connections. If that happens, add Cloudflare Turnstile in front of the `PUT` calls.
