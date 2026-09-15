# PR Proposal: seriousdb Studio — a web UI to browse data, endpoints, and metrics

> **Important:** per [CONTRIBUTING.md](https://github.com/danieldeer/seriousdb/blob/main/docs/contributing.md),
> a PR is only reviewed if it resolves an issue you've been **assigned to**.
> Open this as an issue first, wait for maintainer feedback, then submit the PR.

---

## What this is (and isn't)

A built-in **web dashboard**, mounted inside the FastAPI app, that makes the
server exploratory without curling endpoints or squinting at Swagger.

Today, the only way to see what's in the database is to read the `.sdb` file
or call each endpoint. Swagger gives you the API but not the data. The
maintainer's own README pitches this as "a key-value store that lives in one
file" — the missing piece is one glance at *what's inside that file*.

This is the same niche Drizzle Studio (for Drizzle ORM) fills: a loopback
UI next to your database where you can view and poke at the data.

## What I'm proposing

Three additions to `src/seriousdb/`:

1. **`GET /`** — a self-contained HTML page (server-rendered, no build step)
   that shows:
   - the server status (file backing it, key count)
   - a searchable table of all keys → values
   - inline add / edit / delete controls
   - a live "last write" timestamp
   - quick links to `/docs`, `/redoc`, and the OpenAPI schema
2. **A small read-only REST surface the UI uses**:
   - `GET /db/keys` — list all keys (note: PR #148 covers this; the Studio
     should only depend on it if it's merged, else the Studio owns its own
     list route for now)
   - `GET /stats` — count, backing file size, uptime (new, not covered by
     the health PR #107)
3. **No new runtime dependencies** — plain HTML + vanilla JS served by
   Starlette's `HTMLResponse`, same zero-dep ethos as the landing page.

The UI talks only to existing/matching endpoints (`PUT`/`GET`/`HEAD`/`DELETE`)
plus the two read-only routes above. Nothing about the storage engine changes.

## Why not a separate CLI / app?

There's an existing issue, #144 "A standalone CLI for server configuration
management", which is adjacent but different: that's about *configuring the
server*, not *browsing its data*. A Studio UI is the natural visual companion
and can be shipped inside the server with zero operational cost — no separate
process, no port, no auth story yet. If #144 and this both land, the CLI can
just `open http://localhost:8000` to launch the Studio.

## Issue title

```
Add a "Studio" web UI to browse keys, values, and server stats
```

## Issue body (ready to paste into `gh issue create`)

```markdown
## Why

seriousdb stores keys and values in a file, but there is no way to see what's
in that file without reading `.sdb` directly or using Swagger. For a tool
pitched as "lives in one file", looking inside should be one click.

## What I'm proposing

A server-rendered "Studio" page mounted at `/`:

- table of all keys and values, searchable
- inline add / edit / delete controls
- server stats (key count, backing file, size)
- links to /docs, /redoc, /openapi.json

Plus two small read-only helpers it relies on:
- `GET /stats` (key count, file, uptime)
- reuse `GET /db/keys` for the list (I'll coordinate with #147/#148)

No new dependencies. Plain HTML + vanilla JS served by the existing app.

## What I need from the maintainer

- Is `/` the right mount point, or would you prefer `/studio`?
- Should the Studio be mounted always, or gated behind a config flag
  (see #134 static config) so production deployments can disable it?
- If a later PR adds auth (#69), the Studio should inherit it — confirm
  the UI is reviewable now without that.

## Out of scope for this PR

- Authentication / authorization
- Editing `.sdb` directly (UI goes through the same HTTP API as everyone else)
- Real-time updates (polling is fine for v1)
```

## How to actually submit this

```bash
# 1. Create the issue
gh issue create \
  --title 'Add a "Studio" web UI to browse keys, values, and server stats' \
  --body-file /tmp/studio-issue.md

# 2. Wait for maintainer to assign you

# 3. Once assigned, push a branch
git checkout -b feat/studio

# 4. Implement (this repo's merged-feature pattern: code + docs + tests)
#    code:   src/seriousdb/main.py  (+ a new src/seriousdb/studio.py if it grows)
#    tests:  tests/test_e2e.py      (add a Studio test class)
#    docs:   docs/api.md, docs/architecture.md
git add .
git commit -m "feat: add studio web UI for browsing the database"

# 5. Create PR as Draft first, referencing the issue
gh pr create --draft --title "feat: add Studio web UI" --body "Closes #<issue-number>"
```

```bash
# Verification before the PR (per contributing.md)
uv tool run ruff check .
uv tool run ruff format .
uv run python -m unittest discover -s tests -v
```

## Industry inspiration

| Tool | What to steal |
|---|---|
| [Drizzle Studio](https://orm.drizzle.team/docs/drizzle-studio) | Loopback editor — view/edit rows without leaving the project |
| [PocketBase Admin UI](https://pocketbase.io) | Self-hosted single-binary DB with a built-in web admin on a separate route |
| [Adminer / phpMyAdmin](https://www.adminer.org) | Monolithic single-page DB browser, zero build step |
| [Upstash console](https://upstash.com) | Redis REST console — key list + edit pane + copyable commands |
| [jq-less curl sanity](https://redis.io/commands/keys/) | Redis `KEYS`-style overview: the schema-less "show me everything" view |

### Patterns to borrow

- Single route, server-rendered shell + tiny JS, no framework
- READ-only mode by default; writes via the same API surface everyone uses
- A live stats footer (`n keys · bytes · server uptime`)

### Things to avoid

- A React/Vite build step bolted inside the Python package
- Writing to `.sdb` behind the Cache's back (must go through `Cache`)
- Polluting `/db` routes with HTML responses (keep JSON API clean; UI lives at its own path)

## Notes

- Reuses the repo's documented endpoints (PUT/GET/HEAD/DELETE) so it stays
  correct even as the engine evolves (e.g. WAL PR #97).
- Coordinate on `GET /db/keys`: if #148 merges first, the Studio consumes it;
  otherwise this PR includes its own small list route and drops it after #148.