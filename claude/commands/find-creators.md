---
description: Find influencers to promote your product
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-search-influencers
---

The user wants to find creators to promote their product. Gather the following details before searching — ask for any that are missing:

1. **Product/Brand**: What they're promoting
2. **Geography**: Where the target audience is located (audience geo, not creator location)
3. **Target Audience**: Demographics and interests
4. **Platform**: Instagram, TikTok, or YouTube
5. **Creator Size**: Nano (1-10K), Micro (10-100K), Macro (100K+), Mega (1M+)
6. **Has Emails**: Whether contact info is required
7. **Account Type**: Creators, Brands, or All

User provided context: $ARGUMENTS

Once you have enough detail, call `hypeauditor-search-influencers` with:
- Map geography to `audience_geo` (preferred) unless user says "based in" or "located in"
- Map size tiers to `followers_count_from` / `followers_count_to`
- Set `quality_score_min` to at least 40
- If emails needed: `blogger_has_contacts: true` and include `features.blogger_emails` in fields

Present results as a markdown table with: Creator, Followers, Engagement Rate, Quality Score, and a brief recommendation.
