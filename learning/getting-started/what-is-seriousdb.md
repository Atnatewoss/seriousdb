# What is seriousdb?

## One-line summary

A tiny HTTP-based key-value store written in Python. Store and retrieve
strings by name — nothing else, nothing more.

## What problem does it solve?

Sometimes you need somewhere to put a few key-value pairs — a user
preference, a feature flag, a counter — and you don't want to set up
Postgres, Redis, or anything with a daemon. seriousdb gives you that
space with one command and one file on disk.

## How does it work?

```
┌─────────────────────────────────────────────┐
│  FastAPI app (Python)                       │
│                                             │
│  In-memory dict:  {"name": "Alice", ...}    │
│         ▲ writes                           │
│         │ in JSON                          │
│         ▼                                  │
│  .sdb file on disk                          │
└─────────────────────────────────────────────┘
```

- **Startup:** the app reads `.sdb` from disk into a Python dictionary.
  If the file doesn't exist, it creates one containing
  `{"default": "default"}`.
- **PUT `/db?key=…&value=…`:** inserts or overwrites the key in memory,
  then writes the whole dict back to `.sdb` (in a background task).
- **GET `/db?key=…`:** returns the value for that key.
- **HEAD `/db?key=…`:** returns 200 if the key exists, 404 if not.
- **DELETE `/db?key=…`:** removes the key from memory and returns the old
  value. **Note:** as of the current code, the delete is NOT written to
  disk — meaning a server restart will bring the deleted key back. This
  is a known bug (see [issue #131](https://github.com/danieldeer/seriousdb/pull/131)).

## What is `.sdb`?

Just a JSON file:

```json
{"default": "default", "name": "Alice"}
```

Every PUT rewrites the entire file. There is no database engine — it's
just a Python dict serialised to disk.

## What is NOT in scope (yet)?

- Authentication / authorisation
- Persistence safety (atomic writes, crash recovery)
- Multiple processes accessing the same `.sdb` file
- Richer data types (strings only for now)

All of these are open issues on the GitHub repo.
