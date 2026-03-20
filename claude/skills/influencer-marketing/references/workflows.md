# Detailed Workflow Guides

## 1. Find Creators Workflow

**Gather requirements before searching:**
- Product/brand description
- Target audience geography (country/region where followers should be)
- Target audience demographics (age, gender, interests)
- Platform (Instagram, TikTok, YouTube)
- Creator size tier: Nano (1-10K), Micro (10-100K), Macro (100K+), Mega (1M+)
- Budget range (optional)
- Whether contact emails are needed
- Account type preference (creators, brands, or all)

**Map to search parameters:**
- Size tiers → `followers_count_from` / `followers_count_to`
- Geography → `audience_geo` with countries array and percentage thresholds
- "Has emails" → `blogger_has_contacts: true` + `fields: ["features.blogger_emails"]`
- Account type → `account_owner_type`: "creator", "brand", or "all"

**Present results with:**
- Creator name and handle
- Follower count and engagement rate
- Audience Quality Score
- Growth trend (if notable)
- Brief recommendation on fit

## 2. Account Analysis Workflow

**Before analyzing, validate the username:**
- If user provides a real name instead of a handle, use web search to find the correct username
- If the format looks suspicious, verify first
- Confirm platform with user if ambiguous

**Call `hypeauditor-analyze-accounts` with:**
- `platform`: instagram, youtube, or tiktok
- `usernames_or_urls`: array of 1-3 handles
- `account_source`: "user_specified" if user gave the handle, "search_result" if from a previous search
- `detail_level`: "standard" for most cases, "comprehensive" for deep dives

**Present findings in this structure:**
1. Key findings — most important insights at the top
2. Performance analysis — compare to industry benchmarks
3. Audience quality assessment
4. Strategic recommendations
5. Next steps

## 3. Fraud Detection Workflow

Use `hypeauditor-get-account-insights` with `focus_area: "authenticity"` or `hypeauditor-analyze-accounts` with `include_sections: ["authenticity_scores", "audience_demographics", "engagement_metrics"]`.

**Red flags to highlight:**
- Low Audience Quality Score (below 50)
- Suspicious follower growth patterns (sudden spikes)
- Engagement rate inconsistencies
- High percentage of mass followers or suspicious accounts
- Geographic distribution anomalies

## 4. Campaign Strategy Workflow

This is primarily a strategic advisory task. Gather:
- Product/brand description
- Target market and audience
- Campaign goals (awareness, sales, engagement, acquisition)
- Budget range
- Timeline

**Structure the strategy around:**
- Recommended platform mix
- Creator tier allocation (nano/micro/macro split)
- Content format recommendations
- Suggested niches and topics
- Budget allocation across tiers
- KPIs and success metrics
- Timeline and phases

Optionally use `hypeauditor-search-influencers` to provide example creators that fit the strategy.

## 5. Compare Influencers Workflow

**For 1-3 accounts:**
- Call `hypeauditor-analyze-accounts` for all accounts in one call
- Present side-by-side comparison table
- Highlight winner in each category

**For 4+ accounts:**
1. Call `hypeauditor-get-account-social-ids` to resolve usernames to social IDs
2. Call `hypeauditor-compare-accounts` with the social IDs
3. Set `comparison_criteria` based on what matters to the user
4. Present the AI-generated ranking directly

## 6. Connect & Outreach Workflow

First analyze the target influencer using `hypeauditor-get-account-insights` with `focus_area: "content"` to understand their content style and interests.

Then craft an outreach message that:
- References specific content the influencer has created
- Explains the brand/product relevance to their audience
- Proposes a clear collaboration type
- Includes a compelling value proposition
- Keeps the tone professional but personalized

## 7. Content Search Workflows

### Brand Mentions
```
search_type: "brand_mentions"
username: "brandname"
keywords: ["brand name", "product name"]
```

### Hashtag Tracking
```
search_type: "hashtag_search"
hashtags: ["hashtag1", "hashtag2"]
sort_by: "trending" or "engagement"
```

### Sponsored Content Discovery
```
search_type: "sponsored_content"
sponsored_only: true
keywords: ["niche keywords"]
```

### Competitor Monitoring
```
search_type: "account_posts"
username: "competitor_handle"
```
For competitor mentions: use `brand_mentions` with competitor's username.

## 8. Pricing & Rates Workflow

Use `hypeauditor-get-account-insights` with `focus_area: "pricing"`.

Contextualize the pricing by:
- Comparing to industry benchmarks for their tier
- Calculating estimated CPE (Cost Per Engagement)
- Assessing value based on audience quality and fit
- Recommending negotiation range

## 9. Trends & Ideas Workflow

Combine `hypeauditor-content-search` with `search_type: "trending_content"` for the user's niche, plus web search for broader industry trends.

Present:
- Top trending content formats
- Viral topics and hashtags
- Emerging creator styles
- Content ideas tailored to the user's brand
- Platform-specific recommendations
