# Getting started

You need a public website and a way to prove that it is yours. There is nothing to install.

> Only want a quick look? The [free check](https://radarward.com/free-check) and the [CLI](cli-and-github-action.md) need no account.

## 1. Create an account

[Sign up](https://radarward.com/signup) with Google, or with an email address and a password.

## 2. Add your site

Enter its address in the dashboard. Only public domain names work; IP addresses and private networks are rejected.

## 3. Verify ownership

Choose one method. The dashboard gives you the exact value to use.

| Method | What you do |
| --- | --- |
| DNS TXT record | Add a record at your DNS provider |
| Meta tag | Add a tag to the `<head>` of your home page |
| File | Upload a small text file to the root of your site |

Keep it in place afterwards. Verification is rechecked regularly, and monitoring stops if it is missing three times in a row.

## 4. Read your first report

The first scan starts on its own once your site is verified. You then see:

- A **health score** from 0 to 100
- **Issues** in order of importance, each with evidence, affected URLs and a fix
- Your **uptime**, checked independently of scans

## 5. Fix and check again

Start with the issue at the top of the list. When it is fixed, start a scan from the dashboard. If the problem is gone, the issue closes.

You can start 1 manual scan a day for each site. Scheduled scans run on their own.

## What the free plan includes

| | |
| --- | --- |
| Sites | 1 |
| Crawl | 500 pages per week |
| Uptime check | Every 5 minutes |
| AI visibility | 3 questions per month |
| Keywords | 10 |
| Competitors | 1 |
| History | 30 days |

MCP, the read API, Google Search Console data and a public status page are free on every plan. Telegram and webhook alerts and write access over MCP and the API are included on Pro and above. Bigger plans are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

## Next

- [Set up alerts](alerts.md)
- [Connect your AI assistant](mcp-server.md)
