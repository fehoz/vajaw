# kogud

kogud audits GitLab CI pipelines for jobs that mix `only/except` with `rules`, which GitLab rejects.

## Why
Older pipelines used `only` and `except`, newer ones use `rules`. Adding `rules` to a job that inherits `only` from a template makes the whole pipeline invalid. The failure points at the job but not at the template that caused it.

## Install
```sh
go install github.com/kogud-dev/kogud/cmd/kogud@latest
```

## Usage
```sh
kogud .gitlab-ci.yml
kogud --explain deploy .gitlab-ci.yml
```
```go
findings, err := kogud.MixedRules(".gitlab-ci.yml")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
kogud exits with 0 on a clean run, 1 when it detects problems and 2 when a file cannot be parsed. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
A run of `kogud .gitlab-ci.yml` that catches the mistake shows:
```
.gitlab-ci.yml:121  job "deploy" has rules and inherits only: from .legacy_base (line 14)
```

## Options
| Flag | What it does |
|---|---|
| `--explain JOB` | show where each key of a job came from |
| `--migrate` | suggest equivalent rules for only/except blocks |
| `--format json` | emit JSON |

## In CI
kogud needs no network access and no running services, which makes it safe for locked-down build agents. Point kogud at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: kogud
      name: kogud
      entry: kogud .gitlab-ci.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.kogud.toml` file at the repository root, which kogud reads before parsing flags.
```toml
explain = "deploy"
migrate = true
```

## Limits
It follows `extends` and local includes only. YAML anchors are expanded before the check.
