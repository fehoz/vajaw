# fomod

fomod is a linter that detects HTML pages with more than one `<h1>` or none at all.

## Why
Pages with no main heading give screen reader users no starting point. Several h1s on one page usually mean a layout component reused the wrong level. The check counts h1 elements per page.

## Install
```sh
pipx install fomod
```

## Usage
```sh
fomod dist/
fomod --allow-multiple dist/docs
```
```python
import fomod

report = fomod.h1_count("dist")
if report.findings:
    raise SystemExit(report.summary())
```
When fomod detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Running `fomod dist/` on a tree with this mistake prints a line like:
```
dist/about.html: 3 <h1> elements (lines 12, 88, 140)
```

## Options
| Flag | What it does |
|---|---|
| `--allow-multiple` | only flag pages with no h1 |
| `--json` | output findings as JSON |
| `--hidden` | count visually hidden headings |

## In CI
Because it only parses the files, fomod gives the same answer on a laptop and on a build server. Running fomod in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
fomod:
  stage: test
  script:
    - fomod dist/
```

## Configuration
Defaults can live in `pyproject.toml` under `[tool.fomod]`, so local runs and CI use the same settings.
```toml
[tool.fomod]
allow_multiple = true
json = true
hidden = true
```

## Limits
Headings inside shadow DOM are not seen.
