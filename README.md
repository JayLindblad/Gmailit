# Quietbox

A Reddit reader dressed as an email inbox. At a glance it looks like you're working through mail.

- **Folders are subreddits.** Starts with r/popular, r/AskReddit, r/technology, r/todayilearned, r/worldnews and r/science. Add any subreddit with **Add folder**; your list is kept in the browser.
- **Messages are posts.** The author is the sender, the title is the subject, and the body or link domain is the preview. Score, comment count and time sit on the right. Unread posts are bold.
- **The reply thread is the comments.** Opening a post shows its body, any link or image as an attachment card, and the threaded comments underneath.
- **Tabs** switch between Hot, New, Top today and Rising. **Search** searches all of Reddit. The page arrows move to older and newer posts.
- **Star** a post to keep it in the Starred folder.
- Posts marked NSFW are hidden unless you turn them on at the bottom of the folder list.
- Keyboard: `j`/`k` move, `o` opens, `u` goes back, `s` stars, `/` searches, `r` refreshes.

## How it reads Reddit

Quietbox is one static file, `index.html`, with no build step and no server. It reads Reddit's public, read-only JSON (`/r/<sub>/<sort>.json`, `/search.json` and a post's `.json` for comments) straight from your browser. There's no Reddit sign-in, no API key and nothing secret in the code.

Reddit stopped handing out self-service API keys in November 2025 (new apps now need Reddit's manual approval), so Quietbox doesn't use the OAuth API. The public JSON is limited and unofficial: Reddit allows only a modest number of requests a minute without signing in, and may refuse requests from some networks (VPNs, data centers) or when a browser extension blocks them. The page says so when that happens.

## Running it

- **GitHub Pages:** in the repo's Settings → Pages, set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`. The site appears at `https://<your-user>.github.io/Gmailit/`. On a free GitHub plan, Pages needs the repository to be public.
- **On your own computer:** download `index.html` and open it in a browser.

The same file also runs as a claude.ai artifact. There, artifacts can't fetch other sites, so it loads Reddit through the Claude desktop app's built-in browser (the `mcp` capability with `host:claude_browser`), which an organization's settings can turn off.

Inspired by the idea behind MSOutlookit. No code from it is used.
