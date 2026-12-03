# EconoCloud

Agent-first statistical and econometric analysis platform. A deterministic
64-bit econometrics engine with EViews 12/14 numerical parity, exposed as 31
first-class tools over REST and MCP. Agents do the thinking; the engine does
the statistics. No agent ever computes a statistic locally, and no agent ever
executes code on the engine: it is tools-only by design.

This repository contains the public static site (landing page and the
documentation datasheet). It is the complete deployable artifact: no build
step, no server code, no database, no secrets. The analysis engine runs
separately on Modal and the site only links to it.

## Live endpoints

| Component | URL |
| --- | --- |
| Engine base URL | https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run |
| MCP (Streamable HTTP) | POST https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/mcp |
| REST schema | GET https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/openapi.json |
| Tool catalog | GET https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/v1/tools |

Public launch (v0.5.0): no API key, no sign-up, every route public. Fair use
is bounded by a sliding per-client-IP rate limit (default 120 requests/minute).
Sessions are cryptographically isolated and expire 30 minutes after the last
touch. There is no code-execution sandbox (removed in v0.5.0): synthetic and
simulated data are generated natively with wf_create plus seeded nrnd()/rnd()
draws. One gateway container is kept permanently warm so the first call of a
session never pays a cold start.

## Point any agent here

An agent pointed at the site root already has everything it needs:

- `/agents.md` quick start, also mirrored by the gateway at
  `GET {engine}/agents.md`, which is the canonical machine source of truth
- `/llms.txt` machine index for crawlers and agents
- `docs.html` the full datasheet: protocol, 31-tool catalogue, output
  contract, worked example, platform integration for Claude, ChatGPT, Gemini,
  Codex, Cursor, OpenClaw, Hermes and local agents

MCP one-liner:

```
claude mcp add --transport http econocloud https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run/mcp
```

## Repository layout

| File | Purpose |
| --- | --- |
| `index.html` | Landing page: protocol, tool index, provenance, handoff prompt. Self-contained (CSS, JS and the provenance chart are inlined). |
| `docs.html` | Datasheet: complete agent specification (the `/docs` subpage). Self-contained. |
| `agents.md` | Agent quick start, pointing at the gateway's canonical docs. |
| `llms.txt` | Machine index for crawlers and agents. |
| `vercel.json` | Sends `frame-ancestors *` so Google Sites (and any host) can embed the site; plus `nosniff`. |
| `DEPLOY.md` | Step-by-step deployment guide: Vercel, Google Sites, Netlify, GitHub Pages, S3, nginx. |

## Deploy

Full instructions live in [DEPLOY.md](DEPLOY.md). The short version:

1. **Vercel (recommended):** import the repository at vercel.com/new, or run
   `vercel --prod` inside the folder. Framework Preset: Other, no build
   command, output directory `./`.
2. **Google Sites:** deploy on Vercel first, then in Google Sites use
   Insert > Embed > URL and paste the Vercel URL. `vercel.json` already
   allows framing.
3. **Anywhere else:** upload the folder as-is. The only external references
   are the Google Fonts stylesheet and the engine links; if fonts are
   blocked, pages fall back to system fonts and still render.

Local preview: `python -m http.server 8000` inside this folder, then open
http://localhost:8000.

## Changing the engine URL

The base URL appears as a plain string in `index.html`, `docs.html`,
`llms.txt` and `agents.md`. Search for the URL, replace it, redeploy. No
other edits are needed.

## Security notes

- This repository must never contain API keys, tokens or secrets. Engine
  authentication credentials are provisioned as Modal Secrets on the engine
  side only.
- The engine currently runs PUBLIC LAUNCH mode (`ECONOCLOUD_PUBLIC=1`). To
  restore authenticated mode, remove that environment variable on Modal and
  redeploy the engine; then update the auth lines in `docs.html`.
