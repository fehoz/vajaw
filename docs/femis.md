# femis

femis is a validator that detects Python `logging` calls that format messages with f-strings or `%` before passing them.

## Why
Formatting the message eagerly costs time even when the level is disabled. It also breaks log aggregation that groups by message template. Passing arguments to the logger fixes both.

## Install
```sh
pip install femis
```

## Usage
```sh
femis src/
femis --levels debug,info app/
```
```python
from femis import eager_logging

for f in eager_logging("src"):
    print(f"{f.path}:{f.line} {f.message}")
```
A non-zero exit from femis means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Given a file with the mistake, `femis src/` reports:
```
src/worker.py:57  logger.debug(f"payload={payload}") formats eagerly; use logger.debug("payload=%s", payload)
```

## Options
| Flag | What it does |
|---|---|
| `--levels LIST` | only flag these levels |
| `--fix` | rewrite simple cases automatically |
| `--json` | output findings as JSON |

## In CI
femis works well as one step among other linters, because it checks a single thing and says exactly where. Running femis in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- name: femis
  run: femis src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.femis]`, so local runs and CI use the same settings.
```toml
[tool.femis]
levels = "debug,info"
fix = true
json = true
```

## Limits
Structured logging libraries such as structlog are skipped. Messages built in helper functions are not traced.
