# PR Proposal: landing page + docs site

> **Important:** per [CONTRIBUTING.md](https://github.com/danieldeer/seriousdb/blob/main/contributing.md),
> a PR is only reviewed if it resolves an issue you've been **assigned to**.
> Open this as an issue first, wait for maintainer feedback, then submit
> the PR.

---

## Issue title

```
Add a minimal static landing page for the project
```

## Issue body (ready to paste into `gh issue create`)

```markdown
## Why

The project has a README with solid technical docs, but no visual front
door for people who land on the repo from a video or social link. A small
landing page would:

- Show what seriousdb does in 10 seconds (one screenshot + 4 curl commands)
- Make the quick-start copy-pasteable
- Give the repo a deployable URL on Vercel

## What I'm proposing

A self-contained `landing/` directory containing only static assets —
no build step, no framework, no dependencies:

- `index.html` — single file, inline CSS, dark theme, responsive
- `assets/seriousdb-docs.png` — real screenshot of the Swagger UI
- `vercel.json` — minimal static config
- `README.md` — deploy instructions

The whole PR is 4 files. To deploy:

\```bash
npx vercel deploy landing/ --prod
\```

No changes to the existing code, docs, or CI.

## Screen / preview

I've built the page locally and can share a screenshot in the PR description.
The screenshot of the Swagger UI is already captured and included.

## What I need from the maintainer

- Confirmation this direction is welcome
- Which issues this should be linked to (if any)
- Whether the `landing/` folder location works, or if you'd prefer a
  different path (e.g. `docs/site/`, `www/`)

## Notes

- The HTML file is designed to stay under 10 KB (fast to load, fast to review)
- Colours use CSS custom properties — easy to tweak without touching layout
- The page works without JavaScript
- No external fonts or CDN links — everything is self-contained
```

---

## How to actually submit this

```bash
# 1. Create the issue
gh issue create \
  --title "Add a minimal static landing page for the project" \
  --body-file <paste the issue body above into a temp file>

# 2. Wait for maintainer to assign you

# 3. Once assigned, push a branch
git checkout -b feat/landing-page

# 4. Commit the landing/ files
git add landing/
git commit -m "feat: add static landing page with Swagger UI screenshot"

# 5. Create PR referencing the issue
gh pr create --title "feat: add landing page" --body "Closes #<issue-number>"
```

---

## Industry inspiration (tools in this space)

These are reference landing pages from similar developer tools / databases.
Steal patterns, not content.

### Close analogues (self-hosted, small, single-binary/file DBs)

| Tool | Landing pattern worth stealing |
|---|---|
| [PocketBase](https://pocketbase.io) | Single-binary, zero-dep, dead-simple pitch. Clean hero with terminal snippet. |
| [SQLite](https://sqlite.org) | "No setup" ethos — copy-paste minimalism. |
| [Turso / libSQL](https://turso.tech) | "SQLite in the cloud" — simple value prop, one command to try. |
| [DuckDB](https://duckdb.org) | Embedded analytics — shows code first, marketing second. |
| [Viper](https://github.com/spf13/viper) | Single-file config — similar "one thing, done well" framing. |

### HTTP-based data stores

| Tool | Landing pattern worth stealing |
|---|---|
| [Redis](https://redis.io) | Clean "try this in 30 seconds" curl block. |
| [Valkey](https://valkey.io) | Redis fork — enterprise-simple pitch. |
| [Upstash](https://upstash.com) | Serverless Redis — playground-in-browser (nice-to-have for seriousdb someday). |
| [KeyDB](https://docs.keydb.dev) | Redis-compatible, performance-first, terminal demo. |
| [Dragonfly](https://www.dragonflydb.io) | Drop-in Redis replacement — code-first hero, no marketing fluff. |

### Patterns to borrow

- **"One command" hero** — Redis, Dragonfly, Upstash all lead with a single
  command to try the product. seriousdb's equivalent:
  `uv sync && uv run run.py`
- **Terminal snippet showing real curl** — Dragonfly, Redis both do this.
  Real commands > animated mock dashboards.
- **Swagger / interactive docs screenshot** — Turso and PocketBase show
  their dashboard UI as a screenshot in the landing. Our equivalent is
  the FastAPI Swagger UI at `/docs`.
- **Minimal footer with LICENSE + repo link** — SQLite does this well.
  No social media icons, no newsletter signup.

### Things to avoid

- **Generic "modern SaaS" template look** (purple gradients, fake metrics,
  AI-generated testimonials). seriousdb is a small, honest tool. The
  landing should match that.
- **Framework build steps.** The whole point is "one file." A Vite/Next.js
  build defeats the purpose.
- **External font CDNs.** Latency and privacy concerns for a project that
  prides itself on zero dependencies.
