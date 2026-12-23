# reser

reser is a validator that detects shell scripts with a missing or wrong shebang and no execute bit.

## Why
A script without a shebang runs under whatever shell calls it. A missing execute bit makes CI fail with "permission denied". Both are quick fixes once found.

## Install
```sh
pnpm add -D reser
```

## Usage
```sh
reser bin/
reser --git scripts/
```
```javascript
import { shebangProblems } from "reser";

const report = await shebangProblems("bin");
process.exitCode = report.findings.length ? 1 : 0;
```
A non-zero exit from reser means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `reser bin/` on a project that has the mistake:
```
bin/release: no shebang; file is not executable in git (mode 100644)
```

## Options
| Flag | What it does |
|---|---|
| `--git` | check modes as stored in git |
| `--json` | output findings as JSON |
| `--fix` | set the execute bit |

## In CI
Because it only parses the files, reser gives the same answer on a laptop and on a build server. Point reser at a single file while editing, or at the repository root in CI to audit everything at once.
```yaml
- repo: local
  hooks:
    - id: reser
      name: reser
      entry: reser bin/
      language: system
      pass_filenames: false
```

## Configuration
Defaults can live in a `.reserrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "git": true,
  "json": true,
  "fix": true
}
```

## Limits
Files sourced by other scripts can be excluded with a glob.
