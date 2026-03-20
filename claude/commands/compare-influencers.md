---
description: Compare influencers side-by-side
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-analyze-accounts, mcp__*__hypeauditor-compare-accounts, mcp__*__hypeauditor-get-account-social-ids
---

The user wants to compare influencers to decide who to work with.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Influencer handles** (at least 2)
2. **Platform** (Instagram, TikTok, YouTube)
3. **Comparison criteria** (optional: engagement, audience quality, growth, content, pricing)

**For 1-3 accounts:**
Call `hypeauditor-analyze-accounts` with all accounts in one call. Present a side-by-side comparison table.

**For 4+ accounts:**
1. First call `hypeauditor-get-account-social-ids` to resolve all usernames
2. Then call `hypeauditor-compare-accounts` with the social IDs and relevant `comparison_criteria`

Present results as:
- Comparison table with key metrics for each account
- Winner highlights per category
- Overall recommendation with reasoning
- Specific use case fit (e.g., "Best for awareness", "Best ROI", "Most authentic audience")
