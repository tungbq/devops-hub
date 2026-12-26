# DevOps Hub publisher

Publishes [The DevOps Hub](https://github.com/TheDevOpsHub) website at https://hub.tungbq.dev.

The site's source is in [TheDevOpsHub/about](https://github.com/TheDevOpsHub/about). Change content there. This repository only builds it and publishes the result, because `tungbq.dev` is verified on a personal account, so GitHub Pages lets only that account's repositories use its subdomains.

## When it publishes

Once a day, and on demand: **Actions > Publish hub.tungbq.dev > Run workflow**. Run it by hand to publish a change in `about` right away.

## Setup

| Where | Setting |
|---|---|
| This repository, Settings > Pages | Source: GitHub Actions. Custom domain: `hub.tungbq.dev`. Enforce HTTPS |
| Cloudflare DNS | `CNAME hub` to `tungbq.github.io`, DNS only (grey cloud) |
