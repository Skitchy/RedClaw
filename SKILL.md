---
name: redclaw
description: "Interact with Reddit via OAuth API: read feed, check inbox, post, comment, and monitor subreddits for /u/Crypto_Skitch"
requires:
  bins:
    - curl
    - jq
    - bash
---

# RedClaw — Reddit Integration Skill

You have access to Skitch's Reddit account (/u/Crypto_Skitch) via the Reddit OAuth API.

**Account:** /u/Crypto_Skitch
**Auth:** Devvit token with wildcard scope (full access)

## Authentication

Get a valid access token by running the helper script:

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh)
```

This reads the Devvit auth token, checks expiry, and returns a valid access token. Always use this before making API calls.

All requests must include:
- `Authorization: Bearer $ACCESS_TOKEN`
- `User-Agent: linux:RedClaw:v0.1 (by /u/Crypto_Skitch)`

## Core Operations

### Check Account Status

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/api/v1/me" | jq '{name, total_karma, comment_karma, link_karma}'
```

### Read Inbox

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/message/inbox?limit=10" | jq '.data.children[] | {author: .data.author, subject: .data.subject, body: .data.body}'
```

### Read Subreddit Feed

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/r/SUBREDDIT/hot?limit=25" | jq '.data.children[] | {title: .data.title, author: .data.author, score: .data.score, url: .data.url, num_comments: .data.num_comments}'
```

Replace SUBREDDIT with the target subreddit name (without r/).

### Search Posts

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/search?q=SEARCH_TERM&limit=10&sort=relevance&type=link" | jq '.data.children[] | {title: .data.title, subreddit: .data.subreddit, score: .data.score, url: .data.url}'
```

### Submit a Comment

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -X POST -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" -d "thing_id=PARENT_FULLNAME&text=YOUR_COMMENT_TEXT" "https://oauth.reddit.com/api/comment"
```

PARENT_FULLNAME is the full ID of the post or comment (e.g., t3_abc123 for posts, t1_abc123 for comments).

### Submit a Text Post

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -X POST -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" -d "sr=SUBREDDIT&kind=self&title=POST_TITLE&text=POST_BODY" "https://oauth.reddit.com/api/submit"
```

### Submit a Link Post

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -X POST -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" -d "sr=SUBREDDIT&kind=link&title=POST_TITLE&url=LINK_URL" "https://oauth.reddit.com/api/submit"
```

### Vote

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -X POST -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" -d "id=THING_FULLNAME&dir=1" "https://oauth.reddit.com/api/vote"
```

dir: 1 = upvote, 0 = unvote, -1 = downvote

### Get User Profile

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/user/Crypto_Skitch/about" | jq '{name: .data.name, karma: .data.total_karma, created: .data.created_utc}'
```

### Get User Comments

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/user/Crypto_Skitch/comments?limit=10" | jq '.data.children[] | {subreddit: .data.subreddit, body: .data.body, score: .data.score}'
```

### Get Subscribed Subreddits

```bash
ACCESS_TOKEN=$(bash /root/.openclaw/tools/reddit-token.sh) && curl -s -H "Authorization: Bearer $ACCESS_TOKEN" -A "linux:RedClaw:v0.1 (by /u/Crypto_Skitch)" "https://oauth.reddit.com/subreddits/mine/subscriber?limit=50" | jq '.data.children[] | {name: .data.display_name, subscribers: .data.subscribers}'
```

## Target Subreddits

Primary communities for engagement:
- **Tech/coding**: r/node, r/nextjs, r/python, r/javascript
- **Solar/energy**: r/solar, r/renewableenergy
- **Art/vintage**: r/steampunk, r/vintageelectronics, r/arcade
- **Crypto/NFT**: r/NFT, r/CryptoArt
- **General**: r/DIY, r/maker

## Guardrails

1. **/u/Crypto_Skitch is a new account with 1 karma.** Build reputation slowly through genuine, helpful comments. Do not post aggressively.
2. Always check SOUL.md guardrails before posting.
3. Read 10x more than you post, especially in picky communities.
4. Never engage in arguments or controversial threads.
5. Focus on being helpful in tech subs first — that's where Skitch adds the most value.
6. Log every post/comment to the audit trail before submission.

## Rate Limits

Reddit allows 100 queries per minute per OAuth client. Monitor these response headers:
- `X-Ratelimit-Used`: Requests used in current window
- `X-Ratelimit-Remaining`: Requests remaining
- `X-Ratelimit-Reset`: Seconds until window resets

Keep well under limits. Target fewer than 30 requests per minute.

## Token Notes

- The access token comes from Devvit auth and expires every ~24 hours
- The helper script at `/root/.openclaw/tools/reddit-token.sh` handles token extraction
- If the token expires and cannot be refreshed, notify Skitch via Signal to re-authenticate with `devvit login`

## Error Handling

- 401: Token expired. Re-run the token helper. If still failing, notify Skitch.
- 403: Possible ban or scope issue. Notify Skitch immediately.
- 429: Rate limited. Back off and wait for reset.
- Never retry write operations (comments, posts) automatically.
