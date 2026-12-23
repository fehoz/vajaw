# peket

peket checks git history for commits that add and then remove the same secret-shaped string within a branch.

## Why
Removing a key in a follow-up commit leaves it in history, and squash merges are not guaranteed. Anyone with the branch can still read it. The check lists such pairs so the key gets rotated.

## Install
```sh
pipx install peket
```

## Usage
```sh
peket --range origin/main..HEAD
peket --all
```
```python
from pathlib import Path
from peket import removed_secrets

problems = list(removed_secrets(Path("origin/main..HEAD")))
print(len(problems), "problems")
```
peket exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
When `peket --range origin/main..HEAD` meets this mistake, the report reads:
```
b8e2a41 added AWS key AKIA...7QXZ in config.py; c91f0d2 removed it; rotate the key
```

## Options
| Flag | What it does |
|---|---|
| `--range REVS` | commits to scan |
| `--all` | scan the whole repository history |
| `--json` | output findings as JSON |

## In CI
peket is quick enough to run on every push, and it only reads files, so it never changes what it audits. A first run of peket on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
peket:
  stage: test
  script:
    - peket --range origin/main..HEAD
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.peket]`, so local runs and CI use the same settings.
```toml
[tool.peket]
range = "origin/main..HEAD"
all = true
json = true
```

## Limits
Detection uses common key formats. Values are shown only partly in the output.
