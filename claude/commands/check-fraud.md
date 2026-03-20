---
description: Check an influencer account for fraudulent activity
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-analyze-accounts, mcp__*__hypeauditor-get-account-insights
---

The user wants to check an influencer for fraud and red flags.

User provided context: $ARGUMENTS

If a handle or URL is provided, proceed. If a real name, use web search to find the correct username.

Call `hypeauditor-get-account-insights` with:
- `focus_area`: "authenticity"
- The specified platform and username

Also call `hypeauditor-analyze-accounts` with `include_sections: ["authenticity_scores", "audience_demographics", "engagement_metrics"]` for detailed data.

Focus the analysis on:
- **Audience Quality Score** — flag if below 50
- **Fake follower percentage** — suspicious accounts, mass followers
- **Engagement authenticity** — likes-to-comments ratio, engagement consistency
- **Growth patterns** — sudden spikes suggesting purchased followers
- **Geographic anomalies** — audience location vs expected market
- **Bot indicators** — repetitive comments, engagement pods

Give a clear verdict: Safe, Caution, or Red Flag — with specific evidence.
