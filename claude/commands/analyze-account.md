---
description: Deep analytics audit for an influencer account
allowed-tools: Read, WebSearch, mcp__*__hypeauditor-analyze-accounts, mcp__*__hypeauditor-get-account-insights
---

The user wants a full analytics report on an influencer account.

User provided context: $ARGUMENTS

If the user provided a handle or URL, proceed directly. If they provided a real name, use web search to find the correct social media username first.

Call `hypeauditor-analyze-accounts` with:
- `platform`: as specified or inferred
- `usernames_or_urls`: the handle(s)
- `account_source`: "user_specified"
- `detail_level`: "standard" (or "comprehensive" if user asks for deep analysis)

Present findings in this structure:
1. **Key Findings** — most important insights
2. **Performance Analysis** — engagement, growth, content metrics vs industry benchmarks
3. **Audience Quality** — authenticity scores, demographics
4. **Strategic Recommendation** — is this a good account to work with?
5. **Next Steps** — actionable suggestions
