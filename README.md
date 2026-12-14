<img width="40%" align="right" alt="Ivan racing a stand-up paddleboard" src="http://media.ivanstorck.com/elks-race-side-view.jpg">

### Aloha 🤙 Klahowya Tillicum 💙🌲💚

I'm Ivan, a software architect in Seattle. I help teams ship AI-written code they can trust and still explain a year later. Nights and weekends I build open-source maps of the Salish Sea and tools for a lighter web, mostly with AI agents doing the typing and me doing the arguing.

[Blog](https://ivanstorck.com) · [Work with me](https://ivanstorck.com/work-with-me) · [Now](https://ivanstorck.com/now)

## How I build things

The same few habits show up in nearly every repo here.

- **Write the decision down.** My projects keep architecture decision records in `docs/adr/`. When an agent (or future me) asks why something is built a certain way, the answer lives in the repo and not in somebody's chat history.
- **Static first.** If it can be a file behind a CDN, it is. CharTiles serves nautical charts as byte ranges out of object storage, so there's no tile server to babysit at 2 a.m.
- **Hexagonal, but light.** Domain types and pure helpers live in `src/domain/`, well away from the React components. It keeps the map logic testable, and it keeps agents from wiring business rules into a checkbox.
- **Tests are the review gate for agent code.** Agents write fast. CI decides what merges. (Yes, the ferry map has a test that fails if a ferry route runs over land.)
- **Count the bytes.** I treat page weight as a budget, like latency. Verdant's build measures what each page actually transfers, and wsg-check grades sites against the W3C Web Sustainability Guidelines.

## What I'm building

| Project | What it does | How it's put together |
| --- | --- | --- |
| [Salish Sea Ferry Map](https://github.com/ivanoats/Salish-Sea-Ferry-Map) | Every ferry route in the Salish Sea on one map, across every operator, plus a London Underground style route diagram | Next.js 16, TypeScript and MapLibre GL over a typed static dataset. The octolinear diagram is laid out on a 45° grid that the test suite enforces. [salishseaferrymap.com](https://salishseaferrymap.com) |
| [CharTiles](https://github.com/ivanoats/chartiles) | NOAA nautical charts as web map tiles you can click and inspect | Local build pipeline writes immutable PMTiles archives to Cloudflare R2. A small Worker answers range requests for a MapLibre viewer, and the Astro site is static on Netlify. [chartiles.com](https://chartiles.com) |
| [wsg-check](https://github.com/ivanoats/wsg-check) | Checks a website against the W3C Web Sustainability Guidelines | TypeScript checks shipped as a CLI, a Next.js web app and an MCP server listed in the MCP Registry, so your AI assistant can run it too. [wsg-check.com](https://wsg-check.com) |
| [Rendition](https://github.com/ivanoats/rendition) | Self-hosted media CDN origin that speaks Scene7-style image URLs | Rust and libvips behind any CDN edge, reading from S3. Format negotiation with `Vary: Accept`, and surrogate keys for targeted purges. |
| [Verdant](https://github.com/ivanoats/verdant-wsg-demo) | Small design system with sustainable defaults | A PandaCSS preset on npm. Sites that don't run Panda (like [my blog](https://github.com/ivanoats/ivan-jekyll)) generate Sass tokens from it at build time. [verdant-design.org](https://verdant-design.org) |

Smaller things I use myself: [Is it cold enough for beer outside?](https://github.com/ivanoats/cold-enough-for-beer) (still a very important question), wind and tide for paddlers at [westpointwind.com](https://github.com/ivanoats/nextweather), and [Seattle's trash pickup as a calendar feed](https://github.com/ivanoats/seattle-trash-calendar) on a Cloudflare Worker.

## Tools I reach for

**Languages:** TypeScript, Rust, SQL (PostGIS)  
**Maps:** MapLibre GL, PMTiles, OpenLayers  
**Web:** Next.js, Astro, PandaCSS, Jekyll  
**Infrastructure:** Cloudflare Workers and R2, Netlify, AWS  
**AI-assisted development:** Claude Code, GitHub Copilot, MCP servers, ADRs as agent context  
**Standards:** W3C Web Sustainability Guidelines, WCAG

## Before all this

I've been building on the web for about 30 years. In 2004 I started Sustainable Websites, a carbon-offset web host, and sold the hosting business in 2013. I've taught programming at Code Fellows and the University of Washington. Teaching is still how I check my own designs. If I can't explain it to a room of new developers, it's too complicated.

Off the clock I sail Puget Sound and race paddleboards. I also fly a drone over the Salish Sea for mapping (Part 107 licensed, so the FAA and I are cool).

## Craft at scale

By day I'm an architect for a global retailer. My work there covers:

- Global brand tech and digital asset management, with AI built into the process.
- Headless CMS architecture and large-scale design systems.
- Performance, observability and carbon-aware architecture.

## Say hi

Pull requests welcome, especially if you spot a ferry I missed. You can also find me on [Bluesky](https://bsky.app/profile/ivanstorck.com) or [LinkedIn](https://www.linkedin.com/in/ivanoats/).
