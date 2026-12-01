# Quietbox

An email-style inbox that reads Reddit. Subreddits are folders, posts are messages, and comments are the reply thread, so it looks like work at a glance.

Inspired by the idea behind MSOutlookit. No code from it is used.

Live: https://jaylindblad.github.io/Gmailit/

## How it reads Reddit

Reddit refuses requests made straight from another website, so Quietbox reads through a Reddit tab where you're signed in. A small bookmark (the "Quietbox relay") runs in that tab, opens Quietbox in a new tab, and fetches the pages Quietbox asks for using your own Reddit session.

### Set it up once

1. Open https://jaylindblad.github.io/Gmailit/ on a desktop browser.
2. Drag the **Quietbox relay** button from the welcome message to your bookmarks bar.
3. Open https://old.reddit.com and sign in.
4. Click the **Quietbox relay** bookmark. Quietbox opens in a new tab and loads posts. If your browser blocks the new tab, allow pop-ups for reddit.com and click the bookmark again.
5. Keep the Reddit tab open while you read. A blue bar at the top of it shows the relay is running.

## What the relay will and won't do

- It only answers messages from `https://jaylindblad.github.io`, and only from the tab it opened.
- It only fetches, with GET, these read-only Reddit paths: subreddit listings (hot, new, top, rising), search, and a post's comment thread. Anything else, such as your account, inbox, settings or any write, is refused.
- It never posts, votes, comments or changes anything on Reddit.
- Everything from Reddit is shown as plain text. Links become https links only; no Reddit HTML is rendered.

## Limits

- Bookmarks with scripts need a desktop browser, so the relay doesn't work on phones.
- If Reddit blocks your connection even while you're signed in, the relay can't help.
- Images and video aren't shown inline; each post has a link to open it on Reddit.
- Folders, read state and starred posts are kept in your browser only.

## Keyboard

`j`/`k` next/previous, `o` or Enter open, `u` or Esc back to list, `s` star, `/` search, `r` refresh.

## Files

- `index.html`: the whole app, one file, no build step.
- `.nojekyll`: tells GitHub Pages to serve files as they are.
