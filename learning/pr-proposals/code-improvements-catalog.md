# PR proposal catalog: code improvements (small, individually-shippable)

> **Important:** per [CONTRIBUTING.md](https://github.com/danieldeer/seriousdb/blob/main/docs/contributing.md),
> PRs are only reviewed if they resolve an **assigned** issue or are trivial.
> For each item: open the issue → wait for assignment → Draft PR → ruff → tests.

These are **un**claimed by any open PR right now (checked 15 Sep 2026). Items
already covered by an in-flight PR are listed at the bottom so you don't
duplicate them.

---

## Tier 1 — tiny, low-risk, review-friendly

### 1. Backfill docstrings on public APIs (issue #98)

Open issue: https://github.com/danieldeer/seriousdb/issues/98 — "Add consistent
docstrings to public APIs". No PR in flight.

Currently `Cache.insert/select/delete/load/flush` and every route in
`main.py` (`put`, `get`, `head`, `delete`) are undocumented, and the module
docstring expectation in `docs/api.md` is only partially honored.

Ready-to-paste issue body:

```markdown
Following up on #98: add one-line docstrings to the public API surface —
the four route handlers in main.py and the five Cache methods in cache.py.
Keep the 400/404/500 semantics stated inline so the docs stay self-tested.
No behaviour change; pure documentation.
```

Commit style (matches repo):
```bash
git checkout -b docs/public-api-docstrings
# edit src/seriousdb/main.py, src/seriousdb/cache.py
git commit -m "docs: add docstrings to public API handlers and Cache"
```

Note the `head` route in `main.py:43` is `async` while others are sync, and
`get` is sync — the comments could note why. Also fixes agent-navigability.

### 2. Add `.env.example` (issue #138)

Open issue: https://github.com/danieldeer/seriousdb/issues/138 — "Add
`.env.example` for local development". No PR in flight.

The only configuration is `DB_FILE = ".sdb"` in `config.py`. A conventional
`.env.example` documenting `SERIOUSDB_DB_FILE` / `SERIOUSDB_HOST` /
`SERIOUSDB_PORT` gives new contributors the standard onboarding affordance
without wiring dotenv yet (just document the vars the server *would* read).

```markdown
Add .env.example documenting the env vars the server consumes
(SERIOUSDB_DB_FILE, SERIOUSDB_HOST, SERIOUSDB_PORT). Wire the two or three
the code reads now in config.py; document the rest as future.
```

### 3. Add pre-commit config (issues #5 and #88)

Open issues: #5 "Add automated pre-commit hook for code formatting"
(enhancement) and #88 "add pre-commit config". PR #101 fixed ruff *hygiene*
but did not add a pre-commit hook — so this is still free to claim.

```markdown
Add .pre-commit-config.yaml running ruff check + ruff format and the
unittest suite on commit, matching what CI (.github/workflows/e2e.yml)
already runs. Mirrors the Astral-stack direction in #65.
```

### 4. Clarify the wrong PUT status code (issue #136)

Open issue: "Wrong HTTP status code on successful PUT". A successful PUT
currently returns `200 OK` (`main.py:25-34`). The issue argues 201 Created
(or 204) is more correct. No PR in flight. Sensitive — check the maintainer's
intent on the issue before writing the test expectation, since it changes the
documented API contract in `docs/api.md`.

### 5. Add a `TODO.md` (issue #59)

Open issue: "Add TODO file". Trivially reviewable (docs-only). Low value but
a clean first open-source PR.

---

## Tier 2 — small features, single endpoint/discipline

### 6. `GET /stats` (new — pair with the Studio proposal)

Not in the issue tracker yet. A read-only stats route is the natural
companion to the Studio UI and to the health endpoint (PR #107):

```
GET /stats -> { "keys": 12, "bytes": 214, "file": ".sdb", "uptime_s": 1337 }
```

Ready-to-paste issue body:

```markdown
## Why
There is no way to inspect the health/size of the store without reading the
file. dashboards and the Studio UI need a cheap stats endpoint.

## What I'm proposing
GET /stats returning key count, backing-file bytes, filename, and server
uptime. Read-only, no locks held longer than a snapshot.

## Notes
The health endpoint PR (#107) handles liveness; this adds data.
```

### 7. Root `/` index page (new — ties into Studio)

Right now `GET /` returns 404. A tiny server-rendered index that links to
`/docs`, `/redoc`, `/openapi.json`, and the Studio (when it exists) makes the
server self-guiding. This is the smallest shippable slice of the Studio idea
and a good conversation-opener with the maintainer.

```markdown
GET / currently 404s. Serve a minimal HTML index linking to /docs, /redoc
and /openapi.json so a fresh `uv run run.py` opens to something useful.
No new deps (Starlette HTMLResponse); CSS-free.
```

### 8. OpenAPI metadata + per-route descriptions (new)

The `/docs` page currently shows ugly auto-generated titles like
`Get key: str cache: Cache -> str`. Adding `title`, `summary`, and
`description` to `FastAPI(...)` and `@app.<method>(..., summary=...)`
makes the docs (which this repo *relies on* as its contract) dramatically
more readable — a near-zero-risk quality win and aligns with #98/#96 themes.

```markdown
Polish the OpenAPI surface: set FastAPI(title='seriousdb', version=...),
and per-route summary/description on PUT/GET/HEAD/DELETE so /docs and
docs/api.md agree. No behaviour change.
```

### 9. Consistent error shape (issue #96 / #142 — only if #119 stalls)

PR #119 "centralize exception handling with custom error responses" is in
flight, so **skip unless it gets closed without merging**. If it stalls, the
fallback is: define one error schema (`{"detail": str}` is already FastAPI's
default, but make 500s return the same shape as 404s) and test it.

---

## Brand-new potential issues (not yet on the tracker)

| Title | Why it matters | Effort |
|---|---|---|
| `GET /db` returns `200` but no `Content-Type` on the value | curl users get text/plain; clients that parse JSON break quietly | S |
| Add `Cache.ping()` / test for corrupt-file recovery path | recovery logic (`cache.py:56-75`) has **zero** test coverage; a rename-on-corrupt regression would silently delete data | S |
| Pin Python version constaint + `requires-python` checks in README/Docker/nix | `pyproject.toml` says `>=3.11`, Dockerfile/deps drift | S |
| Response model / Pydantic schema for value type | preparers strict types (#115/#127) and future typed values (#110) | M |
| Request-scoped logging middleware (issue #102) | correlate `x-request-id` with handler logs; no PR in flight | M |
| Split `run.py` uvicorn config into `cli` entry point | enables `synchronicity` of Studio launch and #144 CLI later | M |

---

## Claimed elsewhere — do NOT duplicate

| Topic | Open PR |
|---|---|
| Health/readiness endpoint (#106) | PR #107 |
| `GET /db/keys` (#147) | PR #148 |
| Centralize exception handling (#96) | PR #119 (+tests #126) |
| Static app config (#134) | PR #81 |
| WAL/durability/thread-safety (#20/#90/#92/#64) | PR #97 |
| Default host binding security (#128) | PR #129 |
| Support different value types (#110/#115) | PR #127 |
| ruff hygiene | PR #101 |
| Issue & PR templates (#133/#140) | PR #68 (in flight; check state first) |
| RETURN type annotations on Cache + Nix (#61/#95) | PR #118 / #95 |
| DELETE persistence bug (#131) | PR #131 |
| SECURITY.md | PR #114 |
| Docker multi-stage build | PR #86 |
| Rust engine (#113) | PR #77 |
| CLI for server config (#144) | (nothing yet — the Studio PR is adjacent) |

<!--
Keep this file honest: re-run `gh issue list` + `gh pr list` before trusting
the "no PR in flight" claims; the repo moves fast (all commits 2026-09-13..15).
-->