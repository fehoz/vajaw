# dapeb

dapeb checks React components for hooks called inside conditions or loops.

## Why
Hooks must run in the same order on every render. A `useState` inside an `if` works until the condition flips, then state gets mixed up. The check points at the call and the condition.

## Install
```sh
npm install -g dapeb
```

## Usage
```sh
dapeb src/
dapeb --custom-prefix use src/components
```
```javascript
const { conditionalHooks } = require("dapeb");

const findings = await conditionalHooks("src");
findings.forEach(f => console.log(`${f.file}:${f.line} ${f.message}`));
```
A non-zero exit from dapeb means it detected at least one problem, so a CI step fails without extra glue. Output uses the familiar path:line format that most editors and CI annotators understand.

## Example
Here is one finding from `dapeb src/` on a project that has the mistake:
```
src/components/Cart.tsx:31  useEffect called inside if (items.length); hooks must not be conditional
```

## Options
| Flag | What it does |
|---|---|
| `--custom-prefix TEXT` | name prefix for custom hooks |
| `--json` | output findings as JSON |
| `--early-return` | also flag hooks after an early return |

## In CI
Point dapeb at a single file while editing, or at the repository root in CI to audit everything at once. Most teams run dapeb as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip.
```yaml
- name: dapeb
  run: dapeb src/
```

## Configuration
Defaults can live in a `.dapebrc.json` file at the project root, so local runs and CI use the same settings.
```json
{
  "custom_prefix": "use",
  "json": true,
  "early_return": true
}
```

## Limits
Hooks called through aliases are not recognised. Class components are skipped.
