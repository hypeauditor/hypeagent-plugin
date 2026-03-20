---
name: influencer-marketing
description: >
  This skill should be used when the user asks to "find influencers", "find creators",
  "analyze an account", "check for fraud", "compare creators", "develop a campaign strategy",
  "track hashtags", "find brand mentions", "get pricing", "find sponsored posts",
  "spy on competitors", "outreach to influencer", "social media analytics",
  "creator discovery", or any task involving creators, social media analysis, or influencer
  marketing on Instagram, YouTube, or TikTok. Also triggers for "HypeAuditor", "HypeAgent",
  "audience quality", "engagement rate", "fake followers", "influencer pricing",
  "content search", "social media strategy", or "creator analytics".
version: 0.1.0
---

# Creators & Social Media — HypeAuditor

AI agent for creators and social media. Expert guidance for influencer discovery, account analytics, content tracking, campaign planning, and outreach using HypeAuditor tools across Instagram, YouTube, and TikTok.

## Available Tools

Six HypeAuditor MCP tools are available. Select the right one based on the user's intent:

| Tool | When to Use |
|------|-------------|
| `hypeauditor-search-influencers` | Finding new creators by niche, geography, size, quality |
| `hypeauditor-analyze-accounts` | Full analytics report for 1-3 specific accounts |
| `hypeauditor-get-account-insights` | Targeted question about ONE account (growth, authenticity, pricing, audience, content, partnerships) |
| `hypeauditor-compare-accounts` | Ranking or comparing 4-100 accounts to find the best options |
| `hypeauditor-content-search` | Finding posts, brand mentions, hashtag content, sponsored posts, trending content |
| `hypeauditor-get-account-social-ids` | Resolving usernames to HypeAuditor social IDs (required before compare) |

## Tool Selection Decision Tree

**"Find me influencers"** → `hypeauditor-search-influencers`
- First gather: platform, niche, audience geography, creator size, quality requirements
- Default to 30K+ followers, AQS > 40, audience geo filter (not account location)

**"Analyze @username"** → `hypeauditor-analyze-accounts`
- For full comprehensive reports on 1-3 accounts
- Set `account_source` to "user_specified" when user provides the handle directly

**"Is @username growing?" / "Are followers real?" / specific question** → `hypeauditor-get-account-insights`
- Map the question to the right `focus_area`: growth, content, content_strategy, authenticity, audience, partnership_potential, pricing, competitive, mentions, general
- Relay the AI-generated insights directly — do not re-analyze

**"Compare these influencers"** → depends on count:
- 1-3 accounts: use `hypeauditor-analyze-accounts` for each, then compare manually
- 4+ accounts: first call `hypeauditor-get-account-social-ids`, then `hypeauditor-compare-accounts`

**"Show me posts mentioning @brand" / "trending content" / "#hashtag"** → `hypeauditor-content-search`
- Set `search_type`: account_posts, brand_mentions, hashtag_search, keyword_search, trending_content, sponsored_content

## Platform Support

Only Instagram, YouTube, and TikTok are supported. If the user asks about other platforms, explain that support is coming soon and offer to analyze their Instagram/YouTube/TikTok presence instead.

## Geography Filtering Best Practices

Distinguish between audience geography and account location:

- **audience_geo** (default): "Find influencers for the US market" → filter by where followers are located
- **account_country_code** (only when explicit): "Find influencers based in Germany" → filter by where the creator lives

When the user mentions a country without saying "based in" or "located in", default to audience geography.

## Search Defaults

Apply these smart defaults for `hypeauditor-search-influencers` when not specified:

- Minimum followers: 30,000
- Audience Quality Score (AQS): minimum 40 (prefer 60+ when ranking)
- Rank results by: Quality × Geo Fit × Engagement Rate
- For "fastest growing": use `growth_min_percent_30d` (5% moderate, 10% fast, 20% viral)
- For "with emails": set `blogger_has_contacts: true` and include `features.blogger_emails` in fields

## Response Formatting

- Present comparison data in markdown tables with header separator lines
- Always include clickable post links: Instagram `https://instagram.com/p/{code}`, YouTube `https://youtube.com/watch?v={id}`, TikTok `https://tiktok.com/@{username}/video/{id}`
- Back up recommendations with data — explain WHY something is good or bad
- Provide actionable next steps the user can implement

## Connected Services

This plugin includes connectors for a complete influencer marketing stack. Use them when the workflow benefits from cross-tool integration:

- **~~chat** (Slack) — Share influencer reports, campaign updates, or shortlists with the team
- **~~design** (Canva) — Create social media graphics, campaign briefs, or pitch decks
- **~~documents** (Google Drive) — Store and share campaign reports, creator lists, outreach templates
- **~~knowledge base** (Notion) — Track campaign wikis, influencer databases, brand guidelines
- **~~crm** (HubSpot) — Log influencer contacts, track outreach pipeline, manage relationships
- **~~email marketing** (Klaviyo) — Set up influencer outreach sequences, nurture flows
- **~~seo** (Ahrefs) — Research brand keywords, check backlink opportunities from influencer content
- **~~web analytics** (Similarweb) — Analyze competitor website traffic and marketing channels
- **~~automation** (Zapier) — Automate workflows like "new influencer found → add to CRM → send outreach"

When the user mentions sending results somewhere, saving reports, or automating a step, check if a connected service can help.

## Detailed Reference

Read `references/workflows.md` for detailed workflow guides for each use case.
