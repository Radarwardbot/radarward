<p align="center">
  <a href="https://radarward.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
      <img src="assets/banner-light.png" alt="Radarward: the AI agent that watches your website 24/7. Technical SEO, security, uptime, speed and AI visibility.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://radarward.com/signup"><img src="https://img.shields.io/badge/Radarward-free-2563EB" alt="Radarward is free"></a>
  <a href="https://github.com/Radarwardbot/radarward-mcp"><img src="https://img.shields.io/badge/MCP-server-2563EB" alt="MCP server"></a>
  <a href="https://github.com/Radarwardbot/radarward-cli/actions/workflows/ci.yml"><img src="https://github.com/Radarwardbot/radarward-cli/actions/workflows/ci.yml/badge.svg" alt="radarward-cli CI status"></a>
  <a href="https://github.com/marketplace/actions/radarward-site-check"><img src="https://img.shields.io/badge/GitHub_Marketplace-Site_Check-2563EB?logo=github" alt="Radarward Site Check on GitHub Marketplace"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/docs_license-MIT-09090B" alt="Documentation license: MIT"></a>
  <a href="https://x.com/radarwardbot"><img src="https://img.shields.io/badge/follow-%40radarwardbot-09090B?logo=x" alt="Follow @radarwardbot on X"></a>
</p>

<p align="center">
  <a href="https://radarward.com">Website</a> ·
  <a href="docs/README.md">Docs</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="https://radarward.com/changelog">Changelog</a> ·
  <a href="https://radarward.com/status">Status</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="SUPPORT.md">Support</a>
</p>

# Radarward

**Monitor. Protect. Grow.** Your 24/7 AI agent for SEO, uptime and security.

