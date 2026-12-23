# notan

notan is a validator that detects source files whose licence header is missing or names the wrong licence.

## Why
Many projects require a header in every file, and some licences need it to apply. New files often miss it. The check compares each header with the expected text.

## Install
```sh
python -m pip install --user notan
```

## Usage
```sh
notan src/
notan --template HEADER.txt --year-range lib/
```
```python
import notan

report = notan.license_headers("src")
if report.findings:
    raise SystemExit(report.summary())
```
When notan detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `notan src/` on a project that has the mistake:
```
src/net/pool.go: no licence header; expected Apache-2.0
```

## Options
| Flag | What it does |
|---|---|
| `--template FILE` | expected header text |
| `--year-range` | accept any year range in the header |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, notan gives the same answer on a laptop and on a build server. A first run of notan on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: notan
  run: notan src/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.notan]`, so local runs and CI use the same settings.
```toml
[tool.notan]
template = "HEADER.txt"
year_range = true
json = true
```

## Limits
Generated files can be excluded with a glob.
