# CLI and GitHub Action

[`radarward-cli`](https://github.com/Radarwardbot/radarward-cli) is a free, open-source tool that checks a website once. It needs no account or API key and has no dependencies. Requests go straight from your computer to the site; nothing is sent to Radarward.

It covers on-page SEO (title, meta description, h1, canonical), broken links, noindex, robots.txt, sitemap, AI crawler access, llms.txt, the SSL certificate, HTTPS redirect, security headers and server response time.

## Terminal

You need Node.js 18 or newer and Git.

```bash
npx github:Radarwardbot/radarward-cli check example.com
```

npm 12 and newer block packages from Git by default and stop with `EALLOWGIT`. Allow it for this one command:

```bash
npx --allow-git=root github:Radarwardbot/radarward-cli check example.com
```

| Option | Meaning |
| --- | --- |
| `--json` | Print the result as JSON |
| `--fail-on <fail\|warn>` | Exit with code 1 if a check fails (`fail`), or also on a warning (`warn`) |
| `--min-score <0-100>` | Exit with code 1 if the score is lower |
| `--pages <1-50>` | Pages to open when looking for broken links. The default is `25` |
| `--timeout <ms>` | Time limit for each request. The default is `10000` |

## GitHub Action

[`radarward-action`](https://github.com/Radarwardbot/radarward-action) runs the same check in a workflow. It is on GitHub Marketplace as [Radarward Site Check](https://github.com/marketplace/actions/radarward-site-check). Save this as `.github/workflows/site-check.yml` and change the address:

```yaml
name: Website check

on:
  push:
    branches: [main]
  schedule:
    - cron: "17 6 * * 1" # every Monday at 06:17 UTC
  workflow_dispatch:

permissions: {}

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - uses: Radarwardbot/radarward-action@v1
        with:
          url: example.com
          fail-on: fail # none, fail or warn
```

The result appears in the job summary. The action also sets the outputs `score`, `passes`, `warns`, `fails` and `report`.

## One-time check or monitoring?

| | radarward-cli | Radarward |
| --- | --- | --- |
| Runs | When you start it | 24/7 |
| Looks at | One page, links to up to 50 pages of the same site, and a few public files | The pages of your verified site |
| Alerts | No | Yes |
| History | No | Yes |

All options, checks and the scoring method are in the [radarward-cli README](https://github.com/Radarwardbot/radarward-cli#readme). Pull request comments and the other action inputs are in the [radarward-action README](https://github.com/Radarwardbot/radarward-action#readme).
