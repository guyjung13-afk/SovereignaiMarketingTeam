# Ticket 001 — Enforce HTTPS

**Status:** Logged only. Not applied.
**Repo this ticket lives in:** guyjung13-afk/SovereignaiMarketingTeam
**Cannot target:** guyjung13-afk/sovereignai-landing (Guy lock: no writes to existing repos)

## What was approved

Enable GitHub Pages “Enforce HTTPS” so `http://sovereignai.llc` 301s to `https://sovereignai.llc/`.
HSTS preload / Cloudflare remain out of scope.

## Why it is not executed here

Enforce HTTPS is a GitHub Pages setting on the live origin repo. Cipher may not change settings, branches, or files on any existing repo. This isolated marketing repo has no Pages custom domain and is not the live site.

## Last observed state (read before the lock; not re-checked after stand-down)

- `https_enforced`: false
- `html_url`: http://sovereignai.llc/
- Certificate: approved for sovereignai.llc + www, expires 2026-09-30

## Verify later (when a ticket allows a Pages change on the live origin)

```
curl -sI http://sovereignai.llc
# expect: 301 Location: https://sovereignai.llc/
```

## Owner

Bruce holds the Guy-facing ticket. Cipher does not flip the setting from this repo.
