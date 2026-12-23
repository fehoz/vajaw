# vakad

vakad is a validator that checks `.tool-versions` and `.nvmrc` style files for versions that disagree with CI and Docker files.

## Why
The repository says Node 20 in `.nvmrc`, CI uses 18 and the Dockerfile uses 22. Bugs then appear only in one environment. The check collects every declared runtime version and compares them.

## Install
```sh
go install codeberg.org/vakad/vakad@latest
```

## Usage
```sh
vakad .
vakad --runtimes node,python,go .
```
```go
findings, err := vakad.VersionDrift(".")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
A non-zero exit from vakad means it detected at least one problem, so a CI step fails without extra glue. A SARIF writer is built in, so code scanning views can show the problems inline.

## Example
Given a file with the mistake, `vakad .` reports:
```
node: .nvmrc says 20.11, .github/workflows/ci.yml uses 18, Dockerfile FROM node:22
```

## Options
| Flag | What it does |
|---|---|
| `--runtimes LIST` | runtimes to compare |
| `--json` | output findings as JSON |
| `--minor` | also flag minor version differences |

## In CI
Point vakad at a single file while editing, or at the repository root in CI to audit everything at once. Because it only parses the files, vakad gives the same answer on a laptop and on a build server.
```yaml
- repo: local
  hooks:
    - id: vakad
      name: vakad
      entry: vakad .
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.vakad.toml` file at the repository root, which vakad reads before parsing flags.
```toml
runtimes = "node,python,go"
json = true
minor = true
```

## Limits
Versions set in scripts at run time are not found.
