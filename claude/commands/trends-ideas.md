---
description: Discover trends and content ideas for your niche
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-content-search, mcp__*__hypeauditor-search-influencers
---

The user wants to discover current trends and get promotion ideas for their niche.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Niche/Industry**
2. **Platform** (Instagram, TikTok, YouTube, or All)
3. **Content type** preference (Reels/Shorts, Stories, Posts, Long Videos, or Any)

Search for trending content using `hypeauditor-content-search`:
- `search_type`: "trending_content"
- `keywords`: relevant niche keywords
- `sort_by`: "trending"

Also use web search for broader industry trends.

Optionally find fast-growing creators with `hypeauditor-search-influencers` using `growth_min_percent_30d: 10` and `sort_field: "growth_relative"`.

Present:
1. **Top Trending Formats** — what content types are performing best
2. **Viral Topics & Hashtags** — current hot topics in the niche
3. **Rising Creators** — emerging voices to watch or partner with
4. **Content Ideas** — 5-10 specific content concepts tailored to the user's brand
5. **Platform-Specific Tips** — what works on each platform right now
