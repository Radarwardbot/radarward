# CLI and GitHub Action

[`radarward-check`](https://github.com/Radarwardbot/radarward-check) is a free, open-source tool that checks a website once. It needs no account or API key and has no dependencies. Requests go straight from your computer to the site; nothing is sent to Radarward.

It covers the SSL certificate, HTTPS redirect, security headers, noindex, robots.txt, sitemap, AI crawler access, llms.txt and response time.

## Terminal

You need Node.js 18 or newer and Git.

```bash
npx github:Radarwardbot/radarward-check example.com
```

npm 12 and newer block packages from Git by default and stop with `EALLOWGIT`. Allow it for this one command:

```bash
npx --allow-git=root github:Radarwardbot/radarward-check example.com
```

| Option | Meaning |
| --- | --- |
| `--json` | Print the result as JSON |
| `--fail-on <fail\|warn>` | Exit with code 1 if a check fails (`fail`), or also on a warning (`warn`) |
| `--timeout <ms>` | Time limit for each request. The default is `10000` |

## GitHub Action

Save this as `.github/workflows/site-check.yml` and change the address:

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
      - uses: Radarwardbot/radarward-check@v1
        with:
          url: example.com
          fail-on: fail # none, fail or warn
```

The result appears in the job summary. The action also sets the outputs `score`, `passes`, `warns` and `fails`.

## One-time check or monitoring?

| | radarward-check | Radarward |
| --- | --- | --- |
| Runs | When you start it | 24/7 |
| Looks at | One page and a few public files | The pages of your verified site |
| Alerts | No | Yes |
| History | No | Yes |

All options, checks and the scoring method are in the [radarward-check README](https://github.com/Radarwardbot/radarward-check#readme).
