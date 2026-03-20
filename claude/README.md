# HypeAuditor Marketing Plugin

AI agent for creators and social media, powered by HypeAuditor analytics. Discover and vet influencers, analyze any account, detect fraud, track mentions and hashtags, monitor competitors, plan campaigns, estimate pricing, and craft outreach across Instagram, YouTube, and TikTok.

## Commands

| Command | Description |
|---------|-------------|
| `/find-creators` | Find influencers to promote your product |
| `/analyze-account` | Deep analytics audit for an influencer account |
| `/check-fraud` | Check an influencer account for fraudulent activity |
| `/develop-strategy` | Plan an influencer marketing campaign strategy |
| `/compare-influencers` | Compare influencers side-by-side |
| `/connect-outreach` | Craft outreach messages for influencer partnerships |
| `/trends-ideas` | Discover trends and content ideas for your niche |
| `/pricing-rates` | Get fair pricing insights for influencer collaborations |
| `/brand-mentions` | Track who's talking about your brand |
| `/track-hashtags` | Monitor hashtag performance and top content |
| `/find-sponsored-posts` | Discover sponsored content and paid partnerships |
| `/spy-competitors` | Monitor competitor content and strategy |

## Skills

**influencer-marketing** — Domain knowledge for tool selection, search defaults, geography filtering, response formatting, and detailed workflow guides for each use case.

## Included Connectors

This plugin ships with 10 MCP server connections for a complete influencer marketing stack:

| Connector | URL                                     | Purpose |
|-----------|-----------------------------------------|---------|
| **HypeAuditor** | `https://mcp.hypeagent.io/mcp`          | Creator discovery, account analysis, content search |
| **Slack** | `https://slack.mcp.claude.com/mcp`      | Share reports and updates with your team |
| **Google Drive** | `https://mcp.google.com/drive`          | Store and share campaign docs and creator lists |
| **Notion** | `https://mcp.notion.com/mcp`            | Campaign wikis, influencer databases, brand guidelines |
| **Canva** | `https://mcp.canva.com/mcp`             | Create social graphics, campaign briefs, pitch decks |
| **Klaviyo** | `https://mcp.klaviyo.com/mcp`           | Email marketing campaigns and outreach sequences |
| **HubSpot** | `https://mcp.hubspot.com/anthropic`     | CRM for managing influencer relationships and pipeline |
| **Ahrefs** | `https://api.ahrefs.com/mcp/mcp`        | SEO analytics, keyword research, backlink opportunities |
| **Similarweb** | `https://mcp.similarweb.com`            | Competitive web analytics and traffic insights |
| **Zapier** | `https://mcp.zapier.com/api/v1/connect` | Workflow automation across tools |

Each connector requires its own authentication. Connect them through Claude's connector settings.

See `CONNECTORS.md` for details on tool categories and alternative options.

## Platform Support

Instagram, YouTube, and TikTok are fully supported. Other platforms are planned for future releases.
