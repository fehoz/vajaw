# korel

korel is a validator that detects GitHub Actions `needs:` entries that name a job missing from the workflow.

## Why
A renamed job leaves its dependents pointing at nothing. GitHub then rejects the whole workflow at run time with a terse error that is easy to miss on a branch. Checking the job graph locally catches it before pushing.

## Install
```sh
go install github.com/korel-dev/korel/cmd/korel@latest
```

## Usage
```sh
korel .github/workflows/release.yml
korel .github/workflows/
```
```go
findings, err := korel.UnknownNeeds(".github/workflows")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
When korel detects nothing it prints nothing and exits 0; syntax errors in the input exit with 2. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Given a file with the mistake, `korel .github/workflows/release.yml` reports:
```
release.yml:58  job "publish" needs "build-wheels", which is not defined (jobs: build_wheels, test)
```

## Options
| Flag | What it does |
|---|---|
| `--cycles` | also report dependency cycles |
| `--suggest` | print the closest job name for each miss |
| `--json` | emit findings as JSON |

## In CI
Point korel at a single file while editing, or at the repository root in CI to audit everything at once. korel works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- repo: local
  hooks:
    - id: korel
      name: korel
      entry: korel .github/workflows/release.yml
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.korel.toml` file at the repository root, which korel reads before parsing flags.
```toml
cycles = true
suggest = true
json = true
```

## Limits
Jobs from reusable workflows are treated as opaque. Matrix-expanded names are not part of `needs:` and are not checked.
