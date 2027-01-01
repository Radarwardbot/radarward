# Architecture

Radarward is hosted. You do not deploy servers, install agents or add code to your pages. This page describes what you can see from the outside: what contacts your site, what happens to the result and how you reach it.

```mermaid
sequenceDiagram
    participant Y as You
    participant R as Radarward
    participant S as Your website
    Y->>R: Add a site and verify ownership
    loop Around the clock
        R->>S: Uptime check
    end
    loop Every week on the free plan
        R->>S: Crawl (GET and HEAD)
        R->>R: Run checks, group issues, update the score
    end
    R-->>Y: Alert or summary
    Y->>S: Apply the fix
    Y->>R: Check again
```

## What contacts your site

Only Radarwardbot does, and it says who it is in every request.

| | |
| --- | --- |
| Methods | `GET` and `HEAD` |
| Pace | At most 2 requests at a time, at least 500 ms apart |
| robots.txt | Followed |
| Busy servers | It slows down when your server asks it to |
| Never | Submits forms, tries to sign in or attempts attacks |

A full scan runs only on a verified site. The free check and live tracking read just the home page and a few public files.

## From page to issue

1. Pages are found through your sitemap and internal links.
2. Rules check each page for SEO, security and other technical problems.
3. Pages with the same problem become one issue with a list of URLs.
4. Severity and reach set the order and the health score.

Detection is rule-based. AI is used for tasks such as summaries and brand visibility questions.

## How you reach it

| Interface | Use it for |
| --- | --- |
| [Dashboard](https://radarward.com/login) | Everything, including sites, alerts and API keys |
| [Email, Telegram and webhooks](alerts.md) | Hearing about problems |
| [MCP server](mcp-server.md) | Working from an AI assistant |
| [REST API](https://radarward.com/api-docs) | Working with your data from your own software |

MCP and the read API are free on every plan. Write access over MCP and the API, Telegram and webhook alerts are included on Pro and above. Bigger plans are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

## Your data

- What Radarward collects and how it is handled is described in the [privacy policy](https://radarward.com/legal/privacy-policy).
- On the free plan, the dashboard shows the last 30 days of scan and uptime history.
- Only a hash of your API key is stored.
- Nothing changes on your site without your approval.

See also: [security and data protection](https://radarward.com/security).