[Radarward](https://radarward.com) is a free AI website monitoring agent. The agent, **Radarwardbot**, watches technical SEO, security, uptime, speed and AI visibility, then shows you what broke, the evidence and how to fix it.

- [x] **Uptime.** Checks around the clock and confirms an outage before alerting you
- [x] **Technical SEO.** Indexing blocks, titles, broken links, redirects, sitemap and robots.txt changes
- [x] **Security.** HTTPS, certificate expiry, security headers and cookies, checked passively
- [x] **Speed.** Mobile performance of your home page, measured with Google PageSpeed
- [x] **AI visibility.** Whether AI crawlers can read your site, whether AI answers mention your brand, and an alert when it drops out
- [x] **Google Search Console.** Clicks, impressions, top queries and sudden drops, with your permission
- [x] **Keywords.** Average Google position over time for the searches you follow, from your own Search Console data
- [x] **Competitors.** Your site next to others on technical SEO, response time, uptime and AI answers
- [x] **Change timeline.** Page changes, issues, fixes and outages in one list
- [x] **WordPress.** Updates and suspicious files, with fixes you approve one by one. Pro and above
- [x] **Public status page.** An optional page with your uptime history and outages
- [x] **Alerts.** Email on every plan. Telegram and webhooks on Pro and above
- [x] **MCP server.** Work with your monitoring data from Claude, Cursor and other AI assistants
- [x] **Dashboard.** One health score and a prioritized list of issues

![Radarward dashboard with a health score, open issues sorted by severity and a suggested fix](assets/dashboard.png)

<p align="center"><sub>The Radarward dashboard with sample data.</sub></p>

> [!NOTE]
> This is the home of Radarward on GitHub: documentation, roadmap and feedback. Radarward itself is a hosted, proprietary service, and its source code is not published here. Our [CLI, GitHub Action, agent skill and examples](#ecosystem) are open source.

## Quick start

In a hurry? [Get started in 2 minutes](https://radarward.com/api-docs#quickstart) on the website has the short version.

### 1. Monitor your site

1. [Create a free account](https://radarward.com/signup).
2. Add your site's address. There is nothing to install.
3. Verify that the site is yours with a DNS TXT record, a meta tag or a small file.

The first scan then starts on its own. See [Getting started](docs/getting-started.md).

**The free plan has no end date and needs no card. It includes:**

| Sites | Crawl | Uptime check | AI visibility | Keywords | Competitors | History |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 500 pages per week | Every 5 minutes | 3 questions per month | 10 | 1 | 30 days |

MCP, the read API, Google Search Console data and a public status page are free on every plan. Telegram and webhook alerts and write access over MCP and the API are included on Pro and above. Bigger plans are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

### 2. Check any site from your terminal

[`radarward-cli`](https://github.com/Radarwardbot/radarward-cli) runs a one-time check with no account and no API key. You need Node.js 18 or newer and Git.

```bash
npx github:Radarwardbot/radarward-cli check example.com
```

With npm 12 or newer, allow the Git package for this one command:

```bash
npx --allow-git=root github:Radarwardbot/radarward-cli check example.com
```

### 3. Add it to GitHub Actions

[Radarward Site Check](https://github.com/marketplace/actions/radarward-site-check) is on GitHub Marketplace. Add this step to a workflow:

```yaml
- uses: Radarwardbot/radarward-action@v1
  with:
    url: example.com
    fail-on: fail
```

The result appears in the job summary. A full workflow is in [CLI and GitHub Action](docs/cli-and-github-action.md).

### 4. Connect your AI assistant

Radarward hosts a remote MCP server at `https://radarward.com/api/mcp`. Add it, then sign in with your Radarward account when your browser opens. There is no key to copy.

- **Claude** (web and desktop): open Settings, then Connectors. Choose "Add custom connector" and paste the address above.
- **Cursor:** [Add to Cursor](https://cursor.com/en/install-mcp?name=radarward&config=eyJ1cmwiOiJodHRwczovL3JhZGFyd2FyZC5jb20vYXBpL21jcCJ9)
- **Claude Code:** run this, then type `/mcp` and choose radarward to sign in.

```bash
claude mcp add --transport http radarward https://radarward.com/api/mcp
```

Then ask: *"What should I fix first on example.com, and how?"*

Setup with an API key, for Codex, scripts and other clients, is in [MCP server](docs/mcp-server.md). Reading over MCP is free on every plan. Write access is included on Pro and above.

### 5. Get alerts in Telegram

Add the Radarward bot to your Telegram group, connect the group in your dashboard and choose which events it receives. See [Alerts](docs/alerts.md). Telegram is included on Pro and above.

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Uptime</h3>
      Repeated checks confirm an outage before you hear about it. Certificate and domain expiry are tracked too.
    </td>
    <td width="50%" valign="top">
      <h3>Technical SEO</h3>
      Finds pages hidden from search, missing or duplicate titles, incorrect canonicals, broken links and redirect chains.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Security</h3>
      Passive checks of HTTPS, headers such as HSTS and CSP, and cookie settings. No attack attempts, ever.
    </td>
    <td valign="top">
      <h3>Speed</h3>
      Tracks the mobile performance score of your home page, so a slow release does not go unnoticed.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>AI visibility</h3>
      Checks access for GPTBot, OAI-SearchBot, ClaudeBot and PerplexityBot, looks for llms.txt, and asks AI the questions you choose to see if your brand comes up.
    </td>
    <td valign="top">
      <h3>Fixes, not just findings</h3>
      Every issue comes with evidence, the affected URLs and steps to fix it. Copy any issue as a prompt for your coding assistant.
    </td>
  </tr>
</table>

See [everything Radarwardbot checks](https://radarward.com/features) and a [sample report](https://radarward.com/sample-report).

## How it works

1. **Verify.** You prove that the site is yours. Without that, no full scan starts.
2. **Crawl.** Radarwardbot follows your sitemap and internal links and respects robots.txt.
3. **Check.** Rules run on what it found. Pages with the same problem are grouped into one issue.
4. **Prioritize.** Issues are ranked by severity and reach and summed up in a health score from 0 to 100.
5. **Alert.** Critical issues and outages are sent right away. The rest waits for a summary.
6. **Fix and recheck.** You apply the fix and scan again, by hand once a day per site or on the next scheduled scan. If the problem is gone, the issue closes.

## Architecture

Radarward is a hosted platform, so there is nothing to deploy or maintain. This is the view from the outside:

```mermaid
flowchart LR
    site["Your website"]
    subgraph rw["Radarward (hosted)"]
        direction TB
        bot["Radarwardbot<br/>uptime checks and crawls"]
        rules["Checks<br/>SEO, security, speed, AI visibility"]
        score["Issues and health score"]
        bot --> rules --> score
    end
    dash["Dashboard"]
    alerts["Email, Telegram<br/>and webhooks"]
    mcp["MCP server"]
    ai["Claude, Cursor and<br/>other assistants"]

    bot -- "GET and HEAD only" --> site
    score --> dash
    score --> alerts
    score --> mcp
    mcp <--> ai
```

- **Radarwardbot** is the only part that contacts your site. It identifies itself by name and reads public pages.
- **Checks** are rule-based. AI helps with explanations and visibility questions, not with detection.
- **The dashboard** is where you add sites, read issues and manage alerts, connected apps and API keys.
- **The MCP server** gives an AI assistant the access you choose when you connect it: read only, or read and write.

More on crawl limits, safety and data in [Architecture](docs/architecture.md).

## Ecosystem

| Repository | What it is |
| --- | --- |
| [radarward-cli](https://github.com/Radarwardbot/radarward-cli) | Open-source command-line tool for a one-time website check |
| [radarward-action](https://github.com/Radarwardbot/radarward-action) | GitHub Action that runs the same check after each deploy. On [GitHub Marketplace](https://github.com/marketplace/actions/radarward-site-check) |
| [radarward-mcp](https://github.com/Radarwardbot/radarward-mcp) | Tool reference and client templates for the hosted MCP server |
| [radarward-skills](https://github.com/Radarwardbot/radarward-skills) | Website check skill for Claude Code, Cursor and Codex |
| [radarward-examples](https://github.com/Radarwardbot/radarward-examples) | curl, Node.js, Python and GitHub Actions examples for the free check API |
| [awesome-website-monitoring](https://github.com/Radarwardbot/awesome-website-monitoring) | Curated tools for uptime, technical SEO, security and AI search |

The [AI Visibility Index](https://radarward.com/live-tracking#ai-index) is a public weekly ranking of the brands AI recommends in B2B SaaS, technology, gaming, health and finance.

There are also [free web tools](https://radarward.com/tools) that need no account, including an [AI bot access test](https://radarward.com/tools/ai-bot-test) and an [llms.txt generator](https://radarward.com/tools/llms-txt-generator).

## Documentation

| Guide | Covers |
| --- | --- |
| [Getting started](docs/getting-started.md) | Account, verification and your first scan |
| [MCP server](docs/mcp-server.md) | Connecting Claude, Cursor and Codex |
| [CLI and GitHub Action](docs/cli-and-github-action.md) | One-time checks in a terminal or CI |
| [Alerts](docs/alerts.md) | Email, Telegram and webhooks |
| [Architecture](docs/architecture.md) | How the pieces fit, crawl behavior and data |
| [FAQ](docs/faq.md) | Short answers to common questions |

The REST API and MCP endpoint are documented at [radarward.com/api-docs](https://radarward.com/api-docs).

## Roadmap

Planned: alerts in Slack and Microsoft Teams, and SMS and voice calls for critical outages. These are plans without dates, not commitments. See the [roadmap](ROADMAP.md), or [suggest a feature](https://github.com/Radarwardbot/radarward/issues/new?template=feature_request.yml).

Watch this repository to follow along.

## Community and support

- [GitHub Issues](https://github.com/Radarwardbot/radarward/issues). Best for: bugs, feature ideas and documentation fixes.
- [info@radarward.com](mailto:info@radarward.com). Best for: anything about your account or your site.
- [@radarwardbot on X](https://x.com/radarwardbot). Best for: news.
- [Security policy](SECURITY.md). For vulnerabilities. Please do not open a public issue.

## Contributing

Documentation fixes, bug reports and ideas are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

The documentation in this repository is available under the [MIT License](LICENSE). The license does not cover the hosted Radarward service, which is proprietary and subject to its [terms of use](https://radarward.com/legal/terms-of-use), or the Radarward name, logo and product images. See [NOTICE.md](NOTICE.md).
