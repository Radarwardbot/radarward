# FAQ

### Is Radarward free?

Yes. The free plan covers 1 site, a crawl of up to 500 pages per week, an uptime check every 5 minutes, 3 AI visibility questions per month and 30 days of history. It has no end date and needs no card. MCP, the read API, Google Search Console data and a public status page are free on every plan. Write access and other advanced features are available on request: open a ticket in the support section of your [dashboard](https://radarward.com/login), or write to [info@radarward.com](mailto:info@radarward.com).

### Is Radarward open source?

The hosted service is not. [radarward-check](https://github.com/Radarwardbot/radarward-check), [radarward-skills](https://github.com/Radarwardbot/radarward-skills) and [radarward-examples](https://github.com/Radarwardbot/radarward-examples) are open source under the MIT License.

### Can I host it myself?

No. If you want something that runs entirely on your side, use `radarward-check`, or see the self-hosted tools in [awesome-website-monitoring](https://github.com/Radarwardbot/awesome-website-monitoring).

### What is the difference between Radarward and Radarwardbot?

Radarward is the platform. Radarwardbot is the agent that does the work, and the name you will see in your server logs.

### Will it slow down my site?

It is built not to. It sends at most 2 requests at a time, waits at least 500 ms between them and slows down if your server is busy.

### Can it change my site?

Not without your approval. For most sites, Radarward gives you the fix and you apply it.

### What does "AI visibility" mean?

Two things. First, whether AI crawlers such as GPTBot and ClaudeBot can read your site. Second, whether AI answers mention your brand when asked the questions you choose. Nobody can guarantee that an AI assistant will recommend you.

### Is it a keyword or backlink tool?

No. It covers the technical side: SEO, security, uptime, speed and AI access.

### How do I block Radarwardbot?

To keep it from crawling your pages, disallow `Radarwardbot` in your robots.txt. It follows the file.
