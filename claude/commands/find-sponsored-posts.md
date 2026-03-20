---
description: Discover sponsored content and paid partnerships
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-content-search
---

The user wants to find sponsored content and paid partnerships in their niche for competitive intelligence and inspiration.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Niche or brand name** — the industry or specific brand to research
2. **Platform** (Instagram, TikTok, YouTube)
3. **Creator size** (optional: Nano, Micro, Macro, or Any)
4. **Time period** (optional: Last 7, 30, or 90 days)

Call `hypeauditor-content-search` with:
- `search_type`: "sponsored_content"
- `sponsored_only`: true
- `keywords`: niche or brand keywords
- `search_depth_days`: based on time period
- Map creator size to follower thresholds if specified

Present:
1. **Sponsored Content Overview** — volume of sponsored posts found
2. **Top Sponsored Posts** — highest-performing paid content, with clickable links
3. **Active Brands** — which brands are running influencer campaigns in this space
4. **Creator Pricing Signals** — what types of creators are getting sponsored (tier, niche)
5. **Content Formats** — what formats work best for sponsored content in this niche
6. **Campaign Inspiration** — takeaways and ideas for the user's own campaigns
