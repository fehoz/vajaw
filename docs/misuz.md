# misuz

misuz is a validator that detects systemd timer units without a matching service or with `OnCalendar` syntax errors.

## Why
A timer whose service is misnamed loads fine and never triggers anything. A bad OnCalendar value fails silently in older versions. The check validates both.

## Install
```sh
python -m pip install --user misuz
```

## Usage
```sh
misuz /etc/systemd/system
misuz deploy/units/
```
```python
import misuz

report = misuz.timer_problems("/etc/systemd/system")
if report.findings:
    raise SystemExit(report.summary())
```
Exit status 1 signals problems and 2 signals unreadable input, which keeps misuz easy to wire into scripts. Each finding carries a file path and line number, so editors can jump straight to the mistake.

## Example
Running `misuz /etc/systemd/system` on a tree with this mistake prints a line like:
```
backup.timer: Unit=backups.service does not exist; OnCalendar "daily 3:00" is invalid
```

## Options
| Flag | What it does |
|---|---|
| `--json` | output findings as JSON |
| `--next` | print the next trigger time for each timer |
| `--user` | check user units |

## In CI
misuz works well as one step among other linters, because it checks a single thing and says exactly where. Most teams run misuz as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
misuz:
  stage: test
  script:
    - misuz /etc/systemd/system
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.misuz]`, so local runs and CI use the same settings.
```toml
[tool.misuz]
json = true
next = true
user = true
```

## Limits
Calendar parsing follows systemd 252 rules.
