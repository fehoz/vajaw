# zabuk

zabuk checks GitHub Actions workflows for `timeout-minutes` missing on jobs, which then run for six hours by default.

## Why
A hung test or stuck network call can hold a runner for the full six-hour limit. Self-hosted runners and paid minutes make that costly. Setting a sensible timeout per job turns the hang into a quick failure.

## Install
```sh
go install codeberg.org/zabuk/zabuk@latest
```

## Usage
```sh
zabuk .github/workflows
zabuk --max 60 .github/workflows/
```
```go
findings, err := zabuk.MissingTimeouts(".github/workflows")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
zabuk returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `zabuk .github/workflows` on a project that has the mistake:
```
e2e.yml:15  job "browser-tests" has no timeout-minutes; default is 360
```

## Options
| Flag | What it does |
|---|---|
| `--max MIN` | flag timeouts larger than this value |
| `--steps` | also require timeouts on long-running steps |
| `--json` | machine-readable output |

## In CI
A first run of zabuk on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear. Running zabuk in a pull request job keeps these problems out of the main branch without anyone having to remember the rule.
```yaml
- repo: local
  hooks:
    - id: zabuk
      name: zabuk
      entry: zabuk .github/workflows
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.zabuk.toml` file at the repository root, which zabuk reads before parsing flags.
```toml
max = 60
steps = true
json = true
```

## Limits
It does not estimate how long a job should take. Reusable workflow calls are checked at the caller.
