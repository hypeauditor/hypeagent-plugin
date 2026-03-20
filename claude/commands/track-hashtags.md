---
description: Monitor hashtag performance and top content
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-content-search
---

The user wants to track hashtag performance and find top content using specific hashtags.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Hashtags** to track (comma-separated)
2. **Platform** (Instagram, TikTok, YouTube)
3. **Sort by** — Most Likes, Most Views, Most Comments, Most Recent
4. **Content type** (optional: Reels/Shorts, Posts, Videos)

Call `hypeauditor-content-search` with:
- `search_type`: "hashtag_search"
- `hashtags`: array of hashtags (without #)
- `sort_by`: map user preference to "engagement", "views", or "recent"
- `content_types`: if specified by user

Present:
1. **Hashtag Overview** — total content found, engagement trends
2. **Top Performing Posts** — best content using these hashtags, with clickable links
3. **Creator Highlights** — who's driving the most engagement with these hashtags
4. **Content Patterns** — common formats, styles, and themes among top posts
5. **Recommendations** — how to use these hashtags effectively, related hashtags to consider
