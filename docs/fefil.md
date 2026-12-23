# fefil

fefil checks JavaScript code for regular expressions with nested quantifiers that can take exponential time.

## Why
A pattern like `(a+)+$` backtracks for ages on crafted input. On a server, one request can block the event loop. The check flags patterns at risk of this ReDoS problem.

## Install
```sh
pnpm add -D fefil
```

## Usage
```sh
fefil src/
fefil --strict lib/
```
```javascript
const { slowRegexes } = require("fefil");

const findings = await slowRegexes("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
Problems make fefil exit with 1, and the summary line at the end counts them by rule. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
Here is one finding from `fefil src/` on a project that has the mistake:
```
src/validate/email.js:4  /^([a-z0-9]+\.)+[a-z]+$/ has nested quantifiers; vulnerable to catastrophic backtracking
```

## Options
| Flag | What it does |
|---|---|
| `--strict` | also flag overlapping alternations |
| `--json` | output findings as JSON |
| `--format sarif` | write a SARIF report |

## In CI
fefil is quick enough to run on every push, and it only reads files, so it never changes what it audits. fefil works well as one step among other linters, because it checks a single thing and says exactly where.
```yaml
- name: fefil
  run: fefil src/
```

## Configuration
Defaults can live in a `.fefilrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "strict": true,
  "json": true
}
```

## Limits
Patterns built from strings at run time are not analysed. It reports risk, not proven attacks.
