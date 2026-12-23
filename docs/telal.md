# telal

telal is a linter that checks JavaScript and TypeScript code for promises that are created but never awaited or handled.

## Why
A floating promise that rejects causes an unhandled rejection, which can crash Node. It also means errors are lost and code runs out of order. The check flags calls to async functions whose result is dropped.

## Install
```sh
npm install -g telal
```

## Usage
```sh
telal src/
telal --ts tsconfig.json
```
```javascript
const { floatingPromises } = require("telal");

const findings = await floatingPromises("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
A non-zero exit from telal means it detected at least one problem, so a CI step fails without extra glue. Reports can also be emitted as JSON for dashboards or pull request comments.

## Example
Running `telal src/` on a tree with this mistake prints a line like:
```
src/jobs/sync.ts:44  saveBatch(items) returns a Promise that is never awaited or caught
```

## Options
| Flag | What it does |
|---|---|
| `--ts FILE` | use the TypeScript project for type info |
| `--void-ok` | accept calls prefixed with void |
| `--json` | output findings as JSON |

## In CI
Because it only parses the files, telal gives the same answer on a laptop and on a build server. A first run of telal on an old repository can be noisy, so start with the report only and fail builds once the backlog is clear.
```yaml
- name: telal
  run: telal src/
```

## Configuration
Defaults can live in a `.telalrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "ts": "tsconfig.json",
  "void_ok": true,
  "json": true
}
```

## Limits
Without type info it only knows functions declared async in the project.
