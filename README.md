# Code Word media

Daily videos for [YouTube @spreadTheCodeWord](https://www.youtube.com/@spreadTheCodeWord) and [Instagram @codeword.dev](https://www.instagram.com/codeword.dev/).

Every day has 5 topics, one per series: System Design (HLD), Low Level Design, DSA, AI concepts and Tech News.

| Folder | What's inside | Format |
|---|---|---|
| `youtube-videos/<date>/` | Regular YouTube videos, narrated in English | 1920×1080 (16:9) |
| `youtube-shorts/<date>/` | YouTube Shorts, narrated in Hinglish | 1080×1920 (9:16) |
| `instagram-reels/<date>/` | Instagram Reels, narrated in Hinglish | 1080×1920 (9:16) |

Each date folder also holds the post text:

- `videos.json` (YouTube): `file`, `title`, `desc`, `tags` for each video.
- `captions.json` (Instagram): `file`, `caption` for each Reel.

The Shorts and Reels are the same video files, so git stores them only once.

## Batches

| Date | HLD | LLD | DSA | AI | News |
|---|---|---|---|---|---|
| 2026-12-20 | IPL live streaming at scale | Token bucket rate limiter | Two Sum | Embeddings | OpenAI Skydive |
| 2026-12-21 | Christmas flash sale (no overselling) | Observer pattern (order tracking) | Sliding window | Tokens (strawberry) | Record $10B crypto theft |
| 2026-12-31 | WhatsApp New Year midnight spike (HLD only, held for New Year's Eve) | | | | |
