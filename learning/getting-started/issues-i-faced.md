# Issues I faced

## 1. `uv sync` fails with `ModuleNotFoundError: No module named 'encodings'`

### Symptom

```
seriousdb on  main
❯ uv sync
...
  × Failed to build `seriousdb @ file:///home/.../seriousdb`
  ├─▶ The build backend returned an error
  ╰─▶ Call to `setuptools.build_meta.build_editable` failed (exit status: 1)

      [stderr]
      Python path configuration:
        PYTHONHOME = '/tmp/.mount_teraxCEPpIi/usr/'
        ...
      Fatal Python error: init_fs_encoding:
        failed to get the Python codec of the filesystem encoding
      ModuleNotFoundError: No module named 'encodings'
```

### What's actually happening

This is **not a bug in seriousdb**. The error comes from a clash between
`uv`'s build isolation and the environment's `PYTHONHOME` / `PYTHONPATH`
variables.

When you run `uv sync`, `uv` spawns a fresh, isolated Python interpreter
to build the package. If `PYTHONHOME` is set in your shell — for example
by an AppImage, Snap, or a Nix environment — that fresh interpreter picks
up the wrong `sys.path`, finds an incompatible `encodings` module (or
doesn't find it at all), and dies before any seriousdb code runs.

The hint about adding `encodings` to `build-system.requires` is a red
herring. The `encodings` module is part of Python's stdlib; it only
goes missing when the interpreter is pointed at the wrong prefix.

### How to reproduce

Any environment with `PYTHONHOME` set will hit this. In this repo:

```bash
PYTHONHOME=/tmp/.mount_teraxCEPpIi/usr/ uv sync   # fails
env -u PYTHONHOME uv sync                          # succeeds
```

Confirmed by copying `pyproject.toml` + `src/` to a clean temp directory
and running both variants.

### The fix

Unset `PYTHONHOME` and `PYTHONPATH` before running any `uv` or `python`
commands inside this repo:

```bash
env -u PYTHONHOME -u PYTHONPATH uv sync
env -u PYTHONHOME -u PYTHONPATH uv run run.py
```

Or make it permanent in your shell profile:

```bash
# Remove these lines (or guard them to only apply outside .venv):
unset PYTHONHOME
unset PYTHONPATH
```

### Why the .venv was empty

The first `uv sync` attempt failed before writing anything into `.venv`.
The virtualenv exists (with just the bare skeleton) but has no packages
installed — so running `.venv/bin/python` directly also fails with the
same `encodings` error because the env vars are inherited.

### Verdict

Not a seriousdb issue. However, it would be nice to add a **Troubleshooting**
section to `README.md` or `docs/development.md` noting this, especially
since the AppImage / Nix / container environment this happens in is common
for developers. A small docs PR could help future contributors.

---

## 2. Missing blank line in `cache.py` (ruff)

Running `ruff check .` on the current `main` reports:

```
src/seriousdb/cache.py:5:1: E302 expected 2 blank lines, found 1
```

This is a trivial linting issue — `threading.Lock` import should be
followed by two blank lines before the class definition. Not blocking,
but shows the codebase doesn't yet enforce formatting in CI.
