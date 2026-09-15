# Agent Instructions

Run `ruff check .` / `ruff format .` (via `uv tool run ruff` or `uv run`) before finishing work. Tests: `uv run python -m unittest discover -s tests -v`.

## Agent skills

This repo is wired for the Matt Pocock engineering skills (installed under `skills/` and per-agent dirs).

### Issue tracker

Issues and specs live in the repo's GitHub Issues, driven through the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical roles mapped onto this repo's labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout: root `CONTEXT.md` plus `docs/adr/`. Created lazily by `/domain-modeling`. See `docs/agents/domain.md`.