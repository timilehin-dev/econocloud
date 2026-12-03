# EconoCloud public site: deployment guide

Static Machine Bureau site for EconoCloud v0.5.0 (public launch). No build step,
no server code, no database. Every page is self-contained: CSS, JS and the provenance
chart are inlined, so any single file works on any host.

## Contents

| File | Purpose |
| --- | --- |
| index.html | Landing page: protocol, tool index, provenance, handoff prompt |
| docs.html | Datasheet: complete agent specification (the /docs subpage) |
| llms.txt | Machine index for crawlers and agents, pointing at the gateway |
| agents.md | Agent quick start, pointing at the gateway's canonical docs |
| vercel.json | Sends `frame-ancestors *` so Google Sites can embed the site |

## Option A: deploy on Vercel (recommended origin)

1. CLI route: `npm i -g vercel`, then inside this folder run `vercel --prod`.
   Accept the defaults (Framework Preset: Other; no build command; output dir `./`).
2. Dashboard route: go to vercel.com/new and drag this folder into the drop zone.
3. Note the production URL (for example `https://econocloud.vercel.app`).

The engine stays on Modal; the site only links to it. Nothing else to configure.

## Option B: try it inside Google Sites

Google Sites cannot host raw HTML files, so it embeds the live Vercel URL:

1. Deploy to Vercel first (Option A) and copy the URL.
2. In Google Sites: Insert > Embed > URL tab > paste the Vercel URL > Insert.
3. Stretch the embed block to the full page width; give it about 1000 px of height.
4. Publish. The page renders inside the iframe, and internal links
   (landing <-> docs) navigate inside the same frame.

`vercel.json` ships `Content-Security-Policy: frame-ancestors *`, which is what makes
the Google Sites embed work. Keep the file when you deploy.

Alternative (Embed code tab): paste the snippet below, replacing the URL:

```html
<iframe src="https://YOUR-VERCEL-URL" width="100%" height="1200" style="border:0"></iframe>
```

## Anywhere else (Netlify Drop, GitHub Pages, S3, nginx)

Upload the folder as-is. There is no build step and nothing to install. The only
external references are the Google Fonts stylesheet and the EconoCloud gateway
links; if fonts are blocked, the pages fall back to system fonts and still render.

## Changing the engine URL later

The base URL appears as a plain string in index.html, docs.html, llms.txt and
agents.md. Search for `https://adukesdesign--econocloud-engine-econocloudgateway-web.us-east.modal.run` and replace it, then redeploy. No other edits needed.

## Engine access model (for reference)

The gateway currently runs PUBLIC LAUNCH mode (`ECONOCLOUD_PUBLIC=1`): every route,
including `/mcp`, accepts anonymous calls. Reverting to authenticated mode only
requires removing that env flag on Modal and redeploying the engine; this static
site would then need the auth line in docs.html updated.
