# resef

resef audits git repositories for merge conflict markers committed by mistake.

## Why
Lines like `<<<<<<< HEAD` sometimes slip through when a conflict is resolved in a hurry. In YAML or JSON they break the file; in Markdown they just look broken. Scanning tracked files catches them before release.

## Install
```sh
python -m pip install --user resef
```

## Usage
```sh
resef .
resef --staged
```
```python
import resef

report = resef.conflict_markers(".")
if report.findings:
    raise SystemExit(report.summary())
```
resef exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Given a file with the mistake, `resef .` reports:
```
src/config/routes.yaml:41  conflict marker "<<<<<<< HEAD" found
```

## Options
| Flag | What it does |
|---|---|
| `--staged` | only scan staged changes, for pre-commit hooks |
| `--exclude GLOB` | skip test fixtures that contain markers on purpose |
| `--json` | output findings as JSON |

## In CI
resef needs no network access and no running services, which makes it safe for locked-down build agents. Point resef at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
resef:
  stage: test
  script:
    - resef .
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.resef]`, so local runs and CI use the same settings.
```toml
[tool.resef]
staged = true
json = true
```

## Limits
Lines of seven equals signs in Markdown headings can look like markers and are only flagged when paired.
