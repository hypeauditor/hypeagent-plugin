---
description: Get fair pricing insights for influencer collaborations
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-get-account-insights, mcp__*__hypeauditor-analyze-accounts
---

The user wants to know how much to offer an influencer for a collaboration.

User provided context: $ARGUMENTS

Gather if not provided:
1. **Influencer handle/URL**
2. **Platform**
3. **Content type** — Post, Story, Reel, Video, Package Deal
4. **Budget range** (optional)

Call `hypeauditor-get-account-insights` with:
- `focus_area`: "pricing"
- The specified platform and username

Present:
1. **Estimated Rate Range** — low, mid, high for the requested content type
2. **Value Assessment** — CPE (Cost Per Engagement), estimated reach, audience quality factor
3. **Benchmark Comparison** — how this rate compares to similar creators in the niche and tier
4. **Negotiation Tips** — suggested approach and reasonable negotiation range
5. **Package Suggestions** — if a bundle deal would offer better ROI
