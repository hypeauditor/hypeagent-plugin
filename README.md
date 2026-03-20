# HypeAgent Plugin

AI agent for creators and social media, powered by HypeAuditor. Discover and vet influencers, analyze any social media account, detect fraud, track brand mentions and hashtags, monitor competitors, plan campaigns, estimate pricing, and craft outreach — across Instagram, YouTube, and TikTok.

## Platforms

| Platform | Status | Directory |
|----------|--------|-----------|
| **Claude (Cowork & Claude Code)** | Available | [`claude/`](./claude) |
| **OpenAI (ChatGPT)** | Coming soon | [`openai/`](./openai) |

## Install (Claude)

### Option 1: Marketplace

Add the marketplace in Claude Code or Cowork:

```
/plugin marketplace add hypeauditor/hypeagent-plugin
```

Then browse and install from the plugin menu.

### Option 2: Direct install

```
/plugin add hypeauditor/hypeagent-plugin/claude
```

### Option 3: Manual

Download the latest `hypeauditor-marketing.plugin` from [Releases](https://github.com/hypeauditor/hypeagent-plugin/releases) and drag it into Cowork.

## What's included

### 12 Slash Commands

| Command | What it does |
|---------|-------------|
| `/find-creators` | Find influencers by niche, geography, size, and quality |
| `/analyze-account` | Full analytics audit for any Instagram/YouTube/TikTok account |
| `/check-fraud` | Detect fake followers, engagement pods, and suspicious growth |
| `/develop-strategy` | Plan an influencer marketing campaign end-to-end |
| `/compare-influencers` | Side-by-side comparison with rankings and recommendations |
| `/connect-outreach` | Generate personalized outreach messages for creators |
| `/trends-ideas` | Discover trending content and promotion ideas in your niche |
| `/pricing-rates` | Get fair pricing estimates for influencer collaborations |
| `/brand-mentions` | Track who's mentioning your brand across social media |
| `/track-hashtags` | Monitor hashtag performance and top-performing content |
| `/find-sponsored-posts` | Find sponsored content and paid partnerships in any niche |
| `/spy-competitors` | Analyze competitor content strategy and performance |

### MCP Connectors

The plugin ships with connectors for a complete marketing stack:

- **HypeAuditor** — Creator discovery, analytics, content search (required)
- **Slack** — Share reports with your team
- **Google Drive** — Store campaign docs and creator lists
- **Notion** — Campaign wikis and influencer databases
- **Canva** — Create social graphics and campaign visuals
- **Klaviyo** — Email outreach sequences
- **HubSpot** — CRM for influencer relationships
- **Ahrefs** — SEO analytics
- **Similarweb** — Competitive web analytics
- **Zapier** — Workflow automation

## Requirements

- Claude Pro, Team, or Enterprise plan with Cowork enabled
- HypeAuditor account (for analytics tools)

## License

MIT
