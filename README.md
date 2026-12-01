# Quietbox

A Reddit reader dressed as an email inbox. At a glance it looks like you're working through mail.

- **Folders are subreddits.** Starts with r/popular, r/AskReddit, r/technology, r/todayilearned, r/worldnews and r/science. Add any subreddit with **Add folder**; your list is kept in the browser.
- **Messages are posts.** The author is the sender, the title is the subject, and the body or link domain is the preview. Score, comment count and a relative time sit on the right. Unread posts are bold.
- **The reply thread is the comments.** Opening a post shows its body, any link or image as an attachment card, and the threaded comments underneath.
- **Tabs** switch between Hot, New, Top today and Rising. **Search** searches all of Reddit. Older and newer pages work like an inbox's page arrows.
- **Star** a post to keep it in the Starred folder.
- Posts marked NSFW are hidden unless you turn them on at the bottom of the folder list.
- Keyboard: `j`/`k` move, `o` opens, `u` goes back, `s` stars, `/` searches, `r` refreshes.

## How it gets live data

Reddit's public JSON listings (`/r/<sub>/<sort>.json`, `/search.json`, `<permalink>.json`) power everything, read-only and with no Reddit login.

The page is published as a claude.ai artifact, and artifacts can't fetch other sites directly. So it uses the artifact `mcp` capability with `host:claude_browser`, the browser built into the Claude desktop app: the page opens one tab there, navigates it to the JSON URL and reads the text back (`preview_start`, `navigate`, `get_page_text`). That means:

- Live posts and comments load only when the page is open in the **Claude desktop app**, by the artifact's owner. The app asks once for permission the first time.
- Anywhere else (a normal browser, the phone app, or this file opened on its own) it shows the last copy loaded on that device, or a welcome message if there is none.
- If a response is too long to come through whole, the page keeps the posts and comments that arrived complete.

## Files

- `index.html` – the whole app: one self-contained page, no build step, no dependencies beyond the Inter font.

Inspired by the idea behind MSOutlookit. No code from it is used.
