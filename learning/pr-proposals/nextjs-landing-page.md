# PR Proposal: Next.js landing page

> **Important:** per [CONTRIBUTING.md](https://github.com/danieldeer/seriousdb/blob/main/docs/contributing.md),
> a PR is only reviewed if it resolves an issue you've been **assigned to**.
> Open this as an issue first, wait for maintainer feedback, then submit the PR.

---

## What this is

A **Next.js** rewrite of the landing page that currently exists (locally, not
committed) as a static `landing/index.html`. This proposal **upgrades the
existing idea in `learning/pr-proposals/landing-page-and-docs.md`** from a
static HTML file to a real Next.js site.

Trade-off to be explicit about: the static proposal's "no framework build
step" ethos is the exact thing Next.js throws away. The gain is a
maintainable site that can grow into docs, an interactive try-it playground,
and SEO-friendly content — and it can reply as the Studio's marketing face
instead of the Swagger screenshot.

## What I'm proposing

A `landing/` directory rebuilt as a minimal Next.js app (App Router,
TypeScript, no UI framework):

```
landing/
├── app/                (Next.js App Router)
│   ├── layout.tsx
│   ├── page.tsx        hero + curl demo + quickstart
│   └── globals.css
├── components/         (CodeBlock, Navbar, Footer, TryIt)
├── package.json
├── vercel.json
└── README.md
```

Pages/sections:
- **Hero** — same value prop as current page ("a key-value store that lives
  in one file"), one-command start
- **Interactive demo** — a `<TryIt>` component that runs `PUT`/`GET` against a
  live deployed instance (like the Upstash playground) instead of a static
  screenshot
- **API / quickstart** — copy-paste curl blocks
- **Live status** — ping the deployed `/db` health and show "online"

Deployment: Vercel (already the plan — `landing/vercel.json` exists).

## Issue title

```
Build the landing page with Next.js
```

## Issue body (ready to paste into `gh issue create`)

```markdown
## Why

The project has no committed landing page. There is a static prototype in
`landing/` that was never submitted. A Next.js site gives us:

- a maintainable home page instead of a 327-line single HTML file
- an interactive "try it" demo (not just a screenshot)
- a foundation to host docs later

## What I'm proposing

A minimal Next.js (App Router + TypeScript) site under `landing/`:

- hero + value prop
- interactive PUT/GET demo against a live deploy
- curl quickstart
- Vercel config (already present at landing/vercel.json)

Runs with `npm run dev` locally; `vercel --prod` deploys.

## What I need from the maintainer

- OK to move from the static HTML approach to Next.js?
- Landing page in this repo, or a separate repo?
- Should the interactive demo point at a real hosted instance? If so,
  the maintainer provides the URL; the PR ships with a placeholder.

## Out of scope

- Docs site (separate concern, could reuse this app later)
- Design system / multiple pages — one page, done well
```

## How to actually submit this

```bash
# 1. Create the issue, wait for assignment
gh issue create \
  --title "Build the landing page with Next.js" \
  --body-file /tmp/landing-issue.md

# 2. Once assigned
git checkout -b feat/nextjs-landing
# scaffold in ./landing
# commit, then:
gh pr create --draft --title "feat: Next.js landing page" --body "Closes #<issue-number>"
```

```bash
# Verification
cd landing && npm install && npm run build && npm run lint
```

## Industry inspiration

| Reference | What to steal |
|---|---|
| [Drizzle Studio landing](https://orm.drizzle.team) | Loopback DB UI demo embedded in marketing |
| [Turso](https://turso.tech) | One-command start, code-first hero, interactive terminal |
| [Upstash](https://upstash.com) | Live playground for a key-value store |
| [PocketBase](https://pocketbase.io) | Self-hosted single-binary pitch: zero-config honesty |

### Patterns to borrow

- Interactive "try it" instead of static screenshots (the Store value prop is
  verbs: PUT, GET, DELETE — show them running)
- Layout-shift-free code blocks; copy button
- Honest single-page scope; avoid the generic SaaS hero

### Things to avoid

- Shipping the Next.js build output / `node_modules` (add `.gitignore`)
- Replacing the repo's "no dependency" story with a heavy site
- Confusing Next.js with the Python app — the site is purely presentational

## Notes

- Supersedes `landing-page-and-docs.md` (static HTML plan); that doc can be
  archived when this lands.
- Keep the page dependency-light (no tailwind/component lib optional; use
  plain CSS modules or globals.css to match the current minimal aesthetic).
- The existing `landing/assets/seriousdb-docs.png` can still serve as an
  og-image/fallback until the live demo works.