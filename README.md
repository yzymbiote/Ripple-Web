# Ripple

A live tracker of disruptions in critical tech supply chains: the chips, memory, power and batteries behind AI and the energy transition. When something breaks, Ripple shows who gets hit and why.

**Live site: [ripple-d17.pages.dev](https://ripple-d17.pages.dev/)**

![The world view: live events on a pixel-art globe, with arcs to the companies they reach](media/world-tour.gif)

## What it does

- **Maps who supplies whom.** 64 companies and 43 places and materials across memory, chip packaging, power equipment, energy, batteries and raw materials. Every supplier link is backed by a quote from the company's own filings.
- **Reads the news every day.** Collects filings and news, flags new disruptions (fires, earthquakes, export bans, tariffs, shortages, blockades) and folds duplicate coverage into one event.
- **Traces the ripple.** Follows each event through the supply map to the companies it reaches, and says whether each one is hurt, helped or unclear, with the chain of links that connects them.
- **Runs "what if" scenarios.** Break a company, a place or a material and see who is most exposed, ranked, before it happens.
- **Checks itself.** Compares each call against share price moves over the following day, week and month.
- **Follows events over time.** Events stay active while they are in the news, fade when they go quiet, and move to the archive when they are over.

## Screenshots

| Home: today's events as short stories | What if: an earthquake hits Taiwan |
|---|---|
| ![Home page](media/home.jpg) | ![What-if simulation](media/whatif.jpg) |
| **Event page: who is affected and why** | **Explore: the full supply map** |
| ![Event page](media/event.jpg) | ![Explore page](media/explore.jpg) |

![World view](media/world.jpg)

## How it works

```mermaid
flowchart LR
    A[Company filings<br/>SEC, Korea, Japan] --> C[Daily collection<br/>GitHub Actions]
    B[News<br/>GDELT, Google News] --> C
    P[Share prices] --> C
    C --> Q[Nightly AI review<br/>extracts supplier links,<br/>checks events]
    Q --> R[Rule checks<br/>quote must name both sides,<br/>duplicates merged]
    R --> M[(Supply map<br/>and events)]
    M --> T[Ripple tracer<br/>exposure scores]
    T --> S[Website<br/>Cloudflare Pages]
```

1. **Collect.** Every day an automated job pulls new company filings, news and share prices.
2. **Read.** A scheduled AI session reads the new material. It extracts supplier links (only when a quote names both companies) and decides whether each article is a new event, an update to an open one, or noise.
3. **Check.** Rule-based checks reject anything the source text doesn't support. Links that need a human eye wait for review.
4. **Trace.** For each event, a tracer walks the supply map. A link's strength depends on how confident the source is, how large the share is and how many alternatives exist. It ranks every exposed company and keeps the path that explains why.
5. **Publish.** The site rebuilds itself with the new data. There is no server, so it loads fast and costs nothing to run.

## Built with

Python, SQLite, JavaScript (canvas, no framework), GitHub Actions, Cloudflare Pages, Claude.

## About the code

The source code is private. This repository is a project overview only. Copyright (c) 2026 Yahya Zamindar, all rights reserved; see [LICENSE](LICENSE).

Research and information only. Not investment advice.
