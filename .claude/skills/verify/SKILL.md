---
name: verify
description: How to build, launch, and drive this app end-to-end to verify changes.
---

# Verifying changes in this repo

## Launch

`uv` is not installed on this machine; the backend venv already exists at `server/.venv`.
Both servers must run OUTSIDE the bash sandbox (they bind ports; sandbox blocks listen()).

```bash
# Backend (FastAPI, port 8001) — run in background
cd server && .venv/bin/python main.py

# Frontend (Vite, port 3000) — run in background
cd client && npm run dev
```

If `server/.venv` is missing or stale: `python3 -m venv server/.venv && server/.venv/bin/pip install -r server/requirements.txt`.

Health check: `curl -s -o /dev/null -w "%{http_code}" http://localhost:8001/` and `http://localhost:3000/` (curl to localhost also needs the sandbox disabled). Free stuck ports with `lsof -ti:3000,8001 | xargs kill -9`.

The project `/start` and `/stop` skills wrap this; `/start` assumes `uv`, which fails here — fall back to `.venv/bin/python`.

## Drive

- API surface: curl `http://localhost:8001/api/...` (docs at `/docs`).
- UI surface: CLAUDE.md mandates Playwright MCP tools (`mcp__playwright__*`) against `http://localhost:3000`. Full-page snapshots of the Orders tab exceed the tool result limit (250 orders) — grep the saved overflow file instead of re-reading it whole.
- Backend serves in-memory data loaded at startup: after editing `server/data/*.json` or `server/main.py`, restart the backend.

## Gotchas

- `App.vue` calls `/api/tasks` on every page; that endpoint doesn't exist in `server/main.py`, so a 404 console error on load is pre-existing noise, not your change.
- Vite dev server hot-reloads .vue edits; no rebuild needed.
