---
description: Track who's talking about your brand
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-content-search
---

The user wants to find content mentioning their brand across social media.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Brand or product name**
2. **Platform** (Instagram, TikTok, YouTube)
3. **Time period** (Last 7, 30, or 90 days)
4. **Minimum creator followers** (optional)

Call `hypeauditor-content-search` with:
- `search_type`: "brand_mentions"
- `username`: brand's social handle (if applicable)
- `keywords`: brand name variations
- `search_depth_days`: based on time period
- `sort_by`: "trending" for most impactful mentions

Present:
1. **Overview** — total mentions found, platforms breakdown
2. **Top Mentions** — highest-engagement posts mentioning the brand, with clickable links
3. **Key Creators** — who's talking about the brand, their reach and influence
4. **Sentiment Summary** — positive, neutral, negative tone of mentions
5. **Opportunities** — creators who mentioned the brand organically and could be great partners
