---
description: Monitor competitor content and strategy
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-content-search, mcp__*__hypeauditor-analyze-accounts, mcp__*__hypeauditor-get-account-insights
---

The user wants to spy on a competitor's social media activity and content strategy.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Competitor handle or URL**
2. **Platform** (Instagram, TikTok, YouTube)
3. **Analysis focus** — Top Performing, Recent Posts, Sponsored Only, or All Content
4. **User's own brand** (optional, for comparison context)

Based on the analysis focus:

**For "Top Performing" or "All Content":**
Call `hypeauditor-content-search` with `search_type: "account_posts"` and the competitor's username. Sort by "engagement" for top performing.

**For "Sponsored Only":**
Call `hypeauditor-content-search` with `search_type: "account_posts"` and `sponsored_only: true`.

**For deeper strategy analysis:**
Also call `hypeauditor-get-account-insights` with `focus_area: "content_strategy"` to understand their posting patterns.

Present:
1. **Content Strategy Summary** — posting frequency, content mix, primary themes
2. **Top Performing Content** — their best posts with engagement metrics and links
3. **Sponsored Partnerships** — brands they're working with (if visible)
4. **Audience Engagement Patterns** — what resonates with their audience
5. **Gaps & Opportunities** — weaknesses you can exploit or content angles they're missing
6. **Actionable Takeaways** — specific things the user can do differently
