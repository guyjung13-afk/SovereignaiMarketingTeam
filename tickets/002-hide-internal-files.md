# Ticket 002 — Hide internal files

**Status:** Implemented in this repo as `_config.yml`.
**Not applied to:** any existing live origin (Guy lock).

## Change

New Jekyll `_config.yml` exclude:

- README.md
- Agents.md
- polish-loop.sh
- polish-loop.py
- polish-loop.ps1
- docs
- .gitignore

No `_headers` file.

## Verify (only after a later ticket applies this config to a Pages origin)

```
curl -sI https://sovereignai.llc/Agents.md
# expect: 404
```
