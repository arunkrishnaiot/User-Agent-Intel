# UAIntel — Deployment Record

This documents what's actually been set up for this project (as opposed to the generic
template instructions), so future changes are easy to make.

## Live Site
- https://uaintel.tech
- https://www.uaintel.tech

## GitHub
- Repo: https://github.com/arunkrishnaiot/User-Agent-Intel (public)
- Branch: `main`
- Scope: only the project folder was committed — the local `.gitignore` also excludes
  `__pycache__/`, `*.pyc`, `.env`, and `uaintel.db` (a local runtime SQLite file that
  regenerates automatically and isn't source-controlled).

## Cloudflare Account Resources
| Resource | Name | ID |
|---|---|---|
| Worker | `uaintel` | — |
| D1 database | `uaintel-community` | `13e706a6-a9a5-4cb6-99c9-cfd8398e36e3` |
| KV namespace | `uaintel-cache` | `fa12c540267e455a93e9cea4420a4701` |
| Custom domain | `uaintel.tech`, `www.uaintel.tech` | zone already on this Cloudflare account |

These IDs live in [`wrangler.toml`](wrangler.toml) — they're resource identifiers, not
secrets, so it's fine that they're committed to the public repo.

D1 schema (`ua_records`, `ua_reports` tables — see [`schema.sql`](schema.sql)) has already
been applied to the live database. KV is used for per-IP rate limiting.

## Local Machine Setup
- Node.js LTS (v24) was installed via `winget install OpenJS.NodeJS.LTS`
- Project deps installed via `npm install` (installs `wrangler`, `hono`, `typescript`)
- Logged into Cloudflare via `npx wrangler login` (one-time OAuth in the browser)

## How to Ship a Change (current workflow — manual deploy)
GitHub and Cloudflare are **not** connected — pushing to GitHub only updates the repo,
it does **not** redeploy the live site. Deploying is a separate step:

```bash
# 1. Edit the UI
#    Only public/index.html is actually served at "/" on the live site.
#    frontend/index2.html, indexX.html, indexn.html are unused leftover copies —
#    ignore those unless you're cleaning them up.

# 2. Commit + push (keeps GitHub as the source of history)
git add .
git commit -m "describe the change"
git push

# 3. Deploy to Cloudflare (this is the step that actually goes live)
npx wrangler deploy
```

Or just ask Claude to "deploy" after pushing — Node/wrangler are already set up on this
machine and logged in.

## Optional: Auto-Deploy on Push
Cloudflare Workers Builds can auto-deploy on every `git push`, removing step 3 above.
Not set up yet — requires a one-time manual step in the Cloudflare dashboard (Workers &
Pages → `uaintel` → Settings → Build → connect to `arunkrishnaiot/User-Agent-Intel`),
since it needs an interactive dashboard login.

## Local Development
```bash
npm run dev       # runs the Worker locally via wrangler dev
```

## Notes
- Weekly cron (`wrangler.toml` → `[triggers]`) refreshes the six upstream threat-feed
  sources into KV every Sunday 00:00 UTC.
- The community DB and rate-limit cache are fresh/empty under this Cloudflare account —
  separate from whatever data the original open-source template author had.
